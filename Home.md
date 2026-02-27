# 📚 PassGuard Technical Wiki

환영합니다! 본 Wiki는 `PassGuard` (온프레미스 기반 수능 OCR 성적 분석 및 합격 예측 플랫폼)의 **심층 기술 백서**입니다. 

본 프로젝트는 단순한 기능 구현을 넘어, **"클라우드 종속성(Vendor Lock-in) 탈피"**와 **"대규모 트래픽 앞에서의 시스템 고가용성(HA) 확보"**라는 두 가지 엔지니어링 과제를 해결하는 데 집중했습니다.

---

## 🎯 핵심 설계 철학 (Core Design Principles)

1. **AWS-Free 온프레미스 자립:** 클라우드의 Managed Service(ELB, EBS, S3 등)에 의존하지 않고, MetalLB, Longhorn, MinIO 등 오픈소스 생태계를 조합하여 자체적인 엔터프라이즈급 K8s 클러스터를 구축했습니다.
2. **트래픽 탄력성 (Resilience):** 입시철 특유의 스파이크 트래픽(Spike Traffic)을 견디기 위해, 병목 지점인 OCR 워커를 물리적으로 분리(MSA)하고 오토스케일링(HPA)을 적용했습니다.
3. **운영 자동화 (Zero-Ops):** ArgoCD를 통한 GitOps 배포 파이프라인과 '연도 자동 갱신 알고리즘'을 도입하여 관리자의 수동 개입을 원천 차단했습니다.

---

## 🗺️ 기술 백서 목차 (Wiki Directory)

면접관님 및 동료 개발자분들을 위해 도메인별 상세 설계와 검증 리포트를 아래 페이지에 요약 없이 기록했습니다. (항목 클릭 시 이동)

### 1. 🏗️ [Tech Stack & Architecture (기술 스택 및 아키텍처)](./Tech-Stack)
* 7가지 핵심 기술 스택의 도입 배경 및 엔지니어링 의사결정(Why?) 근거.
* 단일 장애점(SPOF)을 제거한 온프레미스 네트워크 및 스토리지 아키텍처.

### 2. 📐 [System & Data Design (시스템 및 데이터 설계)](./System-Design)
* 수백만 건의 입결 데이터를 빠르게 처리하기 위한 PostgreSQL 연도별 파티셔닝 전략.
* 하드코딩을 제거한 '가변 연도 매핑(Dynamic Year Sync)' 알고리즘 명세.

### 3. 🚀 [Performance & Load Testing (성능 검증 리포트)](./Performance-Test)
* k6를 활용한 동시 접속자 1,000명 스트레스 테스트 시나리오.
* HPA(오토스케일링) 트리거 작동 분석 및 평균 응답 속도(Latency) 방어 결과.