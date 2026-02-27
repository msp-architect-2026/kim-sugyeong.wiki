# 🚀 성능 검증 및 부하 테스트 리포트 (Performance & Load Testing)

인프라의 한계를 파악하고, 설계한 **HPA(Horizontal Pod Autoscaler)**가 의도대로 작동하는지 검증하기 위해 오픈소스 부하 테스트 툴인 `k6`를 활용했습니다.



## 1. 테스트 환경 및 시나리오 (Test Scenario)

* **테스트 목표:** 수능 성적 발표 당일, 특정 시간대에 사용자가 폭주하는 상황(Spike Traffic) 시뮬레이션.
* **타겟 API:** `POST /api/v1/ocr/extract` (CPU 리소스를 가장 많이 소모하는 OCR 분석 엔드포인트)
* **부하 조건 (Virtual Users):**
  * 0 → 1,000명으로 3분간 점진적 증가 (Ramping-up)
  * 1,000명 상태로 5분간 극한 부하 유지 (Peak Load)
  * 1,000 → 0명으로 2분간 서서히 쿨다운 (Ramping-down)

---

## 2. HPA 오토스케일링 검증 결과 (HPA Validation)
(작성 예정)

---

## 3. 📊 최종 성능 지표 (Key Metrics)

부하 테스트를 통해 얻어낸 최종 시스템 성능 데이터입니다.
(작성 예정)

## 💡 회고 및 트러블슈팅 (Lessons Learned)
(작성 예정)