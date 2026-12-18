# 이석원　·　AI 활용 개발자

**내가 불편한 것부터 직접 만들어 해결하자.**

조리를 배울 때는 손님이 어떻게 먹어야 편할지 고민했습니다. 지금은 제가 만든 화면에서 사람들이 어디서 멈추는지 봅니다. 요리 영상을 보다가 손에 양념이 묻었을 때, 매번 손을 씻는 대신 손짓으로 영상을 멈추고 싶었던 게 까딱의 시작입니다.

[코드 바로 찾기](REPOSITORIES.md)　·　[까딱 사용해 보기](https://kkaddak.duckdns.org/)　·　[가챠스페이스 열기](https://gachaspace.duckdns.org/)

## 대표 프로젝트

화면을 누르면 해당 프로젝트의 사용법과 실제 작동 화면이 열립니다.

<table>
<tr><td width="25%" align="center"><a href="https://github.com/sukwon2000k/kkaddak/blob/main/README.md"><img src="screens/kk.webp" height="135" alt="브라우저 테스트와 PC 제어"><br><strong>까딱</strong></a></td>
<td width="25%" align="center"><a href="https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/playbridge/README.md"><img src="screens/approve.webp" height="135" alt="매칭 신청과 운영진 승인"><br><strong>PlayBridge</strong></a></td>
<td width="25%" align="center"><a href="https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/gachaspace/README.md"><img src="screens/roulette.webp" height="135" alt="초대부터 선물 선택까지"><br><strong>GachaSpace</strong></a></td>
<td width="25%" align="center"><a href="https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/returncheck/README.md"><img src="screens/refundSample.webp" height="135" alt="규정 검색과 환불액 계산"><br><strong>ReturnCheck</strong></a></td></tr>
</table>

## 프로젝트별 사용 안내

| 프로젝트 | 구분 | 사용 흐름 | AI를 활용한 부분 |
| --- | --- | --- | --- |
| [까딱](https://github.com/sukwon2000k/kkaddak/blob/main/README.md) | 개인 | 손짓으로 영상 제어 | 손 인식과 입력 제어 |
| [GachaSpace](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/gachaspace/README.md) | 개인 · 개발 중 | 초대 화면을 PC에서 모바일로 | 모바일 참여 화면 |
| [PlayBridge](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/playbridge/README.md) | 4인 팀 프로젝트 | 신청과 승인을 나눈 이유 | 매칭 요청 오류 분석 |
| [ReturnCheck](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/returncheck/README.md) | 개인 | 영수증 한 장으로 환불 안내 | 영수증 읽기와 규정 검색 |
| [사진 정리함](https://github.com/sukwon2000k/phot-auto-sort-web/blob/main/README.md) | 개인 | 대용량 사진 전송과 분류 | 이미지 분류와 전이학습 |
| [HereLog](https://github.com/sukwon2000k/herelog_solution/blob/main/README.md) | 개인 | 위치 없이 사진 남기기 | 공유용 버전 준비 |
| [부산 관광·상권 분석](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/busan/README.md) | 4인 팀 프로젝트 | 관광 소비와 상권 변화 | 히트맵과 대시보드 |
| [SQLD AI Tutor](https://github.com/sukwon2000k/streamlitchatbot/blob/main/README.md) | 개인 | 개념 검색과 정답 확인 | 검색과 채점 분리 |
| [배터리 지킴이](https://github.com/sukwon2000k/battery-guardian/blob/main/README.md) | 개인 | 잠든 뒤 배터리 보호 | Google Play 내부 테스트와 실기기 검수 |
| [조달로 살아남기](https://github.com/sukwon2000k/jodalsurvival/blob/main/README.md) | 개인 | 납품 결정 전후의 비용 | 한 턴의 계산과 화면 검수 |
| [야마시타 보물 찾으러 갈 사람 구합니다.](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/yamashita/README.md) | 개인 · 개발 중 | 혼자 판 굴에서 만난 흔적 | 초기 데모와 R-28 굴착 검수 |

## 제가 직접 판단한 부분

PlayBridge에서는 매칭과 후기, 커뮤니티 화면과 API 개발을 주도하고 EC2 배포와 Android 앱 전환을 맡았습니다. 부산 분석에서는 상권 자료를 정리하고 구·군별 신규·폐업 추이를 비교했습니다.

GachaSpace, 배터리 지킴이, 조달로 살아남기, 야마시타는 제가 기획하고 직접 써 보면서 예외 상황과 수정 방향을 정했습니다. 코드는 AI가 작성했습니다.
