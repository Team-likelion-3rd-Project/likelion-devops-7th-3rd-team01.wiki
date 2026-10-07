# API 명세서 — AI 뉴스 브리핑 서비스

| 항목 | 내용 |
|------|------|
| 서비스 | AI 뉴스 브리핑 서비스 (백엔드 파트) |
| 인증 | JWT (Bearer Token) / 홈 및 분야 요약 조회는 인증 불필요 |
| Base URL (로컬) | `http://localhost:8080` |
| 데이터 형식 | JSON (`Content-Type: application/json`) |

---

## 공통 규칙

- 모든 실패 응답은 아래 형태를 따른다.

```json
{
  "error": "사용자에게 보여줄 메시지",
  "code": "ERROR_CODE"
}
```

- 날짜/시간 형식은 ISO 8601 표준 (`YYYY-MM-DDTHH:mm:ss`)을 기본으로 한다.
- 인증이 필요한 API는 요청 헤더에 `Authorization: Bearer {accessToken}`을 포함한다.

---

## 1. Health Check

### `GET /health/live`

애플리케이션 생존 여부(Liveness Probe) 확인

**응답 (200 OK)**

```json
{
  "status": "UP"
}
```

### `GET /health/ready`

DB 및 Redis 연결 등 애플리케이션 준비 상태(Readiness Probe) 확인

**응답 (200 OK)**

```json
{
  "status": "UP"
}
```

**응답 (503 Service Unavailable)**

```json
{
  "status": "DOWN"
}
```

---

## 2. 인증 (Auth) API

### 2.1 `POST /api/auth/signup` — 회원가입 (인증 불필요)

신규 사용자를 등록한다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `email` | body | String | Y | 사용자 이메일 (로그인 ID) |
| `password` | body | String | Y | 비밀번호 |
| `nickname` | body | String | Y | 사용자 닉네임 |

**응답 (200 OK)**

```json
{
  "message": "회원가입이 완료되었습니다.",
  "userId": 1
}
```

**응답 (400) — 중복된 이메일**

```json
{
  "error": "이미 존재하는 이메일입니다.",
  "code": "DUPLICATE_EMAIL"
}
```

### 2.2 `POST /api/auth/login` — 로그인 (인증 불필요)

이메일과 비밀번호로 인증 후 JWT 토큰을 발급한다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `email` | body | String | Y | 사용자 이메일 |
| `password` | body | String | Y | 비밀번호 |

**응답 (200 OK)**

```json
{
  "accessToken": "eyJhbGciOiJIUzI1Ni..."
}
```

**응답 (401) — 인증 실패**

```json
{
  "error": "이메일 또는 비밀번호가 일치하지 않습니다.",
  "code": "INVALID_CREDENTIALS"
}
```

---

## 3. 뉴스 요약 (News) API

### 3.1 `GET /api/news/summary` — 분야별 최신 요약 조회 (인증 불필요)

Redis 캐시에 저장된 30분 주기 최신 요약 데이터를 즉시 반환한다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `category` | query | String | N | 카테고리명 (정치, 경제, 사회, 생활/문화, IT/과학, 스포츠) / 미전달 시 전체 홈 데이터 |

**응답 (200 OK)**

```json
{
  "standardTime": "2026-10-07 11:30 기준",
  "category": "IT/과학",
  "issues": [
    {
      "issueTitle": "클라우드 서비스 수요 급증",
      "summary": "클라우드 시장이 확대되면서...",
      "sources": [
        {
          "press": "한국경제",
          "date": "10시간 전",
          "url": "https://n.news.naver.com/..."
        }
      ]
    }
  ]
}
```

---

## 4. 자유 질문 (Question & AI) API

### 4.1 `POST /api/questions` — 자유 질문 접수 (인증 필요)

사용자 질문을 받아 Redis 큐에 등록하고 비동기 처리를 시작한다. (하루 10회 제한 검증)

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `query` | body | String | Y | 사용자의 자유 질문 내용 |

**응답 (202 Accepted)**

```json
{
  "questionId": 123,
  "status": "PENDING",
  "message": "질문이 접수되었습니다."
}
```

**응답 (429) — 횟수 초과**

```json
{
  "error": "하루 질문 횟수(10회)를 초과했습니다.",
  "code": "RATE_LIMIT_EXCEEDED"
}
```

### 4.2 `GET /api/questions/{id}` — 질문 처리 상태 및 결과 조회 (인증 필요)

비동기 처리 중인 질문의 상태 또는 완료된 AI 요약 결과를 조회한다. (폴링용)

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `id` | path | Long | Y | 질문 ID |

**응답 (200 OK)**

```json
{
  "questionId": 123,
  "status": "COMPLETED",
  "queryText": "클라우드 기업 전망 알려줘",
  "answer": "최근 클라우드 시장은 AI 인프라 수요로 인해...",
  "sources": [
    {
      "press": "전자신문",
      "date": "2026-10-07",
      "url": "https://..."
    }
  ]
}
```

---

## 5. 마이페이지 (MyPage) API

### 5.1 `GET /api/mypage/questions` — 내 질문 기록 목록 조회 (인증 필요)

로그인한 사용자의 질문 이력 목록을 조회한다.

**응답 (200 OK)**

```json
{
  "questions": [
    {
      "questionId": 123,
      "queryText": "클라우드 기업 전망 알려줘",
      "status": "COMPLETED",
      "createdAt": "2026-10-07T11:00:00"
    }
  ]
}
```

### 5.2 `DELETE /api/mypage/questions/{id}` — 질문 기록 삭제 (인증 필요)

특정 질문 기록을 삭제한다. (연관된 저장한 질문 데이터도 함께 삭제)

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `id` | path | Long | Y | 삭제할 질문 ID |

**응답 (200 OK)**

```json
{
  "message": "질문 기록이 삭제되었습니다."
}
```

### 5.3 `POST /api/mypage/saved-questions` — 질문 즐겨찾기 등록 (인증 필요)

특정 질문을 저장한 질문 목록에 추가한다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `questionId` | body | Long | Y | 즐겨찾기할 질문 ID |

**응답 (200 OK)**

```json
{
  "message": "질문이 저장되었습니다."
}
```

### 5.4 `GET /api/mypage/saved-questions` — 저장한 질문 목록 조회 (인증 필요)

사용자가 즐겨찾기한 질문 목록을 조회한다.

**응답 (200 OK)**

```json
{
  "savedQuestions": [
    {
      "savedQuestionId": 1,
      "questionId": 123,
      "queryText": "클라우드 기업 전망 알려줘",
      "answer": "..."
    }
  ]
}
```

### 5.5 `POST /api/mypage/saved-articles` — 기사 후보 저장 (인증 필요)

관심 있는 기사 원문을 마이페이지 저장 기사 탭에 북마크한다.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `title` | body | String | Y | 기사 제목 |
| `url` | body | String | Y | 원문 링크 |
| `press` | body | String | N | 언론사명 |
| `publishedDate` | body | String | N | 보도 일자 |

**응답 (200 OK)**

```json
{
  "message": "기사가 저장되었습니다."
}
```

### 5.6 `GET /api/mypage/saved-articles` — 저장한 기사 목록 조회 (인증 필요)

사용자가 스크랩한 기사 목록을 조회한다.

**응답 (200 OK)**

```json
{
  "savedArticles": [
    {
      "articleId": 1,
      "title": "클라우드 시장 전망...",
      "url": "https://...",
      "press": "한국경제",
      "publishedDate": "10시간 전"
    }
  ]
}
```

---

## 6. 상태 코드 전체 요약

| 상태 코드 | code | 상황 |
|---|---|---|
| 400 | `DUPLICATE_EMAIL` | 이미 가입된 이메일로 회원가입 시도 시 |
| 401 | `INVALID_CREDENTIALS` | 로그인 시 이메일 또는 비밀번호 불일치 시 |
| 401 | `UNAUTHORIZED` | 유효하지 않거나 만료된 JWT 토큰으로 요청 시 |
| 429 | `RATE_LIMIT_EXCEEDED` | 하루 자유 질문 횟수(10회) 초과 시 |
| 500 | `INTERNAL_SERVER_ERROR` | 서버 내부 오류 또는 AI/뉴스 API 호출 실패 시 |

---

## 7. 후속 논의 항목

- 네이버 뉴스 검색 API의 일일 호출량 제한(Rate Limit) 초과 시 백엔드 캐시 또는 Fallback 처리 방안
- 자유 질문 비동기 처리 시 프론트엔드 폴링 주기 및 타임아웃 기준 확정
- 실제 AI 연동 시 토큰 사용량 비용 절감을 위한 프롬프트 최적화 방안