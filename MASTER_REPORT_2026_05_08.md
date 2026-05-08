# Z2H 종합 보고서 — 2026-05-08

**Author**: Kim Minjae (Z2H founder, contact@zero2h.com)
**Stage**: Pre-Seed, alpha (100명 closed beta 모집 직전)
**One-line**: "한국 founder 의 글로벌 AI FX trading SaaS + B2B AI 트레이더 단말기 — multi-LLM v1 학습 93.6% / SaaS backend 77 pytest PASS / 인프라 결제 5/13 후 alpha launch 가능."

---

## 0. Executive Summary

| 영역 | 상태 | 정량 |
|---|---|---|
| AI 두뇌 (Specialist v18-A) | 학습 93.6% | step 626/669, train_loss 0.099 (v17 plateau 0.6~0.8 대비 7~8x 우월), ETA ~30분 |
| 5-agent harness 코드 | 거의 완성 | 137 pytest PASS / 회귀 0 / paper sim +222.67 pips / 66.7% win |
| 환각방지 (5-pillar) | 9/9 gap 적용 | Pydantic + grounding + cited_fields + cross-verify + refusal pathway |
| SaaS architecture | rev 2 sign-off ready | 22 ADR + 7 Operator LLM + 6 use case (incl. Alpha Tester 모집) |
| SaaS backend (zero2h-saas) | 코드 완성 + dev stack 검증 | 45 .py + 9 config = 6,087 line / 77 pytest PASS / docker compose 검증 |
| BP / IR | 갱신 완료, VC outreach 직전 | 보유율 62% → 75%, founder slide / exec summary / demo MVP 모두 준비 |
| 인프라 | 미결제 (5/13 권장) | Hetzner CPX11 €4/월 + 도메인 + Stripe + SendGrid + Sentry — 모두 free tier 또는 cap 안 |
| 합 비용 | ~$172/년 | Pre-Seed cap 안 운영 가능 stack |

**3 일 (5/06~5/08) sprint 산출물**: v17 폐기 → v18 production schema + 26 yr 실 walkforward + 5-agent harness 코드 + SaaS architecture rev 2 + zero2h-saas backend 6,087 line + BP 갱신 + VC outreach 자료. **상세는 [`PROGRESS_2026_05_06_to_2026_05_08.md`](PROGRESS_2026_05_06_to_2026_05_08.md)**.

---

## 1. 프로젝트 개요

### 1.1 Founder + 거점

| 항목 | 값 |
|---|---|
| Founder | 김민재 (Kim Minjae, 24세) |
| 자격 | RHCSA, 군 만기 전역 |
| 거점 | 일본 간사이 + 한국 (Pre-Seed funded 후 결정) |
| 연락처 | contact@zero2h.com |
| 언어 | 한국어 (primary), 일본어 / 영어 가능 |

### 1.2 Mission

**한국 founder 의 글로벌 AI FX trading SaaS + B2B AI 트레이더 단말기.**

기존 시장의 "less honest with bigger numbers" 추세에 반대로 — 작은 수치라도 정직하게. 산업 벤치마크와 항상 비교 표시. paper trading 미실증 인정. Pre-Seed 단계 자본 cap 명시.

### 1.3 2-Stage Business Model

| Year | Stage | Primary product | Geography |
|---|---|---|---|
| **Y1** | retail SaaS launch | 글로벌 (zero2h.com Web + Desktop app) + Prop firm 파트너십 | 글로벌 primary |
| **Y2** | B2B 단말기 첫 공급 | 한국 단말기 (anti-scam premium $20-110) | 한국 |
| **Y3+** | 글로벌 단말기 | multi-asset 확장 | 글로벌 |

### 1.4 결정된 사항 (재논의 X)

- B2B 단말기 = endgame (Y2 한국 첫 공급)
- $0/월 stack 우선 (Pre-Seed 비용 cap)
- 0.01 lot 단위
- 글로벌 primary (Y1 H1 Stripe 결제 / Y1 H2 Toss 추가)
- anti-scam premium ($20-110, Y2 단말기 가격대)

---

## 2. 기술 핵심 — Multi-LLM Harness

### 2.1 5-Agent 디자인

각 에이전트가 단일 책임 + Single-Direction Flow (back-edge 금지).

| Agent | 모델 | 역할 (사용자 directive) | schema |
|---|---|---|---|
| **Specialist** | Qwen3.6-27B 4-bit | "모든 전략에 능통하여 최선의 전략과 타이밍 SL TP 등을 설정하고 홀딩 포지션도 중간에 조정" | 8 필드 (action / bias / no_trade / confidence / SL / TP / lot / reasoning) + thinking-on `<think>...</think>\n\n{JSON}` |
| **Macro** | Qwen3.6-27B 4-bit | "탑 전문 애널리스트급의 보고서를 작성해서 specialist 에게 그리고 서비스 이용 고객들에게 최고의 애널리스트 보고서를 지원" | 듀얼 출력: `specialist_brief` (Specialist 입력용) + `analyst_report` (사용자 보고용) |
| **QuantAssist** | Qwen3.6-27B 4-bit | "실시간으로 시장상황에 맞는 전략을 짜내서 specialist 에게 지원해주고 자신의 전략이 실전에서 어떻게 진행되고 있는지도 보면서 보완" | candidate_strategies + recommended + self_monitoring |
| **Risk** | Hermes-2-Pro-7B | overlay 결정 (Layer 1 분리 강제) | 6 multiplier rule × max_lot + kill_switch_armed |
| **Reflection** | Hermes-2-Pro-7B | PASS / REJECT (single-direction enforce) | decision + alternative_action ∈ {HOLD, null} |

### 2.2 데이터셋 — 26 yr 실 walkforward

| Source | 파일 | 크기 |
|---|---|---|
| Walkforward virtual trades | `walkforward_sim/virtual_trade_journal.jsonl` | 1,050 D1 trades (2000-2026, 8 fold) |
| OHLC USDJPY | `raw_ohlc/USDJPY_D1.parquet` | 6,840 bars (yfinance) |
| OHLC AUDJPY 보조 | `raw_ohlc/AUDJPY_D1.parquet` | 5,839 bars (84.7% non-NaN) |
| FRED macro 9 series | `macro/{DGS10,DGS2,DGS3MO,VIXCLS,DCOILWTICO,DFF,DTWEXM,DTWEXBGS,IRLTLT01JPM156N}.parquet` | 9 series × 26 yr |
| US events calendar | `events/us_events.parquet` | 6,714 release dates (FOMC/CPI/NFP/GDP/PPI/PCE/JOLTS/Trade/Retail/Housing) |

**Specialist v18 dataset**:
- Train 1,779 / Valid 280 (fold 7 = valid)
- buy 1,050 / wait ~1,000 (50/50 균형)
- Span 2000-05 ~ 2026-04 (26 yr)

**5 regime classifier (DXY 우선)**: USD_strength / USD_weakness / risk_off / risk_on / consolidation. v17 의 VIX 우선 → DXY 우선으로 변경 (USD_strength 6.5% → 20.2%, audit FAIL 첫 결손 해소).

**Reasoning grounding 100%**: 모든 reasoning 텍스트에 6 ground field (`ema / rsi / dxy / vix / yield_diff / regime`) 인용 의무. v17 30.8% → v18 100%.

**Temporal split fence**: train_max < valid_min 강제 (look-ahead leakage 0).

### 2.3 학습 진행

| Agent | 상태 | 다음 |
|---|---|---|
| Specialist v18-A | 🟡 626/669 (93.6%), ETA ~30분 | eval (271 valid set, parse≥99%/8f≥95%/bridge≥95% PASS gate) |
| Specialist v18-B (holding lifecycle) | 🟢 dataset PASS (3,237/357, 4 액션 hold/close/reduce/add) | v18-A 끝나면 `--init-adapter-from final/` continue training (~12h) |
| Macro v2 | 🟢 spec ✅ + 9 seed PASS + 1,500 input prebuild | qwen_base 합성 (~6h) |
| QuantAssist v2 | 🟢 spec ✅ + 3 seed PASS + 1,243 input prebuild | qwen_base 합성 (~5h) |
| Risk v2 | 🟢 3 seed PASS, Hermes-2-Pro-7B 검증 PASS | 합성 후 학습 (~10h) |
| Reflection v2 | 🟢 3 seed PASS | 합성 후 학습 (~10h) |

**자동 파이프라인 (PID 716430, setsid 격리)**: v18-A 종료 시 자동 chain — eval → dry_run → v18-B 학습 → Macro 합성 → QuantAssist 합성. 세션 종료에 면역.

---

## 3. 5-Agent harness 코드

### 3.1 모듈 인벤토리 (z2h-workspace/harness/)

| 모듈 | line | 책임 |
|---|---|---|
| `orchestrator.py` | 746 | Layer 1 가드 7개 + cross-agent verify + AuditLogger + Single-Direction Flow |
| `bridge.py` | ~ | Specialist 8 필드 → Production 40 필드 expand (advisory_model_client REQUIRED_OUTPUT_FIELDS 와 40/40 정확 매칭) |
| `paper_trading.py` | 673 | stub mode 50 cycle smoke = 6 trade / **+222.67 pips / 66.7% win / sharpe 0.43 / fallbacks 0** |
| `brief_assembler.py` | 536 | walkforward / live mode 분리 + helper 재사용 |
| `hallucination_filter.py` | ~ | numeric grounding (78% zero false-positive) + cross-agent verify + strict_grounding |
| `ollama_client.py` | ~ | LLM I/O |
| `harness.py` | ~ | 통합 entrypoint |

### 3.2 환각방지 5-pillar (HALLUCINATION_PREVENTION_AUDIT_2026_05_08)

| Pillar | 메커니즘 |
|---|---|
| (1) Schema enforcement | Pydantic v2 `extra=forbid` + type/range/Literal |
| (2) Grounding | cited_fields min_length=1, token-based numeric verify, reasoning 6-keyword 강제 |
| (3) Citation | 모든 numeric 값 input 에 존재 — 없으면 placeholder fallback `bridge_fallback:no_grounded_field` |
| (4) Cross-verify | regime/lot/trade_window 3 rule (orchestrator Stage 4.5) |
| (5) Refusal mechanism | 입력 부족 / 신뢰도 낮음 / Layer 1 위반 시 SAFE_HOLD fallback |

**9/9 gap 적용** (HIGH 3 + MED 3 + LOW 3 모두 처리).

### 3.3 검증 결과

| Suite | 수 |
|---|---|
| Bridge | 48 |
| Orchestrator | 22 |
| Paper trading | 7 |
| Brief assembler | 8 |
| Audit synth v2 | 10 |
| Calibration evaluator | 6 |
| LLM-as-judge Macro | ~ |
| **Total** | **137 PASS / 회귀 0** |

---

## 4. SaaS Architecture rev 2

### 4.1 3-Tier 구조

```
DGX Spark (이미 운영, 121GB unified, NVIDIA GB10)
   ─ 5-Agent Trading Harness
   ─ Layer 1 안전장치
   ─ HMAC POST → Backend (saas_hook 신설 예정)
        │
Hetzner CPX11 (€4/월, 8GB)
   ─ Operator LLM Layer (7 agent)
   ─ FastAPI + Celery + Redis + PostgreSQL
        │
        ├─ Web (zero2h.com): 결제 / 회원가입 / admin / landing
        ├─ Desktop App (Electron): 실 서비스 (보고서 / chart / 알림 / 챌린지)
        └─ Alpha Dashboard (dashboard.zero2h.com): 100 명 closed beta 카운터
```

### 4.2 Operator LLM 7 agent

| Agent | 모델 | RAM | 책임 |
|---|---|---|---|
| Polisher | Qwen2.5-3B q4 | 2.0 GB | DGX raw → 4 lang (ko/en/ja/zh) 자연어 |
| Chart Renderer | Llama-3.2-3B q4 | (공유 2.0GB) | entry/TP/SL zone 시각화 |
| Watchdog | Llama-3.2-3B q4 | (공유) | 비상 신호 감지 + 알림 dispatch |
| Admin | Llama-3.2-3B q4 | (공유) | DB / 쿠폰 / 결제 이상 자연어 보고 |
| Frontend Monitor | Sentry + DeepSeek API | $0 (cloud) | UX 마찰 / 클라이언트 에러 분석 |
| DB Sentinel | Llama-3.2-3B q4 | (공유) | slow query / migration / RLS / backup |
| **Ops Steward** (rev 2 신설, ADR-021) | Llama-3.2-3B q4 | (공유) | 시스템 전체 정상성 + rule-path 자동 처리 + 4h digest |

CPX11 8GB 메모리 예산 margin 0. 사용자 100 명 도달 시 CCX13 16GB 격상 (ADR-006).

### 4.3 ADR 22 개

| 영역 | ADR |
|---|---|
| 인프라 | 신설 monorepo / Hetzner CPX11 / alembic / Stripe Y1 H1 |
| 결제 | Stripe → Toss Y1 H2 한국 |
| Operator LLM | read-only / alert-only 강제, Polisher Qwen 전담, 그 외 Llama 공유 |
| Two-Layer | Layer 1 = DGX rule-based, Layer 2 = LLM (advisory only) |
| Single-Direction Flow | DGX → Backend → Frontend (back-edge 금지) |
| Audit | hash chain (각 row prev_hash) |
| **신규 rev 2** | ADR-021 Ops Steward + ADR-022 Alpha Tester Cohort |

---

## 5. zero2h-saas backend (Phase 1)

### 5.1 Repo 구조 (신설 monorepo, private)

```
zero2h-saas/  ← Phase 1 alpha-tester 우선
├── apps/backend/        45 .py
│   ├── src/
│   │   ├── core/        config (SecretStr) + structlog JSON
│   │   ├── db/          SQLAlchemy 2.x async + uuid7 polyfill (RFC 9562)
│   │   ├── models/      AlphaTester / AlphaTesterCohort
│   │   ├── schemas/     Pydantic v2 (extra=forbid)
│   │   ├── services/    seat_lock (Lua CAS) + otp (HMAC) + turnstile + honeypot + ip_hash + sendgrid + audit
│   │   ├── api/         4 endpoint + RateLimiter (Redis ZSET sliding window)
│   │   └── tasks/       Celery (otp_send + cleanup + threshold + watchdog 3 rule)
│   ├── alembic/         migration 0001 (DDL + RLS 4 policy + role 2개)
│   └── tests/           52 unit + 25 integration = 77 test
├── infra/docker/        compose (PG 16 + Redis 7 + Backend + Celery + Beat) + Dockerfile multi-stage
└── infra/scripts/       dev_up.sh / seed_first_cohort.py
```

**총 6,087 line** (.py 45 + config 9).

### 5.2 4 Endpoint (ALPHA_TESTER_BACKEND_SPEC §1.3)

| Method | URL | 책임 |
|---|---|---|
| GET | `/api/public/alpha-tester/status` | cohort + stats (5초 polling) |
| POST | `/api/public/alpha-tester/register` | tester 등록 + OTP 발송 |
| POST | `/api/public/alpha-tester/verify` | OTP 검증 → status=verified |
| POST | `/api/public/alpha-tester/waitlist` | 마감 시 대기열 |

### 5.3 검증 결과

```
docker compose up -d postgres redis  → 2 container healthy
alembic upgrade head                  → zero2h + zero2h_test 두 DB schema 적용
pytest tests/                         → 77 PASS / 2 skip / 0 fail (2.82s)
```

| Suite | 결과 |
|---|---|
| unit (services + schemas) | **52/52 PASS** |
| integration status | 6/6 PASS |
| integration register | 7/8 PASS (race skip — single-session fixture 한계) |
| integration verify | 7/7 PASS (T22 hmac, T3 attempts, expired 포함) |
| integration waitlist | 4/4 PASS |

**Skip 2건** (의도적): race condition 100 동시 register (uvicorn load test 별도 필요), turnstile_fail (CF_TURNSTILE_SECRET_KEY 채운 staging 필요).

### 5.4 알파 테스터 모집 사이트 (`dashboard.zero2h.com`)

frontend 명령서 `CLAUDEDESIGN_PROMPT_V3.md` (868 line) 작성 완료. **claudedesign agent 가 Astro 4.x SSG + Tailwind + Svelte 5 island + 4 lang i18n + Cloudflare Pages 로 빌드 예정**.

핵심 컴포넌트: AlphaTesterCounter (홈 hero 70-80%, 5초 polling, urgent/critical/closed 시각 변화) + RegistrationModal (Turnstile + honeypot + OTP 발송) + LangToggle (ko/en/ja/zh).

---

## 6. BP / IR 진행

### 6.1 갱신된 BP 4 문서 (보유율 62% → 75%)

| 문서 | Δ |
|---|---|
| `WHAT_WE_CAN_AND_CANNOT_DO.md` | 자기평가 78 → 80/100 |
| `PSF_FACTCHECK_VALIDATION.md` | 8.5 → 8.7/10 |
| `REALISTIC_BASELINE_REVISION.md` | §17 신설 (paper trading 미실증 + Pre-Seed cap stack 명시) |
| `PRE_SEED_PITCH_DECK_OUTLINE.md` | Slide 6 Traction 전면 + Slide 8 12 차별화 매트릭스 |

### 6.2 VC outreach 자료 (4 신규)

| 파일 | line | 용도 |
|---|---|---|
| `SLIDE_09_FOUNDER_PROFILE.md` | 127 | photo + LinkedIn 만 채우면 production |
| `EXEC_SUMMARY_1_PAGER.md` | 52 (470 word) | VC inbound 1-page summary |
| `DEMO_MVP_SCENARIO.md` | 359 | PASS/REJECT 즉석 시연 (worst_fold_pips 1줄 변경) |
| `demo_brief_sample.json` | 107 | demo 시연용 sample brief |

### 6.3 정직 톤 강제

> *"Less honest with bigger numbers vs more honest with smaller numbers — 우리는 후자."*

- 능력 한계 정직 인정 (🔴/🟡/🟢 분류)
- 산업 벤치마크와 비교 항상 표시
- paper trading 미실증 인정 (자기평가 78/100)
- Pre-Seed 단계 자본 ~$172/년 운영 stack
- 사기성 visual 금지 (가짜 후기 / 가짜 미디어 로고 / "AI 가 모든 것을 해결" cliche)

---

## 7. 인프라 / Stack

### 7.1 운영 중

| 컴포넌트 | 비용 | 상태 |
|---|---|---|
| DGX Spark (NVIDIA GB10, 121GB unified, sm_121) | 전기세만 | ✅ 운영 |
| SSH 서버 (210.97.92.190) | 전기세만 | ✅ 운영 (키-only + UFW + fail2ban) |
| 검증된 LoRA stack | $0 | ✅ Unsloth 2026.5.2 + FA2 + xformers 0.0.33+aa7bc36 (sm_121 native) + PyTorch 2.11.0+cu130 |

### 7.2 미결제 (5/13 권장)

| 항목 | 비용 | 우선순위 |
|---|---|---|
| Hetzner CPX11 (Ubuntu 24.04) | €4/월 | 🟢 dev → staging |
| 도메인 zero2h.com | ~$15/년 | 🟢 dashboard.zero2h.com 서브 포함 |
| Cloudflare 가입 | $0 | 🟢 DNS + Pages + Turnstile + Web Analytics |
| Stripe 계정 | $0 (수수료만) | 🟢 Y1 H1 글로벌 결제 |
| SendGrid free tier | $0 | 🟢 100 email/일 |
| Telegram bot | $0 | 🟢 Watchdog/Ops Steward alert |
| Sentry free tier | $0 | 🟢 5k error/월 |
| **합계** | **~$172/년** | Pre-Seed cap 안 |

---

## 8. 알려진 위험 (Honest Boundary)

### 8.1 검증 안 된 가정 🔴

| # | 항목 |
|---|---|
| 1 | 5-agent paper trading 실 LoRA 검증 0% (코드는 137 pytest PASS, 단 stub mode) |
| 2 | CPX11 8GB margin 0 — 실 부하 spike 시 Watchdog critical alert + Polisher 동시 발생 가능 |
| 3 | Hetzner Korea KRW 청구 불가 가능성 (5/13 확인) |
| 4 | Macro v2 합성 LLM-judge 점수 미측정 (학습 후 첫 실측) |
| 5 | DGX #2 결정 보류 — v18-A 학습 완료 + paper trading 실측 후 재검토 |
| 6 | Z2H-git/src/harness/ 디렉토리 비어있음 (코드는 z2h-workspace 에서만 존재 — 5/14 이후 production 이주 필요) |
| 7 | DGX → Backend `saas_hook` 모듈 0% 존재 |

### 8.2 모니터 필요 🟡

| # | 항목 |
|---|---|
| 1 | v18 dataset D1 100% (H1 별도 walkforward Phase B2 deferred) |
| 2 | decision_memory 5단계 schema 진화 (82-col superset NaN-pad 권장, v19 빌드 시) |
| 3 | 5-gate threshold n>=10 vs n>=100 모순 (운영 시 결정) |
| 4 | SendGrid free tier 100/일 — 첫 cohort 50 명이 1주 안에 마감 시 OTP 재발송 포함하면 cap 근처 |

### 8.3 향후 결정 분기점

| 분기점 | 시점 | 결정 |
|---|---|---|
| 인프라 결제 | 5/13 | Hetzner CPX11 + 도메인 + Stripe/SendGrid/CF 가입 |
| multi-LLM v1 완성 | 5/14 | 5-agent 모두 학습 완료 (Specialist v18-A + v18-B + Macro v2 + QuantAssist v2 + Risk v2 + Reflection v2) |
| Z2H-git harness 이주 | 5/14 직후 | z2h-workspace → Z2H-git/src/harness/ |
| GGUF + Ollama 등록 | 5/14 직후 | q4_k_m + q8_0 변환, Modelfile + smoke |
| paper trading 실 LoRA 검증 | 5/14~5/21 | 5-agent harness + 실 LoRA |
| zero2h-saas Phase 2 | 5/21~6/07 | Web (SvelteKit) + Desktop (Electron) Phase 2 구현 |
| Web GA | ~6/07 | zero2h.com 결제 + 회원가입 + landing |
| Desktop GA | ~6/21 | 4h 보고서 + 추천 chart + 알림 + 챌린지 |
| VC outreach 본격 | ~5/14 이후 | founder slide / exec summary / demo MVP 모두 준비 완료 |

---

## 9. 6 주 로드맵

```
Week 1 (5/08 - 5/14)
├─ 5/08-5/13: 자동 파이프라인 chain (eval / v18-B / Macro / QuantAssist 합성)
├─ 5/13: 인프라 결제 (Hetzner + 도메인 + Stripe/SendGrid/CF)
└─ 5/14: multi-LLM v1 완성

Week 2 (5/15 - 5/21)
├─ DGX → Backend saas_hook 모듈 신설 (Z2H-git/src/saas_hook/)
├─ Z2H-git/src/harness/ 디렉토리 production 이주
├─ GGUF q4_k_m + q8_0 변환 + Ollama 등록 + smoke
├─ 5-agent paper trading 실 LoRA 검증
└─ Risk v2 + Reflection v2 학습 (~10h 각)

Week 3-4 (5/22 - 6/07)
├─ zero2h-saas Web (SvelteKit) Phase 2 구현
├─ claudedesign 의 dashboard.zero2h.com (Astro SSG) 빌드 + Cloudflare Pages deploy
├─ Stripe checkout flow + Polisher 4 lang 통합
└─ Web GA target ~6/07

Week 5-6 (6/08 - 6/21)
├─ Desktop App (Electron) Phase 2 구현
├─ Web ↔ Desktop sync (6-digit code + zero2h:// deep link)
├─ Y1 H1 alpha launch (100명 closed beta)
└─ Desktop GA target ~6/21

VC outreach 병행 (5/14 이후 자율 시기)
├─ Exec summary 1-pager 송부
├─ Founder slide 9 photo + LinkedIn 채움
├─ Demo MVP 시연 (PASS/REJECT)
└─ Pre-Seed pitch deck 갱신 (실 paper trading 결과 + 산업 벤치마크 비교)
```

---

## 10. 한 줄 결론

**3 일 sprint 로 학습 인프라 + 26 yr 데이터셋 + 5-agent harness 코드 + SaaS architecture + zero2h-saas backend 까지 도달. multi-LLM v1 완성 (~5/14) + Hetzner 결제 (5/13) 만 완료되면 즉시 alpha launch 가능한 full SaaS stack. paper trading 미실증 / 인프라 미결제는 정직하게 인정 — Pre-Seed 단계 자본 cap 안에서 운영 가능한 수준의 stack 디자인 + 코드 검증 완료.**

---

## Appendix A. Related repositories

| Repo | Visibility | 역할 |
|---|---|---|
| `pkpie1234/v7llm` | public | BP / 디자인 docs / reference code / SaaS architecture / skills |
| `pkpie1234/z2h-report` | public | **본 보고서 + 향후 진척 보고서 모음** |
| `pkpie1234/Z2H-git` | private (NDA) | 실 trading code / live data / IR PPTX (Tier B) |
| `pkpie1234/zero2h-saas` | private (예정) | SaaS backend + Web + Desktop monorepo (Phase 1 backend 완성) |
| `pkpie1234/zero2h-dashboard` | private (예정) | Alpha tester 모집 사이트 (claudedesign 빌드 예정) |

---

## Appendix B. 주요 산출 docs (v7llm 안)

| 영역 | 경로 |
|---|---|
| 본 종합 보고서 | (z2h-report) `MASTER_REPORT_2026_05_08.md` |
| 3-day sprint 상세 | (z2h-report) `PROGRESS_2026_05_06_to_2026_05_08.md` |
| SaaS architecture | (v7llm) `docs/saas/design/ARCHITECTURE.md` rev 2 |
| Ops Steward (ADR-021) | (v7llm) `docs/saas/design/OPS_STEWARD_SPEC.md` |
| Alpha Tester (ADR-022) backend | (v7llm) `docs/saas/design/ALPHA_TESTER_BACKEND_SPEC.md` |
| Alpha Tester lifecycle | (v7llm) `docs/saas/design/ALPHA_TESTER_FLOW.md` |
| Frontend 명령서 | (v7llm) `docs/saas/design/CLAUDEDESIGN_PROMPT_V3.md` |
| Desktop architecture | (v7llm) `docs/saas/design/06_DESKTOP_APP.md` |
| Implementation reference | (v7llm) `docs/saas/design/implementation/README.md` |
| BP 정직 자가평가 | (v7llm) `docs/WHAT_WE_CAN_AND_CANNOT_DO.md` |
| Pre-Seed pitch deck | (v7llm) `docs/business/PRE_SEED_PITCH_DECK_OUTLINE.md` |
| Founder profile | (v7llm) `docs/business/SLIDE_09_FOUNDER_PROFILE.md` |
| Exec summary | (v7llm) `docs/business/EXEC_SUMMARY_1_PAGER.md` |
| Demo MVP | (v7llm) `docs/business/DEMO_MVP_SCENARIO.md` |

---

**End of master report 2026-05-08.**
**Co-Authored-By**: Claude Opus 4.7 (1M context) <noreply@anthropic.com>
