# 까딱

[최신 사용법과 AI 활용 기록](https://github.com/sukwon2000k/kkaddak/blob/main/README.md)

**손에 양념이 묻었을 때 영상을 멈추려면?**

요리 영상을 보면서 따라 하다 보면, 꼭 두 손에 양념이 묻었을 때 다음 장면으로 넘어갔습니다. 영상을 잠깐 멈추려고 매번 손을 씻는 게 번거로웠습니다.

개인 프로젝트 · 웹 손동작 테스트와 Windows 제어 연동

[← 전체 프로젝트](../README.md)　·　[웹 체험 · EXE 다운로드](https://kkaddak.duckdns.org/)　·　[시연 영상](https://youtu.be/qSrZcw6F0Hk)　·　[소스 코드](https://github.com/sukwon2000k/kkaddak)

| 까딱 시작 화면 | 브라우저에서 손동작 시험 | Windows 제어 설정 |
|:---:|:---:|:---:|
| <img src="../screens/kk.webp" width="284" alt="까딱 시작 화면"> | <img src="../screens/ktest.webp" width="284" alt="브라우저에서 손동작 시험"> | <img src="../screens/kwin.webp" width="284" alt="Windows 제어 설정"> |

## 사용 순서

1. 웹사이트에서 손동작 테스트를 열고 카메라를 허용합니다.
2. 손을 화면 안에 넣고 클릭 테스트로 인식 결과를 확인합니다.
3. 다른 프로그램까지 조작하려면 Windows 설치 파일을 내려받아 실행하고 제어할 동작을 선택합니다.

## 브라우저를 벗어나서도 쓰려면

브라우저 안에서 클릭을 시험하는 것과 요리 영상이 재생되는 다른 창을 조작하는 것은 달랐습니다.

웹에서는 손 모양을 먼저 연습하고, Windows에서는 설치형 앱을 통해 PC를 제어할 수 있게 나눴습니다. 웹 화면과 설치 파일은 업데이트 시점이 다를 수 있습니다.

### 손이 카메라 밖으로 나가면

웹캠 밖에서 손가락을 펴면 앱은 그 순간을 볼 수 없습니다. 손을 다시 비췄을 때 사진이 따라오지 않도록 손이 사라지는 순간 드래그를 끝내고 다음 입력을 기다리게 했습니다. 웹에서 시험한 동작을 Windows 마우스 입력에 연결했습니다. 메모장을 열어도 제어 상태가 보이게 메뉴를 위에 띄웠습니다. 클릭은 투명한 메뉴를 통과해 아래 창으로 전달됩니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 웹 화면 | React · TypeScript · Vite | 브라우저에서 손동작을 시험하고 제스처에 동작을 연결합니다. |
| UI 도구 | Tailwind CSS · shadcn/ui | 설정과 스킬 편집 화면에서 같은 입력 요소를 씁니다. |
| 손 인식 | MediaPipe · Web Worker | 손의 위치를 읽는 작업을 화면 처리와 분리합니다. |
| Windows | Electron · electron-builder | 웹에서 익힌 손짓을 설치형 앱의 PC 제어로 연결합니다. |
| 백엔드 | Python · FastAPI · Uvicorn | 계정과 인증 요청을 받아 처리합니다. |
| DB와 환경 | MySQL · PyMySQL · Docker Compose | 계정 정보를 저장하고 개발용 DB를 실행합니다. |

## 코드와 자료

[손 인식](https://github.com/sukwon2000k/kkaddak/blob/main/apps/web/src/vision.worker.ts) · [오버레이 화면](https://github.com/sukwon2000k/kkaddak/blob/main/apps/web/src/desktop/DesktopOverlay.tsx) · [Windows 창 제어](https://github.com/sukwon2000k/kkaddak/blob/main/apps/desktop/overlay.cjs) · [계정 API](https://github.com/sukwon2000k/kkaddak/blob/main/apps/api/app/main.py) · [DB 스키마](https://github.com/sukwon2000k/kkaddak/blob/main/apps/api/migrations/001_initial.sql)

---

[전체 프로젝트](../README.md)　·　[다음 프로젝트 · GachaSpace](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/gachaspace/README.md)
