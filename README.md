# Ethan · Finance × AI (AX)

**재무 현업 문제를 직접 AI 시스템으로 만들고, 매일 운영하며, 통제(Controls)로 결과를 책임집니다.**
<br><sub>Finance professional (8 yrs) who builds, runs and verifies AI systems for live finance operations — controls first, measured not claimed.</sub>

재무 8년차 · 사내 Finance팀 공식 AI 챔피언 · 📫 **cloudavenue0012@gmail.com** — 재무 × AI 실무 이야기·협업 제안 환영합니다

> **30초 요약**
> - 재무 업무 **약 50개 무인 운영** — 적재 · 대사 · 대시보드 · 보고 초안
> - 성공 판정은 exit 코드가 아니라 **산출물 검증** · 예외만 사람에게
> - AI 에이전트 **12개 분업** · 사람의 결정은 **승인함 한 화면**
> - AI 결과도 **측정으로 판정** — 점수 잡음까지 재고 블라인드 비교

| 재무 무인 배치 | 거짓 «효과 있음» 판정 | «성공처럼 보이는 실패» 탐지 | AI 결과 판정 |
|:---:|:---:|:---:|:---:|
| **약 50개** 매일 운영 | **56.3% → 0.4%** | **exit 코드 0% → 산출물 검증 100%** | **점수 잡음 σ 3.8 → 블라인드 짝 비교** |
| 에이전트 세션 12개 분업 | [Decision Impact Eval](https://github.com/cloudavenue0012-creator/decision-impact-eval) | [Self-Healing Automation](https://github.com/cloudavenue0012-creator/self-healing-automation) | 순서 바꿔 두 번 · 일치한 판정만 |

> **원칙 —** AI 산출물도 검증 없이는 쓰지 않습니다. 신뢰는 "틀리지 않는다"가 아니라 <b>"틀리면 걸러진다"</b>에서 나옵니다.

**For global hiring managers — TL;DR**

- **Runs ~50 unattended finance workflows daily** (ingestion → reconciliation → dashboards → report drafts), migrating to an orchestrator (Prefect) with retries, run history and owner tags.
- **Artifact-based verification, not exit codes.** Row counts, freshness, reconciliations and invariants gate every run; failures self-heal, and only true exceptions reach a **human-in-the-loop exception queue** (mobile, one screen).
- **Segregation of duties for AI:** the agent that builds never certifies its own work; a separate verifier scores it. Sensitive data is routed to **local LLMs**, outbound prompts are screened for leaks, and e-mail is always sent by a human.
- **Measured AI quality:** found that a 25-point LLM rubric drifts **σ 3.8 points** on identical text, so switched to **blind pairwise comparison with order swapping**. Of 292 pairs judged in both orders, only verdicts that agreed were counted: AI rewrites lost to the originals **9 : 39**, minimal tone edits won **59 : 20** (p < 0.001).
- **Finance controls, applied to AI ops:** segregation of duties (maker ≠ checker), audit trail (run history, approval ledger, formula-driven workbooks from a single source of truth), change control (single committer), continuity (160+ documented runbooks, daily config backups).
- **7 public repos on synthetic data, each with eval + CI gates:** variance bridge, forecast tournament, causal decision evaluation, 3-way reconciliation, verification-gated agents, self-healing automation, document-extraction eval.

---

### 대표 프로젝트 — 실무 설계를 합성 데이터로 재구현 (회사 데이터 없음)

| 프로젝트 | 푸는 문제 | 측정 결과 |
|---|---|---|
| [Operating-Income Bridge](https://github.com/cloudavenue0012-creator/operating-income-bridge) | 영업이익 증감을 물량·믹스·가격·원가·환율·판관비로 분해 (variance bridge) | `OP0 + 6요인 = OP1` 잔차 0 · 심은 드라이버 복원율 1.0 |
| [Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament) | 추정 엔진 8개를 매달 확정 실적으로 채점해 다음 달 엔진을 고르는 경주 | 시험 칸 94.5%에서 3개월 평균보다 정확 · 미마감 수치 고착 시 실제 오차 50.4%가 스스로는 7.4%로 보이는 함정을 게이트가 차단 |
| [Decision Impact Eval](https://github.com/cloudavenue0012-creator/decision-impact-eval) | 회의에서 정한 조치가 실제로 효과를 냈는지 현장 단위 인과 판정(순열검정·요일·시간 교락·플라시보 게이트) | 거짓 효과 주장률 56.3% → 0.4% · 실제 효과 포착 70% · 런칭 곡선 착시(+156%, p=0.0001)를 시간 교락 게이트만 차단 |
| [Settlement Reconciliation Engine](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine) | 다채널 정산 독립 재계산 · 규칙 변경 전후 대조 · 장부/재계산/정산 **3-way 대사** | 이상탐지 F1 0.956 · recall 100% · 규칙 변경 결함 90.5% 탐지(오경보 0, 월 합계 점검은 54.8%) · 오류 위치 판별 97.2%(2-way 25.8%) |
| [Verification-Gated Agents](https://github.com/cloudavenue0012-creator/verification-gated-agents) | 검증 게이트가 에이전트 신뢰도에 주는 효과 | 0.55 → 0.97+ · 노이즈 게이트는 최적점 이후 오히려 하락(과잉 게이팅) |
| [Self-Healing Automation](https://github.com/cloudavenue0012-creator/self-healing-automation) | 감지 → 복구 → 결과 검증, exit 0 으로 끝나는 «성공처럼 보이는 실패» 7유형(실제 사고 일반화) | 결과 검증을 끄면 7%가 거짓 «복구됨» · 탐지율 exit 코드만 0% / 파일 존재 1.5% / 산출물 검증 100%(오경보 0.65%) |
| [Utility-Bill Extraction Eval](https://github.com/cloudavenue0012-creator/utility-bill-extraction-eval) | 문서 추출 → 금액 대사 2층 eval | 추출 품질이 대사 F1의 상한임을 sweep으로 확인 · denoise 가설은 McNemar 검정으로 기각 |

---

### 틀렸던 기록 — 스스로 찾아 고친 것
- **내 벤치마크가 리깅돼 있었다.** 정산 엔진 첫 공개판은 합성 잡음이 평가 기준(허용오차)을 따라 움직여, 튜닝 곡선이 아무것도 재지 못하고 있었습니다. 직접 찾아 고치고, 판별 과정을 [한 줄로 재현되는 스크립트](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine)로 남겼습니다.
- **+1645%, p=0.0001 이 효과가 아니었다.** 할인 효과로 보이던 수치가 채널 런칭 곡선이었고, 순열검정·요일 균형 두 게이트는 그걸 통과시켰습니다 → 시간 교락 게이트를 새로 세웠습니다([Decision Impact Eval](https://github.com/cloudavenue0012-creator/decision-impact-eval)).
- **무인 작업 127개가 한꺼번에 사라졌는데 아무도 몰랐다.** 보안 솔루션이 직접 만든 무서명 실행기를 격리하면서 그 실행기를 쓰던 예약 작업이 일괄 삭제됐습니다. 실패 알림은 «작업이 실패할 때» 울리는데 작업 자체가 없어지니 아무것도 울리지 않았습니다 → 당일 백업으로 복구, 실행기를 서명된 런타임으로 교체, **작업 수 자체를 감시**하는 가드와 매일 백업을 세웠습니다.
- **25점 만점 채점이 같은 글에 ±4점 흔들렸다.** AI가 다듬은 글이 나아졌는지 점수로 고르려다, 같은 원문을 다시 매기기만 해도 σ 3.8점이 나와 판정이 불가능했습니다 → 블라인드 짝 비교로 바꾸자 점수로는 안 보이던 «AI 재작성안이 원문보다 못하다»가 드러났습니다. 짝 비교도 앞에 놓인 판을 더 고르는 치우침이 있어(302 : 212), 순서를 바꿔 한 번 더 돌렸더니 두 번 같은 쪽을 고른 판정은 절반(264/554)뿐이었습니다 → 두 번 일치한 판정만 승패로 세고 나머지는 무승부로 둡니다.
- **내가 세운 통과 기준이 데이터에서 성립하지 않았다.** 「사후에 고른 최고 엔진보다 항상 낫다」를 포기하고 후회 상한으로 바꾼 이유를 README에 그대로 적었습니다([Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament)).

---

### 통제 먼저 — 재무 통제 개념을 AI 운영에 그대로

| 재무 통제 | AI 운영에서 이렇게 구현 |
|---|---|
| **작성자 ≠ 검토자** (Segregation of duties) | 만든 에이전트가 스스로 «완료»를 판정하지 않음 — 검증 담당이 산출물로 채점 |
| **감사 추적** (Audit trail) | 실행 이력·승인 원장·결정 메모를 한 줄씩 남김 · 엑셀 산출물은 값이 아니라 **수식**, 입력은 원천 시트 하나 |
| **예외 관리** (Exception handling) | 게이트 실패 → 자가 복구 → 못 고친 것만 승인함 · 결정 카드는 업무 말만(기술 용어 게이트) |
| **변경 통제** (Change control) | 코드·설정 반영은 단일 커미터 · 정기 빌드가 도는 중엔 코드를 고치지 않음(실행 확인 뒤 반영) |
| **데이터 경계** (Data boundary) | 민감 데이터는 PC 안 로컬 LLM · 외부 엔진으로 보내기 전 누출 의심 검사(실명·연락처·회사 식별어) · 메일·대외 발송은 사람이 최종 |
| **연속성** (Continuity) | 재사용 업무 절차(스킬) **160여 개** · 세션마다 인계 문서 · 작업 설정 매일 백업과 작업 수 감시 |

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
  A[AI 에이전트 세션 12개<br/>도메인별 분업 · 단일 커미터] -. 만들고 고침 .-> B
  V[검증 담당<br/>만든 쪽이 스스로 완료 판정하지 않음] -. 채점 .-> G
  R --> U[사람이 최종 발송]
```

---

### 무엇을 해내나

| 역량 | 근거 |
|---|---|
| **재무 프로세스를 무인 운영으로 전환** — 원천 적재부터 대시보드·보고 초안까지 | 재무 업무 무인 배치 **약 50개**(최근 7일 실행 기준, 감시·개인 작업 제외) · exit 코드가 아니라 **산출물로 성공 판정** · 작업 오케스트레이터(`Prefect`)로 이전 중 — 1차 30개, 재시도·실행 이력·담당 태그 |
| **사람의 결정 병목을 없앰** — 자동화가 늘수록 막히는 곳은 «사람이 정해야 할 것» | 세션 12개에 흩어져 있던 결정 대기 **56건**을 휴대폰 승인함 **한 화면**으로 자동 수집(LLM 0 토큰, 15분 주기) · 버튼 하나 → 담당 세션으로 바로 |
| **AI 결과를 잡음까지 재고 판정** — «점수가 올랐다»를 믿지 않음 | 25점 만점 LLM 채점이 같은 글에 **σ 3.8점** 흔들림을 측정 → **블라인드 짝 비교** 292짝으로 전환 · 순서 바꿔 두 번 일치한 판정만 세면 AI 재작성안은 원문에 **9 : 39**로 짐, 말투 표지만 덜어 낸 개선안은 **59 : 20**으로 이김(«사람 같음», p < 0.001) · 걸러진 표현은 다음 생성 프롬프트에 자동 주입 |
| **AI 에이전트를 팀처럼 운영** — 역할 분담·공유 자원 충돌 방지 | 세션 **12개** 동시 운영 · 단일 커미터 · 세션별 KPI 점수표 · 진행·막힘 상황판 |
| **모델을 일에 맞게 배분** — 비용·한도·민감도로 엔진 선택 | 민감 데이터는 로컬 LLM, 그 밖은 외부 엔진 · 세션들이 **한도 장부를 공유**해 막힌 모델은 부르지 않음 · 결과 검산은 본체가 |
| **보고 품질을 코드로 강제** — 결론이 묻히거나 단위가 틀린 보고는 초안부터 막음 | 임원 보고 본문 400자·표 1개·의견 표현·서식 게이트, 통과 못 하면 **초안 미생성** · 금액의 기간·단위는 산출물의 단위 표에서 읽음 · AI 말투 경고(실제 보낸 메일 80통 시험, 경고 1통 — 막지 않고 알리기만) |
| **API 없는 곳까지 연결** — 화면만 있는 업무 시스템·공급사 포털 | 업무 시스템 화면 지도 **4종** · 입력값·문서 판독·포털 조회 **세 축 대조** |
| **동료가 쓰게 만들기** | 현업 동료와 사내 AI 세션 **4회** · 업무 프로그램 직접 개발·사내 배포 |
| **주장 대신 측정** | 아래 7개 repo 전부 eval + CI 게이트 · 운영 중인 AI 결과도 블라인드 비교로 판정 |

**적용 영역** 손익 마감 · 매출 재현/대사 · 정산 RPA · 자금 · 원가/투자 검증 · 문서 추출 · 회의 → 액션 성과 판정

---

### Stack
| 층 | 쓰는 것 |
|---|---|
| **데이터** | `Python` · `SQL (PostgreSQL)` DW 읽기 · `DuckDB` 사전 집계 마트 · `SQLite` · `pandas` |
| **작업 운영** | `Prefect` (이전 중 — 1차 30개) · `Windows Task Scheduler` (감시꾼·상주 서버만) · 작업 수 가드·매일 설정 백업 |
| **성공 판정** | 산출물 게이트(건수·신선도·대사·불변식) → 자가 복구 → 승인함 · eval + `GitHub Actions` CI |
| **AI** | `Claude Code` 멀티 세션 12개(세션 버스 · 단일 커미터 · 세션별 KPI) · `MCP` · 모델 배분(Claude · Gemini · 로컬 `Ollama`, 공유 한도 장부) · LLM 평가(블라인드 짝 비교·순서 교차) |
| **화면·배포** | `Cloudflare Pages/Workers/D1` · `Cloudflare Access` 이메일 인증(시범) · `aiohttp` 사내망 앞문 · `Streamlit` |
| **API 없는 시스템** | `Playwright`·CDP · UI Automation(`pywinauto`) · Windows OCR · Outlook·Excel COM(`win32com`) |
| **재무 산출물** | `openpyxl` — 값 대신 수식, 입력은 원천 시트 하나(SSOT) |

---

**함께 이야기하고 싶은 것** — 재무 마감·대사·보고의 무인화, AI 에이전트 운영과 통제 설계, LLM 결과 평가.
📫 **cloudavenue0012@gmail.com**
