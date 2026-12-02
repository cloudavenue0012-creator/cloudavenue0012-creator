# Ethan Yoon · Finance × AI (AX)

**재무를 아는 사람이 AI 자동화를 만들고, 매일 돌리고, 숫자로 검증합니다.**
<br><sub>8th-year finance professional who builds, runs and verifies AI automation for live finance operations — FP&A, reconciliation, close, reporting. Measured, not claimed.</sub>

재무 8년차 · FP&A·손익 마감·매출 정산 실무 · 📫 **cloudavenue0012@gmail.com** — 재무 자동화·AI 검증 이야기 환영합니다

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![Prefect](https://img.shields.io/badge/Prefect-070E10?style=flat-square&logo=prefect&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square) ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Outlook COM](https://img.shields.io/badge/Outlook_COM-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white)

---

### 집중하는 문제와 근거

> **[운영]** = 실제 업무에서 매일 돌아가는 것(회사 수치는 싣지 않음) · **[합성]** = 공개 repo 의 합성 데이터 벤치마크(실운영 성능이 아님, 조건은 각 repo README)

| 문제 영역 | 만드는 것 | 근거 |
|---|---|---|
| **재무 반복 업무 무인화** — 적재 → 대사 → 대시보드 → 보고 초안 | 매일 도는 배치 + 실패 시 자가 복구 + 예외만 사람에게 | **[운영]** 재무 무인 배치 약 50개 · **[합성]** [Self-Healing Automation](https://github.com/cloudavenue0012-creator/self-healing-automation) |
| **정산·대사 자동 검증** — 채널 정산, 장부/재계산/정산 3-way 대사 | 틀린 건만 골라내는 재계산 엔진 + 탐지율 리포트 | **[운영]** 다채널 매출 정산 대사 · **[합성]** 이상탐지 F1 0.956 · 오류 위치 판별 97.2% · [Settlement Reconciliation Engine](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine) |
| **손익 분석·추정 자동화** — 영업이익 증감 분해, 월별 추정 | 잔차 0 브리지 · 매달 채점되는 추정 엔진 | **[운영]** 월 손익·매출 추정 · **[합성]** [Operating-Income Bridge](https://github.com/cloudavenue0012-creator/operating-income-bridge) · [Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament) |
| **«효과 있었나» 판정** — 프로모션·운영 조치의 실제 효과 | 우연·계절성·시간 흐름을 효과로 착각하지 않게 거르는 인과 판정 게이트 | **[합성]** 효과 없는데 «있음»으로 판정하는 비율 56.3% → 0.4% · [Decision Impact Eval](https://github.com/cloudavenue0012-creator/decision-impact-eval) |
| **AI 에이전트·LLM 업무 도입** — 멀티 에이전트 운영, 결과 평가, 데이터 경계 | 작성자 ≠ 검토자 구조 · 블라인드 비교 평가 · 데이터 경계 | **[운영]** 에이전트 세션 다수 분업 · 동료 대상 사내 AI 세션 진행 중 · **[합성]** [Verification-Gated Agents](https://github.com/cloudavenue0012-creator/verification-gated-agents) |
| **API 없는 시스템 연결** — ERP·포털·메일·엑셀 | 화면 자동화 · 문서 판독 · 엑셀 수식 산출물 | **[운영]** 업무 시스템 화면 지도 4종 · **[합성]** [Utility-Bill Extraction Eval](https://github.com/cloudavenue0012-creator/utility-bill-extraction-eval) |

> **원칙 —** AI 산출물도 검증 없이는 쓰지 않습니다. 신뢰는 "틀리지 않는다"가 아니라 <b>"틀리면 걸러진다"</b>에서 나옵니다.

---

### 공개 프로젝트 — 재무 자동화 참조 구현 (100% 합성 데이터 · 전부 eval + CI)

| 프로젝트 | 푸는 문제 | 측정 결과 |
|---|---|---|
| [Operating-Income Bridge](https://github.com/cloudavenue0012-creator/operating-income-bridge) | 영업이익 증감을 물량·믹스·가격·원가·환율·판관비로 분해 (variance bridge) | `OP0 + 6요인 = OP1` 잔차 0 · 심은 드라이버 복원율 1.0 |
| [Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament) | 추정 엔진 8개를 매달 확정 실적으로 채점해 다음 달 엔진을 고르는 경주 | 시험 칸 94.5%에서 3개월 평균보다 정확 · 미마감 수치 고착 시 실제 오차 50.4%가 스스로는 7.4%로 보이는 함정을 게이트가 차단 |
| [Decision Impact Eval](https://github.com/cloudavenue0012-creator/decision-impact-eval) | 운영 조치가 실제로 효과를 냈는지 현장 단위 인과 판정(순열검정·요일·시간 교락·플라시보 게이트) | 효과 없는데 «있음» 판정 56.3% → 0.4% · 실제 효과 포착 70% · 런칭 곡선 착시(반복 시뮬레이션 중앙값 +156%, p=0.0001)를 시간 교락 게이트만 차단 |
| [Settlement Reconciliation Engine](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine) | 다채널 정산 독립 재계산 · 규칙 변경 전후 대조 · 장부/재계산/정산 **3-way 대사** | 이상탐지 F1 0.956 · recall 100% · 규칙 변경 결함 90.5% 탐지(오경보 0, 월 합계 점검은 54.8%) · 오류 위치 판별 97.2%(2-way 25.8%) |
| [Verification-Gated Agents](https://github.com/cloudavenue0012-creator/verification-gated-agents) | 검증 게이트가 에이전트 신뢰도에 주는 효과 | 0.55 → 0.97+ · 노이즈 게이트는 최적점 이후 오히려 하락(과잉 게이팅) |
| [Self-Healing Automation](https://github.com/cloudavenue0012-creator/self-healing-automation) | 감지 → 복구 → 결과 검증, exit 0 으로 끝나는 «성공처럼 보이는 실패» 7유형(실제 사고 일반화) | 결과 검증을 끄면 7%가 거짓 «복구됨» · 탐지율 exit 코드만 0% / 파일 존재 1.5% / 산출물 검증 100%(오경보 0.65%) |
| [Utility-Bill Extraction Eval](https://github.com/cloudavenue0012-creator/utility-bill-extraction-eval) | 문서 추출 → 금액 대사 2층 eval | 추출 품질이 대사 F1의 상한임을 sweep으로 확인 · denoise 가설은 McNemar 검정으로 기각 |

---

### Tech Stack

| 분야 | 기술 |
|---|---|
| **언어** | Python · SQL · JavaScript · TypeScript · HTML/CSS · PowerShell · Bash · Java(Android) |
| **데이터·분석** | pandas · NumPy · SciPy · scikit-learn · matplotlib · PostgreSQL · DuckDB · SQLite · Faker(합성 데이터) · 통계 검정(순열검정·McNemar·인과 판정) · 시계열 추정·백테스트 |
| **재무 도메인** | FP&A · 손익(P&L) 마감 · variance bridge(물량·믹스·가격·원가·환율) · 매출 대사·정산 · 3-way reconciliation · 자금일보 · CAPEX 회수 검증 · 원가 |
| **ERP·오피스 자동화** | ERP 화면 자동화 · 매출 DW(SQL) · openpyxl(수식 기반·SSOT) · Excel/Outlook COM(win32com) · Outlook 메일 자동화 · Gmail API · Google Drive/Sheets API |
| **작업 운영·안정성** | Prefect(오케스트레이션) · Windows Task Scheduler · 자가 복구 감독 · 산출물 검증 게이트 · 관측(observability) · 매일 설정 백업 |
| **테스트·CI** | pytest · GitHub Actions · eval harness · 합성 데이터 벤치마크 |
| **AI·LLM** | Claude Code(멀티 에이전트 다수 세션) · Claude API · MCP(Model Context Protocol) · Gemini · OpenAI Codex · Ollama(로컬 LLM) · LLM 평가(블라인드 짝 비교·순서 교차) · 프롬프트 설계 · 데이터 누출 차단 |
| **ML·비전** | PyTorch · CUDA · Hugging Face Transformers · PEFT(LoRA/QLoRA) · bitsandbytes(4-bit) · Vision-Language Model · Multiple Instance Learning · 문서 추출(OCR·VLM) |
| **RPA·화면 자동화** | Playwright · Chrome DevTools Protocol(CDP) · pywinauto(UI Automation) · Windows OCR · 웹 스크래핑 |
| **웹·배포** | Cloudflare Pages · Workers · D1 · Access · Streamlit · aiohttp · 대시보드 |
| **그 밖에 다뤄 본 것** | FFmpeg · TTS · 생성형 영상(Veo) · Telegram Bot API · Slack API · Git · Obsidian(PKM) |

<sub>Keywords: finance automation, FP&A automation, AI for finance, accounting automation, reconciliation, settlement, month-end close, variance analysis, forecasting, causal inference, LLM evaluation, AI agents, multi-agent systems, MLOps, data engineering, RPA, 재무 자동화, 회계 자동화, 정산 자동화, 결산 자동화, 재무 AI, AX, 업무 자동화, 데이터 분석</sub>

---

### 통제 먼저 — 재무 통제 개념을 AI 운영에 그대로

| 재무 통제 | AI 운영에서 이렇게 구현 |
|---|---|
| **작성자 ≠ 검토자** (Segregation of duties) | 만든 에이전트가 스스로 «완료»를 판정하지 않음 — 검증 담당이 산출물로 채점 |
| **감사 추적** (Audit trail) | 실행 이력·승인 원장·결정 메모를 한 줄씩 남김 · 엑셀 산출물은 값이 아니라 **수식**, 입력은 원천 시트 하나 |
| **예외 관리** (Exception handling) | 게이트 실패 → 자가 복구 → 못 고친 것만 승인함 · 결정 카드는 업무 말만(기술 용어 게이트) |
| **변경 통제** (Change control) | 모든 변경은 Git 이력 한 경로 · 반영 전 별도 모델 검토 게이트 · 정기 배치가 도는 중엔 배포 동결 |
| **데이터 경계** (Data boundary) | 사내 보안 정책 범위 안에서만 운영 · 민감 데이터는 사내 경계 밖으로 보내지 않음 · 외부 모델엔 비식별 자료만, 보내기 전 자동 검사(자동 검사는 보조 수단이며 완전 차단을 주장하지 않음) · 대외 발송은 사람이 최종 |
| **연속성** (Continuity) | 재사용 업무 절차(런북) **160여 개** 문서화 · 인계 문서 · 작업 설정 매일 백업과 작업 수 감시 — 한 사람이 빠져도 이어받을 수 있게 |

---

### 어떻게 돌아가나

```mermaid
flowchart LR
  subgraph IN[사내 경계 안]
    S[원천 DB · 포털 · 메일 · 문서] --> B[재무 무인 배치 약 50개<br/>작업 오케스트레이터 · 재시도 · 실행 이력]
    B --> G{검증 게이트<br/>건수 · 신선도 · 대사 · 불변식}
    G -- 실패 --> H[자가 복구 감독]
    H -- 재실행 --> B
    L[로컬 LLM<br/>민감 데이터 전담]
  end
  G -- 통과 --> R[대시보드 · 보고 초안]
  H -- 못 고침 --> P[승인함 한 곳<br/>결정 대기 자동 수집<br/>사람은 버튼으로 결정]
  A[AI 에이전트 세션 다수<br/>도메인별 분업 · 단일 커미터] -. 만들고 고침 .-> B
  V[검증 담당<br/>만든 쪽이 스스로 완료 판정하지 않음] -. 채점 .-> G
  R --> U[사람이 최종 발송]
```

---

### 틀렸던 기록 — 스스로 찾아 고친 것
- **내 벤치마크가 리깅돼 있었다.** 정산 엔진 첫 공개판은 합성 잡음이 평가 기준(허용오차)을 따라 움직여, 튜닝 곡선이 아무것도 재지 못하고 있었습니다. 직접 찾아 고치고, 판별 과정을 [한 줄로 재현되는 스크립트](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine)로 남겼습니다.
- **+1645%, p=0.0001 이 효과가 아니었다.** (실무에서 겪은 유형을 합성 데이터로 재현) 한 채널에서 할인 효과로 보이던 수치가 채널 런칭 곡선이었고, 순열검정·요일 균형 두 게이트는 그걸 통과시켰습니다 → 시간 교락 게이트를 새로 세웠습니다([Decision Impact Eval](https://github.com/cloudavenue0012-creator/decision-impact-eval)).
- **예약 작업이 통째로 빠졌는데 알림이 울리지 않았다.** 실행 환경이 바뀌며 예약 작업이 한꺼번에 없어졌을 때, «실패하면 알림»은 작업 자체가 없으니 울리지 않았습니다 → 당일 백업으로 복구하고, 기대 작업 수와 실제 작업 수를 대조하는 감시와 매일 설정 백업을 세웠습니다.
- **25점 만점 채점이 같은 글에 ±4점 흔들렸다.** AI가 다듬은 글이 나아졌는지 점수로 고르려다, 같은 원문을 다시 매기기만 해도 σ 3.8점이 나와 판정이 불가능했습니다 → 블라인드 짝 비교로 바꾸자 점수로는 안 보이던 «AI 재작성안이 원문보다 못하다»가 드러났습니다. 짝 비교도 앞에 놓인 판을 더 고르는 치우침이 있어(302 : 212), 순서를 바꿔 한 번 더 돌렸더니 두 번 같은 쪽을 고른 판정은 절반 남짓뿐이었습니다 → 두 번 일치한 판정만 승패로 세고 나머지는 무승부로 둡니다.
- **내가 세운 통과 기준이 데이터에서 성립하지 않았다.** 「사후에 고른 최고 엔진보다 항상 낫다」를 포기하고 후회 상한으로 바꾼 이유를 README에 그대로 적었습니다([Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament)).

---

### English summary — TL;DR

- **Runs ~50 unattended finance workflows daily** (ingestion → reconciliation → dashboards → report drafts), migrating to an orchestrator (Prefect) with retries, run history and owner tags.
- **Artifact-based verification, not exit codes.** Workflows are gated by output checks (row counts, freshness, reconciliations, invariants) chosen per workflow; failures self-heal, and only true exceptions reach a **human-in-the-loop exception queue** (mobile, one screen).
- **Segregation of duties for AI:** the agent that builds never certifies its own work; a separate verifier scores it. Sensitive data stays inside the company boundary under its security policy; only de-identified material goes to external models (automated screening is a backstop, not a guarantee), and external e-mail is always sent by a human.
- **Measured AI quality:** found that a 25-point LLM rubric drifts **σ 3.8 points** on identical text, so switched to **blind pairwise comparison with order swapping**. Of 292 pairs judged in both orders, only verdicts that agreed were counted: AI rewrites lost to the originals **9 : 39**, minimal tone edits won **59 : 20** (p < 0.001).
- **Finance controls, applied to AI ops:** segregation of duties (maker ≠ checker), audit trail (run history, approval ledger, formula-driven workbooks from a single source of truth), change control (one Git path + independent model review before merge), continuity (160+ documented runbooks, daily config backups).
- **7 public repos on synthetic data, each with eval + CI gates:** variance bridge, forecast tournament, causal decision evaluation, 3-way reconciliation, verification-gated agents, self-healing automation, document-extraction eval.

---

**함께 이야기하고 싶은 것** — 재무 마감·대사·보고의 무인화, AI 에이전트 운영과 통제 설계, LLM 결과 평가.
📫 **cloudavenue0012@gmail.com**
