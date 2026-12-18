# SQLD AI Tutor

[최신 사용법과 AI 활용 기록](https://github.com/sukwon2000k/streamlitchatbot/blob/main/README.md)

**방금 읽은 SQL 개념을 문제로 풀면**

SQLD를 준비하던 중 수업에서 AI 챗봇 과제가 나왔습니다. 개념을 읽을 때는 알 것 같다가도 문제로 만나면 헷갈려서, 공부한 자리에서 바로 문제를 풀 수 있게 만들었습니다.

개인 프로젝트 · 학습 자료 선별, 검색과 채점 흐름

[← 전체 프로젝트](../README.md)　·　[소스 코드](https://github.com/sukwon2000k/streamlitchatbot)

<img src="../screens/tutor.webp" width="825" alt="질문과 연습문제 선택">

## 사용 순서

1. 학습할 단원을 고릅니다. 예를 들어 COUNT(*)와 COUNT(열)의 차이를 물어본 다음 같은 주제로 문제를 요청합니다.
2. 라디오 버튼으로 답하고 채점합니다. 틀린 문제의 해설과 누적 정답률을 확인합니다.

## 학습 자료를 고르면서

시험공부와 수업 과제를 함께 하면서 설명을 읽고 문제를 따로 찾던 시간을 줄이고 싶었습니다.

공식 기출 자료를 충분히 확보하기 어려워 블로그와 카페 등의 학습 자료를 검토했습니다. 연습문제는 공식 기출과 구분합니다. 자료를 열람했다는 사실만으로 재배포 권한이 생기지 않아 원문을 이 안내에 싣지 않았습니다.

### 예시 질문

> 값이 10, NULL, 10인 세 행에서 COUNT(*), COUNT(열), COUNT(DISTINCT 열)은 각각 얼마야?

행 전체를 세면 3, NULL을 제외하면 2, 중복까지 제외하면 1입니다. 같은 열로 조건을 하나씩 바꿔 가며 차이를 볼 수 있습니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 화면 | Python · Streamlit | 개념을 물어본 자리에서 문제를 풀고 채점과 해설을 봅니다. |
| 질문 처리 | LangChain · Agent / Tool | 질문에 따라 자료 검색, 출제, 채점 도구를 호출합니다. |
| 벡터 DB | Chroma · RAG | 선별한 학습 자료에서 질문과 관련된 부분을 찾습니다. |
| AI와 예외 처리 | OpenAI API · 키워드 검색 | 답변을 생성하고 벡터 검색이 어려울 때는 키워드로 자료를 찾습니다. |
| 학습 기록 | 세션 상태 · 학습 이력 | 답안을 기록해 누적 정답률과 약한 단원을 보여 줍니다. |

## 코드와 자료

[검색과 대체 경로](https://github.com/sukwon2000k/streamlitchatbot/blob/main/src/rag_service.py) · [문제와 채점](https://github.com/sukwon2000k/streamlitchatbot/blob/main/src/quiz_service.py) · [학습 기록](https://github.com/sukwon2000k/streamlitchatbot/blob/main/src/memory_service.py) · [자료 정책](https://github.com/sukwon2000k/streamlitchatbot/blob/main/docs/%EC%9B%90%EC%9E%90%EB%A3%8C_%EC%A0%80%EC%9E%91%EA%B6%8C_%EB%B0%8F_%EA%B0%B1%EC%8B%A0%EC%A0%95%EC%B1%85.md)

---

[전체 프로젝트](../README.md)　·　[다음 프로젝트 · 배터리 지킴이](https://github.com/sukwon2000k/battery-guardian/blob/main/README.md)
