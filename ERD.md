# ERD

## ERD (개념)
![ERD]({{이미지 경로}})

## 유저테이블: `users`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `user_id` | `BIGINT` | PK, Auto Increment |
| `email` | `VARCHAR(255)` | NOT NULL, Unique |
| `password` | `VARCHAR(255)` | NOT NULL |
| `nickname` | `VARCHAR(50)` | NOT NULL |
| `created_at` | `TIMESTAMP` | Default: CURRENT_TIMESTAMP |
| `updated_at` | `TIMESTAMP` | Default: CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP |

## 질문테이블: `questions`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `question_id` | `BIGINT` | PK, Auto Increment |
| `user_id` | `BIGINT` | FK (`users.user_id`), ON DELETE CASCADE |
| `query_text` | `TEXT` | NOT NULL |
| `ai_response` | `TEXT` | NULL |
| `status` | `VARCHAR(20)` | NOT NULL (`PENDING`, `COMPLETED`, `FAILED`) |
| `created_at` | `TIMESTAMP` | Default: CURRENT_TIMESTAMP |

## 질문저장테이블: `saved_questions`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `saved_question_id` | `BIGINT` | PK, Auto Increment |
| `user_id` | `BIGINT` | FK (`users.user_id`), ON DELETE CASCADE |
| `question_id` | `BIGINT` | FK (`questions.question_id`), ON DELETE CASCADE |
| `created_at` | `TIMESTAMP` | Default: CURRENT_TIMESTAMP |

## 기사저장테이블: `saved_articles`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| `article_id` | `BIGINT` | PK, Auto Increment |
| `user_id` | `BIGINT` | FK (`users.user_id`), ON DELETE CASCADE |
| `title` | `VARCHAR(255)` | NOT NULL |
| `url` | `VARCHAR(508)` | NOT NULL |
| `press` | `VARCHAR(100)` | NULL |
| `published_date` | `VARCHAR(50)` | NULL |
| `created_at` | `TIMESTAMP` | Default: CURRENT_TIMESTAMP |

## 마이그레이션
| 버전 | 내용 |
|------|------|
| `V1` | 초기 스키마 생성: `users`, `questions`, `saved_questions`, `saved_articles` 테이블 생성 및 외래 키(FK) 제약조건 설정 |
