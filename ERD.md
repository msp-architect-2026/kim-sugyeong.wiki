<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🗃 ERD</h1>
<p><a href="https://claude.ai/chat/Home">← Wiki Home</a></p>
<hr>
<h2>테이블 관계도</h2>
<pre><code>USERS
  │
  ├─── 1:N ──► OCR_RESULTS
  │                │
  │                ├─── 1:N ──► GRADE_SCORES
  │                │
  │                └─── 1:N ──► RECOMMENDATIONS
  │                                   │
  │                          N:1 ──► UNIVERSITIES
  │                                   │
  │                          N:1 ──► DEPARTMENTS
  │
  ├─── 1:N ──► PAYMENTS
  │
  └─── 1:N ──► APPLICATIONS
                     │
            N:1 ──► UNIVERSITIES
                     │
            N:1 ──► DEPARTMENTS
</code></pre>
<hr>
<h2>테이블 상세 정의</h2>
<h3><code>USERS</code> — 사용자</h3>

컬럼 | 타입 | 제약 | 설명
-- | -- | -- | --
id | UUID | PK | 사용자 고유 ID
email | VARCHAR(255) | UNIQUE, NOT NULL | 이메일 (로그인 ID)
password_hash | VARCHAR(255) | NOT NULL | bcrypt 해시 비밀번호
name | VARCHAR(50) | NOT NULL | 이름
role | ENUM | NOT NULL | USER / ADMIN
created_at | TIMESTAMP | NOT NULL | 가입일시
updated_at | TIMESTAMP | NOT NULL | 수정일시


<hr>
<p><a href="https://claude.ai/chat/Home">← Wiki Home</a></p></body></html><!--EndFragment-->
</body>
</html># 🗃 ERD

[[← Wiki Home](https://claude.ai/chat/Home)](Home)

---

## 테이블 관계도

```
USERS
  │
  ├─── 1:N ──► OCR_RESULTS
  │                │
  │                ├─── 1:N ──► GRADE_SCORES
  │                │
  │                └─── 1:N ──► RECOMMENDATIONS
  │                                   │
  │                          N:1 ──► UNIVERSITIES
  │                                   │
  │                          N:1 ──► DEPARTMENTS
  │
  ├─── 1:N ──► PAYMENTS
  │
  └─── 1:N ──► APPLICATIONS
                     │
            N:1 ──► UNIVERSITIES
                     │
            N:1 ──► DEPARTMENTS
```

---

## 테이블 상세 정의

### `USERS` — 사용자

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | UUID | PK | 사용자 고유 ID |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | 이메일 (로그인 ID) |
| `password_hash` | VARCHAR(255) | NOT NULL | bcrypt 해시 비밀번호 |
| `name` | VARCHAR(50) | NOT NULL | 이름 |
| `role` | ENUM | NOT NULL | `USER` / `ADMIN` |
| `created_at` | TIMESTAMP | NOT NULL | 가입일시 |
| `updated_at` | TIMESTAMP | NOT NULL | 수정일시 |

---

### `OCR_RESULTS` — OCR 처리 결과

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | UUID | PK | 결과 고유 ID |
| `user_id` | UUID | FK → USERS | 업로드한 사용자 (NULL 허용: 비회원) |
| `image_url` | TEXT | NOT NULL | MinIO 저장 이미지 경로 |
| `status` | ENUM | NOT NULL | `PENDING` / `PROCESSING` / `DONE` / `FAILED` |
| `raw_text` | TEXT | | OCR 추출 원본 텍스트 |
| `is_premium_unlocked` | BOOLEAN | NOT NULL DEFAULT false | 결제 완료 여부 |
| `created_at` | TIMESTAMP | NOT NULL | 업로드 일시 |

---

### `GRADE_SCORES` — 과목별 등급 (OCR 추출 결과)

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | UUID | PK | |
| `ocr_result_id` | UUID | FK → OCR_RESULTS | |
| `subject` | VARCHAR(50) | NOT NULL | 과목명 (국어, 수학, 영어 등) |
| `grade` | SMALLINT | NOT NULL | 등급 (1~9) |
| `standard_score` | SMALLINT | | 표준점수 (영어·한국사 제외) |
| `percentile` | DECIMAL(5,2) | | 백분위 |
| `raw_score` | SMALLINT | | 원점수 |

---

### `UNIVERSITIES` — 대학교 기준 데이터

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | UUID | PK | |
| `name` | VARCHAR(100) | UNIQUE, NOT NULL | 대학교명 |
| `region` | VARCHAR(50) | NOT NULL | 지역 (서울, 경기 등) |
| `type` | ENUM | NOT NULL | `국립` / `사립` |
| `website` | VARCHAR(255) | | 대학 홈페이지 URL |

---

### `DEPARTMENTS` — 학과 기준 데이터 (연도별 입시 정보)

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | UUID | PK | |
| `university_id` | UUID | FK → UNIVERSITIES | |
| `name` | VARCHAR(100) | NOT NULL | 학과명 |
| `year` | SMALLINT | NOT NULL | 입시 기준 연도 |
| `min_grade` | SMALLINT | NOT NULL | 해당 연도 최저 합격 등급 |
| `capacity` | SMALLINT | | 모집 정원 |
| `applicants` | INT | | 해당 연도 지원자 수 |
| `competition_rate` | DECIMAL(5,2) | | 경쟁률 |

> 📌 연도별로 행을 추가해 관리합니다. 매년 새 입시 데이터를 INSERT하면 자동으로 전년도 기준 추천에 반영됩니다.

---

### `RECOMMENDATIONS` — AI 추천 결과

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | UUID | PK | |
| `ocr_result_id` | UUID | FK → OCR_RESULTS | |
| `university_id` | UUID | FK → UNIVERSITIES | |
| `department_id` | UUID | FK → DEPARTMENTS | |
| `rank` | SMALLINT | NOT NULL | 추천 순위 (1~3) |
| `pass_probability` | DECIMAL(5,2) | NOT NULL | 합격 확률 (%) |
| `reference_year` | SMALLINT | NOT NULL | 기준 연도 (전년도 자동 적용) |
| `predicted_applicants` | INT | | 경쟁자 지원자 수 예측 |
| `created_at` | TIMESTAMP | NOT NULL | |

---

### `PAYMENTS` — 결제 내역

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | UUID | PK | |
| `user_id` | UUID | FK → USERS | |
| `ocr_result_id` | UUID | FK → OCR_RESULTS | 결제 대상 분석 결과 |
| `payment_key` | VARCHAR(255) | UNIQUE | 토스페이먼츠 결제 키 |
| `order_id` | VARCHAR(255) | UNIQUE, NOT NULL | 주문 ID |
| `amount` | INT | NOT NULL | 결제 금액 (원) |
| `status` | ENUM | NOT NULL | `PENDING` / `DONE` / `CANCELED` / `FAILED` |
| `paid_at` | TIMESTAMP | | 결제 완료 일시 |
| `created_at` | TIMESTAMP | NOT NULL | |

---

### `APPLICATIONS` — 원서 접수 내역

| 컬럼 | 타입 | 제약 | 설명 |
|------|------|------|------|
| `id` | UUID | PK | |
| `user_id` | UUID | FK → USERS | |
| `ocr_result_id` | UUID | FK → OCR_RESULTS | |
| `university_id` | UUID | FK → UNIVERSITIES | |
| `department_id` | UUID | FK → DEPARTMENTS | |
| `status` | ENUM | NOT NULL | `SUBMITTED` / `CANCELED` |
| `applied_at` | TIMESTAMP | NOT NULL | 접수 일시 |

---

## 인덱스 전략

| 테이블 | 인덱스 컬럼 | 목적 |
|--------|------------|------|
| `OCR_RESULTS` | `user_id`, `status` | 사용자별 처리 상태 조회 |
| `GRADE_SCORES` | `ocr_result_id` | 결과별 등급 조회 |
| `DEPARTMENTS` | `university_id`, `year` | 연도별 학과 데이터 조회 |
| `RECOMMENDATIONS` | `ocr_result_id`, `rank` | 추천 결과 순위 조회 |
| `PAYMENTS` | `user_id`, `status` | 사용자 결제 내역 조회 |
| `APPLICATIONS` | `user_id`, `university_id` | 지원 현황 및 랭킹 집계 |

---

[[← Wiki Home](https://claude.ai/chat/Home)](Home)