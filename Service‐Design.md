# 📱 화면 구성 및 API 설계 명세 (Service Design)

> 본 문서는 PassGuard 플랫폼의 사용자 경험(UX) 흐름을 정의한 화면 구성과, 마이크로서비스 간 데이터를 주고받는 핵심 RESTful API의 설계 의도를 명세합니다.

---

## 🖥️ 1. 화면 구성 및 User Flow

사용자의 이탈률을 최소화하고, 결제 전환율을 높이기 위해 총 7개의 핵심 화면으로 구성했습니다.

1. **로그인 / 회원가입 페이지**
   * JWT 기반의 인증 토큰 발급.
2. **성적표 업로드 페이지 (Drag & Drop)**
   * 클라이언트 사이드에서 이미지 확장자 및 크기 1차 검증(리사이징)을 수행하여 네트워크 대역폭 낭비 방지.
   * 업로드 중 '스켈레톤 UI'와 로딩 스피너를 제공하여 OCR 분석 대기 시간 동안의 사용자 이탈 방지.
3. **추천 결과 (요약) 페이지**
   * 추출된 내 성적을 바탕으로 **작년도 입결 기준 합격 유력 대학 3순위**를 티저(Teaser) 형태로 제공.
4. **결제 페이지 (PG 연동)**
   * 아임포트(또는 토스페이먼츠) 등 외부 결제 모듈과 연동.
   * 무결성을 위해 클라이언트 결제 요청 전 서버에서 가주문 번호를 생성하고 검증.
5. **대학 지원 및 상세 분석 리포트 페이지**
   * 결제 완료 사용자에게만 개방되는 핵심 뷰.
   * XGBoost가 산출한 **합격 확률(%), 대학별 지원자 수 예측 그래프** 시각화.
   * 실제 모의 지원 버튼 클릭 기능 제공.
6. **지원자 랭킹 페이지 (Real-time)**
   * Redis 캐시와 연동되어 **'현재 가장 많이 지원한 대학 랭킹'**을 1초 단위로 갱신하여 제공.
7. **관리자 대시보드**
   * 전체 가입자 수, 누적 결제액, 시스템 인프라(Pod) 상태 요약 제공.

---

## ⚙️ 2. 핵심 API 명세서 (API Specification)

Frontend, NestJS(Backend), FastAPI(ML/OCR 워커) 간의 명확한 역할 분담을 위한 엔드포인트 설계입니다.

### 🛡️ 인증 (Auth)
* `POST /auth/signup` : 신규 사용자 정보 암호화(Bcrypt) 및 DB 저장.
* `POST /auth/login` : 자격 증명 검증 및 JWT Access/Refresh Token 발급.

### 🔍 OCR 분석 (Vision)
* `POST /score/upload`
  * **흐름:** 이미지 수신 ➔ MinIO 스토리지 저장 ➔ FastAPI OCR Pod으로 비동기 분석 요청(Message Queue 또는 gRPC) ➔ 파싱된 성적 데이터 반환.
  * **설계 의도:** 무거운 CPU 연산을 NestJS 메인 스레드에서 완전히 분리.

### 🎯 대학 추천 (Recommendation)
* `GET /recommendations`
  * **흐름:** 사용자의 내신/수능 데이터를 기반으로 파티셔닝된 PostgreSQL(`admission_data_{year}`)을 조회하여 TOP 3 추천 목록 반환.
  * **내부 연산:** FastAPI의 XGBoost 모델 Pod을 호출하여 합격 확률(Predict) 실시간 추론.

### 💳 결제 트랜잭션 (Payment)
* `POST /payment/request` : 결제 금액 위변조 방지를 위한 사전 주문 데이터 생성.
* `POST /payment/confirm` : PG사 Webhook 수신 및 최종 결제 금액 검증 후 DB 상태 업데이트 (트랜잭션 락 적용).

### 🏫 모의 지원 (Application)
* `POST /application`
  * **흐름:** 특정 대학 지원 시 PostgreSQL에 지원 이력 저장(Insert) ➔ 동시에 Redis `ZSET`의 해당 대학 점수를 +1 갱신 (Write-Through 전략).

### 🏆 실시간 랭킹 (Ranking)
* `GET /ranking/university`
  * **흐름:** DB 쿼리 없이 Redis에서 `ZREVRANGE` 명령어로 상위 10개 대학 목록 즉시 반환.
  * **설계 의도:** 초당 수백 회 호출되는 메인 페이지의 병목을 제거하여 응답 속도 10ms 이하 보장.