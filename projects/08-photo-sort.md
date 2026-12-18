# 사진 정리함

[최신 사용법과 AI 활용 기록](https://github.com/sukwon2000k/phot-auto-sort-web/blob/main/README.md)

**마지막 조각에서 실패해도 처음부터 보내지 않도록**

여행 사진에서 음식 사진만 따로 모으고 싶었습니다. 셀카와 풍경 사이에서 한 장씩 찾는 게 번거로워 ZIP으로 묶었더니, 이번엔 용량이 커서 업로드가 되지 않았습니다.

개인 프로젝트 · 업로드 흐름, 사진 분류와 선택 검증

[← 전체 프로젝트](../README.md)　·　[소스 코드](https://github.com/sukwon2000k/phot-auto-sort-web)

| 분할 업로드 진행률 | 분류 후 선택한 사진 |
|:---:|:---:|
| <img src="../screens/up.webp" width="427" alt="분할 업로드 진행률"> | <img src="../screens/choices.webp" width="427" alt="분류 후 선택한 사진"> |

## 사용 순서

1. 사진과 ZIP을 선택하고 분할 전송 진행률을 확인합니다.
2. 분류가 끝나면 사진을 검토하고 필요한 원본만 골라 ZIP으로 받습니다.

## 전송이 중간에 끊겼을 때

여행 사진을 한데 모은 ZIP이 전송 한도를 넘어갔습니다. 다시 보내는 동안 어디서 실패했는지도 알기 어려웠습니다.

브라우저가 50 MiB씩 나눠 보내고 서버가 조각을 확인해 원본을 복원합니다. 전송이 실패하면 해당 조각만 다시 보냅니다. 분류 결과는 사용자가 확인한 뒤 원본을 골라 받습니다.

### 선택한 원본이 끝까지 유지되는지

음식으로 고정한 테스트 사진 62장 중 한 장을 제외했습니다. 페이지를 오간 뒤 내려받은 ZIP에도 61장만 남았습니다. 이 테스트는 선택 상태를 확인한 것이며 모델의 분류 정확도를 나타내지는 않습니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 웹 화면 | React · JavaScript · Vite | 업로드 진행률과 분류된 사진을 보여 주고 내려받을 대상을 고릅니다. |
| 백엔드 | Python · FastAPI · Uvicorn | 사진과 ZIP 파일을 50 MiB 단위로 받아 실패한 조각만 다시 받습니다. |
| 파일 저장 | 서버 파일 시스템 · ZIP | 받은 조각을 합쳐 분류하고, 사용자가 선택한 원본을 다시 묶습니다. |
| 사진 분류 | PyTorch · EfficientNetV2-L · Pillow | 이미지를 모델 입력에 맞게 읽고 사진 종류를 판별합니다. |
| 테스트 | Vitest · Testing Library · jsdom | 분류 결과를 검토하고 선택하는 화면을 테스트합니다. |

## 코드와 자료

[분할 전송](https://github.com/sukwon2000k/phot-auto-sort-web/blob/main/frontend/src/api.js) · [조각 복원](https://github.com/sukwon2000k/phot-auto-sort-web/blob/main/app/services/chunks.py) · [분류 모델](https://github.com/sukwon2000k/phot-auto-sort-web/blob/main/app/services/predictor.py) · [선택 화면](https://github.com/sukwon2000k/phot-auto-sort-web/blob/main/frontend/src/ResultReview.jsx) · [검증 기록](https://github.com/sukwon2000k/phot-auto-sort-web/blob/main/VALIDATION.md)

---

[전체 프로젝트](../README.md)　·　[다음 프로젝트 · HereLog](https://github.com/sukwon2000k/herelog_solution/blob/main/README.md)
