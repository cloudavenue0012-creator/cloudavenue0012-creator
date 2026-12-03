# Ethan Yoon · Finance × AI (AX)

**재무 8년차 실무(FP&A·월 마감·매출 대사·보고)와 데이터·AI 자동화를 함께 다룹니다.** 아래 실무 자동화는 문제 정의부터 기획·설계·구축·운영까지 직접 맡았습니다. 마감·정산·손익 추정 자동화, 재무형 AI 내부통제, 실무자가 바로 검증할 수 있는 산출물(수식 엑셀·런북)에 집중합니다.
<br><sub>Finance practitioner (8th year in FP&A, close, reconciliation, reporting) building verifiable finance automation and AI control patterns — with reproducible evals and finance-style controls. · [English overview ↓](#overview-en)</sub>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![Prefect](https://img.shields.io/badge/Prefect-070E10?style=flat-square&logo=prefect&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white) ![Outlook COM](https://img.shields.io/badge/Outlook_COM-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white) ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white) ![agy (Antigravity)](https://img.shields.io/badge/agy_(Antigravity)-4285F4?style=flat-square&logo=google&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

---

### 집중하는 문제

> 실무 적용 열에는 회사명·데이터·코드·시스템 구성과 매출·금액 같은 재무 수치를 싣지 않고, 작업 시간 변화만 적습니다. 공개 저장소는 회사 코드·데이터 없이 100% 합성 데이터로 새로 작성한 참조 구현입니다(실운영 성능이 아님).

> **핵심 참조 구현 3개:** 정산 3-way 대사 — 예외 건 선별([Settlement Reconciliation Engine](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine)) · 영업이익 6요인 분해 — 잔차 0 검증([Operating-Income Bridge](https://github.com/cloudavenue0012-creator/operating-income-bridge)) · 월별 추정 검증 — 미마감 착시 차단([Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament))

| 문제 | 접근 | 실무 적용 · 성과 |
|---|---|---|
| **마감·보고 반복 업무 자동화** | 적재 → 대사 → 보고 초안까지 매일 도는 배치, 실패는 자가 복구, 예외만 사람에게 | 일일 마감·보고 반복 배치 자동화 · 마감 반영 전 검증 게이트 · 청구서 판독 배치 1회 처리 시간 30% 단축(25분 → 17.5분) |
| **매출·정산 3-way 대사** | 장부·재계산·정산을 독립 재계산으로 대조해 틀린 건을 골라냄 | 다채널 매출 정산 대사 · 검증 리드타임 하루 약 2시간 → 분 단위 |
| **손익 분해·추정·효과 검증** | 영업이익 증감 요인 분해, 매달 채점되는 추정, 운영 조치의 실제 효과 판정 | 월 손익 대시보드·매출 추정 자동화 |
| **AI 도입의 통제·팀 확산** | 작성자 ≠ 검토자 구조, 실무 담당자가 교차 검증할 수 있는 산출물, 데이터 경계 | AI 에이전트 분업 운영 · 런북 문서화 · 동료 대상 사내 AI 세션 진행 중 |

> **원칙 —** AI 산출물도 검증 없이는 쓰지 않습니다. 목표는 "틀리지 않는다"가 아니라 <b>"틀리면 걸러지는 구조"</b>입니다.

---

### 통제 먼저 — 재무 통제 개념을 AI 운영에 그대로

| 재무 통제 | AI 운영에서 이렇게 구현 |
|---|---|
| **작성자 ≠ 검토자** (Segregation of duties) | 만든 에이전트가 스스로 «완료»를 판정하지 않음 — 별도 검증 단계가 산출물로 채점, 최종 승인은 사람 |
| **감사 추적** (Audit trail) | 실행 이력·승인 기록·결정 메모를 남김 · 엑셀 산출물은 값이 아니라 **수식**, 입력은 원천 시트 하나 |
| **예외 관리** (Exception handling) | 게이트 실패 → 자가 복구 → 못 고친 것만 사람에게 · 결정 요청은 업무 언어로 정리해 전달 |
| **변경 통제** (Change control) | 모든 변경은 Git 이력 한 경로 · 반영 전 별도 검토 · 정기 배치가 도는 중엔 배포 동결 |
| **데이터 경계** (Data boundary) | 조직 보안 정책을 전제로 설계 · 민감 데이터·원천 문서는 내부 통제 경계 밖으로 반출하지 않음 · 대외 발송은 항상 사람이 최종 승인 |
| **연속성** (Continuity) | 표준 운영 절차(런북) 문서화 · 설정 백업과 작업 수 감시 — 팀 단위로 지속 운영할 수 있는 구조 · 산출물은 비개발 동료도 검증할 수 있게(수식 엑셀·업무 언어 요약) |

---

### 공개 프로젝트 — 재무 자동화 참조 구현 (100% 합성 데이터 · 전부 eval + CI)


**재무 대표 구현**

| 프로젝트 | 푸는 문제 | 실무 효용 · 합성 검증 |
|---|---|---|
| [Settlement Reconciliation Engine](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine) | 다채널 정산 독립 재계산 · 규칙 변경 전후 대조 · **3-way 대사** | 월 합계 점검이 놓치는 규칙 변경 오류를 건 단위로 특정 (합성 검증: 결함 탐지 90.5% vs 월 합계 54.8% · 위치 특정 97.2% vs 2-way 25.8%) |
| [Operating-Income Bridge](https://github.com/cloudavenue0012-creator/operating-income-bridge) | 영업이익 증감을 물량·믹스·가격·원가·환율·판관비로 분해 (variance bridge) | `OP0 + 6요인 = OP1` 잔차 0 · 요인별 증감 복원 100% |
| [Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament) | 추정 엔진 8개를 매달 확정 실적으로 채점해 다음 달 엔진을 고름 | 검증 구간의 94.5%에서 3개월 이동평균보다 정확 · 미마감 수치가 굳으면 실제 오차 50.4%가 7.4%로 보이는 착시를 게이트가 차단 |

**AI 통제·자동화 검증 패턴**

| 프로젝트 | 푸는 문제 | 실무 효용 · 합성 검증 |
|---|---|---|
| [Self-Healing Automation](https://github.com/cloudavenue0012-creator/self-healing-automation) | 감지 → 복구 → 결과 검증 · exit 0 으로 끝나는 «성공처럼 보이는 실패» 7유형(배치 자동화의 대표 침묵 실패 패턴) | 겉보기 성공(exit 0) 배치의 누락·빈 산출물을 자동 차단 (합성 검증: 탐지율 exit 코드만 0% · 파일 존재 1.5% · 산출물 검증 100%) |
| [Verification-Gated Agents](https://github.com/cloudavenue0012-creator/verification-gated-agents) | 검증 게이트를 몇 겹 쌓아야 에이전트 결과를 믿을 수 있나 | 신뢰도 0.55 → 0.97+ · 부정확한 게이트는 일정 수 이상 쌓으면 오히려 하락 |
| [Decision Impact Eval](https://github.com/cloudavenue0012-creator/decision-impact-eval) | 할인 등 운영 조치의 실제 효과를 현장 단위로 판정 (요일·성장 추세·플라시보 점검으로 오판 차단) | 효과 없는데 «있음» 판정 56.3% → 0.4% · 실제 효과 포착 70% |
| [Utility-Bill Extraction Eval](https://github.com/cloudavenue0012-creator/utility-bill-extraction-eval) | 청구서 문서 추출 → 금액 대사 2단 평가 | 이 합성 실험에서는 앞단 문서 추출 정확도가 대사 품질의 상한으로 작용함을 확인 · 전처리 개선 가설은 통계 검정으로 기각 |

---

### 참조 아키텍처 — 통제 패턴

```mermaid
flowchart LR
  subgraph IN[내부 통제 경계 · 일반 패턴]
    S[원천 데이터 · 문서] --> B[정기 자동화 배치<br/>재시도 · 실행 이력]
    B --> G{검증 게이트<br/>건수 · 신선도 · 대사 · 불변식}
    G -- 실패 --> H[자가 복구]
    H -- 재실행 --> B
    B <-. 민감 처리 .-> L[내부 허용 모델·도구]
    G -- 통과 --> R[대시보드 · 보고 초안]
    H -- 못 고침 --> P[승인 대기 목록<br/>사람이 결정]
    V[별도 검증 단계<br/>만든 쪽이 완료 판정하지 않음] -. 채점 .-> G
  end
  R --> U[사람이 최종 발송]
```
<sub>일반적인 재무 자동화 내부통제 참조 패턴이며, 민감 데이터와 내부 배치는 외부 환경과 분리하는 원칙을 전제로 합니다.</sub>

---

### 틀렸던 기록 — 공개 실험·개인 검증에서 스스로 찾아 고친 것
- **검증 기준 설계 오류로 «잘 맞는 착시»가 생겼다.** 정산 엔진 초기 공개판에서 허용오차 기준과 합성 잡음이 맞물려 실제 성능을 재지 못하던 결함을 찾아 고치고, 판별 과정을 [재현 스크립트](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine)로 남겼습니다.
- **통계적으로 유의해 보인 할인 성과가 착시였다.** 시뮬레이션에서 채널 초기 성장 곡선이 할인 효과(중앙값 +156%, p=0.0001)로 오판돼 기존 두 점검을 통과하는 결함을 찾고, 시간 흐름 점검을 추가했습니다([Decision Impact Eval](https://github.com/cloudavenue0012-creator/decision-impact-eval)).
- **«실패하면 알림»만으로는 작업 누락을 못 잡는다.** 배치 자동화에서 흔한 침묵 실패(작업 정의 자체가 빠짐)에 대비해, 기대 작업 수와 실제 실행 수를 대조하는 감시 패턴을 설계에 넣었습니다.
- **LLM 절대 점수 채점은 같은 입력에도 ±4점 흔들렸다.** 정성 문서 평가에 LLM 채점을 쓰기 전 개인 글 표본으로 반복 검증해 25점 루브릭의 변동(σ 3.8)을 확인하고, 순서를 바꿔 두 번 일치한 판정만 채택하는 블라인드 짝 비교로 기준을 바꿨습니다.
- **내가 세운 통과 기준이 데이터에서 성립하지 않았다.** 「사후에 고른 최고 엔진보다 항상 낫다」를 버리고, 사후 최고 엔진과의 격차에 상한을 두는 기준으로 바꾼 이유를 그대로 적었습니다([Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament)).

---

### Tech Stack

| 분야 | 기술 |
|---|---|
| **데이터·분석** | Python · SQL · DuckDB · pandas · NumPy · SciPy(통계 검정·추정) |
| **자동화** | Prefect · Playwright · Outlook COM · openpyxl(수식 기반 산출물) |
| **검증·운영** | pytest · GitHub Actions(CI) · eval harness · 산출물 검증 게이트 |
| **재무** | FP&A · 손익 마감 · variance bridge · 3-way 대사 |
| **AI** | Claude Code · Codex · agy(Antigravity) · Ollama(로컬 LLM) · LLM 결과 평가 · 에이전트 통제 |

---

### Overview (EN)

- **Focus (designed, built and run end-to-end):** FP&A, month-end close, 3-way reconciliation and reporting — automated with artifact-gated verification and finance-style controls (maker ≠ checker, audit trail, change control). Settlement verification lead time: ~2 hours/day → minutes.
- **Design rule:** success is judged by the output, not the exit code; only true exceptions reach a human, and the builder never certifies its own work. Sensitive data stays internal under the organization's security policy.
- **Reference repos:** 7 public sandboxes on 100% synthetic data, each with eval + CI — start with [Settlement Reconciliation Engine](https://github.com/cloudavenue0012-creator/settlement-reconciliation-engine), [Operating-Income Bridge](https://github.com/cloudavenue0012-creator/operating-income-bridge) and [Forecast Tournament](https://github.com/cloudavenue0012-creator/forecast-tournament).

---

**대화·교류 주제** — 재무 마감·정산·FP&A 자동화, 재무 조직의 AX 도입과 AI 내부통제·평가 설계(의견 교류는 편하게 메일 주세요).
📫 **cloudavenue0012@gmail.com**
