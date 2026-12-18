# HereLog

[최신 사용법과 AI 활용 기록](https://github.com/sukwon2000k/herelog_solution/blob/main/README.md)

**위치 권한을 거절해도 글은 남길 수 있게**

SETLOG에서 친구들과 사진을 주고받다 보니, 찍은 장소까지 지도에 모아 보면 재밌을 것 같았습니다. 친구마다 어떤 곳에서 시간을 보내는지 한눈에 보고 싶었습니다.

개인 프로젝트 · 방 권한, 게시글과 지도 흐름

[← 전체 프로젝트](../README.md)　·　[소스 코드](https://github.com/sukwon2000k/herelog_solution)

| 기록할 방 선택 | 사진과 글 작성 | 방에 저장한 기록 |
|:---:|:---:|:---:|
| <img src="../screens/room.webp" width="215" alt="기록할 방 선택"> | <img src="../screens/write.webp" width="215" alt="사진과 글 작성"> | <img src="../screens/board.webp" width="215" alt="방에 저장한 기록"> |

## 사용 순서

1. 친구들과 쓸 방을 만들거나 참여합니다.
2. 방 안에서 사진과 글을 작성합니다. 장소가 필요할 때만 위치를 추가합니다.
3. 방의 기록에서 글을 확인합니다. 좌표가 있는 글은 지도에서도 열 수 있습니다.

## 사진부터 올릴 수 있게

사진을 올리려는데 위치를 가져오느라 작성을 마치지 못하면 순서가 잘못됐다고 생각했습니다.

방을 고르고 사진을 쓰는 흐름을 먼저 두고, 위치는 선택 사항으로 뒀습니다. 같은 장소의 기록은 마커로 묶고 저장을 마치면 원래 방으로 돌아갑니다. 채팅은 미해결 부분이 있어 이 안내에서 제외했습니다.

### 위치 응답이 늦을 때

저장을 눌렀다면 좌표를 기다리는 시간은 최대 3.5초입니다. 위치를 받지 못하면 사진과 글만 남깁니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 웹 화면 | HTML · CSS · JavaScript | 방을 먼저 고르고 사진과 글을 작성합니다. |
| 백엔드 | PHP · 세션 | 로그인과 방 참여 여부를 확인하고 게시글과 댓글을 처리합니다. |
| DB | MySQL · SQL | 방 멤버, 게시글, 위치를 분리하고 각각의 키로 연결합니다. |
| 위치와 지도 | Geolocation API · Kakao Maps | 좌표가 있는 글만 지도에 표시합니다. 위치 권한을 거절해도 글을 남길 수 있습니다. |

## 코드와 자료

[위치와 작성](https://github.com/sukwon2000k/herelog_solution/blob/main/js/post.js) · [게시글 저장](https://github.com/sukwon2000k/herelog_solution/blob/main/board/create_post.php) · [지도와 방](https://github.com/sukwon2000k/herelog_solution/blob/main/js/room.js) · [DB 준비](https://github.com/sukwon2000k/herelog_solution/blob/main/database/README.md)

---

[전체 프로젝트](../README.md)　·　[다음 프로젝트 · 부산 관광·상권 분석](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/busan/README.md)
