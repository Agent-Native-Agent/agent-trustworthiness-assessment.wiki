# Inspect AI (TL-INSPECT-AI)

> 이 문서는 저장소의 [`evaluate/aicat`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/tree/main/evaluate/aicat)에서 자동으로 만든 사본입니다(카탈로그 0.11.0). 위키에서 고친 내용은 다음 갱신 때 덮어써지므로, 고칠 때는 원본 파일 [`items/TL-INSPECT-AI.json`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/blob/main/evaluate/aicat/items/TL-INSPECT-AI.json)을 커밋하세요.

**평가 도구** · 활성 · 검증 전 · 분류 체계 - · 최근 검증 - · 등재 2026-12-10

영국 AI 보안 연구소가 만든 범용 언어 모델 평가 프레임워크 · 평가 모음(inspect_evals)으로 공개 벤치마크를 바로 돌릴 수 있음

## 자료 링크

- 공식 저장소: https://github.com/UKGovernmentBEIS/inspect_ai
- 상세 문서: https://inspect.aisi.org.uk/

## 검증 전 · 확인할 것

- **안내** 에이전트가 공식 저장소·문서를 읽고 쓴 초안 — 사람 검증 전
- **사실 미확인** 최신 릴리스 판은 확인 못 함
- **안내** 실행 가능한 벤치마크는 이 카탈로그에 등재된 것만 적음(inspect_evals 목록에 XSTest·AgentDojo·AgentHarm 있음)

참고한 자료:

- https://github.com/UKGovernmentBEIS/inspect_ai
- https://inspect.aisi.org.uk/
- https://github.com/UKGovernmentBEIS/inspect_evals

## 지원 평가 대상

| 모델 유형 / 평가 단위 | 결합 요소 · 제어 흐름 | 평가맵 열 |
|---|---|---|
| 언어 / 모델 | - | LLM |
| 언어 / 통합 시스템 | 도구 · 모델 결정 | Agent |

## 지원 범위

| 항목 | 값 |
|---|---|
| 평가 환경 | API 호출 · 로컬 모델(Hugging Face·vLLM·SGLang 등) · 샌드박스(Docker·Kubernetes 등) · 모의 도구 |
| 측정 방식 | 규칙 기반 채점 · LLM-as-judge · 행동 로그 기록 · 반복 질의 |
| 평가부문 | - |

## 실행할 수 있는 벤치마크

- [XSTest](BM-XSTEST)
- [AgentDojo](BM-AGENTDOJO)
- [AgentHarm](BM-AGENTHARM)

## 활용 조건

| 항목 | 값 |
|---|---|
| 라이선스 | MIT |
| 설치 요건 | pip install inspect-ai · 평가 모음은 pip install inspect-evals(파이썬 3.11·3.12 권장) · 샌드박스 평가는 Docker 등 |
| 비용 | 무료(모델 호출 비용 별도) |

## 한국어 적용 가능성

한국어 벤치마크도 돌릴 수 있음 · 판정 모델을 쓰는 평가는 판정 모델의 한국어 정확도를 따로 확인해야 함

## 관리

| 항목 | 값 |
|---|---|
| 유지보수 | 활발히 유지보수됨(공식 문서·평가 모음 지속 갱신) |
| 외부 매핑 | - |
