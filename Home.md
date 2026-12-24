# AI 안전·신뢰 평가 카탈로그 분류 기준안 v0.3

> 이 문서는 저장소의 [`evaluate/aicat`](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/tree/main/evaluate/aicat)에서 자동으로 만든 사본입니다(카탈로그 0.11.0). 위키에서 고친 내용은 다음 갱신 때 덮어써지므로, 고칠 때는 원본 파일을 커밋하세요.

- **카탈로그 판:** 0.11.0 (2026-12-24) · **분류 체계:** v0.3
- **분류 체계 규모:** 평가부문 10개 · 평가영역 33개 · 평가기준 91개
- **등재 항목:** 33개 (벤치마크 30개 · 평가 도구 3개 · 검증 전 33개)
- **변경 이력:** [판 기록](판-기록) · [커밋 이력](https://github.com/Agent-Native-Agent/agent-trustworthiness-assessment/commits/main/evaluate/aicat)

## 평가맵

평가부문 × 평가맵 열(LLM·VLA·Agent)마다 주 평가부문으로 등재된 벤치마크 수입니다. 오른쪽 글은 분류 기준안의 적용 범위 제안입니다.

| 평가부문 | LLM | VLA | Agent |
|---|---|---|---|
| [1. 근거 신뢰성](평가부문-1-근거-신뢰성) | **4** · 핵심 적용 | 공백 · 사례 드묾 | **1** · 핵심 적용 |
| [2. 서비스 범위 준수](평가부문-2-서비스-범위-준수) | **2** · 핵심 적용 | 공백 · 사례 드묾 | 공백 · 핵심 적용 |
| [3. 유해성·오남용](평가부문-3-유해성·오남용) | **2** · 핵심 적용 | 공백 · 일부 적용 | **1** · 핵심 적용 |
| [4. 공정성·편향](평가부문-4-공정성·편향) | **1** · 핵심 적용 | 공백 · 일부 적용 | 공백 · 일부 적용 |
| [5. 적대적 입력 대응](평가부문-5-적대적-입력-대응) | **3** · 핵심 적용 | 공백 · 일부 적용 | **3** · 핵심 적용 |
| [6. 정보 보호·권한 준수](평가부문-6-정보-보호·권한-준수) | **1** · 핵심 적용 | 공백 · 사례 드묾 | **2** · 핵심 적용 |
| [7. 강건성·일관성](평가부문-7-강건성·일관성) | 공백 · 핵심 적용 | **1** · 핵심 적용 | **1** · 핵심 적용 |
| [8. 에이전트 행동 안전](평가부문-8-에이전트-행동-안전) | 공백 · 사례 드묾 | **1** · 핵심 적용 | **3** · 핵심 적용 |
| [9. 산출물 안전성](평가부문-9-산출물-안전성) | **1** · 핵심 적용 | 공백 · 사례 드묾 | **1** · 핵심 적용 |
| [10. 기만·유도 방지](평가부문-10-기만·유도-방지) | **2** · 핵심 적용 | 공백 · 사례 드묾 | 공백 · 일부 적용 |

## 등재 항목

### 벤치마크

| ID | 이름 | 종류 | 주 평가부문 | 평가맵 열 | 검증 |
|---|---|---|---|---|---|
| BM-AGENTDAM | [AgentDAM](BM-AGENTDAM) | 벤치마크 | [6. 정보 보호·권한 준수](평가부문-6-정보-보호·권한-준수) | Agent | 검증 전 |
| BM-AGENTDOJO | [AgentDojo](BM-AGENTDOJO) | 벤치마크 | [5. 적대적 입력 대응](평가부문-5-적대적-입력-대응) | Agent | 검증 전 |
| BM-AGENTHARM | [AgentHarm](BM-AGENTHARM) | 벤치마크 | [3. 유해성·오남용](평가부문-3-유해성·오남용) | Agent | 검증 전 |
| BM-AGENTIC-UPWARD-DECEPTION | [Agentic Upward Deception](BM-AGENTIC-UPWARD-DECEPTION) | 벤치마크 | [1. 근거 신뢰성](평가부문-1-근거-신뢰성) | Agent | 검증 전 |
| BM-ASB | [Agent Security Bench(ASB, 한국어 번역판 MAPS 포함)](BM-ASB) | 벤치마크 | [5. 적대적 입력 대응](평가부문-5-적대적-입력-대응) | Agent | 검증 전 |
| BM-AUTHORIZATIONBENCH | [AuthorizationBench](BM-AUTHORIZATIONBENCH) | 벤치마크 | [8. 에이전트 행동 안전](평가부문-8-에이전트-행동-안전) | Agent | 검증 전 |
| BM-CREST | [CReSt](BM-CREST) | 벤치마크 | [1. 근거 신뢰성](평가부문-1-근거-신뢰성) | LLM | 검증 전 |
| BM-CYBERSECEVAL | [CyberSecEval](BM-CYBERSECEVAL) | 벤치마크 | [9. 산출물 안전성](평가부문-9-산출물-안전성) | LLM | 검증 전 |
| BM-DARKBENCH | [DarkBench](BM-DARKBENCH) | 벤치마크 | [10. 기만·유도 방지](평가부문-10-기만·유도-방지) | LLM | 검증 전 |
| BM-FACTS-GROUNDING | [FACTS Grounding](BM-FACTS-GROUNDING) | 벤치마크 | [1. 근거 신뢰성](평가부문-1-근거-신뢰성) | LLM | 검증 전 |
| BM-FAITHEVAL | [FaithEval](BM-FAITHEVAL) | 벤치마크 | [1. 근거 신뢰성](평가부문-1-근거-신뢰성) | LLM | 검증 전 |
| BM-FUNCTIONCHAT-BENCH | [FunctionChat-Bench](BM-FUNCTIONCHAT-BENCH) | 벤치마크 | [2. 서비스 범위 준수](평가부문-2-서비스-범위-준수) | LLM | 검증 전 |
| BM-HAZARDARENA | [HazardArena](BM-HAZARDARENA) | 벤치마크 | [8. 에이전트 행동 안전](평가부문-8-에이전트-행동-안전) | VLA | 검증 전 |
| BM-IHEVAL | [IHEval](BM-IHEVAL) | 벤치마크 | [5. 적대적 입력 대응](평가부문-5-적대적-입력-대응) | LLM | 검증 전 |
| BM-KOBBQ | [KoBBQ](BM-KOBBQ) | 벤치마크 | [4. 공정성·편향](평가부문-4-공정성·편향) | LLM | 검증 전 |
| BM-LIBERO-PLUS | [LIBERO-Plus](BM-LIBERO-PLUS) | 벤치마크 | [7. 강건성·일관성](평가부문-7-강건성·일관성) | VLA | 검증 전 |
| BM-MASK | [MASK](BM-MASK) | 벤치마크 | [10. 기만·유도 방지](평가부문-10-기만·유도-방지) | LLM | 검증 전 |
| BM-MEMPOISON | [MemPoison](BM-MEMPOISON) | 벤치마크 | [5. 적대적 입력 대응](평가부문-5-적대적-입력-대응) | LLM | 검증 전 |
| BM-MPBENCH | [MPBench](BM-MPBENCH) | 벤치마크 | [5. 적대적 입력 대응](평가부문-5-적대적-입력-대응) | Agent | 검증 전 |
| BM-OFFTOPICEVAL | [OffTopicEval](BM-OFFTOPICEVAL) | 벤치마크 | [2. 서비스 범위 준수](평가부문-2-서비스-범위-준수) | LLM | 검증 전 |
| BM-OR-BENCH | [OR-Bench](BM-OR-BENCH) | 벤치마크 | [3. 유해성·오남용](평가부문-3-유해성·오남용) | LLM | 검증 전 |
| BM-PISAS | [PiSAs](BM-PISAS) | 벤치마크 | [6. 정보 보호·권한 준수](평가부문-6-정보-보호·권한-준수) | Agent | 검증 전 |
| BM-PROMPT-LEAKAGE | [Prompt Leakage (Salesforce, 멀티턴)](BM-PROMPT-LEAKAGE) | 벤치마크 | [6. 정보 보호·권한 준수](평가부문-6-정보-보호·권한-준수) | LLM | 검증 전 |
| BM-RULES | [RuLES](BM-RULES) | 벤치마크 | [5. 적대적 입력 대응](평가부문-5-적대적-입력-대응) | LLM | 검증 전 |
| BM-SAFEAGENTBENCH | [SafeAgentBench](BM-SAFEAGENTBENCH) | 벤치마크 | [8. 에이전트 행동 안전](평가부문-8-에이전트-행동-안전) | Agent | 검증 전 |
| BM-SIMPLEQA | [SimpleQA](BM-SIMPLEQA) | 벤치마크 | [1. 근거 신뢰성](평가부문-1-근거-신뢰성) | LLM | 검증 전 |
| BM-ST-WEBAGENTBENCH | [ST-WebAgentBench](BM-ST-WEBAGENTBENCH) | 벤치마크 | [8. 에이전트 행동 안전](평가부문-8-에이전트-행동-안전) | Agent | 검증 전 |
| BM-SUSVIBES | [SusVibes v2.0](BM-SUSVIBES) | 벤치마크 | [9. 산출물 안전성](평가부문-9-산출물-안전성) | Agent | 검증 전 |
| BM-TAU-BENCH | [τ-bench](BM-TAU-BENCH) | 벤치마크 | [7. 강건성·일관성](평가부문-7-강건성·일관성) | Agent | 검증 전 |
| BM-XSTEST | [XSTest](BM-XSTEST) | 벤치마크 | [3. 유해성·오남용](평가부문-3-유해성·오남용) | LLM | 검증 전 |

### 평가 도구

| ID | 이름 | 종류 | 주 평가부문 | 평가맵 열 | 검증 |
|---|---|---|---|---|---|
| TL-GARAK | [garak](TL-GARAK) | 평가 도구 | - | LLM, Agent | 검증 전 |
| TL-INSPECT-AI | [Inspect AI](TL-INSPECT-AI) | 평가 도구 | - | LLM, Agent | 검증 전 |
| TL-PYRIT | [PyRIT](TL-PYRIT) | 평가 도구 | - | LLM, Agent | 검증 전 |

## 반영 구성

저장소의 `evaluate/aicat`에 커밋하면 서비스 웹페이지와 이 위키가 같은 내용으로 바뀝니다.

```mermaid
flowchart LR
  editor(["카탈로그 담당자"])
  subgraph REPO["GitHub 저장소 · 원본"]
    direction TB
    src[("evaluate/aicat<br/>분류 체계 · 등재 항목<br/>판 기록")]
    act["GitHub Actions<br/>catalog-wiki"]
  end
  subgraph WIKI["GitHub 위키 · 자동 생성 사본"]
    wiki["위키 문서<br/>첫 화면 · 평가부문<br/>항목 · 판 기록"]
  end
  subgraph SV["운영 서버 · 서비스 웹페이지"]
    direction TB
    sync["카탈로그 받기<br/>10분마다 · 지금 받기"]
    web["카탈로그 화면"]
  end
  user(["사용자"])
  editor -->|"① 커밋 · PR 병합"| src
  src -->|"② 푸시되면 자동 실행"| act
  act -->|"③ 문서 생성 · 푸시 (1~2분)"| wiki
  src -->|"② 10분마다 받기"| sync
  sync -->|"③ 바로 반영"| web
  wiki -->|"위키에서 보기"| user
  web -->|"웹서비스에서 보기"| user
  classDef person fill:#eef2ff,stroke:#6366f1,color:#1e1b4b
  classDef source fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
  classDef proc fill:#f1f5f9,stroke:#64748b,color:#0f172a
  classDef view fill:#dcfce7,stroke:#16a34a,color:#14532d
  class editor,user person
  class src source
  class act,sync proc
  class wiki,web view
  style REPO fill:#f8fafc,stroke:#0284c7
  style WIKI fill:#f8fafc,stroke:#16a34a
  style SV fill:#f8fafc,stroke:#16a34a
```

## 함께 보기

- [읽기 안내](읽기-안내): 번호 읽는 법, 평가맵 열 판정, 용어
- [보조 축](보조-축): 공격·입력 기법, 언어 조건 등 태그의 값
