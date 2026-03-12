# 🎓 수능 AI 대학 입시 예측 플랫폼 — Wiki

<!-- 
> 이 Wiki는 프로젝트의 모든 설계 문서와 이행 결과를 담고 있습니다.

---

-->

## 📂 1. 초기 기획 및 설계 단계

> 프로젝트 시작 시 수립한 기획/설계 문서입니다. 평가 기준 원본으로 보존합니다.

| 문서 | 내용 요약 | 바로가기 |
|------|----------|---------|
| 🖥 **화면 구성** | 전체 UI Flow · 페이지별 와이어프레임 · 라우팅 구조 | [화면 구성](화면-구성) |
| 📡 **API 명세** | 인증 · OCR · 추천 · 결제 · 랭킹 · 원서 접수 전체 API | [API 명세](API-명세) |
| 🗃 **ERD** | 테이블 정의 · 컬럼 상세 · 관계 설명 | [ERD](ERD) |
| 🏗 **Infra Architecture** | On-Premise K8s 3노드 구성도 · 노드 IP · Harbor · NFS | [Infra Architecture](Infra-Architecture) |
| 🧩 **Application Architecture** | 서비스 분리 구조 · 계층 설계 · 데이터 흐름 | [Application Architecture](Application-Architecture) |
| 🚀 **CI/CD 파이프라인** | GitLab CI · Harbor · ArgoCD GitOps · 롤백 전략 | [CI/CD 파이프라인](CI-CD-파이프라인) |
| 📊 **모니터링 & 테스트** | Prometheus · Grafana · AlertManager · K6 부하 테스트 | [모니터링 & 테스트](모니터링-&-테스트) |

---

## 📂 2. 프로젝트 이행 및 최종 완료 보고서 (프로젝트 완료 후 작성 예정)

> 실제 구현 과정, 기술 선택 근거, 트러블슈팅, 향후 계획을 담은 완료 보고서입니다.

| 문서 | 내용 요약 | 바로가기 |
|------|----------|---------|
| 📊 **구현 완료 보고서** | 기술 선택 근거 · 트러블슈팅 5건 · GitOps 자동화 · 향후 계획 | [Implementation_Completion_Report.md](../blob/develop/docs/Implementation_Completion_Report.md) |

<!--
| 🐛 **트러블슈팅 기록** | Tailscale 충돌 · 403 에러 · ImagePullBackOff · OOM · CrashLoop 등 | [트러블슈팅 기록](트러블슈팅-기록) |
-->

---

## 📂 3. 아키텍처 구성도 (프로젝트 완료 후 작성 예정)

---

## 🗓 전체 진행 현황

### ✅ 완료된 인프라 이슈

| 이슈 | 내용 | 완료일 |
|------|------|--------|
| #1 | K8s 3노드 클러스터 (Calico CNI · `.내부도메인.com` DNS) | W01 Day 1 |
| #2 | Nginx Ingress + Cert-Manager (NodePort 30080/30443) | W01 Day 1 |
| #3 | GitLab CE 16.10.0 (DevOps 172.16.10.10 · K8s 클러스터 외부) | W01 Day 1 |
| #4 | Harbor v2.10.2 (Worker2 · Robot Account · Trivy) | W01 Day 1 |
| #5 | GitLab Runner K8s Executor + Kaniko 빌드 파이프라인 | W01 Day 2 |
| #6 | ArgoCD v2.14.2 GitOps (staging Auto / production Manual) | W01 Day 2 |
| #7 | PostgreSQL 16 StatefulSet · Range Partitioning · Flyway | W01 Day 2 |
| #37 | 백엔드/프론트엔드 Skeleton + HealthController + Dockerfile | W01 Day 2 |

### ✅ 완료된 핵심 기능 (데모 준비)

| 이슈 | 내용 | 완료일 |
|------|------|--------|
| — | FastAPI OCR 스캔 엔드포인트 (`POST /api/ocr/scan` · EasyOCR · CPU-only) | 데모 직전 |
| — | React PWA 카메라/갤러리 업로드 + 결과 렌더링 UI | 데모 직전 |
| — | K8s imagePullSecrets · DATABASE_URL 환경변수 체인 수정 | 데모 직전 |
| — | nip.io Ingress 경로 기반 라우팅 (PC + 모바일 동시 접근) | 데모 직전 |
| — | PyTorch CPU-only 교체 (OOM 해소, 이미지 ~1.8GB 절감) | 데모 직전 |

### 🔲 향후 예정 이슈

| 이슈 | 내용 | 우선순위 |
|------|------|---------|
| #8 | Redis (실시간 랭킹 Sorted Set) + MinIO (이미지 스토리지) | 높음 |
| #9 | Kafka (Strimzi) + OCR Worker 큐 처리 | 높음 |
| #24 | Vault + External Secrets (시크릿 중앙 관리) | 중간 |
| #25 | Prometheus + Grafana 모니터링 대시보드 | 중간 |
| #26 | HPA (수능 시즌 트래픽 자동 스케일) + K6 부하 테스트 | 중간 |
| — | 결제 연동 (토스페이먼츠) | 낮음 |
| — | 회원 로그인 · JWT 인증 | 낮음 |

---

## 🏗 인프라 구성 요약

```
On-Premise K8s Cluster (3 Node · Calico CNI)
  Master  172.16.10.11  — Control Plane · Nginx Ingress · Cert-Manager
  Worker1 172.16.10.12  — App Pods (FastAPI · Spring Boot · Frontend · OCR Worker)
  Worker2 172.16.10.13  — Data Pods (PostgreSQL · Redis · MinIO · Kafka) · Harbor

DevOps 서버 172.16.10.10 (K8s 클러스터 외부)
  GitLab CE(8929) · GitLab Runner · NFS Server

접속 주소 (데모)
  PC + 모바일: http://snscore.172.16.10.11.nip.io:30080
  폴백(IP 직접): http://172.16.10.11:30080
```

---

## 🔗 외부 링크

| 항목 | 링크 |
|------|------|
| GitLab 저장소 (app) | `http://172.16.10.10:8929/snscore/app` |
| GitLab 저장소 (k8s-manifests) | `http://172.16.10.10:8929/snscore/k8s-manifests` |
| Harbor 레지스트리 | `http://172.16.10.13:8080` |
| ArgoCD UI | `https://172.16.10.11:30443` |
| 데모 접속 URL | `http://snscore.172.16.10.11.nip.io:30080` |

---

<!--
 > 📌 문서 수정 시 해당 Wiki 페이지에 직접 편집하고, 변경 이유를 편집 요약란에 간단히 기재해 주세요.
-->


<!--


<div align="center">

# 🎓 수능 AI 대학 입시 예측 플랫폼
### AI-Powered CSAT Result Analysis & University Admission Prediction
**On-Premise Kubernetes · ArgoCD · Kafka · AI OCR**

---

[ 프로젝트 개요 ] | [ 시스템 아키텍처 ] | [ 기술 블로그 ] | [ 결과물 리포트 ]

</div>

## 📑 상세 설계 문서 (Documentation Map)

### 1. 서비스 설계 (Product Design)
| 문서명 | 주요 내용 | 바로가기 |
| :--- | :--- | :--- |
| **🖥 화면 구성** | PWA 기반 UI Flow, 성적표 업로드 UX, 결제 플로우 | [화면 구성](화면-구성) |
| **🧩 애플리케이션 아키텍처** | FastAPI(분석) & Spring Boot(도메인) 멀티 런타임 구조 | [Application Architecture](Application-Architecture) |

### 2. 데이터 및 인터페이스 (Data & API)
| 문서명 | 주요 내용 | 바로가기 |
| :--- | :--- | :--- |
| **📡 API 명세서** | 인증, OCR(PaddleOCR), 결제(Toss), 대학 추천 API | [API 명세](API-명세) |
| **🗃 ERD 설계** | User, OCR, Application, Payment 테이블 간의 RDBMS 설계 | [ERD](ERD) |

### 3. 인프라 및 운영 (Infra & DevOps)
| 문서명 | 주요 내용 | 바로가기 |
| :--- | :--- | :--- |
| **🏗 인프라 구성도** | K8s Cluster, Ingress, ArgoCD, Harbor, MinIO 설정 | [Infra Architecture](Infra-Architecture) |
| **🚀 CI/CD 파이프라인** | GitLab Runner를 활용한 이미지 빌드 및 ArgoCD 배포 전략 | [CI/CD Pipeline](Deployment-Pipeline) |
| **📊 모니터링 & 테스트** | Prometheus + Grafana 대시보드 및 k6 시나리오 가이드 | [Monitoring & Test](Monitoring-and-Load-Test) |

---

## 🏗️ System Architecture
수능 성적 발표 당일의 **폭발적인 트래픽($10^n$)**과 **대용량 이미지 분석**을 안정적으로 처리하기 위한 고가용성 아키텍처입니다.



### 💡 Core Engineering Points
* **Traffic Control**: **HPA(Horizontal Pod Autoscaler)**를 활용하여 실시간 트래픽에 따른 동적 리소스 확장.
* **Async Pipeline**: **Kafka** 기반의 비동기 워커 구조로 이미지 분석 부하를 메인 API 서버와 격리.
* **Data Optimization**: **PostgreSQL Partitioning**을 통한 대용량 데이터 조회 성능 최적화.
* **Real-time Ranking**: **Redis Sorted Set**을 활용한 $O(\log N)$ 성능의 지원 현황 집계.

---

## 🛠️ Tech Stack & Role (1-Person)

| 분류 | 기술 스택 | 수행 역할 |
| :---: | :--- | :--- |
| **Frontend** | React, Vite, TailwindCSS | PWA 기반 크로스 플랫폼 UI/UX 개발 |
| **Backend** | FastAPI, Spring Boot | AI 분석 서비스 및 비즈니스 도메인 로직 구현 |
| **AI/OCR** | PaddleOCR, Scikit-learn | 성적표 데이터 추출 및 합격 확률 예측 모델링 |
| **Infra** | K8s, ArgoCD, Kafka | 온프레미스 인프라 구축 및 메시지 큐 파이프라인 설계 |
| **Database** | PostgreSQL, Redis, MinIO | 데이터 정합성 설계, 랭킹 캐싱, 오브젝트 스토리지 운영 |

-->

<!--
---

## 📅 Project Milestone
- [x] **Phase 1**: 아이디어 구체화 및 시스템 아키텍처 설계
- [ ] **Phase 2**: 온프레미스 K8s 클러스터 및 개발 환경 인프라 구축 (**Ingress**)
- [ ] **Phase 3**: OCR Worker 및 분석 서비스 API 개발
- [ ] **Phase 4**: PWA 프론트엔드 및 결제 모듈 연동
- [ ] **Phase 5**: k6 부하 테스트를 통한 인프라 튜닝 및 최종 문서화

---
<div align="center">

**Engineering Note**
"복잡한 문제를 단순화하고, 극한의 트래픽에서도 무너지지 않는 안정적인 아키텍처를 지향합니다."

</div>
-->






<!--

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