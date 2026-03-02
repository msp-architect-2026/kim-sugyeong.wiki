# 🎓 수능 AI 대학 입시 예측 플랫폼 — Wiki

> 이 Wiki는 프로젝트의 모든 설계 문서를 담고 있습니다.  
> 개발 시작 전 반드시 각 문서를 숙지하세요.

---

## 📂 Wiki 문서 목록

| 문서 | 내용 요약 | 바로가기 |
|------|----------|---------|
| 🖥 **화면 구성** | 전체 UI Flow · 페이지별 와이어프레임 · 라우팅 구조 | [화면 구성](화면-구성) |
| 📡 **API 명세** | 인증 · OCR · 추천 · 결제 · 랭킹 · 원서 접수 전체 API | [API 명세](API-명세) |
| 🗃 **ERD** | 테이블 정의 · 컬럼 상세 · 관계 설명 | [ERD](ERD) |
| 🏗 **Infra Architecture** | On-Premise K8s 구성도 · 각 컴포넌트 역할 · 배포 흐름 | [Infra Architecture](Infra-Architecture) |
| 🧩 **Application Architecture** | 서비스 분리 구조 · 계층 설계 · 데이터 흐름 | [Application Architecture](Application-Architecture) |

<!--
---

## 🗓 진행 현황

| 단계 | 내용 | 상태 |
|------|------|------|
| 1 | 개인 repo main branch README 작성 | ⬜ |
| 2 | Wiki 문서 전체 등록 | ⬜ |
| 3 | Project 칸반보드 마일스톤 + 이슈 등록 | ⬜ |

<!--
---

## 🔗 외부 링크

| 항목 | 링크 |
|------|------|
| GitHub Repository | [링크 삽입] |
| Project 칸반보드 | [링크 삽입] |
| 피그마 와이어프레임 | [링크 삽입] |
| API 테스트 (Swagger) | [링크 삽입] |

-->









<!--
# 📚 PassGuard Technical Wiki: Architecture & Engineering Whitepaper

> **"수험생에게는 데이터 기반의 정확한 입시 예측을, 엔지니어링적으로는 클라우드 종속성을 완벽히 탈피한 100% 온프레미스 고가용성(HA) 아키텍처를 증명하는 프로젝트입니다."**

본 Technical Wiki는 수능 성적표 기반 대학 합격 예측 플랫폼 `PassGuard`가 어떻게 설계되었고, 대규모 트래픽을 어떻게 견뎌내는지 증명하는 **모든 기술적 의사결정(Decision Making)과 검증 기록**을 담고 있습니다. 

클라우드 매니지드 서비스(AWS, GCP 등)에 의존하지 않고, 오직 오픈소스 생태계와 Bare-Metal 환경만을 이용하여 구축한 자립형 인프라의 여정을 상세히 명세합니다.

---

## 🎯 1. 핵심 설계 철학 및 엔지니어링 성과 (Core Engineering Philosophy)

단순한 기능 구현을 넘어, 대규모 스파이크 트래픽(Spike Traffic)을 견디고 시스템의 무중단 운영을 보장하기 위해 4가지 핵심 철학을 관철했습니다.

### 🚫 AWS-Free: 100% 온프레미스 생태계 구축
퍼블릭 클라우드의 편리함을 배제하고, 인프라의 바닥부터 제어권을 확보했습니다.
* **Network:** AWS ELB를 대체하여 **MetalLB**를 통한 L2 BGP 모드 고정 VIP 라우팅 및 Ingress-Nginx 구축.
* **Storage:** AWS EBS와 S3를 대체하여, 노드 장애 시에도 데이터가 자가 복구되는 **Longhorn(분산 블록 스토리지)**과 **MinIO(오브젝트 스토리지)** 환경 구현.

### ⚡ MSA 기반 병목 제거 및 리소스 최적화
단일 서버 구조가 가지는 성능적 한계를 물리적인 관심사 분리(Separation of Concerns)로 극복했습니다.
* **I/O 중심 작업:** 결제, 인증, DB 조회를 전담하는 메인 서버는 비동기 네트워크 처리에 특화된 **NestJS(Node.js)**로 구성.
* **CPU 중심 작업:** 무거운 이미지 텍스트 추출과 머신러닝 연산은 **FastAPI(Python)** 기반의 **OCR 워커(PaddleOCR)** 및 **ML 워커(XGBoost)**로 분리하여 메인 서버의 이벤트 루프 블로킹(Event Loop Blocking) 원천 차단.

### 🔄 GitOps 기반 선언적 배포 자동화 (Zero-Ops)
운영자의 수동 개입(`kubectl apply`)으로 인한 휴먼 에러를 제거했습니다.
* **ArgoCD**를 도입하여 Git 저장소의 매니페스트(YAML) 상태와 K8s 클러스터의 실제 상태를 100% 실시간으로 동기화(Sync)하는 완벽한 자동화 파이프라인 구축.

### 📈 데이터 기반의 성능 증명 (Data-Driven Verification)
이론적인 설계에 머물지 않고, 오픈소스 부하 테스트 도구인 **k6**를 활용해 인프라의 한계치를 정량적으로 검증했습니다.
* **동시 접속 1,000명** 투입 환경 시뮬레이션.
* CPU 60% 초과 상황에서 HPA(Horizontal Pod Autoscaler)가 작동하여 **Pod 2개 ➔ 6개로 18초 이내 자동 스케일 아웃**.
* 극한의 부하 속에서도 **평균 응답속도 320ms** 유지 증명.

---

## 🖥️ 2. 비즈니스 로직 및 서비스 워크플로우 (Service Workflow)

PassGuard는 사용자의 이탈률을 최소화하고 결제 전환율을 높이기 위해, 마이크로서비스 간의 유기적인 통신을 바탕으로 7단계의 매끄러운 UX와 RESTful API를 제공합니다.

| UI 화면 흐름 | 수행 기능 및 핵심 비즈니스 로직 | 연동 API Endpoint |
| :--- | :--- | :--- |
| **1. 인증 / 회원가입** | JWT 기반 토큰 발급 및 Bcrypt 패스워드 암호화 | `POST /auth/login` |
| **2. 성적표 업로드** | MinIO 스토리지 저장 및 FastAPI OCR 워커 비동기 파싱 | `POST /score/upload` |
| **3. 추천 결과 요약** | 추출된 데이터 기준 작년도 입결 매핑 (TOP 3 대학 티저 제공) | `GET /recommendations` |
| **4. PG 연동 결제** | 아임포트/토스 연동 및 서버단 결제 금액 위변조 사전 검증 | `POST /payment/request` |
| **5. 상세 리포트 및 지원** | XGBoost 산출 **합격 확률(%)** 공개 및 특정 대학/학과 모의 지원 | `POST /application` |
| **6. 실시간 랭킹** | Redis `ZSET`을 활용한 **실시간 가장 많이 지원한 대학 랭킹** 서빙 | `GET /ranking/university`|
| **7. 관리자 대시보드** | 전체 가입자, 누적 결제액, 클러스터 상태(Prometheus 연동) 요약 | (Admin Only) |

---

## 📚 3. 심층 기술 백서 디렉토리 (Wiki Directory)

PassGuard 아키텍처의 가장 깊은 곳에 담긴 치열한 엔지니어링 고민과 트러블슈팅 과정을 아래 상세 문서에 요약 없이 기록했습니다. (항목 클릭 시 해당 문서로 이동합니다.)

### 🏗️ 인프라 및 아키텍처 설계

* 📐 [**Tech-Stack Justification (기술 선정 근거)**](./Tech-Stack) : 애플리케이션 프론트엔드부터 DevOps 모니터링 계층까지, 18가지 전체 기술 스택의 도입 배경과 마이크로서비스 분리 근거.
* 🛡️ [**Security & DR (보안 및 장애 대응)**](./Security-DR) : Nginx Proxy Manager를 통한 SSL 종단점 처리 및 Longhorn 스토리지 노드 장애 발생 시의 자가 복구(Self-Healing) 시나리오.

### 🗄️ 데이터베이스 및 API 설계

* 🗂️ [**Database & Logic (DB 및 파티셔닝 전략)**](./System-Design) : 수백만 건의 입결 데이터를 쿼리 지연 없이 스캔하기 위한 PostgreSQL 연도별 파티셔닝(Table Partitioning) 설계 및 '가변 연도 자동 매핑 알고리즘(Zero-Ops)'.
* 📱 [**UI/UX & API Spec (화면 및 API 명세)**](./Service-Design) : 컴포넌트 렌더링 최적화 전략 및 마이크로서비스 간 데이터를 주고받는 상세 REST API 파라미터 규격.

### 🚀 성능 검증 및 배포 파이프라인
* 🔥 [**Performance & HPA (부하 테스트 리포트)**](./Performance-Test) : k6를 활용한 스파이크 트래픽 시뮬레이션, Prometheus 메트릭을 통한 HPA 반응 속도 분석 및 Cold Start 제어 트러블슈팅.
* 🔄 [**GitOps Pipeline (CI/CD 배포 자동화)**](./GitOps-Pipeline) : GitLab CI를 통한 Docker 이미지 빌드부터, ArgoCD를 이용한 무중단 롤링 배포(Rolling Update) 및 즉각적 롤백 아키텍처.
-->