# 🔄 배포 전략 및 GitOps CI/CD 파이프라인

> 인프라 상태 변화를 코드로 추적하고, 휴먼 에러를 완벽히 차단하기 위해 구축한 완전 자동화 배포 파이프라인 명세입니다.



## 1. 아키텍처 흐름 (Pipeline Architecture)

### 🔹 CI (Continuous Integration) - GitLab CI
1. 개발자가 기능 구현 후 `main` 브랜치에 Push 또는 Merge를 수행합니다.
2. GitLab Runner가 트리거되어 코드 린트(Lint) 및 단위 테스트를 실행합니다.
3. 테스트 통과 시 Docker 이미지를 빌드하고 버전을 태깅(Tagging)하여 내부망의 **Harbor (Private Registry)**에 Push합니다.

### 🔹 CD (Continuous Deployment) - ArgoCD (GitOps)
1. 인프라 상태(Manifest) 전용 Git Repository를 별도로 운영합니다.
2. CI 파이프라인의 마지막 단계에서 신규 이미지 태그 버전으로 Manifest 레포지토리의 `deployment.yaml`을 업데이트합니다.
3. **Pull-based 배포:** 클러스터 내부의 **ArgoCD**가 Manifest 변경을 감지하고, 클러스터의 현재 상태를 Git의 선언적 상태(Desired State)와 100% 동일하게 동기화(Sync)합니다.

---

## 2. 배포 전략 및 롤백 (Deployment Policy)

### 🔹 무중단 배포 (Rolling Update)
* K8s Deployment 전략을 `RollingUpdate`로 설정했습니다. (`maxSurge: 25%`, `maxUnavailable: 0%`)
* 신규 버전의 Pod이 완전히 준비(`Readiness Probe` 통과)될 때까지 기존 Pod을 종료하지 않으므로, 사용자는 배포 과정을 전혀 인지하지 못합니다.

### 🔹 즉각적인 롤백 (Instant Rollback)
* 신규 버전 배포 후 Prometheus 모니터링에서 에러율 상승 감지 시, ArgoCD 대시보드에서 이전 커밋 시점으로 **원클릭 롤백(Sync to previous commit)**이 가능합니다. 
* 이를 통해 Git이 인프라의 완벽한 버전 관리 도구로써 기능하게 됩니다.