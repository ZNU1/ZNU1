# 이진우

**설비를 고치던 현장 경험으로, 믿고 쓸 수 있는 AI 서비스를 만듭니다.**

삼성SDI에서 생산설비를 유지보수했고, 현대자동차 생산라인에서 근무했습니다.
지금은 근거 데이터 구축부터 프론트엔드, AI 서버까지 직접 개발하는 AI 서비스 개발자입니다.

**[포트폴리오 사이트 보기](https://znu1.github.io)**

연락처: bulfox1234@naver.com

## 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<h3>ZIPY</h3>
2026.10 ~ 12, 5인 팀<br><br>
영업 담당자가 고객 요구사항을 입력하면 미팅용 발표 자료를 생성하는 B2B 서비스<br><br>
<b>담당</b> 자료 생성 기능의 프론트엔드와 AI 서버<br>
<b>결과</b> 검수한 근거 데이터 300장 확정<br><br>
<a href="https://znu1.github.io/?p=zipy#zipy">포트폴리오에서 보기</a>
<details>
<summary>자세히 보기</summary>
<br>
<b>한 일</b>
<ul><li><b>근거 데이터 파이프라인 구축</b>: LLM 추출, 규칙 검사, 검증 LLM, 사람 검수를 거쳐 사실 카드 300장을 확정. 생성 단계가 이 카드만 참조하도록 제한해 출처 없는 문장을 차단</li><li><b>슬라이드 레이아웃 엔진 설계</b>: LLM은 구성 요소와 배치 유형만 선택하고, 좌표 계산과 텍스트 넘침 검사는 코드로 분리. 디자인 묶음 10종, 구성 요소 약 50종</li><li><b>프론트엔드 구현</b>: React, TypeScript로 입력, 편집, 디자인, 승인, 내려받기 5단계 화면 개발</li><li><b>AI 서버 구현</b>: FastAPI, LangGraph 기반 자료 생성 흐름과 테스트 코드 작성</li></ul>
<b>세부 결과</b>
<ul><li>본인 커밋 381건 (merge 제외)</li><li>문장 근거 일치율 82.5% (팀 결과)</li><li>통합 테스트 결함 25건 전부 조치 (팀 결과)</li></ul>
<b>기술</b> React, TypeScript, Vite, Python, FastAPI, LangGraph, PostgreSQL, Docker
</details>
</td>
<td width="50%" valign="top">
<h3>AI 스타트업 투자평가 Agent</h3>
2026.09, 5인 팀<br><br>
스타트업 정보를 수집, 분석해 투자 평가 보고서를 생성하는 멀티 에이전트 시스템<br><br>
<b>담당</b> 보고서 생성 Agent, 사실 검증 Agent<br>
<b>결과</b> 보고서 수치 37건이 분석 결과와 전부 일치<br><br>
<a href="https://github.com/ZNU1/ai-startup-investment-agent">코드 보기</a> | <a href="https://znu1.github.io/?p=invest#invest">포트폴리오에서 보기</a>
<details>
<summary>자세히 보기</summary>
<br>
<b>한 일</b>
<ul><li><b>보고서 생성 Agent 구현</b>: 점수표와 인용 번호는 LLM이 아닌 코드로 생성해 수치 변형을 방지</li><li><b>사실 검증 Agent 구현</b>: 보고서의 수치와 단위를 분석 State, 검색 원문과 순차 대조. 불일치 시 1회 재작성하고, 남은 항목은 "확인 필요"로 표기</li><li><b>PDF 출력 구현</b>: 검증을 통과한 보고서를 PDF로 변환</li></ul>
<b>세부 결과</b>
<ul><li>출처와 연결한 인용 16건</li><li>검수한 핵심 주장 8건</li><li>검출한 단위 환산 불일치 1건</li></ul>
<b>기술</b> Python, LangGraph, LangChain, Chroma
</details>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>ㅁ(미음) 밈 검색 서비스</h3>
2026.10, 5인 팀<br><br>
신조어와 밈의 의미, 유래를 근거와 함께 답하는 RAG 기반 검색 서비스<br><br>
<b>담당</b> 검색용 데이터셋 구축<br>
<b>결과</b> 최신 밈 20문항 정답 1문항에서 18문항 (팀 평가)<br><br>
<a href="https://znu1.github.io/?p=mieum#mieum">포트폴리오에서 보기</a>
<details>
<summary>자세히 보기</summary>
<br>
<b>한 일</b>
<ul><li><b>데이터셋 구축</b>: 후보 29개를 2개 출처로 교차 확인해 10종을 선정하고, 의미, 유래, 이표기를 JSONL 스키마로 정리</li><li><b>유행 기간 판정 기준 정의</b>: 네이버 데이터랩 주간 검색량 최고점의 20% 이상 구간으로 정의. 임계값 5~50% 민감도 분석으로 기준의 영향을 기록</li><li><b>근거 자료 관리</b>: 검색량 원본과 출처를 데이터와 함께 보관해 답변의 출처 추적이 가능하도록 구성</li></ul>
<b>세부 결과</b>
<ul><li>뉴스 보완 후 정답 4문항에서 8문항 (10문항 중)</li></ul>
<b>기술</b> JSONL, 네이버 데이터랩, RAG
</details>
</td>
<td width="50%" valign="top">
<h3>ESS 배터리 수명 예측</h3>
2026.10, 2인 팀<br><br>
초기 100사이클 데이터로 리튬이온 배터리 수명을 예측하는 회귀 모델<br><br>
<b>담당</b> 탐색적 데이터 분석, 예측 오차 검증<br>
<b>결과</b> 미학습 배치 39개 셀 중 38개의 과대 예측 확인<br><br>
<a href="https://github.com/ZNU1/ess-battery-project">코드 보기</a> | <a href="https://znu1.github.io/?p=ess#ess">포트폴리오에서 보기</a>
<details>
<summary>자세히 보기</summary>
<br>
<b>한 일</b>
<ul><li><b>배치별 데이터 분석</b>: 배치 간 입력 분포 차이를 확인</li><li><b>오차 방향 검증</b>: 평균 지표(MAPE)만으로는 드러나지 않는 편향을 배치별 분해로 확인. Batch 2는 39개 셀 중 38개가 과대 예측</li><li><b>결론 문서화</b>: 미학습 배치 적용 시 보정이 필요하다는 결론과 분석의 한계를 README로 정리</li></ul>
<b>세부 결과</b>
<ul><li>배치별 오차율(MAPE) Batch 3 13.25%, Batch 2 26.17%</li></ul>
<b>기술</b> Python, pandas, scikit-learn
</details>
</td>
</tr>
</table>

## 기술

| 분야 | 프로젝트에서 사용 |
|---|---|
| AI, LLM | LangGraph, LangChain, RAG, 프롬프트 설계, OpenAI API |
| 프론트엔드 | React, TypeScript, Vite |
| 백엔드 | Python, FastAPI |
| 데이터 | PostgreSQL, SQL, pandas |
| 배포, 운영 | Git, Docker |

<details>
<summary>SKALA 실습으로 학습한 기술</summary>
<br>

| 분야 | 실습으로 학습 |
|---|---|
| AI, LLM | MCP, SSE 스트리밍, sLLM 파인튜닝, Spring AI |
| 프론트엔드 | Vue 3, HTML, CSS, JavaScript |
| 백엔드 | Java, Spring Boot, MSA |
| 데이터 | scikit-learn, PyTorch, Keras, MariaDB |
| 배포, 운영 | Kubernetes, Helm, Jenkins, ArgoCD, MLflow, KServe |

</details>

## 자격

| 자격 | 취득 |
|---|---|
| 빅데이터분석기사 | 2025.07 |
| SQLD | 2025.04 |
| ADsP | 2025.03 |
| 정보처리기사 | 2024.06 |

<details>
<summary>그 외 자격 8개</summary>
<br>

| 자격 | 취득 |
|---|---|
| TOEIC Speaking IM3 | 2026.10 |
| 한국사능력검정 1급 | 2025.10 |
| 컴퓨터활용능력 1급 | 2022.09 |
| 전산회계 1급 | 2022.08 |
| 전산세무 2급 | 2022.08 |
| 위험물기능사 | 2016.12 |
| 생산자동화기능사 | 2016.09 |
| 전기기능사 | 2015.12 |

</details>

## 경력과 학력

| 기간 | 내용 |
|---|---|
| 2026.07 ~ 2026.12 | SKALA 4기, AI 서비스 개발 과정 |
| 2023.08 ~ 2025.05 | 현대자동차, 도장3부 생산라인 |
| 2023.03 ~ 2025.02 | 한국방송통신대학교 컴퓨터과학과 졸업, 평점 3.9 / 4.5 |
| 2018.03 ~ 2021.11 | 삼성SDI, 생산설비 운영 및 유지보수 |
