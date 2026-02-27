# 🛡️ 보안 정책 및 장애 대응 시나리오 (Security & DR)

> 본 문서는 PassGuard 시스템이 외부 위협으로부터 데이터를 안전하게 보호하는 **보안 정책**과, 예기치 못한 물리적/소프트웨어적 결함 발생 시 시스템이 스스로 복구되는 **장애 대응(Disaster Recovery)** 메커니즘을 명세합니다.

---

## 1. 🔒 인프라 및 애플리케이션 보안 정책 (Security Policy)

온프레미스 환경에서는 클라우드가 제공하는 보안 그룹(Security Group)이나 매니지드 보안 서비스를 사용할 수 없으므로, K8s 네이티브 리소스를 활용해 자체적인 보안망을 구축했습니다.

### 🔹 Ingress-Nginx 기반 SSL/TLS 종단점(Termination) 처리
* **구현 방식:** 외부의 모든 트래픽은 MetalLB를 거쳐 Ingress-Nginx Controller로 인입됩니다. 이때 클러스터 내부의 개별 Pod에서 인증서를 관리하지 않고, **Ingress 레벨에서 SSL/TLS 복호화(Termination)**를 일괄 수행하도록 구성했습니다.
* **엔지니어링 이점:**
  1. 인증서 갱신 및 관리를 중앙화하여 유지보수성을 극대화했습니다.
  2. 애플리케이션(NestJS, FastAPI) Pod들이 암복호화 연산에 CPU를 낭비하지 않고 비즈니스 로직에만 자원을 집중할 수 있게 되었습니다.

### 🔹 K8s Secret을 활용한 민감 정보 분리
* **구현 방식:** PostgreSQL, Redis 접속 비밀번호 및 API Key와 같은 민감 정보는 애플리케이션 소스 코드나 `ConfigMap`에 절대 하드코딩하지 않습니다.
* **보안 강화:** K8s의 `Secret` 리소스를 사용하여 Base64로 인코딩된 상태로 etcd에 저장하며, Pod이 생성될 때 환경 변수(Environment Variables)로 안전하게 주입되도록 파이프라인을 설계했습니다. 이를 통해 Git 레포지토리가 퍼블릭으로 공개되어도 민감 정보가 유출되지 않습니다.

---

## 2. 🚨 장애 대응 및 자가 복구 (Disaster Recovery)

"장애는 반드시 발생한다"는 전제하에, 단일 장애점(SPOF)을 제거하고 시스템의 자가 복구(Self-Healing) 능력을 검증했습니다.

### 🔹 Longhorn 스토리지 노드 장애 시 Replica 자동 복구
* **장애 시나리오:** 3대의 워커 노드 중, DB Volume을 담당하고 있는 노드 1대가 물리적으로 전원이 꺼지거나 네트워크가 단절되는 상황.
* **복구 메커니즘 (Longhorn):**
  1. 노드 다운 발생 시, Longhorn Manager가 Volume의 상태를 `Degraded`(저하됨)로 즉시 감지합니다.
  2. 다운된 노드에 있던 데이터 복제본(Replica)을 포기하고, 즉시 **남아있는 정상 노드의 여유 디스크 공간에 새로운 Replica를 재빌드(Rebuild)**합니다.
* **결과:** (추후 작성 예정) <!-- K8s는 DB Pod을 즉시 다른 정상 노드로 스케줄링하며, Longhorn이 데이터 정합성을 보장하므로 **서비스 중단 시간(RTO)과 데이터 유실(RPO)을 0에 가깝게 방어**했습니다. -->

### 🔹 OCR 워커 메모리 누수 방어 (OOM Killed 및 LimitRange)
* **장애 시나리오:** 사용자가 비정상적으로 용량이 큰 고해상도 이미지를 업로드할 경우, PaddleOCR 엔진(Python)의 메모리 사용량이 급증하여 워커 노드 전체의 자원을 고갈시키고 클러스터 붕괴를 유발할 수 있습니다.
* **복구 메커니즘 (Resource Quota & LimitRange):**
  1. OCR 워커 Pod의 매니페스트에 명시적인 `resources.limits.memory` (예: 1Gi)를 강제 할당했습니다.
  2. 특정 연산이 이 임계치를 초과하려고 하면, K8s의 OOM(Out Of Memory) Killer가 노드 보호를 위해 **해당 Pod만 선제적으로 강제 종료(OOMKilled)**시킵니다.
  3. 즉시 ReplicaSet 컨트롤러가 새로운 정상 Pod을 띄워 서비스 가용성을 복구합니다.
* **결과:** (추후 작성 예정) <!-- 하나의 비정상적인 요청이 시스템 전체를 마비시키는 'Noisy Neighbor' 문제를 원천 차단했습니다. -->