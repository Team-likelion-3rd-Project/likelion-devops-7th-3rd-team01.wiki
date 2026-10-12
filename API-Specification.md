# API 명세서 — AI 뉴스 브리핑 서비스

| 항목 | 내용 |
|------|------|
| 서비스 | AI 뉴스 브리핑 서비스 (백엔드 파트) |
| 인증 | JWT를 **httpOnly 쿠키**(`ACCESS_TOKEN`)로 전달 / 홈·분야 요약 조회는 인증 불필요 |
| Base URL (로컬) | `http://localhost:8080` |
| 데이터 형식 | JSON (`Content-Type: application/json`) |

---

## 공통 규칙

### 인증 (쿠키)

- 로그인·회원가입 성공 시 서버가 쿠키를 내려준다. FE는 토큰을 직접 다루지 않는다.
  ```
  Set-Cookie: ACCESS_TOKEN=<JWT>; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=86400
  ```
- FE는 모든 API 요청에 쿠키가 실리도록 `fetch(url, { credentials: 'include' })`로 호출한다.
- **FE와 API는 같은 사이트(같은 상위 도메인)에서 서비스한다.** 다른 사이트면 브라우저가 쿠키를 막을 수 있다.
  - 온프레미스: Nginx가 `/api/*` → 백엔드로 프록시 (같은 출처, CORS 불필요)
  - AWS: 화면 `app.{도메인}` (CloudFront), API `api.{도메인}` (ALB). Route 53 도메인 사용
  - AWS와 로컬 개발(FE dev 서버 → `localhost:8080`)에서는 CORS로 화면 주소만 허용하고 `Access-Control-Allow-Credentials: true`를 준다.
- 로컬(http)에서는 `Secure` 속성을 끈다 (환경 변수 `COOKIE_SECURE=false`).
- CSRF: `SameSite=Lax` + JSON 요청만 허용으로 막는다.
- 토큰 만료(24시간) 후에는 `401 UNAUTHORIZED` → FE는 로그인 팝업을 띄운다.

### 응답 형식

- 실패 응답은 모두 아래 형태를 따른다.
  ```json
  {
    "error": "사용자에게 보여줄 메시지",
    "code": "ERROR_CODE"
  }
  ```
- 날짜·시간은 ISO 8601 + 오프셋 (`2026-10-07T11:30:00+09:00`). "10시간 전" 같은 상대 표기는 FE가 만든다.
- 분야(category)는 아래 코드로 주고받는다. 한글 이름은 응답의 `categoryName`에만 넣는다.

| code | 이름 |
|------|------|
| `POLITICS` | 정치 |
| `ECONOMY` | 경제 |
| `SOCIETY` | 사회 |
| `LIFE_CULTURE` | 생활/문화 |
| `IT_SCIENCE` | IT/과학 |
| `SPORTS` | 스포츠 |

---

## 1. Health Check (Spring Boot Actuator)

| 메서드 | 경로 | 용도 |
|---|---|---|
| GET | `/actuator/health/liveness` | Liveness Probe. 앱 프로세스 생존 여부 |
| GET | `/actuator/health/readiness` | Readiness Probe. DB 연결 포함 준비 상태 |
| GET | `/actuator/info` | 배포된 커밋 SHA·빌드 시각 |
| GET | `/actuator/prometheus` | Prometheus 메트릭 (M4) |

**응답 (200 OK)** / 준비 안 됨이면 **503** + `"status": "DOWN"`

```json
{ "status": "UP" }
```

> Redis는 readiness에 넣지 않는다. Redis가 죽어도 DB로 서비스가 계속되어야 하므로(M6 장애 시나리오), Redis 장애로 Pod가 트래픽에서 빠지면 안 된다.

---

## 2. 인증 (Auth) API

### 2.1 `POST /api/auth/signup` — 회원가입 (인증 불필요)

가입 즉시 로그인 상태가 된다 (쿠키 발급). 로그인 팝업에서 가입 후 하려던 동작을 바로 이어가기 위함.

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `email` | body | String | Y | 이메일 형식, 최대 255자 |
| `password` | body | String | Y | 8~64자 |
| `nickname` | body | String | Y | 1~20자 |

**응답 (201 Created)** + `Set-Cookie: ACCESS_TOKEN=...`

```json
{
  "userId": 1,
  "email": "user@example.com",
  "nickname": "용민"
}
```

| 상태 | code | 상황 |
|---|---|---|
| 400 | `VALIDATION_ERROR` | 형식·길이 오류 |
| 409 | `DUPLICATE_EMAIL` | 이미 가입된 이메일 |

### 2.2 `POST /api/auth/login` — 로그인 (인증 불필요)

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `email` | body | String | Y | 이메일 |
| `password` | body | String | Y | 비밀번호 |

**응답 (200 OK)** + `Set-Cookie: ACCESS_TOKEN=...`

```json
{
  "userId": 1,
  "email": "user@example.com",
  "nickname": "용민"
}
```

| 상태 | code | 상황 |
|---|---|---|
| 401 | `INVALID_CREDENTIALS` | 이메일 또는 비밀번호 불일치 |

### 2.3 `POST /api/auth/logout` — 로그아웃 (인증 불필요)

쿠키를 삭제한다. 로그인 상태가 아니어도 항상 성공한다.

**응답 (204 No Content)** + `Set-Cookie: ACCESS_TOKEN=; Max-Age=0; Path=/`

### 2.4 `GET /api/auth/me` — 현재 로그인 사용자 (인증 필요)

httpOnly 쿠키는 JS에서 읽을 수 없으므로, FE는 앱 시작 시 이 API로 로그인 여부를 판단해 헤더 버튼(로그인/로그아웃)을 그린다.

**응답 (200 OK)**

```json
{
  "userId": 1,
  "email": "user@example.com",
  "nickname": "용민"
}
```

**응답 (401)** `UNAUTHORIZED` → 비로그인 상태로 처리

---

## 3. 뉴스 요약 (News) API

요약은 서버가 30분마다 미리 만들어 둔다. 조회 API는 저장된 결과만 돌려주므로 AI를 호출하지 않는다. 갱신에 실패하면 직전 요약을 그대로 돌려준다.

### 3.1 `GET /api/news/home` — 홈 (인증 불필요)

6개 분야 카드. 분야마다 이슈 제목 3개.

**응답 (200 OK)**

```json
{
  "generatedAt": "2026-10-07T11:30:00+09:00",
  "mock": false,
  "categories": [
    {
      "category": "IT_SCIENCE",
      "categoryName": "IT/과학",
      "issues": [
        { "issueId": 501, "title": "클라우드 서비스 수요 급증" },
        { "issueId": 502, "title": "..." },
        { "issueId": 503, "title": "..." }
      ]
    }
  ]
}
```

- `mock`: `true`이면 FE는 화면 위에 "샘플 데이터" 띠를 띄운다.
- 아직 한 번도 요약이 만들어지지 않은 분야는 `issues: []` (FE는 빈 결과 상태 표시).
- 갱신 실패 여부는 별도 필드 없이 `generatedAt`으로 판단한다. FE는 `generatedAt`이 1시간 넘게 지났으면 "뉴스 갱신이 지연되고 있어요" 안내를 띄운다. (3.2도 같음)

### 3.2 `GET /api/news/categories/{category}` — 분야 페이지 (인증 불필요)

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `category` | path | String | Y | 분야 코드 (`IT_SCIENCE` 등) |

**응답 (200 OK)**

```json
{
  "generatedAt": "2026-10-07T11:30:00+09:00",
  "mock": false,
  "category": "IT_SCIENCE",
  "categoryName": "IT/과학",
  "issues": [
    {
      "issueId": 501,
      "title": "클라우드 서비스 수요 급증",
      "summary": "클라우드 시장이 확대되면서...",
      "sources": [
        {
          "press": "한국경제",
          "title": "클라우드 시장 전망...",
          "url": "https://n.news.naver.com/...",
          "publishedAt": "2026-10-07T01:20:00+09:00"
        }
      ]
    }
  ]
}
```

- 분야당 이슈는 최대 5개 (`rank_no` 순). 홈은 그중 1~3번.
- 홈에서 제목을 눌러 들어온 경우 FE는 `issueId`가 일치하는 이슈를 펼친다 (예: `/category/IT_SCIENCE?open=501`).

| 상태 | code | 상황 |
|---|---|---|
| 404 | `NOT_FOUND` | 없는 분야 코드 |

---

## 4. 질문 (Question) API

### 처리 흐름

1. `POST`로 질문을 보내면 DB에 `PENDING`으로 즉시 기록하고, Redis 대기열에 질문 ID를 넣은 뒤 `202`를 반환한다.
2. 워커(별도 Deployment, 대기열 길이에 따라 KEDA로 확장)가 대기열에서 질문을 꺼내 `PENDING`→`PROCESSING`으로 바꾸고(이미 다른 워커가 바꿨으면 건너뜀), 관련 기사를 찾아 AI로 답을 만든다.
   - Redis 장애 전환으로 대기열 항목이 사라질 수 있으므로, 30초 넘게 `PENDING`인 질문은 서버가 대기열에 다시 넣는다. 질문의 실제 상태는 항상 DB가 기준이다.
3. 결과에 따라 `COMPLETED` / `REJECTED`(뉴스와 무관한 질문) / `FAILED`로 바뀐다.
4. FE는 `GET /api/questions/{id}`를 **2초 간격**으로 폴링한다. 처리 중 다른 화면으로 가도 마이페이지에서 이어서 볼 수 있다.
5. 60초 넘게 끝나지 않은 질문은 서버가 `FAILED`로 바꾼다.

| status | 의미 | FE 표시 |
|---|---|---|
| `PENDING` | 접수됨, 대기 중 | 처리 중 |
| `PROCESSING` | AI 처리 중 | 처리 중 |
| `COMPLETED` | 답 생성 완료 | 답 + 근거 기사 |
| `REJECTED` | 뉴스와 무관한 질문 | 거절 안내 (`answer`에 안내 문구) |
| `FAILED` | 처리 실패 (AI 오류·타임아웃) | 실패 안내 |

### 4.1 `POST /api/questions` — 질문 접수 (인증 필요)

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `query` | body | String | Y | 질문 내용, 1~500자 |

**응답 (202 Accepted)**

```json
{
  "questionId": 123,
  "status": "PENDING"
}
```

| 상태 | code | 상황 |
|---|---|---|
| 400 | `VALIDATION_ERROR` | 빈 질문, 500자 초과 |
| 429 | `RATE_LIMIT_EXCEEDED` | 하루 질문 10회 초과 (자정 KST 기준 초기화, 거절(`REJECTED`)된 질문은 포함, 실패(`FAILED`)한 질문은 제외) |

### 4.2 `GET /api/questions/{id}` — 질문 상태·결과 조회 (인증 필요)

**응답 (200 OK)**

```json
{
  "questionId": 123,
  "status": "COMPLETED",
  "query": "클라우드 기업 전망 알려줘",
  "answer": "최근 클라우드 시장은 AI 인프라 수요로 인해...",
  "sources": [
    {
      "press": "전자신문",
      "title": "AI 인프라 투자 확대...",
      "url": "https://...",
      "publishedAt": "2026-10-07T09:00:00+09:00"
    }
  ],
  "saved": false,
  "createdAt": "2026-10-07T11:00:00+09:00",
  "completedAt": "2026-10-07T11:00:08+09:00"
}
```

- `PENDING`·`PROCESSING`일 때 `answer`, `sources`, `completedAt`은 `null`.
- `saved`: 질문 저장(별) 여부.

| 상태 | code | 상황 |
|---|---|---|
| 404 | `NOT_FOUND` | 없는 질문 **또는 다른 사용자의 질문** (존재 여부를 숨기기 위해 403 대신 404) |

### 4.3 `DELETE /api/questions/{id}` — 질문 기록 삭제 (인증 필요)

질문을 삭제한다. 저장한 질문에서도 함께 사라진다.

**응답 (204 No Content)**

| 상태 | code | 상황 |
|---|---|---|
| 404 | `NOT_FOUND` | 없는 질문 또는 다른 사용자의 질문 |

### 4.4 `PUT /api/questions/{id}/saved` — 질문 저장(별) (인증 필요)

여러 번 호출해도 결과가 같다 (이미 저장된 질문이면 그대로 성공).

**응답 (204 No Content)**

### 4.5 `DELETE /api/questions/{id}/saved` — 질문 저장 해제 (인증 필요)

**응답 (204 No Content)**

4.4·4.5 공통 오류: `404 NOT_FOUND` (없는 질문 또는 다른 사용자의 질문)

---

## 5. 마이페이지 (MyPage) API

목록은 최신순. 페이지 크기는 고정(`size=20`), `page`는 0부터.

### 5.1 `GET /api/mypage/questions?page=0` — 질문 기록 (인증 필요)

**응답 (200 OK)**

```json
{
  "questions": [
    {
      "questionId": 123,
      "query": "클라우드 기업 전망 알려줘",
      "status": "COMPLETED",
      "saved": true,
      "createdAt": "2026-10-07T11:00:00+09:00"
    }
  ],
  "hasNext": false
}
```

### 5.2 `GET /api/mypage/saved-questions?page=0` — 저장한 질문 (인증 필요)

응답 형태는 5.1과 같고, `saved: true`인 질문만 저장한 순서(최신순)로 준다. 상세는 `GET /api/questions/{id}`로 본다.

### 5.3 `POST /api/mypage/saved-articles` — 기사 저장 (인증 필요, 후보 기능)

**요청**

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| `title` | body | String | Y | 기사 제목, 최대 255자 |
| `url` | body | String | Y | 원문 링크, `http(s)://`, 최대 512자 |
| `press` | body | String | N | 언론사명 |
| `publishedAt` | body | String | N | 보도 시각 (ISO 8601) |

**응답 (201 Created)**

```json
{ "savedArticleId": 1 }
```

| 상태 | code | 상황 |
|---|---|---|
| 400 | `VALIDATION_ERROR` | 형식·길이 오류 |
| 409 | `DUPLICATE_ARTICLE` | 이미 저장한 기사 (같은 url) |

### 5.4 `GET /api/mypage/saved-articles?page=0` — 저장한 기사 (인증 필요, 후보 기능)

**응답 (200 OK)**

```json
{
  "savedArticles": [
    {
      "savedArticleId": 1,
      "title": "클라우드 시장 전망...",
      "url": "https://...",
      "press": "한국경제",
      "publishedAt": "2026-10-07T01:20:00+09:00",
      "savedAt": "2026-10-07T12:00:00+09:00"
    }
  ],
  "hasNext": false
}
```

### 5.5 `DELETE /api/mypage/saved-articles/{id}` — 저장한 기사 삭제 (인증 필요, 후보 기능)

**응답 (204 No Content)** / 본인 것이 아니거나 없으면 `404 NOT_FOUND`

---

## 6. 에러 코드 전체

| 상태 | code | 상황 |
|---|---|---|
| 400 | `VALIDATION_ERROR` | 요청 값 형식·길이 오류 |
| 401 | `INVALID_CREDENTIALS` | 로그인 시 이메일 또는 비밀번호 불일치 |
| 401 | `UNAUTHORIZED` | 쿠키 없음, 토큰이 유효하지 않거나 만료 |
| 404 | `NOT_FOUND` | 없는 리소스 또는 다른 사용자의 리소스 |
| 409 | `DUPLICATE_EMAIL` | 이미 가입된 이메일 |
| 409 | `DUPLICATE_ARTICLE` | 이미 저장한 기사 |
| 429 | `RATE_LIMIT_EXCEEDED` | 하루 질문 10회 초과 |
| 500 | `INTERNAL_SERVER_ERROR` | 서버 내부 오류 |

> AI·뉴스 API 실패는 사용자 요청에 500으로 드러나지 않는다. 요약 갱신 실패 → 직전 요약 유지, 질문 처리 실패 → 질문 상태가 `FAILED`.

---

## 7. 결정 사항

- **6분야 뉴스 수집**: 언론사 분야별 RSS를 30분마다 수집. 정치·경제·사회·생활/문화·스포츠는 연합뉴스, IT/과학은 전자신문. 제목·요약문·링크·언론사·날짜만 저장하고 7일 보관.
- **부족한 기사 보완**: 질문과 관련된 기사가 DB에 없으면 네이버 뉴스 검색 API로 검색해 저장 후 답변. 그래도 없으면 "찾지 못했다"고 안내.
- **AI 서비스**: 팀 AWS 계정에서 Bedrock을 쓸 수 있으면 Bedrock, 안 되면 AI 회사 API 직접 호출. 요약과 질문 답변 모두 같은 서비스를 쓰고, 평소 개발·테스트는 mock.

## 8. 후속 논의 항목

- 팀 AWS 계정의 Bedrock 모델 사용 가능 여부·서울 리전 모델·토큰 비용 확인
- FE 연동 검증: 온프레미스는 Nginx `/api` 프록시, AWS는 `https://app.{도메인}`과 `https://api.{도메인}` 분리. 같은 상위 도메인·HTTPS, CORS credentials 및 쿠키 포함 요청 적용. CloudFront `/api/*` 프록시는 사용하지 않음. 실제 도메인·인증서 연결 후 로그인·폴링 2초·타임아웃 60초 검증.
