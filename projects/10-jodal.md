# 조달로 살아남기

[최신 사용법과 AI 활용 기록](https://github.com/sukwon2000k/jodalsurvival/blob/main/README.md)

**직접 주문을 받으면서 배우는 공공조달**

공공조달이 낯선 사람도 작은 회사의 사장이 돼서 주문을 받고 직접 납품해 보면 무슨 일인지 감이 올 것 같았습니다.

개인 출품 · 조달청 AI 게임·콘텐츠 공모전 · 기획, 테스트, 디자인 검수 · 코드 작성 AI

[← 전체 프로젝트](../README.md)　·　[게임 플레이](https://jodalsurvival.netlify.app/)　·　[소스 코드](https://github.com/sukwon2000k/jodalsurvival)

<img src="../screens/order.webp" width="825" alt="조달 의뢰와 경영 상황">

## 사용 순서

1. 난이도와 시작 조건을 선택합니다. 처음이라면 이지로 시작합니다.
2. 주문 조건을 읽고 납품 여부를 결정합니다.
3. 보고서에서 자금과 신뢰도가 어떻게 바뀌었는지 살피고 다음 결정을 내립니다.

## 주문과 결과를 한 화면에서

공공조달을 처음 접하는 사람이 한 번의 주문을 직접 처리해 보면 용어도 이해하기 쉬워질 거라 생각했습니다.

처음에는 선택한 결과를 바로 읽을 수 있게 하고, 난이도가 올라가면서 한정된 정보와 돌발 상황을 고려하게 했습니다. 조달청 AI 게임·콘텐츠 공모전 출품작입니다.

### 플레이하며 바꾼 점

직접 플레이하며 난이도와 이벤트를 조정했습니다. 목표치와 보유량을 같이 두고, 수치가 바뀌면 그 자리에서 변화량이 보이게 했습니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 게임 화면 | React · JavaScript · CSS | 의뢰, 자금과 신뢰도 변화를 사무실과 보고서 화면에 표시합니다. |
| 게임 로직 | JavaScript | 난이도와 납품 선택에 따라 다음 턴의 자금, 사건과 결말이 달라집니다. |
| 브라우저 저장 | localStorage | 같은 브라우저에서 진행하던 경영 기록을 이어갑니다. |
| 빌드 | Vite · Node.js · npm | 브라우저 배포본과 단일 HTML 실행본을 만듭니다. |
| 배포 | Netlify | 설치 없이 웹에서 난이도를 고르고 첫 주문을 받을 수 있습니다. |

## 코드와 자료

[난이도](https://github.com/sukwon2000k/jodalsurvival/blob/main/source/src/difficulty.js) · [턴 진행](https://github.com/sukwon2000k/jodalsurvival/blob/main/source/src/engine.js) · [보고서](https://github.com/sukwon2000k/jodalsurvival/blob/main/source/src/ReportView.jsx)

---

[전체 프로젝트](../README.md)　·　[다음 프로젝트 · 야마시타 보물 찾으러 갈 사람 구합니다.](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/yamashita/README.md)
