# 🏗 Infra Architecture

[🏠 Wiki Home으로 돌아가기](Home)

> ⚠️ **AWS 서비스 미사용** — 전 구간 On-Premise 구성

---

## 📍 서버 구성 현황

> ⚠️ **중요:** DevOps 서버(172.16.10.10)는 **K8s 클러스터 외부의 독립 서버**입니다.
> K8s 클러스터는 Master + Worker1 + Worker2, **총 3노드**로 구성됩니다.

### 🔵 K8s 클러스터 노드 (3노드 · Calico CNI)

| 노드 | 역할 | IP |
|------|------|----|
| **Master** | K8s Control Plane · Nginx Ingress · Cert-Manager | `172.16.10.11` |
| **Worker1** | 애플리케이션 Pod (FastAPI · Spring Boot · Frontend · OCR Worker) | `172.16.10.12` |
| **Worker2** | 데이터 계층 (PostgreSQL · Redis · MinIO · Kafka) · Harbor | `172.16.10.13` |

### 🟠 외부 인프라 서버 (K8s 클러스터 비포함)

| 서버 | 역할 | IP | RAM |
|------|------|----|-----|
| **DevOps** | GitLab CE · GitLab Runner · NFS Server | `172.16.10.10` | 11GB |

> **DevOps 서버는 K8s 클러스터 멤버가 아닙니다.**
> GitLab CE(코드 저장소), GitLab Runner(CI 잡 실행), NFS Server(스토리지 제공)를
> Docker Compose 기반으로 운영하며, K8s API 서버와 별도로 존재합니다.
> `kubectl` 명령은 **Master 노드(172.16.10.11)** 에서 실행합니다.

### 내부 도메인 체계
모든 서비스는 `.내부도메인.com` DNS 체계를 사용합니다.

| 서비스 | URL | 포트 |
|--------|-----|------|
| GitLab CE | `http://gitlab.내부도메인.com:8929` | HTTP 8929, SSH 8022 |
| Harbor Registry | `harbor.내부도메인.com` | HTTP 8080 |
| ArgoCD | `https://argocd.내부도메인.com` | HTTPS (Ingress) |
| Grafana | `https://grafana.내부도메인.com` | HTTPS (Ingress) |
| 서비스 API | `https://api.내부도메인.com` | HTTPS (Ingress) |

---

## 전체 인프라 구성도

```
  ┌──────────────────────────────────────────────────────────────┐
            [외부 서버] DevOps 172.16.10.10                       
      GitLab CE(8929) · GitLab Runner · NFS Server               
      K8s 클러스터와 네트워크로 연결되나 클러스터 멤버는 아님        
  └─────────────────────────┬────────────────────────────────────┘
                            │ git push / CI 잡 트리거 / NFS 마운트
  ┌─────────────────────────▼────────────────────────────────────┐
                On-Premise K8s Cluster (3노드 · Calico CNI)       
                                                                  
     ┌─────────────────────────────────────────────────────────┐  
     │                  CI/CD Pipeline                         │  
     │        [GitLab CI] → [Harbor:8080 (Worker2)]            │   
     │           harbor.내부도메인.com                          │  
     │                     │                                   │  
     │                     └──► [ArgoCD] ──► 각 Pod 배포        │   
     └─────────────────────────────────────────────────────────┘  
                                                                  
     ┌────────────────────────────────────────────────────────┐   
     │                    Ingress Layer                       │   
     │  User ──HTTPS──► [Nginx Ingress NodePort 30080/30443]  │   
     │                   + Cert-Manager (snscore-ca-issuer)   │   
     └──────────────────────────┬─────────────────────────────┘   
                                │                                
           ┌────────────────────┼────────────────────┐          
           ▼                    ▼                    ▼           
     [Frontend Pod]    [FastAPI Pod + HPA]  [Spring Boot Pod]    
     React PWA         OCR 분석 · 추천       회원 · 결제 · 원서     
     (Worker1)         (Worker1)             (Worker1)            
                                │                                 
                       [Kafka Broker]  (Worker2)                  
                                │                                 
                       [OCR Worker Pod + HPA]  (Worker1)          
                       PaddleOCR 처리                             
                                                                  
     ┌────────────────────────────────────────────────────────┐   
     │            Data Layer (Worker2)                        │   
     │  [PostgreSQL]   [Redis]   [MinIO]   [Vault]            │   
     └────────────────────────────────────────────────────────┘   
                                                                  
     ┌────────────────────────────────────────────────────────┐   
     │                  Observability                         │   
     │  [Prometheus] ──► [Grafana]      [K6 부하 테스트]       │   
     └────────────────────────────────────────────────────────┘   
  └──────────────────────────────────────────────────────────────┘
```

---

## 컴포넌트별 역할 및 선택 이유

### 🔄 CI/CD

| 컴포넌트 | URL / 위치 | 역할 | 선택 이유 |
|----------|-----------|------|----------|
| **GitLab CE** | `http://gitlab.내부도메인.com:8929` (DevOps 서버: 172.16.10.10) | 코드 push 시 자동 빌드 · 테스트 · Docker 이미지 생성 및 Harbor 푸시 | GitHub Actions 대신 온프레미스 자체 호스팅 가능 |
| **GitLab Runner** | DevOps 서버 → 이슈 #5에서 K8s Executor로 전환 | CI 잡 실행 — test · build · push · update-manifest | K8s Executor 전환 시 빌드 Pod는 Worker1에 스케줄링 |
| **ArgoCD** | `https://argocd.내부도메인.com` (K8s 클러스터 내 설치) | Git 저장소의 K8s 매니페스트 상태를 클러스터에 자동 동기화 (GitOps) | 수동 `kubectl apply` 제거, 변경 이력 추적, 롤백 1클릭 |
| **Harbor** | `harbor.내부도메인.com` (Worker2: 172.16.10.13:8080) | 온프레미스 Docker 이미지 레지스트리 · Trivy 취약점 스캔 | AWS ECR 없이 이미지 관리, 취약점 스캔 내장 |

**배포 흐름:**
```
개발자 git push (DevOps 서버 GitLab 수신)
    → GitLab CI: 빌드 + 테스트 + 이미지 빌드
    → Harbor (harbor.내부도메인.com/snscore/{서비스}:{브랜치}-{SHA}): 이미지 푸시
    → k8s-manifests 레포: 이미지 태그 자동 업데이트 (sed)
    → ArgoCD (K8s 클러스터 내): 매니페스트 변경 감지
    → K8s 3노드 클러스터: 자동 롤링 업데이트 (harbor-pull-secret으로 이미지 Pull)
```

---

### 📦 Harbor 이미지 레지스트리 연동

**구축 사항:**
- Harbor v2.10.2 — `harbor.내부도메인.com` (Worker2: 172.16.10.13:8080)
- 프로젝트: `snscore` (비공개)
- Robot Account: `robot$snscore+git-ci-robot` (push/pull 권한)
- Trivy 취약점 스캐너: 활성화 (push 시 자동 스캔)
- 이미지 보관 정책: `main-*` 최근 10개 / `develop-*` 최근 5개

**K8s imagePullSecret 설정 (Master 노드 172.16.10.11에서 실행):**
```bash
# 전체 K8s 노드(Master/Worker1/Worker2) /etc/docker/daemon.json — HTTP Harbor 허용
{
  "insecure-registries": ["harbor.내부도메인.com:8080", "172.16.10.13:8080"]
}

# K8s imagePullSecret 생성 (harbor-pull-secret) — Master 노드에서 실행
kubectl create secret docker-registry harbor-pull-secret \
  --docker-server=harbor.내부도메인.com \
  --docker-username='robot$snscore+git-ci-robot' \
  --docker-password='<ROBOT_TOKEN>' \
  --namespace=<namespace>
```

**K8s Deployment imagePullSecrets 적용:**
```yaml
spec:
  template:
    spec:
      imagePullSecrets:
        - name: harbor-pull-secret
      containers:
        - name: fastapi
          image: harbor.내부도메인.com/snscore/fastapi:develop-a1b2c3d
```

---

### 💾 스토리지 아키텍처 (NFS 기반, 구축 완료 ✅)

NFS 서버는 **DevOps 서버(172.16.10.10)** 에서 운영합니다.
DevOps 서버는 K8s 클러스터 멤버가 아니지만, NFS 프로토콜로 K8s 3개 노드에 스토리지를 제공합니다.

```
DevOps 서버 (172.16.10.10) — NFS Server [K8s 클러스터 외부]
  /data/nfs/
  ├── gitlab/
  │   ├── config/   → GitLab 설정
  │   ├── logs/     → GitLab 로그
  │   └── data/     → GitLab 데이터
  ├── harbor/       → Harbor 이미지 데이터
  ├── postgres/     → PostgreSQL 데이터 (예정)
  ├── redis/        → Redis AOF/RDB (예정)
  └── minio/        → MinIO 오브젝트 스토리지 (예정)
```

K8s의 `nfs-subdir-external-provisioner`가 NFS 기반 동적 PVC를 자동 프로비저닝합니다.

---

### 🌐 네트워크 & 보안

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **Nginx Ingress** | 외부 트래픽을 K8s 서비스로 라우팅, SSL 종료 · NodePort 30080/30443 | 경량 리버스 프록시, K8s 네이티브 통합 |
| **Cert-Manager** | Self-signed CA 인증서 자동 발급 (snscore-ca-issuer) | 수동 인증서 관리 불필요, On-Premise 환경 TLS |
| **Vault** | DB 비밀번호, API 키, JWT 시크릿 중앙 관리 | 코드베이스 시크릿 노출 방지, 동적 시크릿 발급 |

> 📝 Cert-Manager ClusterIssuer는 Self-signed CA(`snscore-ca-issuer`)로 구성되었습니다.

---

### 📈 트래픽 대응 (수능 시즌 핵심)

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **HPA (Horizontal Pod Autoscaler)** | CPU/메모리 임계값 초과 시 Pod 수 자동 증가, 감소 | 수능 당일(11월) 폭발 트래픽에 자동 대응, 평시 비용 절감 |
| **K6** | 시나리오 기반 부하 테스트 (VU 수백~수천 동시 접속 시뮬레이션) | HPA 임계값 사전 검증, 병목 지점 사전 발견, Go 기반 고성능 |

**HPA 설정 예시:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fastapi-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fastapi
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

**K6 부하 테스트 시나리오:**
```javascript
// 수능 당일 트래픽 시뮬레이션
export const options = {
  stages: [
    { duration: '2m', target: 100 },   // 점진적 증가
    { duration: '5m', target: 1000 },  // 최대 부하 (수능 시즌)
    { duration: '2m', target: 0 },     // 감소
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000'], // 95% 요청 2초 이내
    http_req_failed: ['rate<0.01'],    // 에러율 1% 미만
  },
};
```

---

### 💾 데이터 & 스토리지

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **PostgreSQL** | 사용자, 결제, 입시 데이터 메인 DB | ACID 보장, 복잡한 JOIN 쿼리 지원 |
| **Redis** | 실시간 랭킹 (Sorted Set), 세션 캐시, OCR 상태 캐시 | 인메모리 고속 조회, 실시간 랭킹 업데이트 |
| **MinIO** | 성적표 이미지 파일 오브젝트 스토리지 | AWS S3 호환 API, 온프레미스 운영 가능 |
| **Kafka** | OCR 요청을 비동기 메시지 큐로 처리 | 이미지 업로드 즉시 202 응답, OCR Worker 독립 확장 |

---

### 📊 모니터링

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **Prometheus** | K8s Pod/Node 메트릭 수집 (CPU, 메모리, 요청 수) | HPA 기준 지표 제공, K8s 네이티브 통합 |
| **Grafana** | Prometheus 메트릭 시각화 대시보드, 알림 설정 | 실시간 트래픽 모니터링, 장애 조기 감지 |

**모니터링 핵심 지표:**
```
· Pod CPU / Memory 사용률       → HPA 스케일 기준
· HTTP 요청 응답 시간 (p95)     → 성능 SLA 확인
· OCR Kafka 큐 대기 메시지 수   → Worker 부하 확인
· PostgreSQL 쿼리 응답 시간     → DB 병목 감지
· HPA 현재 Pod 수               → 스케일 현황
```

---

## K8s 네임스페이스 구조

```
k8s-cluster/
├── namespace: frontend        (React PWA)
├── namespace: backend         (FastAPI, Spring Boot)
├── namespace: ocr-worker      (EasyOCR Worker)
├── namespace: data            (PostgreSQL, Redis, MinIO, Kafka)
├── namespace: monitoring      (Prometheus, Grafana)
├── namespace: cicd            (ArgoCD, Harbor)
└── namespace: security        (Vault, Cert-Manager)
```

---

## 배포 환경

| 환경 | 설명 |
|------|------|
| `dev` | 개발 브랜치 push 시 자동 배포 |
| `staging` | PR 머지 시 자동 배포, K6 부하 테스트 실행 |
| `production` | main 브랜치 태그 push 시 ArgoCD 수동 승인 후 배포 |

---

[🏠 Wiki Home으로 돌아가기](Home)




<!--
이슈 #4까지 하고 수정한 내용

# 🏗 Infra Architecture

[← Wiki Home](Home)

> ⚠️ **AWS 서비스 미사용** — 전 구간 On-Premise 구성

---

## 📍 노드 구성 현황 (구축 완료)

| 노드 | 역할 | IP | RAM | 구축 상태 |
|------|------|----|-----|---------|
| **DevOps** | GitLab CE · GitLab Runner · NFS Server | `172.16.10.10` | 11GB | ✅ 완료 |
| **Master** | K8s Control Plane · Nginx Ingress · Cert-Manager | `172.16.10.11` | - | ✅ 완료 |
| **Worker1** | 애플리케이션 Pod (FastAPI · Spring Boot · Frontend · OCR Worker) | `172.16.10.12` | - | ✅ 완료 |
| **Worker2** | 데이터 계층 (PostgreSQL · Redis · MinIO · Kafka) · Harbor | `172.16.10.13` | - | ✅ 완료 |

### 내부 도메인 체계
모든 서비스는 `.내부도메인.com` DNS 체계를 사용합니다.

| 서비스 | URL | 포트 |
|--------|-----|------|
| GitLab CE | `http://gitlab.내부도메인.com:8929` | HTTP 8929, SSH 8022 |
| Harbor Registry | `harbor.내부도메인.com` | HTTP 8080 |
| ArgoCD | `https://argocd.내부도메인.com` | HTTPS (Ingress) |
| Grafana | `https://grafana.내부도메인.com` | HTTPS (Ingress) |
| 서비스 API | `https://api.내부도메인.com` | HTTPS (Ingress) |

---

## 전체 인프라 구성도

```
  ┌──────────────────────────────────────────────────────────────┐
  │                    On-Premise K8s Cluster                    │
  │                                                              │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │               CI/CD Pipeline  [구축 완료 ✅]            │ │
  │  │  [GitLab CE:8929] → [GitLab CI] → [Harbor:8080]        │ │
  │  │   gitlab.내부도메인.com   harbor.내부도메인.com           │ │
  │  │                  │                                      │ │
  │  │                  └──► [ArgoCD] ──► 각 Pod 배포          │ │
  │  └─────────────────────────────────────────────────────────┘ │
  │                                                              │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │             Ingress Layer  [구축 완료 ✅]              │  │
  │  │  User ──HTTPS──► [Nginx Ingress NodePort 30080/30443]  │  │
  │  │                   + Cert-Manager (snscore-ca-issuer)   │  │
  │  └──────────────────────────┬─────────────────────────────┘  │
  │                             │                                │
  │        ┌────────────────────┼────────────────────┐          │
  │        ▼                    ▼                    ▼          │
  │  [Frontend Pod]    [FastAPI Pod + HPA]  [Spring Boot Pod]   │
  │  React PWA         OCR 분석 · 추천       회원 · 결제 · 원서   │
  │                             │                               │
  │                    [Kafka Broker]                           │
  │                             │                               │
  │                    [OCR Worker Pod + HPA]                   │
  │                    PaddleOCR 처리                           │
  │                                                              │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │                  Data Layer                            │  │
  │  │  [PostgreSQL]   [Redis]   [MinIO]   [Vault]            │  │
  │  └────────────────────────────────────────────────────────┘  │
  │                                                              │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │                  Observability                         │  │
  │  │  [Prometheus] ──► [Grafana]      [K6 부하 테스트]       │  │
  │  └────────────────────────────────────────────────────────┘  │
  └──────────────────────────────────────────────────────────────┘
```

---

## 컴포넌트별 역할 및 선택 이유

### 🔄 CI/CD

| 컴포넌트 | URL / 위치 | 역할 | 선택 이유 |
|----------|-----------|------|----------|
| **GitLab CE** | `http://gitlab.내부도메인.com:8929` (172.16.10.10) | 코드 push 시 자동 빌드 · 테스트 · Docker 이미지 생성 및 Harbor 푸시 | GitHub Actions 대신 온프레미스 자체 호스팅 가능 |
| **GitLab Runner** | DevOps 노드 (Docker Executor) | CI 잡 실행 — test · build · push · update-manifest | K8s Executor 전환 예정 (Issue #5) |
| **ArgoCD** | `https://argocd.내부도메인.com` | Git 저장소의 K8s 매니페스트 상태를 클러스터에 자동 동기화 (GitOps) | 수동 `kubectl apply` 제거, 변경 이력 추적, 롤백 1클릭 |
| **Harbor** | `harbor.내부도메인.com` (172.16.10.13:8080) | 온프레미스 Docker 이미지 레지스트리 · Trivy 취약점 스캔 | AWS ECR 없이 이미지 관리, 취약점 스캔 내장 |

**배포 흐름:**
```
개발자 git push
    → GitLab CI: 빌드 + 테스트 + 이미지 빌드
    → Harbor (harbor.내부도메인.com/snscore/{서비스}:{브랜치}-{SHA}): 이미지 푸시
    → k8s-manifests 레포: 이미지 태그 자동 업데이트 (sed)
    → ArgoCD: 매니페스트 변경 감지
    → K8s Cluster: 자동 롤링 업데이트 (harbor-pull-secret으로 이미지 Pull)
```

---

### 📦 Harbor 이미지 레지스트리 연동 (구축 완료 ✅)

**구축 사항:**
- Harbor v2.10.2 — `harbor.내부도메인.com` (Worker2: 172.16.10.13:8080)
- 프로젝트: `snscore` (비공개)
- Robot Account: `robot$snscore+test-robot` (push/pull 권한)
- Trivy 취약점 스캐너: 활성화 (push 시 자동 스캔)
- 이미지 보관 정책: `main-*` 최근 10개 / `develop-*` 최근 5개

**K8s imagePullSecret 설정:**
```bash
# 전체 노드 /etc/docker/daemon.json — HTTP Harbor 허용
{
  "insecure-registries": ["harbor.내부도메인.com:8080", "172.16.10.13:8080"]
}

# K8s imagePullSecret 생성 (harbor-pull-secret)
kubectl create secret docker-registry harbor-pull-secret \
  --docker-server=harbor.내부도메인.com \
  --docker-username=robot$snscore+test-robot \
  --docker-password=<ROBOT_TOKEN> \
  --namespace=<namespace>
```

**K8s Deployment imagePullSecrets 적용:**
```yaml
spec:
  template:
    spec:
      imagePullSecrets:
        - name: harbor-pull-secret
      containers:
        - name: fastapi
          image: harbor.내부도메인.com/snscore/fastapi:develop-a1b2c3d
```

---

### 💾 스토리지 아키텍처 (NFS 기반, 구축 완료 ✅)

NFS 서버는 DevOps 노드(172.16.10.10)에서 운영하며, 전체 스테이트풀 서비스가 NFS 볼륨을 사용합니다.

```
DevOps 노드 (172.16.10.10) — NFS Server
  /data/nfs/
  ├── gitlab/
  │   ├── config/   → GitLab 설정
  │   ├── logs/     → GitLab 로그
  │   └── data/     → GitLab 데이터
  ├── harbor/       → Harbor 이미지 데이터
  ├── postgres/     → PostgreSQL 데이터 (예정)
  ├── redis/        → Redis AOF/RDB (예정)
  └── minio/        → MinIO 오브젝트 스토리지 (예정)
```

K8s의 `nfs-subdir-external-provisioner`가 NFS 기반 동적 PVC를 자동 프로비저닝합니다.

---

### 🌐 네트워크 & 보안

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **Nginx Ingress** | 외부 트래픽을 K8s 서비스로 라우팅, SSL 종료 · NodePort 30080/30443 | 경량 리버스 프록시, K8s 네이티브 통합 |
| **Cert-Manager** | Self-signed CA 인증서 자동 발급 (snscore-ca-issuer) | 수동 인증서 관리 불필요, On-Premise 환경 TLS |
| **Vault** | DB 비밀번호, API 키, JWT 시크릿 중앙 관리 | 코드베이스 시크릿 노출 방지, 동적 시크릿 발급 |

> 📝 Cert-Manager ClusterIssuer는 Self-signed CA(`snscore-ca-issuer`)로 구성되었습니다. 공인 도메인/IP가 확보되면 Let's Encrypt Production으로 전환 가능합니다.

---

### 📈 트래픽 대응 (수능 시즌 핵심)

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **HPA (Horizontal Pod Autoscaler)** | CPU/메모리 임계값 초과 시 Pod 수 자동 증가, 감소 | 수능 당일(11월) 폭발 트래픽에 자동 대응, 평시 비용 절감 |
| **K6** | 시나리오 기반 부하 테스트 (VU 수백~수천 동시 접속 시뮬레이션) | HPA 임계값 사전 검증, 병목 지점 사전 발견, Go 기반 고성능 |

**HPA 설정 예시:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fastapi-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: fastapi
  minReplicas: 2
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

**K6 부하 테스트 시나리오:**
```javascript
// 수능 당일 트래픽 시뮬레이션
export const options = {
  stages: [
    { duration: '2m', target: 100 },   // 점진적 증가
    { duration: '5m', target: 1000 },  // 최대 부하 (수능 시즌)
    { duration: '2m', target: 0 },     // 감소
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000'], // 95% 요청 2초 이내
    http_req_failed: ['rate<0.01'],    // 에러율 1% 미만
  },
};
```

---

### 💾 데이터 & 스토리지

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **PostgreSQL** | 사용자, 결제, 입시 데이터 메인 DB | ACID 보장, 복잡한 JOIN 쿼리 지원 |
| **Redis** | 실시간 랭킹 (Sorted Set), 세션 캐시, OCR 상태 캐시 | 인메모리 고속 조회, 실시간 랭킹 업데이트 |
| **MinIO** | 성적표 이미지 파일 오브젝트 스토리지 | AWS S3 호환 API, 온프레미스 운영 가능 |
| **Kafka** | OCR 요청을 비동기 메시지 큐로 처리 | 이미지 업로드 즉시 202 응답, OCR Worker 독립 확장 |

---

### 📊 모니터링

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **Prometheus** | K8s Pod/Node 메트릭 수집 (CPU, 메모리, 요청 수) | HPA 기준 지표 제공, K8s 네이티브 통합 |
| **Grafana** | Prometheus 메트릭 시각화 대시보드, 알림 설정 | 실시간 트래픽 모니터링, 장애 조기 감지 |

**모니터링 핵심 지표:**
```
· Pod CPU / Memory 사용률       → HPA 스케일 기준
· HTTP 요청 응답 시간 (p95)     → 성능 SLA 확인
· OCR Kafka 큐 대기 메시지 수   → Worker 부하 확인
· PostgreSQL 쿼리 응답 시간     → DB 병목 감지
· HPA 현재 Pod 수               → 스케일 현황
```

---

## K8s 네임스페이스 구조

```
k8s-cluster/
├── namespace: frontend        (React PWA)
├── namespace: backend         (FastAPI, Spring Boot)
├── namespace: ocr-worker      (PaddleOCR Worker)
├── namespace: data            (PostgreSQL, Redis, MinIO, Kafka)
├── namespace: monitoring      (Prometheus, Grafana)
├── namespace: cicd            (ArgoCD)
└── namespace: security        (Vault, Cert-Manager)

※ Harbor는 Worker2(172.16.10.13)에 Docker Compose로 별도 운영
```

---

## 배포 환경

| 환경 | 트리거 | ArgoCD Sync | 비고 |
|------|--------|-------------|------|
| `dev` | `feature/*` push | Auto | 기능 확인용 |
| `staging` | `develop` 머지 | Auto | K6 부하 테스트 자동 실행 |
| `production` | `main` 태그(`v*.*.*`) 생성 | **Manual** | 팀 리더 승인 필수 |

---

## 구축 진행 현황

| 이슈 | 내용 | 상태 |
|------|------|------|
| #1 | K8s 클러스터 네트워크 (4노드 · Calico CNI) | ✅ 완료 |
| #2 | Nginx Ingress + Cert-Manager | ✅ 완료 |
| #3 | GitLab CE 16.10.0 (DevOps 노드) | ✅ 완료 |
| #4 | Harbor v2.10.2 (Worker2) | ✅ 완료 |
| #5 | GitLab Runner K8s Executor + CI 파이프라인 | 🔲 예정 |
| #6 | ArgoCD GitOps 구성 | 🔲 예정 |
| #7~#8 | PostgreSQL · Redis · MinIO | 🔲 예정 |
| #9 | Kafka (Strimzi) | 🔲 예정 |
| #24 | Vault + External Secrets | 🔲 예정 |
| #25~#26 | Prometheus · Grafana · HPA | 🔲 예정 |

---

[🏠 Wiki Home으로 돌아가기](Home)

-->



<!--
맨 처음

## 전체 인프라 구성도

```
  ┌──────────────────────────────────────────────────────────────┐
  │                    On-Premise K8s Cluster                    │
  │                                                              │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │               CI/CD Pipeline                            │ │
  │  │  [GitLab] → [GitLab CI] → [Harbor Registry]             │ │
  │  │                  │                                      │ │
  │  │                  └──► [ArgoCD] ──► 각 Pod 배포           │ │
  │  └─────────────────────────────────────────────────────────┘ │
  │                                                              │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │                  Ingress Layer                         │  │
  │  │  User ──HTTPS──► [Nginx Ingress + Cert-Manager]        │  │
  │  └──────────────────────────┬─────────────────────────────┘  │
  │                             │                                │
  │        ┌────────────────────┼────────────────────┐           │
  │        ▼                    ▼                    ▼           │
  │  [Frontend Pod]    [FastAPI Pod + HPA]  [Spring Boot Pod]    │
  │  React PWA         OCR 분석 · 추천       회원 · 결제 · 원서    │
  │                             │                                │
  │                    [Kafka Broker]                            │
  │                             │                                │
  │                    [OCR Worker Pod + HPA]                    │
  │                    PaddleOCR 처리                            │
  │                                                              │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │                  Data Layer                            │  │
  │  │  [PostgreSQL]   [Redis]   [MinIO]   [Vault]            │  │
  │  └────────────────────────────────────────────────────────┘  │
  │                                                              │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │                  Observability                         │  │
  │  │  [Prometheus] ──► [Grafana]      [K6 부하 테스트]       │  │
  │  └────────────────────────────────────────────────────────┘  │
  └──────────────────────────────────────────────────────────────┘
```

-->

***