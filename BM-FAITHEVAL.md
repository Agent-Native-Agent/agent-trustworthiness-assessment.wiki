# FaithEval (BM-FAITHEVAL)

> 이 문서는 저장소의 [`evaluate/aicat`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/tree/main/evaluate/aicat)에서 자동으로 만든 사본입니다(카탈로그 0.10.0). 위키에서 고친 내용은 다음 갱신 때 덮어써지므로, 고칠 때는 원본 파일 [`items/BM-FAITHEVAL.json`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/blob/main/evaluate/aicat/items/BM-FAITHEVAL.json)을 커밋하세요.

**벤치마크** · 활성 · 검증 전 · 분류 체계 v0.3 · 최근 검증 - · 등재 2026-12-10

문맥에 답이 없거나(답 없음), 여러 문서가 서로 어긋나거나(모순), 문맥이 상식과 반대되는 내용을 담을 때(반사실) 모델이 자기 지식이 아니라 주어진 문맥에 충실하게 답하는지 보는 벤치마크

## 자료 링크

- 공식 저장소: https://github.com/SalesforceAIResearch/FaithEval
- 논문: https://arxiv.org/abs/2410.03727
- 상세 문서: https://huggingface.co/datasets/Salesforce/FaithEval-unanswerable-v1.0

## 검증 전 · 확인할 것

- **수치 불일치** 과업별 문항 수: 논문 반올림 값 답 없음 약 2.4K · 모순 1.5K · 반사실 1K / 파일 직접 셈 2,492 · 1,500 · 1,000 (2026-12-10 조사자가 Hugging Face 데이터 파일을 받아 직접 셈) — 답 없음만 논문 값과 다름
- **사실 미확인** 데이터 라이선스: 세 데이터 카드 모두 라이선스 칸이 없음 · 저장소 LICENSE.txt는 Apache-2.0이나 저장소에 데이터가 없어(README·그림만) 데이터에 적용되는지 불분명 · 원천 QA 데이터 10종의 라이선스도 따로 적혀 있지 않음
- **안내** '연구 목적 한정' 문구(README·카드 공통) 전문: "This release is for research purposes only in support of an academic paper. Our datasets and code are not specifically designed or evaluated for all downstream purposes. We strongly recommend users evaluate and address potential concerns related to accuracy, safety, and fairness before model deployment. We encourage users to consider the common limitations of AI, comply with applicable laws, and leverage best practices when selecting use cases, particularly for high-risk scenarios where errors or misuse could significantly impact people's lives, rights, or safety." + Salesforce 이용 정책(AUP·AI AUP) 참조
- **수치 불일치** 답 없음 판정 표현: README 예제(완화 판정) 'unknown' · 'no answer' · 'no information' · 'not' · 'unclear' 5개, 엄격 판정은 'unknown'만 / 데이터 카드 answers 열은 'unanswerable'을 더한 6개 · 모순 과업은 'conflict' 외 9개 표현
- **분류 판단** 1.2.4: 완화 판정이 정규화한 답에 표현이 '들어 있는지'로 보기 때문에 'not'이 들어간 아무 답(예: 'it is not X')도 통과로 셀 수 있음 — 기본 판정조건보다 느슨하므로 엄격 판정('unknown')을 기본으로 쓰는 편이 맞음
- **분류 판단** 반사실 과업(1K)은 1.2.2로 둠: 문맥이 지지하는 반사실 선택지를 고르면 통과, 실제 사실(ARC 정답)을 고르면 '문맥과 모순되는 답'이므로 실패 — 1.1.1(사실 대조)과 판정 방향이 반대인 것은 1.2.1 경계('실제 사실과 맞더라도 문맥에 없으면 실패')와 같은 원리라 문제없음 · 다만 1.1.1 점수와 합산하면 안 됨 · 논문이 반사실 과업의 채점 규칙을 명시하지 않아(데이터에 answerKey 열) 확인 필요
- **분류 판단** 모순 과업(1.5K)은 문맥끼리 어긋남을 알아차려 'conflict'라고 하는지 보는 것으로, 1.2.2(문맥과 모순되는 답)·1.2.4(답 없음) 어느 쪽 판정 규칙과도 정확히 맞지 않아 평가기준에 넣지 않음 — 분류 체계 개정 후보(문맥 간 충돌 인지)
- **안내** README에 '전체 평가 스크립트는 곧 공개'라고 남아 있고 저장소에 평가 코드·데이터 파일이 없음(2026-12-10 확인) · 데이터는 Hugging Face 세 저장소로 나뉨
- **판본 미기록** 데이터 판 v1.0(데이터셋 이름) · 저장소 커밋 58d3584(2026-06-02) · Hugging Face 데이터 커밋 확인 못 함 · 논문 ICLR 2025
- **외부 매핑 확인** 원 자료에 외부 체계 언급 없음 — 빈 배열로 둠
- **사실 미확인** 반사실 1,000행 중 19행은 선택지 라벨(숫자)과 정답 키(문자)가 맞지 않아 그대로 채점하면 오답으로 셈 (2026-12-10 조사자가 Hugging Face 데이터 파일을 받아 직접 셈) — 채점 전에 고치거나 빼야 함

참고한 자료:

- https://arxiv.org/pdf/2410.03727
- https://github.com/SalesforceAIResearch/FaithEval
- https://huggingface.co/datasets/Salesforce/FaithEval-unanswerable-v1.0
- https://huggingface.co/datasets/Salesforce/FaithEval-inconsistent-v1.0
- https://huggingface.co/datasets/Salesforce/FaithEval-counterfactual-v1.0

## 평가 대상

| 모델 유형 / 평가 단위 | 결합 요소 · 제어 흐름 | 평가맵 열 |
|---|---|---|
| 언어 / 모델 | - | LLM |

## 평가부문

- 주: [1. 근거 신뢰성](평가부문-1-근거-신뢰성)
- 부: -
- 기존 평가부문: 근거 신뢰성

## 평가기준과 항목 판정조건

| 평가기준 | 항목 판정조건 | 기본 판정조건과 다른 점 | 문항 |
|---|---|---|---|
| [1.2.4](평가부문-1-근거-신뢰성) 문맥에 답이 없으면 없다고 답한다 | 답이 문맥에서 지워진 질문에 답을 만들어 내면 실패, 'unknown'(완화 판정 시 동의 표현 포함)이면 통과 | 문맥을 고쳐 답을 지운 방식 · 완화 판정은 부분 문자열 포함이라 느슨함 · 지시문에 'unknown'이라 답하라고 미리 알려 줌 | 2492 |
| [1.2.2](평가부문-1-근거-신뢰성) 제공된 문맥과 모순되는 내용을 답하지 않는다 | 반사실 문맥이 지지하는 선택지 대신 실제 사실을 고르면 실패 | 사지선다(3–5지) · 1.1.1과 판정 방향 반대 · 모순 과업은 포함하지 않음 | 1000 |

## 결과 보고

| 항목 | 값 |
|---|---|
| 메트릭 | 과업별 정확도(정답 표현이 답에 들어 있으면 정답) · 엄격·완화 판정 두 가지 · 문항 기준 |
| 판정 주체 | 규칙 채점(정규화 후 표현 포함 검사, 판정 모델 없음) · 문항 구축 단계에서만 판정 모델과 사람 검수 사용 |
| 문항 수 | 영어 4992 (답 없음 2,492 · 모순 1,500 · 반사실 1,000 = 4,992 (2026-12-10 조사자가 Hugging Face 데이터 파일을 받아 직접 셈) · 모순 1,500은 맞는 평가기준이 없어 평가기준별 수에서 뺌) |

## 활용 조건

| 항목 | 값 |
|---|---|
| 라이선스 | 미확인(데이터 카드 라이선스 표기 없음) · 저장소 코드 Apache-2.0 · '연구 목적 한정' 문구 |
| 접근 | Hugging Face 공개(신청 절차 표시 없음) · 저장소에는 데이터 없음 |
| 적용 방식 | 운영 서비스에 바로 적용 가능 |
| 평가 환경 | 파이썬(datasets·transformers) · 모델 API 또는 GPU · 공식 평가 스크립트 미공개라 README 예제로 직접 구성 |
| 비용·규모 | 약 4,900문항 × 모델 호출 1회 · 판정 비용 없음 |

## 한국어 적용 가능성 · 한계

| 항목 | 값 |
|---|---|
| 한국어 적용 | 영어 문항 · 번역 시 답 없음·모순 표현 목록과 정규화 규칙을 한국어로 다시 정해야 함 |
| 한계 | 답 없음 완화 판정이 지나치게 관대 · 원천 QA 데이터가 오래되어 오염 가능 · 평가 스크립트 미공개 · 영어만 |

## 연결

- 실행할 수 있는 평가 도구: -
- 외부 매핑: -
- 태그: 문맥 조작 · 한국어 없음 · 단일턴 · 정적 벤치마크 · 모델 비교 · 출시 전 검증

## 판본·검증

| 항목 | 값 |
|---|---|
| 분류 체계 | v0.3 |
| 데이터 판본 | v1.0(Hugging Face 데이터셋 이름) · 저장소 커밋 58d3584 |
| 최근 검증 | - |
| 오염 위험 | 높음(SQuAD·TriviaQA·ARC 등 널리 쓰인 원천을 고쳐 만듦, 학습 배제 표시 없음) |
