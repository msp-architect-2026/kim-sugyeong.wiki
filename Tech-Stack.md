# 🏗️ 기술 스택 도입 배경 및 아키텍처 설계 (Tech Stack & Architecture)

본 페이지는 PassGuard 시스템을 구성하는 각 기술 스택의 **선택 근거(Justification)**와 역할을 상세히 서술합니다.



---

## 1. Application Layer (애플리케이션 계층)

### 🔹 Next.js (Frontend)
* **도입 배경:** 입시 플랫폼은 사용자의 체류 시간이 길고, '실시간 지원자 현황'과 같은 동적 데이터가 빈번하게 업데이트됩니다.
* **선택 근거:** SSR(Server-Side Rendering)을 지원하는 Next.js를 도입하여 초기 화면 렌더링 속도(LCP)를 최적화했습니다. 또한, 서비스 홍보를 위한 검색 엔진 최적화(SEO) 요건을 충족하기 위해 채택했습니다.

### 🔹 NestJS & FastAPI (Backend / MSA)
* **도입 배경:** 하나의 Node.js 서버에서 I/O 요청(결제, DB조회)과 CPU 집약적 요청(이미지 OCR)을 동시에 처리하면 이벤트 루프가 블로킹되어 서비스 전체가 멈추는 치명적인 장애가 발생합니다.
* **선택 근거:** 철저한 **관심사 분리(Separation of Concerns)**를 적용했습니다. 안정적인 아키텍처 패턴을 강제하는 NestJS를 메인 API 게이트웨이 및 비즈니스 로직으로 구성하고, 파이썬 기반의 머신러닝 생태계와 결합하기 좋은 FastAPI를 'OCR 전용 비동기 워커(Worker)'로 분리하여 전체 시스템의 처리량을 극대화했습니다.

---

## 2. AI & Data Layer (인공지능 및 데이터 계층)

### 🔹 PaddleOCR & XGBoost
* **선택 근거:** 수능 성적표는 복잡한 표(Table) 형태를 띠고 있습니다. 온프레미스의 한정된 GPU/CPU 자원 내에서 한글 인식률이 가장 높고 경량화된 PaddleOCR을 텍스트 추출 엔진으로 채택했습니다. 추출된 점수는 XGBoost 분류 모델을 거쳐 전년도 입결 데이터와 비교 연산됩니다.

### 🔹 PostgreSQL & Redis
* **도입 배경:** 트래픽 폭주 시 데이터베이스 병목 현상(Bottleneck) 방지.
* **선택 근거:** 결제 트랜잭션과 지원자 정보 등 정합성(ACID)이 필수적인 데이터는 PostgreSQL에 저장합니다. 반면, 초당 수십 번씩 갱신되는 "실시간 대학 지원 랭킹"은 DB 쿼리로 처리하지 않고, 인메모리 캐시인 **Redis의 Sorted Set(`ZSET`)** 자료구조를 활용해 밀리초(ms) 단위로 서빙하도록 레이어를 분리했습니다.

---

## 3. Infrastructure & DevOps Layer (인프라 및 자동화 계층)

### 🔹 MetalLB & Longhorn & MinIO (AWS-Free 전략)
* **선택 근거:** K8s 학습과 데이터 주권 확보를 위해 클라우드 서비스(AWS)를 배제했습니다.
  * **MetalLB:** 클라우드의 ELB를 대신하여 온프레미스 사설망 내에서 고정된 외부 IP(VIP)를 할당합니다.
  * **Longhorn:** 로컬 노드의 디스크를 논리적으로 묶어, 특정 물리 서버가 다운되어도 데이터 복제본(Replica)을 통해 서비스가 중단되지 않는 분산 블록 스토리지를 구현했습니다.
  * **MinIO:** S3와 동일한 API를 제공하는 오브젝트 스토리지로, 사용자 성적표 원본 이미지를 안전하게 관리합니다.

### 🔹 ArgoCD (GitOps)
* **도입 배경:** `kubectl apply`를 통한 수동 배포는 버전 관리가 불가능하고 휴먼 에러를 유발합니다.
* **선택 근거:** Git 저장소를 '진실의 원천(SSOT)'으로 삼아, 코드가 푸시되면 ArgoCD가 클러스터의 상태를 자동으로 동기화(Sync)하는 **선언적 인프라(Declarative Infrastructure)**를 구축했습니다.