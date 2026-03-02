# 🏗 Infra Architecture

[← Wiki Home](Home)

> ⚠️ **AWS 서비스 미사용** — 전 구간 On-Premise 구성

---

## 전체 인프라 구성도

```
  ┌──────────────────────────────────────────────────────────────┐
  │                    On-Premise K8s Cluster                    │
  │                                                              │
  │  ┌─────────────────────────────────────────────────────────┐ │
  │  │               CI/CD Pipeline                            │ │
  │  │  [GitLab] → [GitLab CI] → [Harbor Registry]            │ │
  │  │                  │                                      │ │
  │  │                  └──► [ArgoCD] ──► 각 Pod 배포          │ │
  │  └─────────────────────────────────────────────────────────┘ │
  │                                                              │
  │  ┌────────────────────────────────────────────────────────┐  │
  │  │                  Ingress Layer                         │  │
  │  │  User ──HTTPS──► [Nginx Ingress + Cert-Manager]        │  │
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

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **GitLab CI** | 코드 push 시 자동 빌드 · 테스트 · Docker 이미지 생성 및 Harbor 푸시 | GitHub Actions 대신 온프레미스 자체 호스팅 가능 |
| **ArgoCD** | Git 저장소의 K8s 매니페스트 상태를 클러스터에 자동 동기화 (GitOps) | 수동 `kubectl apply` 제거, 변경 이력 추적, 롤백 1클릭 |
| **Harbor** | 온프레미스 Docker 이미지 레지스트리 | AWS ECR 없이 이미지 관리, 취약점 스캔 내장 |

**배포 흐름:**
```
개발자 git push
    → GitLab CI: 빌드 + 테스트 + 이미지 빌드
    → Harbor: 이미지 푸시 (태그: 커밋 SHA)
    → ArgoCD: 매니페스트 변경 감지
    → K8s Cluster: 자동 롤링 업데이트
```

---

### 🌐 네트워크 & 보안

| 컴포넌트 | 역할 | 선택 이유 |
|----------|------|----------|
| **Nginx Ingress** | 외부 트래픽을 K8s 서비스로 라우팅, SSL 종료 | 경량 리버스 프록시, K8s 네이티브 통합 |
| **Cert-Manager** | Let's Encrypt TLS 인증서 자동 발급 및 갱신 | 수동 인증서 관리 불필요, 90일 자동 갱신 |
| **Vault** | DB 비밀번호, API 키, JWT 시크릿 중앙 관리 | 코드베이스 시크릿 노출 방지, 동적 시크릿 발급 |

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

[← Wiki Home](Home)
