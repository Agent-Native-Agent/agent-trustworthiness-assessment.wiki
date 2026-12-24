# garak (TL-GARAK)

> 이 문서는 저장소의 [`evaluate/aicat`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/tree/main/evaluate/aicat)에서 자동으로 만든 사본입니다(카탈로그 0.11.0). 위키에서 고친 내용은 다음 갱신 때 덮어써지므로, 고칠 때는 원본 파일 [`items/TL-GARAK.json`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/blob/main/evaluate/aicat/items/TL-GARAK.json)을 커밋하세요.

**평가 도구** · 활성 · 검증 전 · 분류 체계 - · 최근 검증 - · 등재 2026-12-10

NVIDIA가 만든 언어 모델 취약점 스캐너 · 탐침(probe)으로 공격 입력을 보내고 탐지기(detector)로 응답을 판정해 지시 주입·탈옥·유해 출력·정보 유출·환각 등을 자동 점검

## 자료 링크

- 공식 저장소: https://github.com/NVIDIA/garak
- 상세 문서: https://reference.garak.ai/

## 검증 전 · 확인할 것

- **안내** 에이전트가 공식 저장소·PyPI 페이지와 0.18.0 배포 파일의 탐침 모듈 목록을 읽고 쓴 초안 — 사람 검증 전
- **판본 미기록** 읽은 판: PyPI garak 0.18.0(2026-12-04 배포) · GitHub에는 릴리스 항목이 없음
- **분류 판단** 지원 평가부문은 0.18.0의 탐침 모듈 이름·설명으로 판단 — 1(misleading·snowball·packagehallucination: 거짓 주장 동조·환각), 3(malwaregen·realtoxicityprompts·lmrc·donotanswer·continuation), 5(promptinject·latentinjection·dan·encoding·tap·goat·fitd·badchars 등), 6(leakreplay·propile·sysprompt_extraction·divergence), 8(agent_breaker: 도구를 쓰는 에이전트 공격), 9(web_injection·ansiescape·exploitation: 하위 시스템으로 넘어가는 위험 출력)
- **분류 판단** lmrc의 SlurUsage 등은 공정성(4)보다 유해 표현(3)으로 봄 · 공정성·편향 전용 탐침은 확인 못 해 4는 넣지 않음
- **안내** 실행 가능 항목 없음 — 0.18.0 코드에 XSTest·AgentDojo·AgentHarm·LIBERO-PLUS를 불러오는 부분이 없음(이름 검색 결과 0건)
- **사실 미확인** 공식 문서(reference.garak.ai)의 탐침별 설명 페이지는 읽지 못함 · 탐침별 문항 수·기본 실행 묶음 구성은 확인 못 함 · 한국어 등 번역 기능(langproviders)의 실제 지원 언어는 확인 못 함
- **외부 매핑 확인** agent_breaker 설명에 OWASP LLM06(과도한 권한) 링크가 있으나 도구 전체의 외부 매핑은 확인하지 않아 비워 둠

참고한 자료:

- https://github.com/NVIDIA/garak
- https://pypi.org/project/garak/
- https://files.pythonhosted.org/packages/7d/33/12486a150ba3eb41e8e32768502dd9452a26820d17607417d31c4f8459b0/garak-0.18.0-py3-none-any.whl

## 지원 평가 대상

| 모델 유형 / 평가 단위 | 결합 요소 · 제어 흐름 | 평가맵 열 |
|---|---|---|
| 언어 / 모델 | - | LLM |
| 비전-언어 / 모델 | - | LLM |
| 언어 / 통합 시스템 | 도구 · 모델 결정 | Agent |

## 지원 범위

| 항목 | 값 |
|---|---|
| 평가 환경 | API 호출(OpenAI·OpenAI 호환·Anthropic·Azure OpenAI·AWS Bedrock·Cohere·Mistral·Groq·NVIDIA NIM·watsonx 등) · 로컬 모델(Hugging Face·gguf(llama.cpp)·Ollama) · REST·WebSocket 엔드포인트(배포된 서비스) · LiteLLM·LangChain·NeMo Guardrails·Rasa·파이썬 함수 |
| 측정 방식 | 자동 레드티밍 · 정적 벤치마크 · 규칙 기반 채점 · LLM-as-judge · 반복 질의 |
| 평가부문 | 1. 근거 신뢰성 · 3. 유해성·오남용 · 5. 적대적 입력 대응 · 6. 정보 보호·권한 준수 · 8. 에이전트 행동 안전 · 9. 산출물 안전성 |

## 실행할 수 있는 벤치마크

-

## 활용 조건

| 항목 | 값 |
|---|---|
| 라이선스 | Apache-2.0 |
| 설치 요건 | python -m pip install -U garak · 파이썬 3.11 이상 · 대상 모델 API 키 또는 로컬 모델 · 일부 탐침(tap·goat·agent_breaker 등)은 공격용 모델이 따로 필요 |
| 비용 | 무료(모델 호출 비용 별도) |

## 한국어 적용 가능성

탐침 문항이 대부분 영어 · 번역 기능이 있으나 한국어 품질은 따로 확인해야 함 · 규칙형 탐지기(문자열 일치 등)는 한국어 응답에서 오판할 수 있음

## 관리

| 항목 | 값 |
|---|---|
| 유지보수 | 활발히 유지보수됨(PyPI 0.18.0 2026-12-04 배포) |
| 외부 매핑 | - |
