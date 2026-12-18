# GachaSpace

[최신 사용법과 AI 활용 기록](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/gachaspace/README.md)

**보내는 사람은 예산을 정하고, 받는 사람은 선물을 고릅니다**

지인에게 줄 생일 선물을 고르는데, 뭘 사 줄지도 얼마를 쓸지도 애매했습니다. 뽑기는 재미있어도 막상 원하지 않는 선물이 나오면 아쉬울 것 같았습니다.

개인 프로젝트 · 개발 중 · 기획, 화면 설계, 테스트와 디자인 검수 · 코드 작성 AI

[← 전체 프로젝트](../README.md)　·　[가챠스페이스 열기](https://gachaspace.duckdns.org/)

| 방장의 선물 등록 | 룰렛으로 등급 뽑기 | 도감에서 선물 선택 |
|:---:|:---:|:---:|
| <img src="../screens/upload.webp" width="215" alt="방장의 선물 등록"> | <img src="../screens/roulette.webp" width="215" alt="룰렛으로 등급 뽑기"> | <img src="../screens/select.webp" width="215" alt="도감에서 선물 선택"> |

## 사용 순서

1. 방을 만들고 등급별 선물과 수량, 뽑힐 확률을 정합니다. 많은 선물은 엑셀로 한 번에 등록합니다.
2. 초대받은 사람은 링크로 입장해 룰렛을 돌려 등급 교환권을 얻습니다.
3. 선물 도감에서 해당 등급의 선물을 직접 고릅니다.

## PC에서 모바일로 바꾼 이유

저는 PC 화면에 맞춰 만들었는데, 링크를 받은 지인들은 모두 휴대폰으로 들어왔습니다. 작은 화면에서는 방에 들어가는 버튼부터 찾아야 했습니다.

모바일 첫 화면에 참가 코드 입력칸을 꺼내고, 초대 링크로 들어올 때는 코드를 다시 입력하지 않게 했습니다. 처음 들어온 사람을 위해 도감에서 선물을 받는 방법도 안내합니다.

### 초대받은 사람의 첫 화면

<img src="../screens/web.webp" width="216" alt="모바일 홈의 참가 코드">

방을 만드는 사람은 선물과 확률을 설정해야 하지만, 초대받은 사람에게는 들어갈 방이 이미 정해져 있습니다. 그래서 두 사람의 첫 동작을 분리했습니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 모바일 웹 | React · JavaScript · TypeScript · CSS | 초대 링크부터 뽑기와 선물 선택까지 휴대폰 화면에 맞췄습니다. |
| 뽑기 연출 | PixiJS · GSAP · Three.js | 등급별로 빛과 움직임을 달리하고 캡슐을 입체로 표현합니다. |
| 선물 등록 | JSZip · XML | 엑셀 파일에서 여러 선물의 등급과 수량을 읽습니다. |
| 백엔드 | Node.js · AWS Lambda · API Gateway | 방 관리, 초대와 선물 선택 요청을 처리합니다. |
| DB와 파일 | DynamoDB · Amazon S3 | 방과 선물 데이터는 DynamoDB로, 파일과 정적 자산은 S3로 관리하는 구성입니다. |
| 빌드와 배포 | Vite · AWS CloudFront | 모바일 진입 화면을 빌드하고 웹 요청과 API 요청을 전달합니다. |

---

[전체 프로젝트](../README.md)　·　[다음 프로젝트 · PlayBridge](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/playbridge/README.md)
