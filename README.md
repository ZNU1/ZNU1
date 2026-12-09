# 이진우

**설비를 고치던 현장 경험으로, 믿고 쓸 수 있는 AI 서비스를 만듭니다.**

삼성SDI에서 생산설비를 유지보수했고, 현대자동차 생산라인에서 근무했습니다.
지금은 근거 데이터 구축부터 프론트엔드, AI 서버까지 직접 개발하는 AI 서비스 개발자입니다.

[포트폴리오 사이트](https://znu1.github.io) | bulfox1234@naver.com

## 프로젝트

### ZIPY
2026.10 ~ 12, 5인 팀. 영업 담당자가 고객 요구사항을 입력하면 미팅용 발표 자료를 생성하는 B2B 서비스

- 담당: 자료 생성 기능의 프론트엔드와 AI 서버
- 핵심: LLM이 검수를 마친 근거 데이터만 참조해 문장을 쓰도록 제한
- 결과: 근거 데이터 300장 확정, 본인 커밋 381건
- 기술: React, TypeScript, Vite, Python, FastAPI, LangGraph, PostgreSQL, Docker

### [AI 스타트업 투자평가 Agent](https://github.com/ZNU1/ai-startup-investment-agent)
2026.09, 5인 팀. 스타트업 정보를 수집, 분석해 투자 평가 보고서(PDF)를 생성하는 멀티 에이전트 시스템

- 담당: 보고서 생성 Agent, 사실 검증 Agent
- 핵심: 보고서의 수치를 분석 결과, 검색 원문과 자동으로 대조
- 결과: 보고서 수치 37건이 분석 결과와 전부 일치, 단위 환산 불일치 1건 검출
- 기술: Python, LangGraph, LangChain, Chroma

### ㅁ(미음) 밈 검색 서비스
2026.10, 5인 팀. 신조어와 밈의 의미, 유래를 근거와 함께 답하는 RAG 기반 검색 서비스

- 담당: 검색용 데이터셋 구축
- 핵심: 최신 밈 10종의 의미와 유래를 검색용 데이터로 구축
- 결과: 최신 밈 20문항 정답 수 1문항에서 18문항 (팀 평가)

### [ESS 배터리 수명 예측](https://github.com/ZNU1/ess-battery-project)
2026.10, 2인 팀. 초기 100사이클 데이터로 리튬이온 배터리 수명을 예측하는 회귀 모델

- 담당: 탐색적 데이터 분석, 예측 오차 검증
- 핵심: 평균 오차 지표에 가려진 예측 편향을 배치별 분석으로 확인
- 결과: 미학습 배치 39개 셀 중 38개가 과대 예측임을 확인
- 기술: Python, pandas, scikit-learn

## 기술

| 분야 | 프로젝트에서 사용 | 실습으로 학습 |
|---|---|---|
| AI, LLM | LangGraph, LangChain, RAG, 프롬프트 설계, OpenAI API | MCP, SSE 스트리밍, sLLM 파인튜닝, Spring AI |
| 프론트엔드 | React, TypeScript, Vite | Vue 3, HTML, CSS, JavaScript |
| 백엔드 | Python, FastAPI | Java, Spring Boot, MSA |
| 데이터 | PostgreSQL, SQL, pandas | scikit-learn, PyTorch, Keras, MariaDB |
| 배포, 운영 | Git, Docker | Kubernetes, Helm, Jenkins, ArgoCD, MLflow, KServe |

## 경력과 학력

| 기간 | 내용 |
|---|---|
| 2026.07 ~ 2026.12 | SKALA 4기, AI 서비스 개발 과정 |
| 2023.08 ~ 2025.05 | 현대자동차, 도장3부 생산라인 |
| 2023.03 ~ 2025.02 | 한국방송통신대학교 컴퓨터과학과 졸업, 평점 3.9 / 4.5 |
| 2018.03 ~ 2021.11 | 삼성SDI, 생산설비 운영 및 유지보수 |
