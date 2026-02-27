# ☁️ PassGuard Infrastructure & Application Wiki

이 위키는 `PassGuard` 서비스의 **온프레미스 클라우드 네이티브 아키텍처, GitOps 기반 CI/CD 자동화, 분산 데이터베이스 설계, 그리고 k6 기반의 트래픽 엔지니어링** 등 전반적인 구성 요소와 엔지니어링 결정 사항을 문서화한 공간입니다.

각 항목은 실제 대규모 입시 트래픽 상황(Spike Traffic)을 전제로 설계되었으며, 장애 복구 시나리오(DR)와 운영 자동화(Zero-Ops) 정책을 포함합니다.

---

## 🧭 1. 프로젝트 인프라 방향성 및 발전 단계

초기 로컬 테스트 환경에서 시작하여, 고가용성을 보장하는 완전한 쿠버네티스 오케스트레이션 환경으로 진화한 과정을 담았습니다.

* **Phase 1: 컨테이너화 및 분리 (Dockerization)**
  * FE(Next.js), BE(NestJS), AI(FastAPI)의 역할을 완전히 분리하여 Docker 이미지로 패키징.
  * 로컬 환경에서 `docker-compose`를 통한 네트워크 분리 및 일관성 확보.
* **Phase 2: Kubeadm 기반 온프레미스 오케스트레이션 (AWS-Free)**
  * 클라우드 벤더(AWS EKS 등)에 의존하지 않고 Bare-Metal K8s 클러스터 직접 구축.
  * 클라우드 네이티브 생태계(MetalLB, Ingress-Nginx, Longhorn, MinIO)를 활용하여 AWS의 ELB, EBS, S3 역할을 완벽히 대체.
* **Phase 3: GitOps 및 자율 확장 고도화 (Full Automation & Scaling)**
  * ArgoCD를 도입하여 클러스터 상태와 Git 레포지토리를 100% 동기화(Sync).
  * HPA(오토스케일링) 정책을 적용하고, k6 부하 테스트를 통해 검증 완료.

---

## 🧱 2. 단계별 심층 설계 문서 (Wiki Directory)

실무 수준의 아키텍처 구성과 정책, 트러블슈팅 과정은 아래 링크를 통해 확인하실 수 있습니다.

### 📐 [01. 아키텍처 개요 및 기술 선정 근거](./Tech-Stack)
* **네트워크 구조:** MetalLB(L2 BGP)와 Ingress를 활용한 외부 트래픽 수용 및 내부 DNS 통신 구조.
* **MSA 설계:** I/O 바운드(NestJS)와 CPU 바운드(FastAPI)를 물리적으로 격리한 워커(Worker) 아키텍처 상세.
* **기술 선택의 이유:** 왜 Redis를 썼는지, 왜 Longhorn이 필수였는지에 대한 철저한 논리적 근거.

### 🗄️ [02. 데이터베이스 파티셔닝 및 Zero-Ops 알고리즘](./System-Design)
* **ERD 설계:** 결제 무결성을 보장하는 트랜잭션 구조 및 Redis `Sorted Set`을 활용한 10ms 단위 랭킹 서빙 아키텍처.
* **연도별 파티셔닝:** 수백만 건의 입결 데이터를 쿼리 지연 없이 처리하기 위한 PostgreSQL `Table Partitioning` 전략.
* **Dynamic Year Sync:** 매년 시스템 관리자가 하드코딩된 연도를 수정할 필요 없이, 서버 클록 기반으로 타겟 연도를 스스로 찾아 매핑하는 자동화 알고리즘.

### 🚀 [03. 배포 전략 및 GitOps (CI/CD 파이프라인)](./GitOps-Pipeline)
* **CI 파이프라인:** GitLab CI/Runner를 통한 Lint → Build → Harbor(Private Registry) Push 자동화.
* **CD 파이프라인 (GitOps):** * 개발자가 매니페스트(YAML)를 Git에 Push.
  * **ArgoCD**가 변경을 감지하고 K8s 클러스터에 무중단 롤링 업데이트(Rolling Update) 수행.
  * 배포 플로우 및 Health Check 실패 시 자동 롤백 정책.

### 🧪 [04. 트래픽 엔지니어링 및 성능 테스트 (k6 & HPA)](./Performance-Test)
* **부하 테스트 시나리오:** 수능 발표 당일 동시 접속자 1,000명이 몰리는 상황을 `k6` 스크립트로 구현.
* **HPA 반응 지표:** CPU 60% 도달 시점부터 Pod이 2개에서 6개로 스케일 아웃(Scale-out)되는 과정의 Prometheus 메트릭 분석.
* **운영 지표 도출:** 최대 수용 가능 RPS(초당 요청 수) 1,200 달성 및 평균 응답 속도 320ms 유지에 대한 정량적 증명.

### 🛡️ [05. 보안 및 장애 대응 (Security & DR)](./Security-DR)
* **보안 정책:** Ingress-Nginx를 통한 SSL/TLS(HTTPS) 종단점 처리 및 DB 접근용 Secret 분리 관리.
* **장애 대응 (Disaster Recovery):** * Longhorn 기반 스토리지 노드 장애 시 Replica 자동 복구 시나리오.
  * OCR 워커 메모리 누수 발생 시 OOM Killed 방지를 위한 K8s `LimitRange` 및 `Resource Quota` 설정 기준.