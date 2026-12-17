# 이석원　·　웹 개발

**내가 불편한 것부터 직접 만들어 해결하자.**

조리를 배울 때는 손님이 어떻게 먹어야 편할지 고민했습니다. 지금은 제가 만든 화면에서 사람들이 어디서 멈추는지 봅니다. 요리 영상을 보다가 손에 양념이 묻었을 때, 매번 손을 씻는 대신 손짓으로 영상을 멈추고 싶었던 게 까딱의 시작입니다.

[코드 바로 찾기](REPOSITORIES.md)　·　[까딱 사용해 보기](https://kkaddak.duckdns.org/)　·　[가챠스페이스 열기](https://gachaspace.duckdns.org/)

## 먼저 보여 드리고 싶은 네 가지

<table>
<tr><td width="25%" align="center"><a href="projects/06-kkaddak.md"><img src="screens/kk.webp" height="135" alt="브라우저 테스트와 PC 제어"><br><strong>까딱</strong></a></td>
<td width="25%" align="center"><a href="projects/01-playbridge.md"><img src="screens/approve.webp" height="135" alt="매칭 신청과 운영진 승인"><br><strong>PlayBridge</strong></a></td>
<td width="25%" align="center"><a href="projects/07-gachaspace.md"><img src="screens/roulette.webp" height="135" alt="초대부터 선물 선택까지"><br><strong>GachaSpace</strong></a></td>
<td width="25%" align="center"><a href="projects/02-returncheck.md"><img src="screens/refundSample.webp" height="135" alt="규정 검색과 환불액 계산"><br><strong>ReturnCheck</strong></a></td></tr>
</table>

| 프로젝트 | 만들면서 바꾼 부분 | 기술 |
|---|---|---|
| **[까딱](projects/06-kkaddak.md)** | 손이 카메라 밖으로 사라지면 드래그를 끝내도록 했습니다. | React · MediaPipe · Electron |
| **[PlayBridge](projects/01-playbridge.md)** | 한 팀을 승인한 뒤 다른 신청 팀이 계속 기다리지 않게 했습니다. | React · FastAPI · PostgreSQL |
| **[GachaSpace](projects/07-gachaspace.md)** | 지인들이 휴대폰으로만 들어와서 첫 화면과 초대 과정을 바꿨습니다. | React · AWS Lambda · DynamoDB |
| **[ReturnCheck](projects/02-returncheck.md)** | 회사와 상품이 같으면 규정을 다시 쓰고 취소일에 맞춰 금액만 계산합니다. | Netlify Functions · OpenAI API |

## 그 밖에 만든 것들

| 분야 | 프로젝트 | 살펴볼 부분 |
|---|---|---|
| 웹 | [사진 정리함](projects/08-photo-sort.md) | 마지막 조각에서 실패해도 처음부터 보내지 않도록 |
| 웹 | [HereLog](projects/04-herelog.md) | 위치 권한을 거절해도 글은 남길 수 있게 |
| 데이터·AI | [부산 관광·상권 분석](projects/05-busan-analysis.md) | 관광객이 몰리는 곳에서 주변 상권으로 |
| 데이터·AI | [SQLD AI Tutor](projects/03-sqld-ai-tutor.md) | 방금 읽은 SQL 개념을 문제로 풀면 |
| 앱 | [배터리 지킴이](projects/09-battery-guardian.md) | 밤새 방전돼 아침 알람을 놓친 뒤 |
| 게임 | [조달로 살아남기](projects/10-jodal.md) | 직접 주문을 받으면서 배우는 공공조달 |
| 게임 | [야마시타](projects/11-yamashita.md) | 내가 판 땅굴에 다른 사람이 있다면 |

PlayBridge와 부산 분석은 팀 프로젝트입니다. 가챠스페이스, 배터리 지킴이, 조달로 살아남기, 야마시타는 제가 기획하고 직접 사용해 보면서 수정 방향과 디자인을 정했습니다. 코드는 AI로 작성했습니다.
