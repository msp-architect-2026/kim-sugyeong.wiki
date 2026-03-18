# 🧩 Application Architecture

[🏠 Wiki Home으로 돌아가기](Home)

---


## 전체 서비스 구성도

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                             │
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │             React PWA (TypeScript + Vite)               │   │
│   │   React Query (서버 상태)  │  Zustand (클라이언트 상태)   │   │
│   └────────────────────────┬────────────────────────────────┘   │
└────────────────────────────│────────────────────────────────────┘
                             │ HTTPS / REST
┌────────────────────────────▼────────────────────────────────────┐
                       Gateway Layer                               
               Nginx Ingress (라우팅 + Rate Limiting)               
    /api/ocr·recommend·result → FastAPI                            
    /api/auth·payment·apply   → Spring Boot                       
└───────────┬────────────────────────────────┬────────────────────┘
            │                                │
┌───────────▼───────────┐   ┌────────────────▼────────────────────┐
    FastAPI Service                  Spring Boot Service           
    (Python)                         (Java)                        
                                                                   
  · OCR 상태 조회                · 회원가입 / 로그인 (JWT)             
  · 대학 추천 API                · 결제 처리 (토스페이먼츠)            
  · 합격 확률 예측               · 원서 접수 관리                      
  · 랭킹 조회                    · 마이페이지 이력                    
└───────────┬───────────┘   └─────────────────┬────────────────────┘
            │ Kafka Produce                   │
┌───────────▼───────────┐                     │
│   Kafka Broker        │                     │
│   Topic: ocr-jobs     │                     │
└───────────┬───────────┘                     │
            │ Kafka Consume                   │
┌───────────▼───────────┐                     │
    OCR Worker Service                        │
    (Python + HPA)                            │
                                              │
  · PaddleOCR 실행                            │
  · 등급 파싱                                 │
  · 결과 DB 저장                              │
                                             |
└───────────┬───────────┘                    │
            │                                │
┌───────────▼────────────────────────────────▼────────────────────┐
                          Data Layer                               
                                                                   
    [PostgreSQL]        [Redis]          [MinIO]                   
    · Users             · 실시간 랭킹     · 성적표 이미지            
    · OCR Results       · 세션 캐시      · (S3 호환)                
    · Recommendations   · OCR 상태                                 
    · Payments                                                     
    · Applications                                                 
└─────────────────────────────────────────────────────────────────┘
```

---

## 🐳 컨테이너 이미지 관리 (Harbor 중심)

모든 서비스 컨테이너 이미지는 온프레미스 Harbor 레지스트리에서 관리됩니다.

### 이미지 Pull 워크플로우
```
GitLab CI (빌드)
    │
    ▼  docker push
Harbor (harbor.내부도메인.com)
    │  snscore 프로젝트
    │  imagePullSecrets: harbor-pull-secret
    ▼  kubectl apply / ArgoCD Sync
K8s Pod (컨테이너 실행)
    · frontend     → harbor.내부도메인.com/snscore/frontend:{태그}
    · fastapi      → harbor.내부도메인.com/snscore/fastapi:{태그}
    · spring       → harbor.내부도메인.com/snscore/spring:{태그}
    · ocr-worker   → harbor.내부도메인.com/snscore/ocr-worker:{태그}
```

### 이미지 네이밍 규칙
```
harbor.내부도메인.com/snscore/{서비스}:{브랜치}-{커밋SHA 7자리}

예시:
  harbor.내부도메인.com/snscore/fastapi:develop-a1b2c3d
  harbor.내부도메인.com/snscore/frontend:main-f4e5d6c
```

### K8s imagePullSecret
- Secret 이름: `harbor-pull-secret`
- 인증 계정: `robot$snscore+git-ci-robot` (Harbor Robot Account)
- 등록 네임스페이스: `frontend`, `backend`, `ocr-worker`

---

## 서비스별 책임 분리

### Frontend — React PWA

```
src/
├── pages/           # 라우트별 페이지 컴포넌트
│   ├── Landing.tsx
│   ├── Upload.tsx
│   ├── Result.tsx       # 무료 결과
│   ├── Premium.tsx      # 프리미엄 결과 (결제 후)
│   ├── Ranking.tsx
│   ├── Apply.tsx
│   └── Mypage.tsx
├── components/      # 공용 UI 컴포넌트
│   ├── GradeCard.tsx
│   ├── UniversityCard.tsx
│   ├── PassProbGauge.tsx
│   └── PaymentModal.tsx
├── hooks/           # React Query 훅 (API 연동)
├── stores/          # Zustand 전역 상태
└── api/             # Axios API 클라이언트
```

**역할:** UI 렌더링, 사용자 인터랙션, OCR 폴링 (jobId로 상태 주기 확인)

---

### FastAPI — 분석 서비스 (Python)

```
app/
├── routers/
│   ├── ocr.py          # OCR 업로드, 상태 조회
│   ├── result.py       # 분석 결과 조회 (무료/프리미엄)
│   ├── recommend.py    # 대학 추천 API
│   └── ranking.py      # 실시간 랭킹
├── services/
│   ├── recommend_service.py   # 추천 로직 (XGBoost 모델 호출)
│   └── ranking_service.py     # Redis Sorted Set 기반 랭킹
├── models/            # SQLAlchemy ORM 모델
└── kafka/
    └── producer.py    # OCR 작업 Kafka 발행
```

**역할:** 이미지 수신 → Kafka 발행 → 추천 결과 제공 → 랭킹 조회

---

### Spring Boot — 비즈니스 서비스 (Java)

```
src/main/java/
├── auth/
│   ├── AuthController.java
│   ├── JwtProvider.java
│   └── UserService.java
├── payment/
│   ├── PaymentController.java
│   └── TossPaymentService.java   # 토스페이먼츠 API 연동
├── apply/
│   ├── ApplicationController.java
│   └── ApplicationService.java
└── mypage/
    └── MypageController.java
```

**역할:** 회원 인증(JWT), 결제 처리, 원서 접수, 마이페이지 이력

---

### OCR Worker — 비동기 처리 (Python)

```
worker/
├── consumer.py        # Kafka Consumer (ocr-jobs 토픽 구독)
├── ocr_engine.py      # PaddleOCR 실행 및 텍스트 추출
├── parser.py          # 성적표 텍스트 → 과목별 등급 파싱
└── db_writer.py       # 파싱 결과 PostgreSQL 저장
```

**역할:**
```
Kafka 메시지 수신
    → MinIO에서 이미지 다운로드
    → PaddleOCR 텍스트 추출
    → 정규식으로 과목별 등급 파싱
    → OCR_RESULTS, GRADE_SCORES 테이블에 저장
    → OCR 상태를 DONE으로 업데이트
```

**HPA 적용 이유:** 수능 당일 이미지 업로드가 집중되므로 Worker Pod 수를 자동 확장하여 Kafka 큐 지연 방지

---

## 핵심 데이터 흐름

### 1. 성적표 업로드 → OCR 처리 흐름

```
[사용자] 이미지 업로드
    → [FastAPI] MinIO에 이미지 저장
    → [FastAPI] Kafka "ocr-jobs" 토픽에 jobId + 이미지 경로 발행
    → [FastAPI] 즉시 202 응답 { jobId }
    
[OCR Worker] Kafka 메시지 소비
    → MinIO에서 이미지 다운로드
    → PaddleOCR 실행
    → 과목별 등급 파싱
    → PostgreSQL에 GRADE_SCORES 저장
    → OCR_RESULTS status = DONE 업데이트

[프론트엔드] 3초마다 GET /api/ocr/status/:jobId 폴링
    → status = DONE 확인 시 결과 화면으로 이동
```

---

### 2. 대학 추천 흐름 (전년도 자동 적용)

```python
# FastAPI recommend_service.py
def get_recommendations(ocr_result_id: str, user_id: str):
    # 1. 전년도 자동 계산
    reference_year = datetime.now().year - 1  # 항상 전년도
    
    # 2. OCR 결과에서 과목별 등급 조회
    grades = db.query(GradeScore).filter_by(ocr_result_id=ocr_result_id).all()
    
    # 3. 전년도 학과 데이터에서 합격 가능 대학 필터링
    candidates = db.query(Department).filter(
        Department.year == reference_year,
        Department.min_grade >= min(g.grade for g in grades)
    ).all()
    
    # 4. XGBoost 모델로 합격 확률 예측
    for dept in candidates:
        dept.pass_prob = model.predict(features)
    
    # 5. TOP 3 반환
    return sorted(candidates, key=lambda x: x.pass_prob, reverse=True)[:3]
```

---

### 3. 실시간 랭킹 흐름

```
[원서 접수 발생]
    → Spring Boot: APPLICATIONS 테이블에 INSERT
    → Redis: ZINCRBY "ranking:universities" 1 "{university_id}"

[랭킹 조회 요청]
    → FastAPI: Redis ZREVRANGE "ranking:universities" 0 9 WITHSCORES
    → TOP 10 대학 및 지원자 수 반환 (DB 조회 없이 인메모리 조회)
```

---

## 웹(PWA) vs 네이티브 앱 선택 근거

| 항목 | 웹 (PWA) ✅ 채택 | 네이티브 앱 |
|------|----------------|------------|
| 배포 속도 | URL 접속 즉시 | 스토어 심사 1~7일 |
| 크로스플랫폼 | iOS · Android · PC 단일 코드 | 플랫폼별 별도 개발 |
| OCR 업로드 | 브라우저 카메라 API 지원 | 네이티브 카메라 별도 구현 |
| 수능 시즌 배포 | 핫픽스 즉시 반영 | 스토어 재심사 필요 |
| 초기 개발 비용 | 낮음 | 높음 (iOS+Android 각각) |
| 오프라인 지원 | Service Worker PWA | 네이티브 우위 (사용 케이스 없음) |

> **결론:** 수능 시즌 단기 폭발 트래픽 + 긴급 배포 + 크로스플랫폼 요구 → **웹(PWA)** 선택

---

[🏠 Wiki Home으로 돌아가기](Home)

***
