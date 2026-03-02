# 🚀 CI/CD 파이프라인 (Deployment Pipeline)

본 문서는 GitLab CI와 ArgoCD를 활용한 **GitOps 기반의 지속적 통합 및 배포** 전략을 기술합니다. 코드의 품질을 유지하고 온프레미스 환경으로의 안전한 자동 배포를 목표로 합니다.

---

## 🏗️ Pipeline Architecture
전체 파이프라인은 **CI(Continuous Integration)**와 **CD(Continuous Deployment)** 영역으로 분리되어 운영됩니다.



### 1. CI: 지속적 통합 (GitLab CI)
GitLab Runner를 통해 소스 코드 빌드 및 컨테이너화를 자동화합니다.
* **Build**: Docker를 사용하여 이미지 빌드 (Multi-stage build 적용으로 이미지 경량화).
* **Push**: 빌드된 이미지를 온프레미스 컨테이너 레지스트리인 **Harbor**에 푸시.
* **Manifest Update**: 배포용 Git 레포지토리(Ops Repo)의 YAML 파일 내 이미지 태그를 자동으로 업데이트.

### 2. CD: 지속적 배포 (ArgoCD)
**GitOps** 원칙에 따라 배포를 관리합니다.
* **Sync Strategy**: Ops Repo의 매니페스트 상태와 K8s 클러스터 상태를 실시간 동기화.
* **Self-Healing**: 클러스터 내 리소스가 의도한 상태에서 벗어날 경우 ArgoCD가 자동 복구.
* **Rollback**: 문제 발생 시 Git 커밋 이력을 바탕으로 즉각적인 배포 롤백 수행.

---

## 🛠️ CI/CD 상세 설정

| 단계 | 도구 | 상세 설명 |
| :---: | :--- | :--- |
| **CI Runner** | GitLab Runner | 온프레미스 서버 내 Shell/Docker Executor로 동작 |
| **Registry** | Harbor | 이미지 보안 스캔 및 온프레미스 환경 내 이미지 캐싱 |
| **CD Tool** | ArgoCD | Git 레포지토리 기반의 선언적 K8s 리소스 관리 |
| **Strategy** | Rolling Update | 무중단 서비스를 위한 순차적 파드 교체 전략 |

---

## 📊 CI/CD 성과 지표
* **배포 시간**: 코드 푸시부터 배포 완료까지 평균 5분 이내 소요.
* **안정성**: GitOps 도입으로 인한 배포 설정 오류 0% 지향.
* **보안**: Vault를 활용한 시크릿 관리로 파이프라인 내 민감 정보 노출 방지.

---
[🏠 Wiki Home으로 돌아가기](Home)