# UI Screens

AWS 운영 배포 화면 기준입니다. 화면별 동작 흐름은 User Flows, 구조와 설계 이유는 프론트엔드 설계 페이지를 참고하세요.

## 1. 홈 — / (HomePage)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/5f6780c3-e47d-42c7-ab6d-d8d3f2389197" />

분야별 이슈 요약을 한눈에 보는 첫 화면입니다. 위쪽에 질문 입력창이 있고, 분야 카드 6장(AI, IT 일반, 모바일·통신, 컴퓨터, 보안, 과학)마다 이슈 제목 3개와 "더 보기"가 있습니다. 헤더 옆에 요약 생성 시각이 표시되고, 1시간 넘게 갱신되지 않으면 "뉴스 갱신이 지연되고 있어요" 안내가 뜹니다. 샘플 데이터는 [샘플]로 표시합니다.

## 2. 분야 페이지 — /category/:code (CategoryPage)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/17b5e9de-937a-479e-8e3a-3c1138ce695e" />

한 분야의 이슈 목록입니다. 제목을 누르면 요약, 출처, 원문 링크가 펼쳐집니다. 위쪽에 다른 분야로 이동하는 버튼 줄이 있고, 하단에 질문 입력창이 고정되어 있습니다.

## 3. 로그인 — /login (LoginPage)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/fefb69de-29da-4e6c-a223-12f6a0239ab8" />

이메일과 비밀번호로 로그인합니다. 정보가 맞지 않으면 화면 안에 안내가 뜨고, 회원가입 화면으로 이동할 수 있습니다. 로그인하면 원래 가려던 화면으로 돌아가고, 쓰던 질문은 입력창에 복원됩니다.

## 4. 회원가입 — /signup (SignupPage)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/7233ef69-eb7b-4e32-a257-ac3aba63ddc8" />

이메일, 비밀번호, 닉네임으로 가입합니다. 가입하면 바로 로그인됩니다. 이미 가입된 이메일이나 입력 형식 오류는 화면 안에서 안내합니다.

## 5. 질문 결과 — /questions/:id (QuestionPage)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/0fc29c20-f156-4da7-b6bb-47c032def92c" />

로그인한 사용자가 보낸 질문의 처리 상태와 결과를 보여 주는 화면입니다. 2초마다 상태를 확인하고, 화면 아래에 "다른 질문하기"와 "내 질문 보기" 버튼이 있습니다.

## 6. 마이페이지 — 질문 목록 — /mypage (MyPage)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/c2dd247c-d6ae-4a75-a34d-b20a4c60b4b5" />

내가 보낸 질문을 최신순으로 보여 줍니다. 질문 제목을 누르면 질문 결과 화면으로 이동하고, 상태(대기 중, 답변 만드는 중, 완료, 답할 수 없는 질문, 실패)와 시각, 저장·삭제 버튼이 있습니다. 목록이 길면 "더 보기"로 이어서 불러옵니다.

## 7. 마이페이지 — 저장한 질문 — /mypage?tab=saved-questions (MyPage)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/f2494909-0b1a-4498-8377-138588581ede" />

저장한 질문만 모아 봅니다. 제목을 누르면 질문 결과 화면으로 이동하고, "저장됨" 버튼으로 해제하면 목록에서 사라집니다.

## 8. 마이페이지 — 저장한 기사 — /mypage?tab=saved-articles (MyPage)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/e2a88763-39f1-43d4-95a7-b03565aadb91" />

저장한 기사의 제목, 언론사, 저장 시각을 보여 줍니다. 제목을 누르면 원문이 새 창에서 열리고, "저장 해제"로 목록에서 뺄 수 있습니다.