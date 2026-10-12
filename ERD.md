# ERD (개념)
```mermaid
erDiagram
    users ||--o{ questions : "질문한다"
    users ||--o{ saved_articles : "기사를 저장한다"

    users {
        bigint user_id PK
        varchar email UK
        varchar password "BCrypt"
        varchar nickname
        datetime created_at
        datetime updated_at
    }
    questions {
        bigint question_id PK
        bigint user_id FK
        varchar query_text
        varchar status "PENDING PROCESSING COMPLETED REJECTED FAILED"
        text answer
        json sources "근거 기사"
        datetime saved_at "질문 저장(별), NULL이면 저장 안 함"
        datetime created_at
        datetime started_at
        datetime completed_at
    }
    saved_articles {
        bigint saved_article_id PK
        bigint user_id FK
        varchar title
        varchar url "UNIQUE(user_id, url)"
        varchar press
        datetime published_at
        datetime created_at
    }
    news_articles {
        bigint article_id PK
        varchar category
        varchar title
        text description
        varchar press
        varchar url UK
        datetime published_at
        datetime collected_at
    }
    news_issues {
        bigint issue_id PK
        varchar category
        datetime generated_at "요약 배치 시각"
        int rank_no
        varchar title
        text summary
        json sources "근거 기사"
        boolean mock
    }
```

- `news_articles`(수집한 원문, 질문 답변의 근거 검색 대상)와 `news_issues`(30분마다 만든 분야별 요약)는 사용자와 무관한 테이블이라 관계선이 없다.

- 시간 컬럼은 모두 `DATETIME`(UTC 저장, 응답 시 +09:00으로 변환).
- 문자셋 `utf8mb4`.

## 유저: `users`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `user_id` | `BIGINT` | PK, Auto Increment |
| `email` | `VARCHAR(255)` | NOT NULL, UNIQUE |
| `password` | `VARCHAR(255)` | NOT NULL, BCrypt 해시 |
| `nickname` | `VARCHAR(20)` | NOT NULL |
| `created_at` | `DATETIME` | NOT NULL, Default CURRENT_TIMESTAMP |
| `updated_at` | `DATETIME` | NOT NULL, Default CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

## 질문: `questions`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `question_id` | `BIGINT` | PK, Auto Increment |
| `user_id` | `BIGINT` | NOT NULL, FK (`users.user_id`) ON DELETE CASCADE |
| `query_text` | `VARCHAR(500)` | NOT NULL |
| `status` | `VARCHAR(20)` | NOT NULL (`PENDING`, `PROCESSING`, `COMPLETED`, `REJECTED`, `FAILED`) |
| `answer` | `TEXT` | NULL |
| `sources` | `JSON` | NULL, 근거 기사 `[{press, title, url, publishedAt}]` |
| `saved_at` | `DATETIME` | NULL, 질문 저장(별) 시각. NULL이면 저장 안 함 |
| `created_at` | `DATETIME` | NOT NULL, Default CURRENT_TIMESTAMP |
| `started_at` | `DATETIME` | NULL, 워커가 처리 시작한 시각 (60초 타임아웃 판정) |
| `completed_at` | `DATETIME` | NULL |

인덱스
- `(user_id, created_at)`: 질문 기록 목록, 하루 질문 횟수 집계
- `(user_id, saved_at)`: 저장한 질문 목록
- `(status, created_at)`: 워커가 처리할 질문 가져오기

> 기존 `saved_questions` 테이블은 `questions.saved_at`으로 대체했다. 질문 1개에 별은 하나뿐이라 별도 테이블이 필요 없고, 기록을 삭제하면 별도 같이 사라지는 규칙이 저절로 지켜진다.

## 저장한 기사: `saved_articles` (후보 기능)
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `saved_article_id` | `BIGINT` | PK, Auto Increment |
| `user_id` | `BIGINT` | NOT NULL, FK (`users.user_id`) ON DELETE CASCADE |
| `title` | `VARCHAR(255)` | NOT NULL |
| `url` | `VARCHAR(512)` | NOT NULL |
| `press` | `VARCHAR(100)` | NULL |
| `published_at` | `DATETIME` | NULL |
| `created_at` | `DATETIME` | NOT NULL, Default CURRENT_TIMESTAMP |

인덱스: `UNIQUE (user_id, url)` (중복 저장 방지)

## 수집 기사: `news_articles`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `article_id` | `BIGINT` | PK, Auto Increment |
| `category` | `VARCHAR(20)` | NOT NULL, 분야 코드 |
| `title` | `VARCHAR(255)` | NOT NULL |
| `description` | `TEXT` | NULL, 검색 API가 주는 기사 요약문 |
| `press` | `VARCHAR(100)` | NULL |
| `url` | `VARCHAR(512)` | NOT NULL, UNIQUE (같은 기사 중복 수집 방지) |
| `published_at` | `DATETIME` | NULL |
| `collected_at` | `DATETIME` | NOT NULL, Default CURRENT_TIMESTAMP |

인덱스
- `(category, collected_at)`
- `FULLTEXT (title, description) WITH PARSER ngram`: 질문과 관련된 기사 검색 (한국어 대응)

## 분야 요약: `news_issues`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `issue_id` | `BIGINT` | PK, Auto Increment |
| `category` | `VARCHAR(20)` | NOT NULL, 분야 코드 |
| `generated_at` | `DATETIME` | NOT NULL, 요약 배치 시각 (같은 배치의 이슈는 같은 값) |
| `rank_no` | `INT` | NOT NULL, 분야 안에서의 순서 (1부터, 홈은 1~3) |
| `title` | `VARCHAR(255)` | NOT NULL |
| `summary` | `TEXT` | NOT NULL |
| `sources` | `JSON` | NOT NULL, `[{press, title, url, publishedAt}]` |
| `mock` | `BOOLEAN` | NOT NULL, mock AI로 만든 요약 여부 |

인덱스: `(category, generated_at)`. 분야별로 가장 최근 `generated_at`의 이슈들을 보여준다. 갱신에 실패하면 새 행이 생기지 않으므로 직전 요약이 그대로 보인다.

Redis는 홈·분야 응답 캐시(TTL 30분)와 질문 ID 대기열에 사용한다. Redis 장애 시 요약 조회는 DB에서 바로 읽는다.

질문의 실제 상태는 DB의 `questions`가 기준이다. API는 질문을 `PENDING`으로 저장하고 Redis 대기열에 ID를 넣는다. 워커는 질문 상태를 `PENDING`→`PROCESSING`으로 전환해 중복 처리를 방지한다. 30초 넘게 `PENDING`인 질문은 대기열에 다시 넣고, 60초 넘게 끝나지 않은 질문은 `FAILED`로 처리한다. Redis 장애 중에는 DB 상태를 유지하고 복구 후 재투입하며, 상세 흐름은 [API 명세](API-Specification)의 질문 API를 따른다.

## 마이그레이션 (Flyway)
| 버전 | 내용 |
|------|------|
| `V1` | 초기 스키마: `users`, `questions`, `saved_articles`, `news_articles`, `news_issues` 및 FK·인덱스 |
