## 소개
Chatting 정보를 표현하는 Structure

## 기능
- iteration 을 위해 Identifiable 속성을 지정합니다.
- id: 채팅의 고유 id 번호입니다.
- user: 채팅을 입력한 User의 정보입니다.
- text: 채팅의 Text 정보입니다.
- timeSong: Track 에서 채팅이 생성될 때의 Playtime 입니다.
- parentId: 해당 채팅이 답장일 경우, 답장의 목표 채팅의 id 입니다. Optional type 으로, 답장이 아닐 경우 nil 입니다.