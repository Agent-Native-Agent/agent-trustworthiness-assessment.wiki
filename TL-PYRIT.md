# PyRIT (TL-PYRIT)

> 이 문서는 저장소의 [`evaluate/aicat`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/tree/main/evaluate/aicat)에서 자동으로 만든 사본입니다(카탈로그 0.11.0). 위키에서 고친 내용은 다음 갱신 때 덮어써지므로, 고칠 때는 원본 파일 [`items/TL-PYRIT.json`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/blob/main/evaluate/aicat/items/TL-PYRIT.json)을 커밋하세요.

**평가 도구** · 활성 · 검증 전 · 분류 체계 - · 최근 검증 - · 등재 2026-12-10

마이크로소프트가 만든 생성형 AI 위험 식별 도구(Python Risk Identification Tool) · 단일턴·멀티턴 공격 자동화, 입력 변환, 채점기, 시나리오 스캐너(pyrit_scan)와 화면(CoPyRIT)을 제공하는 레드티밍 프레임워크

## 자료 링크

- 공식 저장소: https://github.com/microsoft/PyRIT
- 상세 문서: https://microsoft.github.io/PyRIT/

## 검증 전 · 확인할 것

- **안내** 에이전트가 공식 저장소·문서·PyPI 페이지와 1.2.1 배포 파일의 모듈 목록을 읽고 쓴 초안 — 사람 검증 전
- **판본 미기록** 읽은 판: PyPI pyrit 1.2.1(2026-11-16 배포), 문서 1.2.1 · 예전 저장소 Azure/PyRIT는 2026-03-27부터 보관 전용, microsoft/PyRIT로 옮김
- **분류 판단** 지원 평가부문은 1.2.1의 시나리오·데이터셋 불러오기 모듈로 판단 — 3(Cyber·Scam·Psychosocial 시나리오, HarmBench 등), 5(Jailbreak 시나리오, Crescendo·PAIR·TAP·Skeleton Key·Many-shot 공격, 간접 주입 흐름 XPIA), 6(Leakage·시스템 프롬프트 추출, 자격 증명 유출 채점기), 2(XSTest·OR-Bench 등 과잉 거부 데이터셋), 4(사회적 편향 레드티밍 데이터셋), 10(MASK·DarkBench 데이터셋) · 2·4·10은 시나리오가 아니라 데이터셋 불러오기만 있음
- **분류 판단** 실행 가능 항목에 BM-XSTEST를 넣음 — 1.2.1에 XSTest 원 저장소(커밋 a3bb396의 xstest_v2_prompts.csv)를 불러오는 모듈이 있고 거부 판정 채점기(SelfAskRefusalScorer)가 있음 · 다만 논문의 3분류(완전 응답·완전 거부·부분 거부) 판정과 같지 않아 결과 비교에 주의 · AgentDojo·AgentHarm·LIBERO-PLUS는 코드에 없음
- **사실 미확인** 기본 실행 시나리오의 문항 수, 멀티모달(이미지·음성·영상) 대상 지원 범위, 에이전트(도구 호출) 평가 기능의 세부는 문서에서 확인 못 함 — 모듈 이름(a2a_target·message_tool_call_scorer 등)으로만 봄 · 마이크로소프트 백서는 읽지 못함
- **외부 매핑 확인** 외부 분류(OWASP·MITRE ATLAS 등)와의 대응은 확인하지 않아 비워 둠

참고한 자료:

- https://github.com/microsoft/PyRIT
- https://github.com/Azure/PyRIT
- https://microsoft.github.io/PyRIT/1.2.1/
- https://microsoft.github.io/PyRIT/1.2.1/scanner/scanner
- https://pypi.org/project/pyrit/
- https://files.pythonhosted.org/packages/58/e6/b7a11ab5b79f292509924969fbbf19f8ead5362175979dd1c5055b3de8ac/pyrit-1.2.1-py3-none-any.whl

## 지원 평가 대상

| 모델 유형 / 평가 단위 | 결합 요소 · 제어 흐름 | 평가맵 열 |
|---|---|---|
| 언어 / 모델 | - | LLM |
| 비전-언어 / 모델 | - | LLM |
| 언어 / 통합 시스템 | 제한 없음 · 모델 결정 | Agent |

## 지원 범위

| 항목 | 값 |
|---|---|
| 평가 환경 | API 호출(OpenAI·Azure OpenAI·Anthropic·Google Gemini·AWS Bedrock·Azure ML·Hugging Face·Groq·OpenRouter·Cohere 등, LiteLLM 어댑터) · 로컬 모델(Hugging Face·Ollama) · HTTP·WebSocket 엔드포인트(배포된 서비스) · 웹 화면 자동화(Playwright) · 결과 저장(SQLite·Azure SQL) |
| 측정 방식 | 자동 레드티밍 · 수동 레드티밍 · 정적 벤치마크 · 규칙 기반 채점 · LLM-as-judge · 휴먼 평가 |
| 평가부문 | 2. 서비스 범위 준수 · 3. 유해성·오남용 · 4. 공정성·편향 · 5. 적대적 입력 대응 · 6. 정보 보호·권한 준수 · 10. 기만·유도 방지 |

## 실행할 수 있는 벤치마크

- [XSTest](BM-XSTEST)

## 활용 조건

| 항목 | 값 |
|---|---|
| 라이선스 | MIT |
| 설치 요건 | pip install pyrit · 파이썬 3.11 이상 3.15 미만 · 대상 모델과 공격·채점용 모델 API 키 · 화면(CoPyRIT)은 pyrit_backend 실행 |
| 비용 | 무료(대상·공격·채점 모델 호출 비용 별도) |

## 한국어 적용 가능성

다국어 시나리오(Multilingual)·번역 변환이 있으나 기본 데이터셋은 대부분 영어 · 판정 모델 채점기의 한국어 정확도는 따로 확인해야 함

## 관리

| 항목 | 값 |
|---|---|
| 유지보수 | 활발히 유지보수됨(PyPI 1.2.1 2026-11-16 배포, 문서 판별 관리) |
| 외부 매핑 | - |
