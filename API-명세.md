# 📡 API 명세

[🏠 Wiki Home으로 돌아가기](Home)

> Base URL: `https://api.수능플랫폼.com`  
> 인증 방식: JWT Bearer Token  
> Content-Type: `application/json`

---

## 목차

- [인증 (Auth)](#인증-auth)
- [OCR & 분석](#ocr--분석)
- [대학 추천](#대학-추천)
- [결제 (Payment)](#결제-payment)
- [랭킹](#랭킹)
- [원서 접수](#원서-접수)
- [공통 응답 형식](#공통-응답-형식)

---

## 인증 (Auth)

### POST `/api/auth/register` — 회원가입

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "name": "홍길동"
}
```

**Response `201`**
```json
{
  "success": true,
  "message": "회원가입이 완료되었습니다."
}
```

---

### POST `/api/auth/login` — 로그인

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response `200`**
```json
{
  "accessToken": "eyJhbGci...",
  "refreshToken": "eyJhbGci...",
  "expiresIn": 3600
}
```

---

### POST `/api/auth/refresh` — 토큰 갱신

**Request Body**
```json
{
  "refreshToken": "eyJhbGci..."
}
```

**Response `200`**
```json
{
  "accessToken": "eyJhbGci...",
  "expiresIn": 3600
}
```

---

## OCR & 분석

### POST `/api/ocr/upload` — 성적표 업로드 & OCR 요청

> 성적표 이미지를 업로드하면 Kafka 큐를 통해 비동기 OCR 처리가 시작됩니다.

**Request** `multipart/form-data`
```
file: [이미지 파일 JPG/PNG/PDF]
```

**Response `202`** (처리 시작)
```json
{
  "jobId": "job_abc123",
  "status": "PENDING",
  "message": "OCR 처리가 시작되었습니다. 상태를 조회하세요."
}
```

---

### GET `/api/ocr/status/:jobId` — OCR 처리 상태 조회

**Response `200`**
```json
{
  "jobId": "job_abc123",
  "status": "DONE",
  "resultId": "result_xyz789"
}
```

| `status` 값 | 의미 |
|-------------|------|
| `PENDING` | 대기 중 |
| `PROCESSING` | 처리 중 |
| `DONE` | 완료 |
| `FAILED` | 실패 |

---

### GET `/api/result/:id` — 분석 결과 조회 (무료)

**Response `200`**
```json
{
  "resultId": "result_xyz789",
  "grades": [
    { "subject": "국어", "grade": 2, "standardScore": 128, "percentile": 89 },
    { "subject": "수학", "grade": 1, "standardScore": 140, "percentile": 96 },
    { "subject": "영어", "grade": 1, "percentile": null },
    { "subject": "한국사", "grade": 2, "percentile": null }
  ],
  "isPremiumUnlocked": false,
  "previewUniversities": [
    { "name": "██████대학교", "blurred": true },
    { "name": "██████대학교", "blurred": true }
  ]
}
```

---

### GET `/api/result/:id/premium` — 프리미엄 분석 결과 (결제 필요)

> `Authorization: Bearer {accessToken}` + 결제 완료 필수

**Response `200`**
```json
{
  "resultId": "result_xyz789",
  "referenceYear": 2025,
  "recommendations": [
    {
      "rank": 1,
      "university": "서울대학교",
      "department": "컴퓨터공학부",
      "passProb": 72.4,
      "minGrade": 1,
      "predictedApplicants": 320
    },
    {
      "rank": 2,
      "university": "연세대학교",
      "department": "소프트웨어학부",
      "passProb": 85.1,
      "minGrade": 1,
      "predictedApplicants": 280
    },
    {
      "rank": 3,
      "university": "고려대학교",
      "department": "컴퓨터학과",
      "passProb": 91.3,
      "minGrade": 1,
      "predictedApplicants": 245
    }
  ]
}
```

---

## 대학 추천

### GET `/api/recommend` — 등급별 대학 추천

> `year` 파라미터 미입력 시 `현재연도 - 1` 자동 적용

**Query Parameters**
| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `grade` | int | ✅ | 수능 등급 (1~9) |
| `year` | int | ❌ | 기준 연도 (기본: 전년도) |
| `region` | string | ❌ | 지역 필터 (서울, 경기 등) |

**Response `200`**
```json
{
  "referenceYear": 2025,
  "grade": 1,
  "universities": [
    {
      "university": "서울대학교",
      "departments": [
        { "name": "컴퓨터공학부", "minGrade": 1, "passProb": 72.4 },
        { "name": "전기정보공학부", "minGrade": 1, "passProb": 68.1 }
      ]
    }
  ]
}
```

---

### GET `/api/recommend/:id/departments` — 학과별 세부 추천

**Response `200`**
```json
{
  "universityId": "univ_001",
  "universityName": "서울대학교",
  "departments": [
    {
      "departmentId": "dept_001",
      "name": "컴퓨터공학부",
      "minGrade2025": 1,
      "minGrade2024": 1,
      "passProb": 72.4,
      "predictedApplicants": 320,
      "competitionRate": 8.3
    }
  ]
}
```

---

### GET `/api/predict/applicants` — 대학별 지원자 수 예측

**Query Parameters**
| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `universityId` | string | ✅ | 대학 ID |
| `departmentId` | string | ❌ | 학과 ID |

**Response `200`**
```json
{
  "universityId": "univ_001",
  "predictedApplicants": 320,
  "lastYearApplicants": 298,
  "changeRate": "+7.4%"
}
```

---

## 결제 (Payment)

### POST `/api/payment/create` — 결제 세션 생성

**Request Body**
```json
{
  "resultId": "result_xyz789",
  "amount": 9900
}
```

**Response `200`**
```json
{
  "paymentKey": "pay_key_abc",
  "orderId": "order_001",
  "amount": 9900,
  "checkoutUrl": "https://payment.toss.im/..."
}
```

---

### POST `/api/payment/confirm` — 결제 승인

**Request Body**
```json
{
  "paymentKey": "pay_key_abc",
  "orderId": "order_001",
  "amount": 9900
}
```

**Response `200`**
```json
{
  "success": true,
  "resultId": "result_xyz789",
  "message": "결제가 완료되었습니다. 프리미엄 분석을 이용하세요."
}
```

---

### GET `/api/payment/history` — 결제 내역 조회

> `Authorization: Bearer {accessToken}` 필수

**Response `200`**
```json
{
  "payments": [
    {
      "orderId": "order_001",
      "amount": 9900,
      "status": "DONE",
      "paidAt": "2025-11-20T14:32:00Z",
      "resultId": "result_xyz789"
    }
  ]
}
```

---

## 랭킹

### GET `/api/ranking/universities` — 인기 대학 랭킹

**Query Parameters**
| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `limit` | int | ❌ | 반환 개수 (기본 10) |

**Response `200`**
```json
{
  "updatedAt": "2025-11-20T15:00:00Z",
  "ranking": [
    { "rank": 1, "university": "서울대학교", "applicants": 8420 },
    { "rank": 2, "university": "연세대학교", "applicants": 7310 },
    { "rank": 3, "university": "고려대학교", "applicants": 6980 }
  ]
}
```

---

### GET `/api/ranking/departments` — 인기 학과 랭킹

**Response `200`**
```json
{
  "ranking": [
    { "rank": 1, "department": "의예과", "university": "서울대학교", "applicants": 2150 },
    { "rank": 2, "department": "컴퓨터공학부", "university": "서울대학교", "applicants": 1870 }
  ]
}
```

---

## 원서 접수

### POST `/api/apply` — 원서 접수

> `Authorization: Bearer {accessToken}` + 결제 완료 필수

**Request Body**
```json
{
  "resultId": "result_xyz789",
  "universityId": "univ_001",
  "departmentId": "dept_001"
}
```

**Response `201`**
```json
{
  "applicationId": "app_001",
  "status": "SUBMITTED",
  "university": "서울대학교",
  "department": "컴퓨터공학부",
  "appliedAt": "2025-11-20T14:55:00Z"
}
```

---

### GET `/api/apply/:id` — 접수 현황 조회

**Response `200`**
```json
{
  "applicationId": "app_001",
  "status": "SUBMITTED",
  "university": "서울대학교",
  "department": "컴퓨터공학부",
  "appliedAt": "2025-11-20T14:55:00Z"
}
```

---

## 공통 응답 형식

### 에러 응답
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "인증이 필요합니다."
  }
}
```

### 주요 에러 코드

| HTTP 상태 | 코드 | 설명 |
|-----------|------|------|
| 400 | `INVALID_REQUEST` | 잘못된 요청 파라미터 |
| 401 | `UNAUTHORIZED` | 인증 토큰 없음 또는 만료 |
| 402 | `PAYMENT_REQUIRED` | 결제 필요 |
| 403 | `FORBIDDEN` | 권한 없음 |
| 404 | `NOT_FOUND` | 리소스 없음 |
| 500 | `INTERNAL_ERROR` | 서버 오류 |

---

[🏠 Wiki Home으로 돌아가기](Home)
