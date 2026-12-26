# PlayBridge

**따로 연락하던 친선전 신청을 동호회 안에서**

[← 전체 프로젝트](../../README.md)　·　[팀 저장소](https://github.com/mi2o2im8/DebugNet)　·　[매칭 코드](https://github.com/mi2o2im8/DebugNet/blob/main/backend/app/services/match_service.py)　·　[PDF 13쪽](https://sukwon-dev.broaddeer.chatgpt.site/assets/sukwon-portfolio.pdf#page=13)

| 4인 팀 | React · FastAPI |
| --- | --- |
| **담당** | 매칭·후기·커뮤니티 화면과 API 개발 주도, EC2 배포와 Android 전환 |
| **마감 검증** | 20시 종료 경기로 19시 59분에는 신청 가능, 20시에는 마감임을 함수 테스트로 확인했습니다. |

상대 동호회를 찾고 일정을 맞추려면 각자 아는 사람에게 일일이 연락해야 했습니다. 저희는 동호회를 관리하는 곳에서 다른 팀과 친선전까지 잡을 수 있게 하자고 했습니다.

| 상대 팀 찾기 | 경기장과 일정 확인 | 운영진의 신청 관리 |
|:---:|:---:|:---:|
| <img src="../../screens/rivals.webp" width="215" alt="상대 팀 찾기"> | <img src="../../screens/apply.webp" width="215" alt="경기장과 일정 확인"> | <img src="../../screens/approve.webp" width="215" alt="운영진의 신청 관리"> |

## 사용 순서

1. 상대 팀을 찾고 경기 날짜와 장소를 확인합니다.
2. 우리 동호회를 선택해 매칭을 신청합니다.
3. 모집한 팀의 운영진이 신청을 검토하고 승인합니다. 경기가 끝나면 후기를 남길 수 있습니다.

## 신청과 승인을 나눈 이유

신청 버튼을 눌렀다는 사실만으로 경기가 확정되면, 같은 자리에 여러 팀이 신청했을 때 문제가 생깁니다. 그래서 신청한 팀과 승인할 운영진이 보는 화면을 나눴습니다.

서버에서 운영진 권한과 모집 상태를 확인합니다. 매칭 요청에서 422 오류가 났을 때는 화면이 보낸 값과 API가 요구하는 형식을 대조했습니다. 배포 중 502 오류는 Uvicorn과 systemd의 실행 상태부터 점검했습니다.

### 한 자리에 세 팀이 신청하면

다른 팀에 계속 대기 중이라고 뜨면 다음 경기를 잡기 어렵습니다. React에서 상대 팀을 한 번 더 확인하고, FastAPI가 운영 권한과 모집 상태를 검증합니다. 경기를 만들고 남은 신청은 자동 거절합니다. 날짜에 한국 시각까지 함께 비교했습니다. 종료 시각이 20시인 테스트에서 19시 59분에는 신청 가능, 20시에는 마감으로 바뀌었습니다. 두 운영진이 동시에 승인할 때 여러 저장 작업을 하나의 트랜잭션으로 묶는 일은 과제로 남았습니다.

### 제 커밋

- [매칭 화면 연결](https://github.com/mi2o2im8/DebugNet/commit/b43538ffbb494c27f71d62d799cfae4d7d14bbd2)
- [운영진 매칭 관리와 후기 API 연결](https://github.com/mi2o2im8/DebugNet/commit/0df330b605d899a25538a84d500187249bca17b6)
- [경기 날짜 기준 수정](https://github.com/mi2o2im8/DebugNet/commit/3ffa47d262174d81588b54b2dced9e5001a1ca79)

## 승인 전후를 각 팀에서 확인하려면

한 날짜에 A·B·C팀이 신청한 경우를 예로 들었습니다. 모집 팀이 B팀을 승인하면 B팀 일정에 경기가 잡히고 A·C팀은 거절 상태로 바뀝니다. 상대를 추천하는 부분에서는 화면과 API 연동을 맡았습니다.

<p><img src="../../screens/clubhome.webp" width="250" alt="동호회 일정과 관리 메뉴"></p>

### 신청 팀과 모집 팀이 확인할 내용

| 시점 | 신청 팀 | 모집 팀 운영진 |
| --- | --- | --- |
| 신청 직후 | 응답을 기다립니다. | 신청한 팀과 일정을 비교합니다. |
| B팀 승인 후 | B팀은 확정 일정을 확인하고 A·C팀은 다른 경기를 찾을 수 있습니다. | 모집이 마감되고 선택한 상대와 경기가 만들어집니다. |
| 경기 종료 후 | 경기 후기를 남길 수 있습니다. | 지난 경기와 결과를 확인합니다. |

[팀 저장소의 실행 안내](https://github.com/mi2o2im8/DebugNet)와 [제가 남긴 커밋](https://github.com/mi2o2im8/DebugNet/commits?author=sukwon2000k)을 함께 볼 수 있습니다. 운영진 화면을 확인하려면 모집 동호회의 관리 권한이 필요합니다.

## AI 활용 · 매칭 요청 오류 분석

경기 상세 화면에서 422가 났을 때 AI와 요청 경로를 짚어 봤습니다. 화면이 보낸 URL과 FastAPI가 받는 필드 이름을 대조해 서로 다른 부분을 맞췄습니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 웹 화면 | React · React Router · Vite | 팀을 찾고 신청한 뒤 운영진이 승인하는 화면을 연결했습니다. |
| 백엔드 | Python · FastAPI · Pydantic | 요청 형식을 검사하고 신청한 팀과 운영진의 권한을 구분합니다. |
| DB | Supabase · PostgreSQL | 모집 상태와 참가 신청을 조회하고 확정된 경기를 기록합니다. |
| 서버 배포 | AWS EC2 · Ubuntu · Nginx | 웹 요청을 FastAPI에 전달하도록 서버를 구성했습니다. |
| 운영 점검 | Uvicorn · systemd | 502 오류가 났을 때 서버 프로세스와 서비스 로그를 확인했습니다. |
| 앱 전환 | Capacitor · Android | 모바일 화면과 뒤로 가기 동작을 조정했습니다. |

## 코드와 자료

[상대 팀 화면](https://github.com/mi2o2im8/DebugNet/blob/main/frontend/src/pages/Match/MatchTeamDetail.jsx) · [신청 관리](https://github.com/mi2o2im8/DebugNet/blob/main/frontend/src/pages/Match/MatchManagementDetail.jsx) · [매칭 처리](https://github.com/mi2o2im8/DebugNet/blob/main/backend/app/services/match_service.py)

---

[전체 프로젝트](../../README.md)　·　[다음 프로젝트 · ReturnCheck](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/returncheck/README.md)
