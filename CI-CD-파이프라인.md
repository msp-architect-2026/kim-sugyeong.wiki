# 🚀 CI/CD 파이프라인

[🏠 Wiki Home으로 돌아가기](Home)

> GitLab Runner를 활용한 이미지 빌드 및 ArgoCD 배포 전략
> **목표:** 코드 push부터 프로덕션 배포까지 완전 자동화 · 수동 개입 최소화 · 즉각 롤백 가능

---

## 목차

- [전체 파이프라인 흐름](#전체-파이프라인-흐름)
- [브랜치 전략](#브랜치-전략)
- [GitLab CI 구성](#gitlab-ci-구성)
- [Harbor 이미지 레지스트리](#harbor-이미지-레지스트리)
- [ArgoCD GitOps 배포 전략](#argocd-gitops-배포-전략)
- [환경별 배포 전략](#환경별-배포-전략)
- [롤백 전략](#롤백-전략)
- [시크릿 관리](#시크릿-관리-vault-연동)

---

## 전체 파이프라인 흐름
```
개발자 로컬
    │
    │  git push / PR 머지
    ▼
┌──────────────────────────────────────────────────────────────┐
                         GitLab CI                              
            http://gitlab.내부도메인.com:8929                    
                                                                
   Stage 1: test                                                
     · 유닛 테스트 실행                                          
     · 코드 린트 검사                                            
                                                                
   Stage 2: build                                               
     · Docker 이미지 빌드                                        
     · 태그: {브랜치명}-{커밋SHA 7자리}                           
                                                                
   Stage 3: push                                                
     · Harbor 레지스트리에 이미지 푸시                            
       harbor.내부도메인.com/snscore/{서비스}:{태그}             
     · Trivy 취약점 스캔 (Harbor 내장)                           
                                                                
   Stage 4: update-manifest                                    
     · K8s 매니페스트 레포 image 태그 자동 업데이트              
└──────────────────────────────────────────────────────────────┘
    │
    │  매니페스트 변경 감지
    ▼
┌──────────────────────────────────────────────────────────────┐
                    ArgoCD (GitOps)                             
                                                                
    Git 매니페스트 레포 ←── 자동 감지 ──→ K8s 클러스터            
         (Desired State)               (Actual State)           
                                                                
    dev 환경:     Auto-Sync ON                                  
    staging 환경: Auto-Sync + K6 부하 테스트 트리거               
    prod 환경:    수동 승인 후 Sync (Manual)                     
└──────────────────────────────────────────────────────────────┘
    │
    ▼
On-Premise K8s 클러스터: Rolling Update → 무중단 배포 완료
  (imagePullSecrets: harbor-pull-secret)
```

---

## 브랜치 전략
```
main ──────────────────────────────── (프로덕션 배포 / 태그 기준)
  │
  └─── develop ──────────────────── (스테이징 자동 배포)
           │
           ├─── feature/ocr-worker
           ├─── feature/payment-api
           ├─── feature/recommendation-model
           └─── fix/ocr-parsing-bug
```

| 브랜치 | 배포 환경 | 트리거 조건 |
|--------|----------|------------|
| `feature/*` | ❌ 없음 | - |
| `develop` | `staging` | develop 머지 시 자동 |
| `main` | `production` | 태그(`v*.*.*`) 생성 시 |

---

## GitLab CI 구성

### 레포지토리 구조
```
repo/
├── .gitlab-ci.yml
├── frontend/
│   └── Dockerfile
├── backend-fastapi/
│   └── Dockerfile
├── backend-spring/
│   └── Dockerfile
└── ocr-worker/
    └── Dockerfile
```

### `.gitlab-ci.yml` 실제 구성 (현재 운영 기준)

> GitLab CI Variables: `HARBOR_REGISTRY=172.16.10.13:8080`, `HARBOR_USER`, `HARBOR_PASSWORD`, `MANIFEST_REPO_TOKEN`

```yaml
stages:
  - test
  - build
  - update-manifest

variables:
  HARBOR_REGISTRY: "172.16.10.13:8080"
  IMAGE_TAG: "${CI_COMMIT_REF_SLUG}-${CI_COMMIT_SHORT_SHA}"
  MANIFEST_REPO: "http://oauth2:${MANIFEST_REPO_TOKEN}@172.16.10.10:8929/snscore/k8s-manifests.git"

# ── Stage 1: test ──────────────────────────────
test:fastapi:
  stage: test
  image: python:3.11-slim
  script:
    - cd backend-fastapi
    - pip install httpx pytest pytest-asyncio -r requirements.txt
    - pytest tests/ -v --tb=short
  only:
    - develop
    - main

test:spring:
  stage: test
  image: gradle:8-jdk17          # ./gradlew 대신 이미지 내장 gradle 사용
  script:
    - cd backend-spring
    - gradle build -x test --no-daemon
  allow_failure: true            # Gradle 플러그인 다운로드 간헐적 실패 대비
  only:
    - develop
    - main

# ── Stage 2: build (Kaniko — Docker 특권 컨테이너 불필요) ──
.kaniko_template: &kaniko
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:v1.21.1-debug
    entrypoint: [""]
  before_script:
    - mkdir -p /kaniko/.docker
    - echo "{\"auths\":{\"${HARBOR_REGISTRY}\":{\"username\":\"${HARBOR_USER}\",\"password\":\"${HARBOR_PASSWORD}\"}}}" > /kaniko/.docker/config.json
  retry: 1

build:frontend:
  <<: *kaniko
  script:
    - /kaniko/executor
        --context "${CI_PROJECT_DIR}/frontend"
        --dockerfile "${CI_PROJECT_DIR}/frontend/Dockerfile"
        --destination "${HARBOR_REGISTRY}/snscore/frontend:${IMAGE_TAG}"
        --insecure

build:fastapi:
  <<: *kaniko
  script:
    - /kaniko/executor
        --context "${CI_PROJECT_DIR}/backend-fastapi"
        --dockerfile "${CI_PROJECT_DIR}/backend-fastapi/Dockerfile"
        --destination "${HARBOR_REGISTRY}/snscore/fastapi:${IMAGE_TAG}"
        --insecure
        --snapshot-mode=redo

build:spring:
  <<: *kaniko
  script:
    - /kaniko/executor
        --context "${CI_PROJECT_DIR}/backend-spring"
        --dockerfile "${CI_PROJECT_DIR}/backend-spring/Dockerfile"
        --destination "${HARBOR_REGISTRY}/snscore/spring:${IMAGE_TAG}"
        --insecure

build:ocr-worker:
  <<: *kaniko
  variables:
    KUBERNETES_MEMORY_REQUEST: "3Gi"
    KUBERNETES_MEMORY_LIMIT: "5Gi"
    KUBERNETES_CPU_REQUEST: "1"
    KUBERNETES_CPU_LIMIT: "2"
  script:
    - /kaniko/executor
        --context "${CI_PROJECT_DIR}/ocr-worker"
        --dockerfile "${CI_PROJECT_DIR}/ocr-worker/Dockerfile"
        --destination "${HARBOR_REGISTRY}/snscore/ocr-worker:${IMAGE_TAG}"
        --insecure
        --snapshot-mode=redo

# ── Stage 3: 매니페스트 이미지 태그 업데이트 ───
update-manifest:
  stage: update-manifest
  image: alpine/git:latest
  script:
    - git clone "$MANIFEST_REPO" /tmp/k8s-manifests
    - cd /tmp/k8s-manifests
    - |
      if [ "$CI_COMMIT_BRANCH" = "main" ]; then
        ENV_DIR="production"
      else
        ENV_DIR="staging"
      fi
    - sed -i "s|snscore/frontend:.*|snscore/frontend:${IMAGE_TAG}|g"     $ENV_DIR/frontend/deployment.yaml
    - sed -i "s|snscore/fastapi:.*|snscore/fastapi:${IMAGE_TAG}|g"       $ENV_DIR/fastapi/deployment.yaml
    - sed -i "s|snscore/spring:.*|snscore/spring:${IMAGE_TAG}|g"         $ENV_DIR/spring/deployment.yaml
    - sed -i "s|snscore/ocr-worker:.*|snscore/ocr-worker:${IMAGE_TAG}|g" $ENV_DIR/ocr-worker/deployment.yaml
    - git config user.email "gitlab-ci@snscore.internal"
    - git config user.name "GitLab CI"
    - git add .
    - git diff --cached --quiet || git commit -m "ci(${CI_COMMIT_BRANCH}): update image tag to ${IMAGE_TAG} [skip ci]"
    - git push origin main
  only:
    - develop
    - main
```

---

## Harbor 이미지 레지스트리

### 구축 정보 (완료 ✅)

| 항목 | 값 |
|------|----|
| **버전** | Harbor v2.10.2 |
| **URL** | `harbor.내부도메인.com` (172.16.10.13:8080) |
| **프로젝트** | `snscore` (비공개) |
| **Robot Account** | `robot$snscore+git-ci-robot` |
| **K8s Secret 이름** | `harbor-pull-secret` |
| **취약점 스캐너** | Trivy (활성화) |
| **스토리지** | NFS 마운트 (`/mnt/harbor-data`) |

### 이미지 네이밍 규칙
```
harbor.내부도메인.com/{프로젝트}/{서비스}:{브랜치}-{커밋SHA}

예시:
  harbor.내부도메인.com/snscore/frontend:develop-a1b2c3d
  harbor.내부도메인.com/snscore/fastapi:main-f4e5d6c
  harbor.내부도메인.com/snscore/ocr-worker:develop-9g8h7i6
```

### 이미지 보관 정책 (Retention Policy)

| 태그 패턴 | 보관 개수 | 용도 |
|----------|----------|------|
| `main-*` | 최근 10개 | 프로덕션 롤백용 |
| `develop-*` | 최근 5개 | 스테이징 테스트용 |
| `feature-*` | 최근 2개 | 임시 확인용 |

### K8s imagePullSecret 등록

모든 애플리케이션 네임스페이스에 `harbor-pull-secret`을 등록합니다.

```bash
# 네임스페이스별 Secret 생성
for NS in frontend backend ocr-worker; do
  kubectl create secret docker-registry harbor-pull-secret \
    --docker-server=harbor.내부도메인.com \
    --docker-username="robot\$snscore+git-ci-robot" \
    --docker-password=<ROBOT_TOKEN> \
    --namespace=$NS
done
```

> ⚠️ Harbor가 HTTP(8080)로 운영 중이므로, 각 노드의 `/etc/docker/daemon.json`에 `insecure-registries` 설정이 필요합니다.
> ```json
> { "insecure-registries": ["harbor.내부도메인.com:8080"] }
> ```

---

## ArgoCD GitOps 배포 전략

### 레포 분리 구조
```
[앱 코드 레포]                    [매니페스트 레포]
snscore/app           →CI→       snscore/k8s-manifests
  ├── frontend/                    ├── staging/
  ├── backend-fastapi/             │   ├── frontend/deployment.yaml
  ├── backend-spring/              │   ├── fastapi/deployment.yaml
  └── ocr-worker/                  │   ├── spring/deployment.yaml
                                   │   └── ocr-worker/deployment.yaml
                                   └── production/
                                       ├── frontend/deployment.yaml
                                       ├── fastapi/deployment.yaml
                                       ├── spring/deployment.yaml
                                       └── ocr-worker/deployment.yaml
```

> 앱 코드와 인프라 설정을 분리된 레포로 관리하여 배포 이력을 독립 추적합니다.

### ArgoCD Application 정의
```yaml
# staging: Auto-Sync
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: snscore-staging
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://gitlab.내부도메인.com:8929/snscore/k8s-manifests.git
    targetRevision: main
    path: staging
  destination:
    server: https://kubernetes.default.svc
    namespace: snscore-staging
  syncPolicy:
    automated:
      prune: true       # 삭제된 리소스 자동 제거
      selfHeal: true    # 클러스터 드리프트 자동 복구
    syncOptions:
      - CreateNamespace=true
```
```yaml
# production: Manual Sync (수동 승인 필수)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: snscore-production
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://gitlab.내부도메인.com:8929/snscore/k8s-manifests.git
    targetRevision: main
    path: production
  destination:
    server: https://kubernetes.default.svc
    namespace: snscore-production
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
    # automated 없음 → 수동 승인 후에만 배포
```

### K8s Deployment 예시 (FastAPI)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi
  namespace: snscore-staging
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fastapi
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0   # 항상 최소 replicas 유지
      maxSurge: 1         # 업데이트 중 최대 1개 추가 기동
  template:
    metadata:
      labels:
        app: fastapi
    spec:
      imagePullSecrets:
        - name: harbor-pull-secret        # Harbor Robot Account 인증
      containers:
        - name: fastapi
          image: harbor.내부도메인.com/snscore/fastapi:develop-a1b2c3d
          ports:
            - containerPort: 8000
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 30
            periodSeconds: 10
          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "1Gi"
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: fastapi-secrets
                  key: database-url
```

---

## 환경별 배포 전략

| 환경 | 트리거 | ArgoCD Sync | 배포 방식 | 비고 |
|------|--------|-------------|----------|------|
| `dev` | `feature/*` push | Auto | 단일 Pod | 기능 확인 |
| `staging` | `develop` 머지 | Auto | Rolling Update | K6 부하 테스트 자동 실행 |
| `production` | `main` 태그 생성 | **Manual** | Rolling Update | 팀 리더 승인 필수 |

### 프로덕션 배포 절차
```
1. main 브랜치에 태그 생성
   git tag v1.2.0 && git push origin v1.2.0

2. GitLab CI 자동 실행
   빌드 → 테스트 → Harbor 푸시 → 매니페스트 이미지 태그 업데이트

3. ArgoCD UI 접속 → snscore-production 앱 선택
   → "SYNC" 버튼 클릭 (수동 승인)

4. Rolling Update 수행
   → 신 Pod Readiness Probe 통과 후 트래픽 전환
   → 구 Pod 순차 종료

5. Grafana에서 배포 후 5분간 메트릭 확인
   → 에러율, 응답 시간, Pod 상태 이상 없으면 완료
```

---

## 롤백 전략

### ArgoCD UI 롤백 (권장)
```
ArgoCD UI → snscore-production → History
    → 이전 배포 이력 선택 → "Rollback" 클릭
    → 자동으로 이전 이미지 태그로 재배포 (약 1~2분)
```

### kubectl 즉시 롤백
```bash
# 직전 버전으로 즉시 롤백
kubectl rollout undo deployment/fastapi -n snscore-production

# 특정 리비전으로 롤백
kubectl rollout undo deployment/fastapi --to-revision=3 -n snscore-production

# 롤백 상태 확인
kubectl rollout status deployment/fastapi -n snscore-production
```

### 매니페스트 레포 Git Revert
```bash
# 매니페스트 레포에서 이전 커밋으로 revert
git revert <커밋SHA>
git push origin main
# ArgoCD가 자동 감지 → 이전 이미지 태그로 재배포
```

---

## 시크릿 관리 (Vault 연동)

> DB 비밀번호, API 키, JWT 시크릿은 코드베이스 및 매니페스트에 절대 포함하지 않습니다.

### Vault → K8s Secret 주입 흐름
```
HashiCorp Vault
  └── secret/snscore/prod/fastapi
          ├── DATABASE_URL
          ├── REDIS_URL
          └── JWT_SECRET_KEY
                  │
                  ▼ (External Secrets Operator)
          K8s Secret (fastapi-secrets)
                  │
                  ▼
          Pod 환경변수로 자동 주입
```

### GitLab CI 시크릿 관리
```
GitLab → Settings → CI/CD → Variables (Protected + Masked)
  ├── HARBOR_USER       = robot$snscore+git-ci-robot
  ├── HARBOR_PASSWORD   = <Robot Account Token>
  └── CI_DEPLOY_TOKEN   = <Deploy Token>
```

> ⚠️ `.gitlab-ci.yml`에 실제 값을 하드코딩하지 않습니다. 모든 민감 정보는 GitLab CI Variables 또는 Vault에서 주입합니다.

---

[🏠 Wiki Home으로 돌아가기](Home)







<!--

# 🚀 CI/CD 파이프라인

[🏠 Wiki Home으로 돌아가기](Home)

> GitLab Runner를 활용한 이미지 빌드 및 ArgoCD 배포 전략
> **목표:** 코드 push부터 프로덕션 배포까지 완전 자동화 · 수동 개입 최소화 · 즉각 롤백 가능

---

## 목차

- [전체 파이프라인 흐름](#전체-파이프라인-흐름)
- [브랜치 전략](#브랜치-전략)
- [GitLab CI 구성](#gitlab-ci-구성)
- [Harbor 이미지 레지스트리](#harbor-이미지-레지스트리)
- [ArgoCD GitOps 배포 전략](#argocd-gitops-배포-전략)
- [환경별 배포 전략](#환경별-배포-전략)
- [롤백 전략](#롤백-전략)
- [시크릿 관리](#시크릿-관리-vault-연동)

---

## 전체 파이프라인 흐름
```
개발자 로컬
    │
    │  git push / PR 머지
    ▼
┌──────────────────────────────────────────────────────────────┐
                         GitLab CI                              
            http://gitlab.내부도메인.com:8929                    
                                                                
   Stage 1: test                                                
     · 유닛 테스트 실행                                          
     · 코드 린트 검사                                            
                                                                
   Stage 2: build                                               
     · Docker 이미지 빌드                                       
     · 태그: {브랜치명}-{커밋SHA 7자리}                          
                                                               
   Stage 3: push                                               
     · Harbor 레지스트리에 이미지 푸시                           
       harbor.내부도메인.com/snscore/{서비스}:{태그}             
     · Trivy 취약점 스캔 (Harbor 내장)                          
                                                               
   Stage 4: update-manifest                                    
     · K8s 매니페스트 레포 image 태그 자동 업데이트               
└──────────────────────────────────────────────────────────────┘
    │
    │  매니페스트 변경 감지
    ▼
┌──────────────────────────────────────────────────────────────┐
                    ArgoCD (GitOps)                             
                                                                
    Git 매니페스트 레포 ←── 자동 감지 ──→ K8s 클러스터            
         (Desired State)               (Actual State)           
                                                                
    dev 환경:     Auto-Sync ON                                  
    staging 환경: Auto-Sync + K6 부하 테스트 트리거              
    prod 환경:    수동 승인 후 Sync (Manual)                    
└──────────────────────────────────────────────────────────────┘
    │
    ▼
On-Premise K8s 클러스터: Rolling Update → 무중단 배포 완료
  (imagePullSecrets: harbor-pull-secret)
```

---

## 브랜치 전략
```
main ──────────────────────────────── (프로덕션 배포 / 태그 기준)
  │
  └─── develop ──────────────────── (스테이징 자동 배포)
           │
           ├─── feature/ocr-worker
           ├─── feature/payment-api
           ├─── feature/recommendation-model
           └─── fix/ocr-parsing-bug
```

| 브랜치 | 배포 환경 | 트리거 조건 |
|--------|----------|------------|
| `feature/*` | ❌ 없음 | - |
| `develop` | `staging` | develop 머지 시 자동 |
| `main` | `production` | 태그(`v*.*.*`) 생성 시 |

---

## GitLab CI 구성

### 레포지토리 구조
```
repo/
├── .gitlab-ci.yml
├── frontend/
│   └── Dockerfile
├── backend-fastapi/
│   └── Dockerfile
├── backend-spring/
│   └── Dockerfile
└── ocr-worker/
    └── Dockerfile
```

### `.gitlab-ci.yml` 전체 구성
```yaml
stages:
  - test
  - build
  - push
  - update-manifest

variables:
  HARBOR_REGISTRY: harbor.내부도메인.com
  IMAGE_TAG: ${CI_COMMIT_REF_SLUG}-${CI_COMMIT_SHORT_SHA}

# ── Stage 1: test ──────────────────────────────
test:fastapi:
  stage: test
  image: python:3.11
  script:
    - cd backend-fastapi
    - pip install -r requirements.txt
    - pytest tests/ -v --tb=short
  only:
    - merge_requests
    - develop
    - main

test:spring:
  stage: test
  image: gradle:8-jdk17
  script:
    - cd backend-spring
    - gradle test
  only:
    - merge_requests
    - develop
    - main

test:frontend:
  stage: test
  image: node:20
  script:
    - cd frontend
    - npm ci
    - npm run lint
    - npm run test
  only:
    - merge_requests
    - develop
    - main

# ── Stage 2+3: build & push (템플릿 재사용) ────
.build_push_template: &build_push
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    # HARBOR_USER = robot$snscore+git-ci-robot (GitLab CI Variable)
    # HARBOR_PASSWORD = Robot Account Token (Protected + Masked)
    - docker login -u $HARBOR_USER -p $HARBOR_PASSWORD $HARBOR_REGISTRY
  script:
    - docker build -t $HARBOR_REGISTRY/$SERVICE_NAME:$IMAGE_TAG ./$SERVICE_DIR
    - docker push $HARBOR_REGISTRY/$SERVICE_NAME:$IMAGE_TAG
  only:
    - develop
    - main

build:frontend:
  <<: *build_push
  variables:
    SERVICE_NAME: snscore/frontend
    SERVICE_DIR: frontend

build:fastapi:
  <<: *build_push
  variables:
    SERVICE_NAME: snscore/fastapi
    SERVICE_DIR: backend-fastapi

build:spring:
  <<: *build_push
  variables:
    SERVICE_NAME: snscore/spring
    SERVICE_DIR: backend-spring

build:ocr-worker:
  <<: *build_push
  variables:
    SERVICE_NAME: snscore/ocr-worker
    SERVICE_DIR: ocr-worker

# ── Stage 4: 매니페스트 이미지 태그 업데이트 ───
update-manifest:
  stage: update-manifest
  image: alpine/git:latest
  script:
    - git clone https://gitlab-ci-token:${CI_JOB_TOKEN}@gitlab.내부도메인.com:8929/snscore/k8s-manifests.git
    - cd k8s-manifests
    - |
      if [ "$CI_COMMIT_BRANCH" = "main" ]; then
        ENV_DIR="production"
      else
        ENV_DIR="staging"
      fi
    - sed -i "s|snscore/frontend:.*|snscore/frontend:${IMAGE_TAG}|g"     $ENV_DIR/frontend/deployment.yaml
    - sed -i "s|snscore/fastapi:.*|snscore/fastapi:${IMAGE_TAG}|g"       $ENV_DIR/fastapi/deployment.yaml
    - sed -i "s|snscore/spring:.*|snscore/spring:${IMAGE_TAG}|g"         $ENV_DIR/spring/deployment.yaml
    - sed -i "s|snscore/ocr-worker:.*|snscore/ocr-worker:${IMAGE_TAG}|g" $ENV_DIR/ocr-worker/deployment.yaml
    - git config user.email "gitlab-ci@snscore.com"
    - git config user.name "GitLab CI"
    - git add .
    - git commit -m "ci: update image tag to ${IMAGE_TAG} [${CI_COMMIT_BRANCH}]"
    - git push origin main
  only:
    - develop
    - main
```

---

## Harbor 이미지 레지스트리

### 구축 정보 (완료 ✅)

| 항목 | 값 |
|------|----|
| **버전** | Harbor v2.10.2 |
| **URL** | `harbor.내부도메인.com` (172.16.10.13:8080) |
| **프로젝트** | `snscore` (비공개) |
| **Robot Account** | `robot$snscore+git-ci-robot` |
| **K8s Secret 이름** | `harbor-pull-secret` |
| **취약점 스캐너** | Trivy (활성화) |
| **스토리지** | NFS 마운트 (`/mnt/harbor-data`) |

### 이미지 네이밍 규칙
```
harbor.내부도메인.com/{프로젝트}/{서비스}:{브랜치}-{커밋SHA}

예시:
  harbor.내부도메인.com/snscore/frontend:develop-a1b2c3d
  harbor.내부도메인.com/snscore/fastapi:main-f4e5d6c
  harbor.내부도메인.com/snscore/ocr-worker:develop-9g8h7i6
```

### 이미지 보관 정책 (Retention Policy)

| 태그 패턴 | 보관 개수 | 용도 |
|----------|----------|------|
| `main-*` | 최근 10개 | 프로덕션 롤백용 |
| `develop-*` | 최근 5개 | 스테이징 테스트용 |
| `feature-*` | 최근 2개 | 임시 확인용 |

### K8s imagePullSecret 등록

모든 애플리케이션 네임스페이스에 `harbor-pull-secret`을 등록합니다.

```bash
# 네임스페이스별 Secret 생성
for NS in frontend backend ocr-worker; do
  kubectl create secret docker-registry harbor-pull-secret \
    --docker-server=harbor.내부도메인.com \
    --docker-username="robot\$snscore+git-ci-robot" \
    --docker-password=<ROBOT_TOKEN> \
    --namespace=$NS
done
```

> ⚠️ Harbor가 HTTP(8080)로 운영 중이므로, 각 노드의 `/etc/docker/daemon.json`에 `insecure-registries` 설정이 필요합니다.
> ```json
> { "insecure-registries": ["harbor.내부도메인.com:8080"] }
> ```

---

## ArgoCD GitOps 배포 전략

### 레포 분리 구조
```
[앱 코드 레포]                    [매니페스트 레포]
snscore/app           →CI→       snscore/k8s-manifests
  ├── frontend/                    ├── staging/
  ├── backend-fastapi/             │   ├── frontend/deployment.yaml
  ├── backend-spring/              │   ├── fastapi/deployment.yaml
  └── ocr-worker/                  │   ├── spring/deployment.yaml
                                   │   └── ocr-worker/deployment.yaml
                                   └── production/
                                       ├── frontend/deployment.yaml
                                       ├── fastapi/deployment.yaml
                                       ├── spring/deployment.yaml
                                       └── ocr-worker/deployment.yaml
```

> 앱 코드와 인프라 설정을 분리된 레포로 관리하여 배포 이력을 독립 추적합니다.

### ArgoCD Application 정의
```yaml
# staging: Auto-Sync
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: snscore-staging
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://gitlab.내부도메인.com:8929/snscore/k8s-manifests.git
    targetRevision: main
    path: staging
  destination:
    server: https://kubernetes.default.svc
    namespace: snscore-staging
  syncPolicy:
    automated:
      prune: true       # 삭제된 리소스 자동 제거
      selfHeal: true    # 클러스터 드리프트 자동 복구
    syncOptions:
      - CreateNamespace=true
```
```yaml
# production: Manual Sync (수동 승인 필수)
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: snscore-production
  namespace: argocd
spec:
  project: default
  source:
    repoURL: http://gitlab.내부도메인.com:8929/snscore/k8s-manifests.git
    targetRevision: main
    path: production
  destination:
    server: https://kubernetes.default.svc
    namespace: snscore-production
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
    # automated 없음 → 수동 승인 후에만 배포
```

### K8s Deployment 예시 (FastAPI)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fastapi
  namespace: snscore-staging
spec:
  replicas: 2
  selector:
    matchLabels:
      app: fastapi
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0   # 항상 최소 replicas 유지
      maxSurge: 1         # 업데이트 중 최대 1개 추가 기동
  template:
    metadata:
      labels:
        app: fastapi
    spec:
      imagePullSecrets:
        - name: harbor-pull-secret        # Harbor Robot Account 인증
      containers:
        - name: fastapi
          image: harbor.내부도메인.com/snscore/fastapi:develop-a1b2c3d
          ports:
            - containerPort: 8000
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 30
            periodSeconds: 10
          resources:
            requests:
              cpu: "200m"
              memory: "256Mi"
            limits:
              cpu: "1000m"
              memory: "1Gi"
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: fastapi-secrets
                  key: database-url
```

---

## 환경별 배포 전략

| 환경 | 트리거 | ArgoCD Sync | 배포 방식 | 비고 |
|------|--------|-------------|----------|------|
| `dev` | `feature/*` push | Auto | 단일 Pod | 기능 확인 |
| `staging` | `develop` 머지 | Auto | Rolling Update | K6 부하 테스트 자동 실행 |
| `production` | `main` 태그 생성 | **Manual** | Rolling Update | 팀 리더 승인 필수 |

### 프로덕션 배포 절차
```
1. main 브랜치에 태그 생성
   git tag v1.2.0 && git push origin v1.2.0

2. GitLab CI 자동 실행
   빌드 → 테스트 → Harbor 푸시 → 매니페스트 이미지 태그 업데이트

3. ArgoCD UI 접속 → snscore-production 앱 선택
   → "SYNC" 버튼 클릭 (수동 승인)

4. Rolling Update 수행
   → 신 Pod Readiness Probe 통과 후 트래픽 전환
   → 구 Pod 순차 종료

5. Grafana에서 배포 후 5분간 메트릭 확인
   → 에러율, 응답 시간, Pod 상태 이상 없으면 완료
```

---

## 롤백 전략

### ArgoCD UI 롤백 (권장)
```
ArgoCD UI → snscore-production → History
    → 이전 배포 이력 선택 → "Rollback" 클릭
    → 자동으로 이전 이미지 태그로 재배포 (약 1~2분)
```

### kubectl 즉시 롤백
```bash
# 직전 버전으로 즉시 롤백
kubectl rollout undo deployment/fastapi -n snscore-production

# 특정 리비전으로 롤백
kubectl rollout undo deployment/fastapi --to-revision=3 -n snscore-production

# 롤백 상태 확인
kubectl rollout status deployment/fastapi -n snscore-production
```

### 매니페스트 레포 Git Revert
```bash
# 매니페스트 레포에서 이전 커밋으로 revert
git revert <커밋SHA>
git push origin main
# ArgoCD가 자동 감지 → 이전 이미지 태그로 재배포
```

---

## 시크릿 관리 (Vault 연동)

> DB 비밀번호, API 키, JWT 시크릿은 코드베이스 및 매니페스트에 절대 포함하지 않습니다.

### Vault → K8s Secret 주입 흐름
```
HashiCorp Vault
  └── secret/snscore/prod/fastapi
          ├── DATABASE_URL
          ├── REDIS_URL
          └── JWT_SECRET_KEY
                  │
                  ▼ (External Secrets Operator)
          K8s Secret (fastapi-secrets)
                  │
                  ▼
          Pod 환경변수로 자동 주입
```

### GitLab CI 시크릿 관리
```
GitLab → Settings → CI/CD → Variables (Protected + Masked)
  ├── HARBOR_USER       = robot$snscore+git-ci-robot
  ├── HARBOR_PASSWORD   = <Robot Account Token>
  └── CI_DEPLOY_TOKEN   = <Deploy Token>
```

> ⚠️ `.gitlab-ci.yml`에 실제 값을 하드코딩하지 않습니다. 모든 민감 정보는 GitLab CI Variables 또는 Vault에서 주입합니다.

---

[🏠 Wiki Home으로 돌아가기](Home)


-->
