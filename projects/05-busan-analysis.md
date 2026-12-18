# 부산 관광·상권 분석

[최신 사용법과 AI 활용 기록](https://github.com/sukwon2000k/developer-portfolio/blob/main/projects/busan/README.md)

**관광객이 몰리는 곳에서 주변 상권으로**

관광객이 늘었는데도 문을 닫는 가게가 많다는 게 모순처럼 보였습니다. 처음엔 관광객이 일부 지역에만 몰려서 그렇다고 생각했습니다.

4인 팀 · 소비액 단위와 연월 통일, 16개 구·군의 신규·폐업 사업자 비교

[← 전체 프로젝트](../README.md)　·　[팀 저장소](https://github.com/Seongwoo97/MBCA-Team-Project)

| 팀 대시보드의 구·군 비교 | 폐업 위치 히트맵 |
|:---:|:---:|
| <img src="../screens/team.webp" width="427" alt="팀 대시보드의 구·군 비교"> | <img src="../screens/heat.webp" width="427" alt="폐업 위치 히트맵"> |

## 대시보드 읽는 순서

1. 구·군별 신규 사업자 수와 폐업 수를 같은 기간으로 맞춰 비교합니다.
2. 히트맵에서 폐업이 모인 위치를 보고 차트와 함께 해석합니다.

## 관광객이 몰린다는 사실을 다시 봤습니다

처음에는 관광객이 몇 곳에만 몰리는 게 문제라고 생각했습니다. 전국 관광 흐름과 부산을 함께 보면서, 사람들이 꾸준히 찾는 곳을 주변 상권으로 이어지는 출발점으로 보면 어떨지 생각했습니다.

팀은 방문객이 많은 곳과 인근 상권을 잇는 동선을 제안했습니다. 히트맵의 밀도는 폐업 건수가 모인 위치를 보여 줍니다. 이 자료만으로 관광객이 폐업의 원인이라거나 제안의 효과가 입증됐다고 볼 수는 없습니다.

### 자료를 읽을 때

관광소비액은 만원 단위로 맞추고 연월 표기를 통일했습니다. 16개 구·군을 비교할 때는 신규 사업자 수와 폐업 수를 같이 봤습니다. 폐업 위치 히트맵과 사업자 통계는 집계 대상이 달라 두 수치를 그대로 대조하지 않았습니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 전처리 | Python · CSV | 관광소비 금액 단위와 연월을 맞추고 구·군별 신규·폐업을 비교했습니다. |
| 데이터 | 공공데이터 · 지역별 집계표 | 관광객 수와 상권의 변화를 같은 지역과 기간 단위로 비교했습니다. |
| 시각화 | Plotly · Leaflet | 막대그래프로 구·군 차이를 보고 히트맵으로 폐업 위치를 살폈습니다. |
| 대시보드 | HTML · JavaScript | 개인 분석 결과와 팀의 종합 대시보드를 구분해 정리했습니다. |

## 코드와 자료

[개인 작업 폴더](https://github.com/Seongwoo97/MBCA-Team-Project/tree/main/%EC%9D%B4%EC%84%9D%EC%9B%90%20%ED%8C%8C%EC%9D%BC) · [개인 대시보드](https://github.com/Seongwoo97/MBCA-Team-Project/blob/main/%EC%9D%B4%EC%84%9D%EC%9B%90%20%ED%8C%8C%EC%9D%BC/%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C/%EA%B0%9C%EC%9D%B8%EC%9A%A9/%EB%82%B4%EA%BA%BC%20%EB%B6%84%EC%84%9D%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C.html) · [팀 대시보드](https://github.com/Seongwoo97/MBCA-Team-Project/blob/main/%EB%8C%80%EC%8B%9C%EB%B3%B4%EB%93%9C/1%EC%A1%B0_MBCA_Avengers.html)

---

[전체 프로젝트](../README.md)　·　[다음 프로젝트 · SQLD AI Tutor](https://github.com/sukwon2000k/streamlitchatbot/blob/main/README.md)
