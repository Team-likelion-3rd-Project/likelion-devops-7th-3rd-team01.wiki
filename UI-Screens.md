# UI Screens

온프렘 배포 화면 기준입니다. 화면별 동작 흐름은 User Flows, 구조와 설계 이유는 프론트엔드 설계 페이지를 참고하세요.

## 1. 홈 — / (HomePage)

<img width="1442" height="1882" alt="image" src="https://github.com/user-attachments/assets/8842b5ee-0e93-4751-b0de-ca69164abbce" />

분야별 이슈 요약을 한눈에 보는 첫 화면입니다. 위쪽에 질문 입력창이 있고, 분야 카드 6장(AI, IT 일반, 모바일·통신, 컴퓨터, 보안, 과학)마다 이슈 제목 3개와 "더 보기"가 있습니다. 헤더 옆에 요약 생성 시각이 표시되고, 1시간 넘게 갱신되지 않으면 "뉴스 갱신이 지연되고 있어요" 안내가 뜹니다. 샘플 데이터는 [샘플]로 표시합니다.

## 2. 분야 페이지 — /category/:code (CategoryPage)

<img width="1656" height="806" alt="image" src="https://github.com/user-attachments/assets/17af8d5c-1b40-41eb-ae90-c085204e07c0" />

한 분야의 이슈 목록입니다. 제목을 누르면 요약, 출처, 원문 링크가 펼쳐집니다. 위쪽에 다른 분야로 이동하는 버튼 줄이 있고, 하단에 질문 입력창이 고정되어 있습니다.

## 3. 로그인 — /login (LoginPage)

<img width="1568" height="864" alt="image" src="https://github.com/user-attachments/assets/52b229df-4979-4a7e-9064-e9612e790504" />

이메일과 비밀번호로 로그인합니다. 정보가 맞지 않으면 화면 안에 안내가 뜨고, 회원가입 화면으로 이동할 수 있습니다. 로그인하면 원래 가려던 화면으로 돌아가고, 쓰던 질문은 입력창에 복원됩니다.

## 4. 회원가입 — /signup (SignupPage)

<img width="1560" height="1072" alt="image" src="https://github.com/user-attachments/assets/c8398890-0548-40e0-a311-d63212e7e496" />

이메일, 비밀번호, 닉네임으로 가입합니다. 가입하면 바로 로그인됩니다. 이미 가입된 이메일이나 입력 형식 오류는 화면 안에서 안내합니다.

## 5. 질문 결과 — /questions/:id (QuestionPage)

<img width="1542" height="982" alt="image" src="https://github.com/user-attachments/assets/9b66c7cb-9fd9-4195-9b07-362c4d26ed31" />

로그인한 사용자가 보낸 질문의 처리 상태와 결과를 보여 주는 화면입니다. 2초마다 상태를 확인하고, 화면 아래에 "다른 질문하기"와 "내 질문 보기" 버튼이 있습니다.

## 6. 마이페이지 — 질문 목록 — /mypage (MyPage)

<img width="1648" height="912" alt="image" src="https://github.com/user-attachments/assets/dca6c323-2f49-4d23-a185-3aac185999ff" />

내가 보낸 질문을 최신순으로 보여 줍니다. 질문 제목을 누르면 질문 결과 화면으로 이동하고, 상태(대기 중, 답변 만드는 중, 완료, 답할 수 없는 질문, 실패)와 시각, 저장·삭제 버튼이 있습니다. 목록이 길면 "더 보기"로 이어서 불러옵니다.

## 7. 마이페이지 — 저장한 질문 — /mypage?tab=saved-questions (MyPage)

<img width="1644" height="686" alt="image" src="https://github.com/user-attachments/assets/c17de658-12af-4c5f-aaed-4acbcd4d7c35" />

저장한 질문만 모아 봅니다. 제목을 누르면 질문 결과 화면으로 이동하고, "저장됨" 버튼으로 해제하면 목록에서 사라집니다.

## 8. 마이페이지 — 저장한 기사 — /mypage?tab=saved-articles (MyPage)

<img width="1608" height="768" alt="image" src="https://github.com/user-attachments/assets/e2f37fe5-50a4-4666-a422-c117c94ebe82" />

저장한 기사의 제목, 언론사, 저장 시각을 보여 줍니다. 제목을 누르면 원문이 새 창에서 열리고, "저장 해제"로 목록에서 뺄 수 있습니다.


