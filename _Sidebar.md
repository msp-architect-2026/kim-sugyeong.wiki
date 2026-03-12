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
| 🏗 **Infra Architecture** | On-Premise K8s 3노드 구성도 · 노드 IP · Harbor 연동 · NFS 스토리지 | [Infra Architecture](Infra-Architecture) |
| 🧩 **Application Architecture** | 서비스 분리 구조 · 계층 설계 · 데이터 흐름 · 이미지 Pull 워크플로우 | [Application Architecture](Application-Architecture) |
| 🚀 **CI/CD 파이프라인** | GitLab CI · Harbor · ArgoCD GitOps · 롤백 전략 | [CI/CD 파이프라인](CI-CD-파이프라인) |
| 📊 **모니터링 & 테스트** | Prometheus · Grafana · AlertManager · K6 부하 테스트 | [모니터링 & 테스트](모니터링-&-테스트) |

---

## 🗓 진행 현황

| 단계 | 내용 | 상태 |
|------|------|------|
| 1 | 개인 repo main branch README 작성 | ⬜ |
| 2 | Wiki 문서 전체 등록 | ✅ |
| 3 | Project 칸반보드 마일스톤 + 이슈 등록 | ⬜ |

---

## 🏗 인프라 구축 현황

> **인프라 구성 요약:**
> K8s 클러스터 **3노드** (Master 172.16.10.11 · Worker1 172.16.10.12 · Worker2 172.16.10.13)
> + **외부 DevOps 서버** (172.16.10.10 · GitLab CE · Runner · NFS · K8s 클러스터 비포함)

| 이슈 | 내용 | 상태 |
|------|------|------|
| #1 | K8s 클러스터 네트워크 기반 세팅 (**3노드** · Calico CNI · .내부도메인.com DNS) | ✅ Done |
| #2 | Nginx Ingress Controller + Cert-Manager (NodePort 30080/30443) | ✅ Done |
| #3 | GitLab CE 16.10.0 (DevOps 서버 172.16.10.10 · Docker Compose · 메모리 5GB 최적화) | ✅ Done |
| #4 | Harbor v2.10.2 온프레미스 레지스트리 (Worker2 · robot$snscore+test-robot · Trivy 활성화) | ✅ Done |
| #5~ | GitLab Runner K8s Executor · ArgoCD · PostgreSQL · Redis · MinIO · Kafka … | 🔲 진행 예정 |

---

## 🔗 외부 링크

| 항목 | 링크 |
|------|------|
| GitLab 저장소 | [http://gitlab.내부도메인.com:8929/snscore](http://gitlab.내부도메인.com:8929/snscore) |
| Harbor 레지스트리 | [http://harbor.내부도메인.com:8080](http://harbor.내부도메인.com:8080) |
| Project 칸반보드 | [링크 삽입] |
| 피그마 와이어프레임 | [링크 삽입] |
| API 테스트 (Swagger) | [링크 삽입] |

---

> 📌 문서 수정 시 해당 Wiki 페이지에 직접 편집하고,
> 변경 이유를 편집 요약란에 간단히 기재해 주세요.
