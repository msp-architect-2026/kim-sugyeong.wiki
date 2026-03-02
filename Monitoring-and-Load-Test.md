# 📊 모니터링 & 테스트

[🏠 Wiki Home으로 돌아가기](Home)

> Prometheus + Grafana 대시보드 구성 및 K6 부하 테스트 시나리오 가이드  
> **목표:** 수능 시즌 폭발 트래픽 사전 검증 · HPA 임계값 최적화 · 장애 조기 감지

---

## 목차

- [모니터링 아키텍처](#모니터링-아키텍처)
- [Prometheus 수집 지표](#prometheus-수집-지표)
- [Grafana 대시보드 구성](#grafana-대시보드-구성)
- [알림 규칙 (Alerting Rules)](#알림-규칙-alerting-rules)
- [K6 부하 테스트 개요](#k6-부하-테스트-개요)
- [K6 시나리오 가이드](#k6-시나리오-가이드)
- [HPA 임계값 튜닝](#hpa-임계값-튜닝)
- [성능 목표 기준](#성능-목표-기준)

---

## 모니터링 아키텍처
```
┌─────────────────────────────────────────────────────────────┐
│                  On-Premise K8s Cluster                     │
│                                                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │ FastAPI  │  │  Spring  │  │  OCR     │  │  Kafka    │  │
│  │  Pod     │  │  Boot    │  │  Worker  │  │  Broker   │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └─────┬─────┘  │
│       │              │              │               │       │
│       └──────────────┴──────────────┴───────────────┘       │
│                              │ /metrics 엔드포인트            │
│                    ┌─────────▼──────────┐                   │
│                    │    Prometheus       │                   │
│                    │  (메트릭 수집 15s)  │                   │
│                    └─────────┬──────────┘                   │
│                              │                              │
│                    ┌─────────▼──────────┐                   │
│                    │      Grafana        │                   │
│                    │  (시각화 대시보드)  │                   │
│                    └─────────┬──────────┘                   │
│                              │                              │
│                    ┌─────────▼──────────┐                   │
│                    │  AlertManager       │                   │
│                    │  (Slack 알림)       │                   │
│                    └────────────────────┘                   │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │   K6 부하 테스트 (외부 or 별도 Pod에서 실행)           │   │
│  │   → Prometheus Remote Write로 결과 전송              │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Prometheus 수집 지표

### 핵심 수집 대상

| 대상 | Exporter | 주요 지표 |
|------|----------|----------|
| K8s Node | node-exporter | CPU, Memory, Disk I/O, Network |
| K8s Pod | kube-state-metrics | Pod 상태, Restart 횟수, 리소스 사용률 |
| FastAPI | prometheus-fastapi-instrumentator | 요청 수, 응답 시간, 에러율 |
| Spring Boot | micrometer | JVM 메모리, GC, HTTP 요청 메트릭 |
| PostgreSQL | postgres-exporter | 쿼리 응답 시간, 연결 수, 트랜잭션 수 |
| Redis | redis-exporter | 커맨드 수, 메모리 사용량, Hit/Miss율 |
| Kafka | kafka-exporter | Consumer Lag, 토픽 메시지 수 |
| Nginx Ingress | built-in | 요청 수, 응답 코드 분포, 업스트림 응답 시간 |

### FastAPI Prometheus 설정 예시
```python
# backend-fastapi/main.py
from fastapi import FastAPI
from prometheus_fastapi_instrumentator import Instrumentator

app = FastAPI()

# /metrics 엔드포인트 자동 노출
Instrumentator().instrument(app).expose(app)
```

### Prometheus 수집 설정 (`prometheus.yml`)
```yaml
global:
  scrape_interval: 15s     # 15초마다 수집
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: true

  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']

  - job_name: 'redis'
    static_configs:
      - targets: ['redis-exporter:9121']

  - job_name: 'kafka'
    static_configs:
      - targets: ['kafka-exporter:9308']
```

---

## Grafana 대시보드 구성

### 대시보드 목록

| 대시보드명 | 목적 | 주요 패널 |
|-----------|------|----------|
| **🏠 서비스 Overview** | 전체 서비스 상태 한눈에 확인 | 전체 요청 수, 에러율, 평균 응답 시간, Pod 상태 |
| **📈 트래픽 & HPA** | 실시간 트래픽 및 스케일 상태 | 초당 요청 수(RPS), HPA 현재 Pod 수, CPU 사용률 |
| **🔍 OCR 파이프라인** | OCR 처리 성능 모니터링 | Kafka Consumer Lag, OCR 처리 시간, 실패 건수 |
| **💳 결제 & 원서** | 비즈니스 지표 | 결제 성공/실패율, 원서 접수 건수 |
| **🗄 데이터베이스** | DB 성능 모니터링 | PostgreSQL 쿼리 응답 시간, 연결 수, Redis Hit율 |
| **🚀 배포 이벤트** | 배포 타이밍과 메트릭 연계 | 배포 어노테이션 오버레이, 배포 전후 비교 |

### 핵심 패널 PromQL 예시
```promql
# 1. 초당 요청 수 (RPS)
sum(rate(http_requests_total{namespace="snscore-production"}[1m]))

# 2. 에러율 (5xx 비율)
sum(rate(http_requests_total{status=~"5.."}[5m]))
/
sum(rate(http_requests_total[5m])) * 100

# 3. 응답 시간 p95
histogram_quantile(0.95,
  sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
)

# 4. HPA 현재 Pod 수
kube_horizontalpodautoscaler_status_current_replicas{
  namespace="snscore-production"
}

# 5. OCR Worker Kafka Consumer Lag
kafka_consumer_group_lag{
  topic="ocr-jobs",
  group="ocr-worker-group"
}

# 6. PostgreSQL 평균 쿼리 응답 시간
rate(pg_stat_database_blks_hit_total[5m])
```

---

## 알림 규칙 (Alerting Rules)
```yaml
# prometheus-alerts.yaml
groups:
  - name: snscore-critical
    rules:

      # 에러율 5% 초과 시 즉시 알림
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total[5m])) * 100 > 5
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "에러율 {{ $value | printf \"%.1f\" }}% 초과"
          description: "즉시 확인 필요: {{ $labels.namespace }}"

      # 응답 시간 p95 3초 초과
      - alert: SlowResponseTime
        expr: |
          histogram_quantile(0.95,
            sum(rate(http_request_duration_seconds_bucket[5m])) by (le)
          ) > 3
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "p95 응답 시간 {{ $value | printf \"%.1f\" }}초 초과"

      # HPA 최대 Pod 수 도달 (스케일 한계)
      - alert: HPAMaxReplicasReached
        expr: |
          kube_horizontalpodautoscaler_status_current_replicas
          ==
          kube_horizontalpodautoscaler_spec_max_replicas
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "HPA 최대 Pod 수 도달 — 수동 확인 필요"

      # Kafka OCR 큐 지연 500건 초과
      - alert: KafkaOCRLagHigh
        expr: |
          kafka_consumer_group_lag{topic="ocr-jobs"} > 500
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "OCR 큐 대기 {{ $value }}건 — Worker 스케일 확인"

      # Pod CrashLoopBackOff
      - alert: PodCrashLoopBackOff
        expr: |
          kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"} == 1
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Pod CrashLoopBackOff: {{ $labels.pod }}"
```

### AlertManager → Slack 연동
```yaml
# alertmanager.yaml
route:
  receiver: 'slack-notifications'
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 3h

receivers:
  - name: 'slack-notifications'
    slack_configs:
      - api_url: 'https://hooks.slack.com/services/YOUR/WEBHOOK/URL'
        channel: '#snscore-alerts'
        title: '[{{ .Status | toUpper }}] {{ .CommonAnnotations.summary }}'
        text: '{{ .CommonAnnotations.description }}'
        send_resolved: true
```

---

## K6 부하 테스트 개요

### K6를 사용하는 이유

| 항목 | 내용 |
|------|------|
| **목적** | 수능 당일(11월) 폭발 트래픽을 사전 시뮬레이션하여 HPA 동작 검증 |
| **언어** | JavaScript (ES6) — 직관적인 시나리오 작성 |
| **성능** | Go 기반 고성능 엔진, 단일 머신에서 수천 VU 실행 가능 |
| **출력** | Prometheus Remote Write로 Grafana 연계 시각화 |

### 테스트 시나리오 종류

| 시나리오 | 목적 | VU 수 |
|---------|------|-------|
| Smoke Test | 기본 동작 확인 | 5 |
| Load Test | 예상 평균 부하 검증 | 100~300 |
| Stress Test | 수능 당일 피크 트래픽 검증 | 1,000~2,000 |
| Soak Test | 장시간 안정성 확인 | 200 (30분) |
| Spike Test | 갑작스런 트래픽 급증 대응 확인 | 0→2,000→0 |

---

## K6 시나리오 가이드

### 1. Smoke Test — 기본 동작 확인
```javascript
// tests/smoke.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 5,
  duration: '1m',
  thresholds: {
    http_req_failed: ['rate<0.01'],         // 에러율 1% 미만
    http_req_duration: ['p(95)<2000'],      // 95% 요청 2초 이내
  },
};

export default function () {
  // 1. 랜딩 페이지 접속
  const landing = http.get('https://snscore.com/');
  check(landing, { '랜딩 200': (r) => r.status === 200 });

  // 2. 대학 추천 API 호출 (등급 1)
  const recommend = http.get('https://api.snscore.com/api/recommend?grade=1');
  check(recommend, {
    '추천 API 200': (r) => r.status === 200,
    '응답 구조 정상': (r) => JSON.parse(r.body).recommendations !== undefined,
  });
}
```

---

### 2. Load Test — 예상 평균 부하 검증
```javascript
// tests/load.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '3m', target: 100 },    // 점진적 증가
    { duration: '10m', target: 300 },   // 평균 부하 유지
    { duration: '3m', target: 0 },      // 점진적 감소
  ],
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<2000', 'p(99)<5000'],
  },
};

const BASE_URL = 'https://api.snscore.com';

export default function () {
  // 성적표 업로드 → 결과 조회 시나리오
  const uploadRes = http.post(
    `${BASE_URL}/api/ocr/upload`,
    { file: http.file(open('./fixtures/sample-score.jpg'), 'sample.jpg') },
    { headers: { 'Content-Type': 'multipart/form-data' } }
  );

  check(uploadRes, { '업로드 202': (r) => r.status === 202 });

  const jobId = JSON.parse(uploadRes.body).jobId;

  // OCR 상태 폴링 (최대 30초)
  let status = 'PENDING';
  let tries = 0;
  while (status !== 'DONE' && tries < 10) {
    sleep(3);
    const statusRes = http.get(`${BASE_URL}/api/ocr/status/${jobId}`);
    status = JSON.parse(statusRes.body).status;
    tries++;
  }

  check({ status }, { 'OCR 완료': (s) => s.status === 'DONE' });

  sleep(1);
}
```

---

### 3. Stress Test — 수능 당일 피크 트래픽 시뮬레이션
```javascript
// tests/stress.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '2m', target: 200 },    // 워밍업
    { duration: '5m', target: 1000 },   // 수능 당일 오전 피크
    { duration: '5m', target: 2000 },   // 최대 피크 (성적 발표)
    { duration: '3m', target: 500 },    // 감소
    { duration: '2m', target: 0 },      // 종료
  ],
  thresholds: {
    http_req_failed: ['rate<0.05'],      // 스트레스 환경 에러율 5% 미만
    http_req_duration: ['p(95)<5000'],   // 스트레스 환경 5초 이내
  },
};

export default function () {
  const grade = Math.floor(Math.random() * 4) + 1; // 1~4등급 랜덤
  const res = http.get(`https://api.snscore.com/api/recommend?grade=${grade}`);

  check(res, {
    '추천 API 정상': (r) => r.status === 200 || r.status === 429, // 429 Rate Limit도 정상
  });

  sleep(Math.random() * 2); // 0~2초 랜덤 대기 (실제 사용자 패턴)
}
```

---

### 4. Spike Test — 갑작스런 트래픽 급증 대응 확인
```javascript
// tests/spike.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 10 },     // 정상 상태
    { duration: '30s', target: 2000 },  // 급격한 스파이크
    { duration: '3m', target: 2000 },   // 스파이크 유지
    { duration: '30s', target: 10 },    // 정상 복귀
    { duration: '1m', target: 0 },
  ],
  thresholds: {
    http_req_failed: ['rate<0.10'],      // 스파이크 중 에러율 10% 미만
  },
};

export default function () {
  const res = http.get('https://api.snscore.com/api/ranking/universities');
  check(res, { '랭킹 API 응답': (r) => r.status < 500 });
}
```

---

### 5. Soak Test — 장시간 안정성 확인
```javascript
// tests/soak.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '5m', target: 200 },    // 워밍업
    { duration: '30m', target: 200 },   // 30분 지속 부하
    { duration: '5m', target: 0 },
  ],
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(95)<2000'],
  },
};

export default function () {
  // 전체 유저 플로우 순환
  const pages = [
    '/api/recommend?grade=2',
    '/api/ranking/universities',
    '/api/ranking/departments',
  ];

  const url = `https://api.snscore.com${pages[Math.floor(Math.random() * pages.length)]}`;
  const res = http.get(url);
  check(res, { '정상 응답': (r) => r.status === 200 });
  sleep(2);
}
```

---

### K6 실행 명령어
```bash
# Smoke Test
k6 run tests/smoke.js

# Load Test (Prometheus 출력 포함)
k6 run tests/load.js \
  --out prometheus=http://prometheus:9090/api/v1/write

# Stress Test
k6 run tests/stress.js \
  --out prometheus=http://prometheus:9090/api/v1/write

# HTML 리포트 생성
k6 run tests/load.js --out json=results.json
k6-reporter results.json
```

---

## HPA 임계값 튜닝

### K6 결과 기반 HPA 임계값 결정 방법
```
1. Stress Test 실행
   → Grafana에서 CPU 사용률이 최대 부하 시 몇 %인지 확인

2. HPA CPU 목표값 설정 (최대 부하 CPU의 60~70% 수준)
   예) 최대 부하 시 CPU 80% → HPA 목표값 = 60%
   → 스케일 아웃 여유를 충분히 확보

3. minReplicas / maxReplicas 결정
   예) 평상시 2 Pod, 수능 당일 최대 20 Pod
```

### HPA 설정 (FastAPI + OCR Worker)
```yaml
# fastapi-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: fastapi-hpa
  namespace: snscore-production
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
          averageUtilization: 60   # K6 결과 기반 조정
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 70
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30    # 30초 안정화 후 스케일 업
      policies:
        - type: Pods
          value: 4
          periodSeconds: 60            # 1분마다 최대 4개씩 증가
    scaleDown:
      stabilizationWindowSeconds: 300  # 5분 안정화 후 스케일 다운
```
```yaml
# ocr-worker-hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ocr-worker-hpa
  namespace: snscore-production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ocr-worker
  minReplicas: 2
  maxReplicas: 15
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
  # OCR은 CPU 집약적 작업 → CPU 기준 주로 사용
```

---

## 성능 목표 기준 (SLA)

| 지표 | 정상 목표 | 수능 피크 허용 |
|------|----------|--------------|
| p95 응답 시간 | < 2초 | < 5초 |
| p99 응답 시간 | < 5초 | < 10초 |
| 에러율 (5xx) | < 1% | < 5% |
| OCR 처리 시간 | < 30초 | < 60초 |
| Kafka Consumer Lag | < 100건 | < 1,000건 |
| Pod Restart 횟수/일 | 0회 | < 3회 |

### K6 테스트 합격 기준
```javascript
export const options = {
  thresholds: {
    // 이 기준을 통과해야 스테이징 → 프로덕션 배포 승인
    http_req_failed:   ['rate<0.01'],       // 에러율 1% 미만
    http_req_duration: ['p(95)<2000'],      // p95 2초 이내
    http_req_duration: ['p(99)<5000'],      // p99 5초 이내
  },
};
```

> K6 thresholds 실패 시 GitLab CI 파이프라인이 중단되어 프로덕션 배포가 자동으로 막힙니다.

---

[🏠 Wiki Home으로 돌아가기](Home)



<!--

# 📊 모니터링 & 테스트 (Monitoring & Load Test)

본 문서는 시스템의 가용성을 실시간으로 감시하고, **수능 시즌의 극심한 부하**를 견딜 수 있는지 검증하기 위한 모니터링 체계와 테스트 시나리오를 기술합니다.

---

## 📈 실시간 모니터링 전략
Prometheus와 Grafana를 연동하여 클러스터 전반의 리소스 사용량과 서비스 상태를 가시화합니다.



### 1. 메트릭 수집 (Prometheus)
* **Infrastructure**: Node Exporter를 통한 서버 리소스(CPU, RAM, Disk) 수집.
* **K8s Objects**: Kube-state-metrics를 통해 Pod, Deployment, HPA 상태 모니터링.
* **Application**: FastAPI/Spring Boot의 커스텀 메트릭 수집 (요청당 응답 시간 등).

### 2. 시각화 및 알림 (Grafana)
* **대시보드**: HPA 스케일 아웃 현황 및 트래픽 히트맵 대시보드 구축.
* **Alerting**: 특정 임계치 초과 시 (예: CPU 80%) Slack 알림 전송 설정.

---

## 🚀 k6 부하 테스트 시나리오
수능 성적표 발표 당일의 트래픽 급증 상황을 가정하여 시스템의 한계를 테스트합니다.



### 1. 테스트 시나리오 구성
| 테스트 유형 | 목적 | 시나리오 요약 |
| :---: | :--- | :--- |
| **Smoke Test** | 기본 기능 확인 | 최소 부하로 시스템 정상 동작 여부 확인 |
| **Load Test** | 임계치 확인 | 예상 트래픽(1,000 VU)까지 점진적으로 부하 상승 |
| **Stress Test** | 고부하 복구력 | 한계를 초과하는 부하(5,000 VU) 투입 후 HPA 동작 및 복구 확인 |

### 2. HPA 검증 결과
* **목표**: 응답 속도 500ms 미만 유지.
* **결과**: CPU 60% 도달 시 파드가 2개에서 10개로 자동 확장됨을 확인.
* **병목 현상 해결**: 테스트 중 발견된 DB Connection Pool 부족 문제를 Redis 캐싱 강화로 해결.

---

## 🛠️ 사용 도구
* **Monitoring**: Prometheus, Grafana, Loki (Log)
* **Testing**: k6 (JavaScript 기반 시나리오 작성)
* **Profile**: Py-spy (Python 분석 서버 성능 프로파일링)

---
[🏠 Wiki Home으로 돌아가기](Home)

-->