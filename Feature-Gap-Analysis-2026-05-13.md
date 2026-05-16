# Missing Features & Gaps Analysis
**Date:** 2026-05-13  
**Based on:** SRS, SDS, SDD, Test-Plan, TASKS.md, Change-Requests.md  
**Status:** Analysis complete — 14 feature gaps identified

---

## Executive Summary

The trading-bot system has **strong foundational coverage** through Phase 5 implementation (8/13 Phase-5 tasks complete, core engine operational). However, **critical gaps exist** in three categories:

1. **Already-proposed CRs awaiting acceptance or implementation** (CR-001 through CR-012)
2. **Design-level gaps** not yet captured in any CR
3. **Cross-cutting operational concerns** underdocumented

This report categorizes each gap by impact and suggests sequencing for remediation.

---

## Part A: Proposed Change Requests (CR-001 through CR-012)

### Status: **9 Proposed · 2 Accepted · 1 In-Progress · 0 Done**

All CRs are pre-lifecycle. Each requires a full SRS/SDS/SDD/Test-Plan cycle before Phase 5 implementation can proceed.

#### **Urgent / Load-bearing (recommend sequencing into Phase 5)**

| CR | Title | Status | Reason |
|---|---|---|---|
| **CR-009** | Yahoo Finance backtest data feed | ✅ **In-Progress** | Real historical data unblocks Phase 5 demo validity. Landed 2026-05-08. |
| **CR-010** | Sector rotation (Phase 5) | ✅ **In-Progress** | Required by REQ_F_CAP_010; landed 2026-05-08. |
| **CR-008** | Persistence layer (SQLite) | Proposed | Blocks CR-010 holding-period state; CR-009 cache needs durability; REQ_NF_REP_001 (reproducibility) presupposes a durable registry. **High priority.** |

#### **High Value (recommend Phase-5 gate acceptance)**

| CR | Title | Status | Impact |
|---|---|---|---|
| **CR-001** | Remote notifications (email, WhatsApp) | Proposed | Brings operator into loop for trade approvals + KS alerts; fail-open design (no blocking). Unblocks CR-004, CR-006 operational workflows. |
| **CR-004** | Web UI (monitor, backtest manager) | Proposed | Dashboard transport + backtest re-runs; enables CR-008 persistence to be queried. Dependency on CR-001 (auth token reuse) loose. |
| **CR-002** | Quant hypothesis layer | Proposed | Bridges Claude's qualitative reasoning and Python's quantitative validation; improves meta-loop auditability. Light implementation load. **Design clarification:** Validator layer must gate hypotheses *before* backtest to prevent hallucinations (see notes below). |

#### **CR-002 Design Clarification: Hypothesis Validator (Pre-Backtest Gate)**

**Critical insight:** Claude should emit hypotheses → **Validator gates for nonsense** → Only valid hypotheses reach backtest.

**Flow (corrected):**
```
Operator research question
    ↓
Claude → Hypothesis (claim + falsification criterion + rationale)
    ↓
HypothesisValidator [NEW] ← catches hallucinations BEFORE backtest
├─ Structural: all required fields present?
├─ Bounds: parameters in valid ranges? (e.g., dividend yield 4–7% valid; 4–700% invalid)
├─ Falsifiable: criterion is testable? (reject vague claims)
├─ Metric alignment: claim matches test metric? (e.g., "higher Sharpe" needs risk-adjusted return)
└─ Dataset sanity: window not obviously wrong? (e.g., reject 1-week window on 10-year strategy)
    ↓ [Err → return to Claude for refinement]
    ↓ [Ok → mark PENDING]
    ↓
Backtest (hypothesis-mode runner) → empirical test
    ↓
BacktestResult (pass / fail / inconclusive)
    ↓
ImprovementReport (links hypothesis_id + result)
```

**Scope amendment:** CR-002 implementation must include:
- `validator.py` — `HypothesisValidator` with 5 gates (structural, bounds, falsifiable, metric-aligned, dataset-sane).
- Library states: PENDING (awaiting backtest) / VALIDATED / REJECTED.
- Validator rejection returns `Err(reason_for_refinement)` → operator sees why hypothesis failed validation before any backtest runs.

**Rationale:** Without the validator, Claude could propose `"4,000% dividend yield beats market"` → backtest wastes time on nonsense. The validator is the "fact-checker" that keeps Claude honest without blocking the research flow.

#### **Medium Value (recommend Phase 6 acceptance)**

| CR | Title | Status | Impact |
|---|---|---|---|
| **CR-007** | Monte Carlo in backtest | Proposed | Adds distribution-of-outcomes view; refines meta-loop scoring. Rust dependency decision is the blocker; Python-only v1 feasible. |
| **CR-011** | Currency hedging (Phase 5) | Proposed | Fulfills REQ_F_CAP_010 hedging mandate. Gated on CR-001 (notifications) for trade approval UX and CR-008 (hedge state durability). |
| **CR-012** | Hedge overlay manager (Phase 6) | Proposed | Phase-6 capability; lower-priority. Composition of CR-011 + EnsembleStrategy. |

#### **Lower Priority (recommend Phase 7+ or deferral)**

| CR | Title | Status | Impact |
|---|---|---|---|
| **CR-003** | News-feed secondary signal | Proposed | Tactical-strategy refinement; fail-open (news unavailability doesn't block trades). Can land post-Phase-5. |
| **CR-005** | Portfolio management rebalancing | Proposed | Consolidates existing scattered rebalancing logic; nice-to-have for cleaner architecture. Post-Phase-5. |
| **CR-006** | Multi-account management | Proposed | Largest refactor scope. Foundational but post-Phase-5; blocks CR-001 (auth-token per-account semantics), CR-008 (schema account_id columns). **Phase 6 dependency; gate acceptance ASAP to plan scope.** |

---

## Part B: Design-Level Gaps (Not Yet in Any CR)

### B1. **Regime Detector (Critical)**

**Gap:** The system references `MarketRegime` (BULL / BEAR / SIDEWAYS / HIGH_VOL) throughout the SDS/SDD, but no canonical implementation ships with Phase 5.

- **Impact:** 
  - Phase 5 sector rotation (CR-010) needs regime input; currently hand-set in tests.
  - Structured products (REQ_F_STP_003..004) are regime-gated but gate condition is unimplemented.
  - Kill-switch anomaly detector should recognize regime transitions.
  
- **Affected modules:** `phase_engine/`, `risk/`, `strategies/`, `wealth_ops/sector_rotator/`, `safety/anomaly_detector.py`

- **Recommendation:** 
  - **Create CR-013 — Regime Detector** (simple MA crossover + vol bands; backtest-deterministic via seeded clock).
  - Must land before CR-010 completes Phase 5 implementation.
  - Candidate algorithm: 
    - BULL: MA50 > MA200 AND vol < percentile(vol, 75) 
    - BEAR: MA50 < MA200 
    - SIDEWAYS: |MA50 - MA200| < 2% of price
    - HIGH_VOL: vol > percentile(vol, 90)
  
- **Size:** 2–3 days (SDD → code → test).

---

### B2. **Regime Transition Detector for Kill Switch (Critical)**

**Gap:** The kill switch monitors single-day loss (REQ_SDD_ALG_006) and rapid decline (REQ_SDD_ALG_007) but has **no detection of regime *shifts*** that could invalidate strategy assumptions.

- **Impact:** 
  - A sudden shift from BULL → BEAR mid-day can trigger false confidence in tactical entries (momentum strategy assumes continuation).
  - Structured products designed for SIDEWAYS regimes can blow up on regime transition.
  - Kill switch is supposed to be the "non-bypassable veto" (REQ_S_KS_002); missing this is a design defect.

- **Recommendation:**
  - Add a trigger: **regime transition observed** (e.g., yesterday BULL, today BEAR) → raise DEGRADED (not KILL).
  - Configuration: `kill_switch.yaml` gain `regime_transition_threshold: 2` (shift must persist 2 consecutive periods to trigger).
  - Scope: amendment to SRS `REQ_S_KS_003` (financial triggers) + SDD `REQ_SDD_ALG_*`.

- **Size:** 1 day (no CR cycle; SRS amendment via Change-Log; code trivial once regime detector exists).

---

### B3. **Backtest Result Archive / Replay (Critical)**

**Gap:** The walk-forward engine produces `BacktestResult` objects (metrics, equity curve, etc.) but **no mechanism to persist or query them**.

- **Impact:**
  - Operator cannot ask "how did strategy-v2 perform vs. strategy-v1 on the same window?"
  - CR-007 (Monte Carlo) generates N paths per strategy; archive is essential for distribution comparison.
  - CR-004 (web UI) needs historical backtest comparisons; current design has no backend storage.
  - REQ_NF_REP_001 (reproducibility) assumes a persisted registry keyed on (strategy_id, seed, config_hash) — unimplemented today.

- **Affected modules:** `backtesting/`, `strategy_lab/registry/`, persistence layer (CR-008).

- **Recommendation:**
  - Defer to CR-008 (persistence layer); backtest archive is a `backtest_results` table.
  - Until CR-008 ships, add a temporary JSON-lines sink (`backtesting/result_store.py`) so backtests serialize to disk.
  - CR-008 acceptance should include this as a porting target.

- **Size:** 1 day (temp solution); CR-008 scopes the permanent one.

---

### B4. **Strategy Registry Versioning / Promotion Workflow (High)**

**Gap:** The SRS (REQ_F_MTO_005) specifies that "validated entries SHALL be immutable" but the **promotion workflow is unspecified**.

- **Impact:**
  - The meta-loop generates an `ImprovementReport` with a "best candidate" but no procedure for the operator to promote it to "validated" status.
  - CR-004 (web UI) calls out a `registry.promote_to_validated()` mutation but no signature or auth rules exist.
  - REQ_F_MTO_005 says validated entries are immutable; what happens if the operator later wants to adjust parameters post-promotion?

- **Affected modules:** `strategy_lab/registry/`, `strategy_lab/loop_controller/`, `webui/` (pending CR-004).

- **Recommendation:**
  - SRS amendment group `REQ_F_REG_*`:
    - REQ_F_REG_001: Registry carries two buckets — validated (immutable) and experimental (mutable).
    - REQ_F_REG_002: Promotion from experimental to validated requires explicit operator action + cryptographic token (same as KS recovery, REQ_S_KS_009).
    - REQ_F_REG_003: Validated entry carries timestamp + promoter id + rationale.
    - REQ_F_REG_004: Re-parametrization of a validated strategy creates a new experimental version; original remains immutable.
    - REQ_F_REG_005: Registry persists to disk (location TBD by CR-008).
  - Scope: SRS amendment (~1 day) → SDS section in §3.17 (~½ day) → SDD pseudo-code (~½ day) → Test-Plan (~½ day) → code (~1 day).

- **Size:** ~3 days (SRS amendment cycle), then 1 day implementation in Phase 5.

---

### B5. **Fundamental Data Management (High)**

**Gap:** The screener needs `Fundamentals` (yield, payout_ratio, fcf, debt_equity, dividend_history_years) but has **only a mock provider**.

- **Impact:**
  - Backtests use synthetic fundamentals from `MockMarketDataProvider.register_fundamentals()`.
  - Phase 5 demo shows synthetic stocks only; real backtest on "how a dividend-screener would perform in 2018–2022" is impossible.
  - CR-009 (yfinance) explicitly deferred fundamentals out of scope.
  - Phase 5 completion means demo must run end-to-end; without fundamentals, screener produces an empty set.

- **Affected modules:** `screener/`, `data/`, backtest demo.

- **Recommendation:**
  - **Create CR-013.5 — Fundamental Data Provider** (bootstrap):
    - Option 1: Hand-curate a CSV of ~50–100 EU dividend stocks with recent fundamentals (quick, limited coverage).
    - Option 2: Integrate `financialmodelingprep` or `eodhistoricaldata` APIs (better coverage, requires credential management).
    - **Recommendation for v1:** Option 1 (CSV seed) for Phase 5 completion; Option 2 deferred to Phase 6 as a live-data CR.
  - Scope: 
    - CSV schema in `config/` or `data/seed_fundamentals.csv`.
    - `FundamentalsProvider` Protocol implementation (`CSVFundamentalsProvider`).
    - Integration with screener (registrable via `config/system.yaml`).
  - Size: 1 day.

---

### B6. **Trade Rationale / Decision Audit Trail (Medium)**

**Gap:** Every trade is logged, but the **reasoning behind the trade** (which strategy generated it, why risk engine approved it, which tax gate evaluated it) is not recorded.

- **Impact:**
  - Operator cannot debug a loss: "why did we buy ASML in Dec 2024?" → no rationale.
  - Meta-loop `ImprovementReport` is immutable and versioned; the audit trail should link each trade to the report id that justified it.
  - REQ_NF_LOG_001 requires timestamped logs; audit trail is partially there but scattered (strategy output, risk gate, tax gate, execution).

- **Affected modules:** `strategies/`, `risk/`, `tax/`, `backtesting/`, `analytics/`.

- **Recommendation:**
  - New model type `TradeRationale` (frozen dataclass):
    ```python
    @frozen
    class TradeRationale:
        trade_id: TradeId
        strategy_id: StrategyId
        strategy_version: str
        signal_reason: str  # e.g., "dividend yield 5.2% > threshold 4.5%"
        risk_approval: dict  # e.g., {"position_pct": 2.5, "portfolio_vol_impact": 0.05}
        tax_gate_decision: str  # e.g., "expected_net_profit 120 EUR > gate 60 EUR"
        executed_at: datetime
    ```
  - Persisted in CR-008 `trade_rationale` table.
  - Analytics endpoint: `analytics.rationale_for_trade(trade_id) -> TradeRationale`.
  - Size: 2 days (SDD amendment + implementation).

---

### B7. **Overfitting Detection in Walk-Forward (Medium)**

**Gap:** The walk-forward harness checks for OOS collapse (REQ_F_BCT_009: "collapse threshold 0.5x train Sharpe") but has **no penalty for parameter overfitting**.

- **Impact:**
  - A strategy optimized on the train window with 50 parameters and 10 data points per parameter will fit noise; OOS collapse detection is too late.
  - Meta-loop scoring (REQ_F_MTO_003) has no overfitting term; a strategy that fits perfectly on train data gets a high score despite likely poor real-world performance.
  - Risk-guard (REQ_F_MTO_002 step 4) is supposed to catch this but the SDD offers no algorithm.

- **Affected modules:** `backtesting/walk_forward.py`, `strategy_lab/risk_guard.py`.

- **Recommendation:**
  - Add to walk-forward evaluation:
    - **Parameter-to-data ratio:** `n_params / n_train_periods`. Threshold: < 1/10 (one parameter per 10 training samples).
    - **Degrees-of-freedom adjustment** to Sharpe: `adjusted_sharpe = sharpe / sqrt(1 + 0.5 * (n_params / n_train_periods))`.
    - **Information coefficient (IC) test:** if OOS metrics are uncorrelated with train metrics, flag as high overfitting risk.
  - Scope: amendment to SDD `REQ_SDD_ALG_*` + risk-guard gate.
  - Size: 2 days (SDD amendment + implementation).

---

### B8. **Broker Adapter Error Recovery (Medium)**

**Gap:** The `BrokerAdapter` interface specifies methods but has **no retry / backoff policy** for transient broker failures.

- **Impact:**
  - `LocalBrokerAdapter` never fails; live brokers (XTB, etc.) will have network hiccups, rate limits, server errors.
  - Execution layer can retry, but what retry logic applies to a `positions()` call that returns Err? Kill switch? Ignore?
  - REQ_SDD_ERR_005 specifies exponential backoff for alert retries but not for broker retries.

- **Affected modules:** `execution/`, `backtesting/`, kill-switch integration.

- **Recommendation:**
  - New section in SDD: `REQ_SDD_BRK_*` (broker resilience).
    - REQ_SDD_BRK_001: transient errors (network, 5xx, rate-limit) trigger exponential backoff (base 1s, max 60s, jitter).
    - REQ_SDD_BRK_002: permanent errors (4xx auth, bad symbol) log and surface to risk engine / kill switch.
    - REQ_SDD_BRK_003: retry policy configurable in `config/execution.yaml`.
  - Scope: SDD amendment + execution layer enhancement.
  - Size: 2 days (SDD + 1-day implementation).

---

### B9. **Walk-Forward Window Sizing for Different Assets (Medium)**

**Gap:** Walk-forward uses fixed windows (train 24m, valid 6m, OOS 6m for phases 1–4; train 60m for phase 5+) but **doesn't adapt to asset class**.

- **Impact:**
  - Dividend stocks have low turnover; 24-month train window is reasonable.
  - Tactical strategy (trend-following) has higher turnover; 6-month train might be too long (regime changes faster).
  - Turbo derivatives decay; a 24-month backtest window is mostly useless (turbos have 6–12 month lifetimes).
  - REQ_F_BCT_008/009 define one window shape; SDD pseudo-code assumes one shape.

- **Affected modules:** `backtesting/walk_forward.py`, `strategy_lab/backtester.py`.

- **Recommendation:**
  - Extend `Strategy` Protocol: `recommended_walk_forward_windows() -> dict[str, (train_months, valid_months, oos_months)]` keyed on strategy class (core, tactical, turbo).
  - Default: existing (24, 6, 6) for all; strategy can override.
  - Backtester respects override if supplied.
  - Scope: SDD amendment (REQ_SDD_ALG_*) + code.
  - Size: 1 day.

---

### B10. **Correlation Monitoring & Portfolio Concentration (Medium)**

**Gap:** Risk engine (REQ_F_RSK_003) mentions "correlation stacking SHALL trigger rebalancing or rejection" but **no correlation gate is implemented**.

- **Impact:**
  - A 20-position portfolio that is 95% correlated (e.g., all tech sector during a sector rally) has no effective diversification.
  - Risk engine accepts individual positions within limits; portfolio-level correlation is undetected.
  - Post-trade check (REQ_F_RSK_003) is missing from the implementation.

- **Affected modules:** `risk/`, `portfolio/`.

- **Recommendation:**
  - Risk-engine post-trade gate:
    - Compute rolling 60-day correlation matrix of returns across all open positions.
    - If pairwise average correlation > 0.7, flag for review; > 0.85, reject trade.
    - Threshold configurable in `config/risk.yaml`.
  - Scope: risk engine enhancement + SDD amendment.
  - Size: 1-2 days.

---

### B11. **Dividend Estimation / Forward Yield (Low)**

**Gap:** The backtest consumes `Dividend` events but **live systems need forward dividend estimates** to set expected yield targets.

- **Impact:**
  - Screener filters by historical yield; a stock that paid 5% last year might only pay 3% forward (e.g., dividend cut announced).
  - Phase 5 dividend aristocrat weighting assumes forward yield is known; without it, picks might be stale.
  - Tactical strategy benefit of dividend timing is lost.

- **Affected modules:** `data/`, `screener/`, `models/fundamentals.py`.

- **Recommendation:**
  - Extend `Fundamentals` with `forward_dividend_yield_estimate: Decimal | None`.
  - Backtest: use historical yield (as today).
  - Live: live data provider estimates forward yield (e.g., broker-supplied payout guidance, analyst consensus).
  - Screening logic: `yield_3y_avg` (historical) vs. `yield_forward` (forward), flag divergence.
  - Scope: Low priority; deferred to Phase 6 when live data integration happens.

---

### B12. **Performance Metrics: Sortino / Calmar / Omega (Low)**

**Gap:** The meta-loop scoring uses Sharpe only (REQ_F_MTO_003); backtest metrics are limited (CAGR, max DD, Sharpe per the SDD).

- **Impact:**
  - Sortino ratio (downside deviation) would better rank strategies penalizing tail risk.
  - Calmar ratio (CAGR / max DD) is more intuitive for a drawdown-constrained mandate.
  - Omega ratio captures left-tail risk; useful for comparing strategies with same Sharpe but different skew.
  - Not a blocker, but meta-loop could be more sophisticated.

- **Affected modules:** `backtesting/`, `analytics/`, `strategy_lab/evaluator.py`.

- **Recommendation:**
  - Add optional metrics in `BacktestResult`:
    - `sortino_ratio: Decimal`
    - `calmar_ratio: Decimal`
    - `omega_ratio: Decimal`
    - `skew_daily_returns: Decimal`
    - `kurtosis_daily_returns: Decimal`
  - Meta-loop scoring: optional secondary term if operator opts into tail-risk penalty.
  - Scope: low priority; post-Phase-5 enhancement.

---

## Part C: Operational & Deployment Gaps (Not in Spec)

### C1. **Operator Runbook / Manual Recovery (Critical)**

**Gap:** REQ_NF_LIF_002 mentions "Phase 7 — Validation & Traceability" outputs: "`Documentations/Operations.md` (kill switch operator runbook + manual recovery procedure)" — **not written**.

- **Impact:**
  - KS recovery (REQ_S_KS_009) requires "manual operator confirmation" but procedure is unspecified.
  - Multi-account edge cases (CR-006) have no documented decision tree.
  - Deployment never goes live without this.

- **Recommendation:**
  - Create `Documentations/Operations.md` with sections:
    - Kill-switch states and transitions (state machine diagram).
    - How to recognize each trigger type (financial, strategy, execution, integrity).
    - Recovery decision tree (when is it safe to recover?).
    - Token generation / verification procedure (keyed to KS and registry promotion).
    - Emergency stop sequence.
    - Post-incident audit (how to query `ks_snapshots` table).
  - Phase 7 deliverable (but should be drafted alongside Phase 5 implementation).

- **Size:** 2–3 days.

---

### C2. **Configuration Validation & Schema** (Medium)**

**Gap:** The system loads 10+ YAML files (phases.yaml, risk.yaml, tax.yaml, etc.) but **no centralized schema validator** exists.

- **Impact:**
  - A typo in `phases.yaml` (e.g., `max_positions: -5`) is not caught until runtime.
  - Operator cannot reason about the full config space; docs are scattered across 10 files.
  - REQ_SDS_CFG_001 specifies "validated at startup" but the validation rules are ad-hoc per file.

- **Affected modules:** `config/`, `main.py`, `__init__.py`.

- **Recommendation:**
  - Create `config/schema.yaml` (meta-schema for all configs, or use a simple registry):
    ```yaml
    phases.yaml:
      required: [boundaries, hysteresis_pct]
      type: object
      properties:
        boundaries:
          type: array
          items: { type: integer, minimum: 0 }
        hysteresis_pct:
          type: number
          minimum: 0
          maximum: 1
    risk.yaml:
      ...
    ```
  - Validation runner: `python -m trading_system.config --validate`.
  - Integration: startup panics if any config file fails validation.
  - Size: 1–2 days.

---

### C3. **Instrumentation / Logging Standard (Low)**

**Gap:** Each module logs differently (print, print to stderr, file, ???).

- **Impact:**
  - Operator cannot easily filter logs by module or level.
  - No structured logging (JSON-lines) for consumption by monitoring tools.
  - REQ_NF_LOG_001 asks for timestamped logs; implementation is ad-hoc.

- **Recommendation:**
  - Adopt Python `logging` module with:
    - JSON formatter for structured output.
    - Module-level loggers (one per package).
    - Standard levels (DEBUG, INFO, WARNING, ERROR, CRITICAL).
    - Configuration via `config/logging.yaml`.
  - Phase-5 cleanup task: audit existing print() statements, replace with logging.
  - Size: 1 day (cleanup).

---

## Part D: Sequencing Recommendation

### **Phase 5 Critical Path (to unblock Phase 6)**

**Must land in Phase 5 to avoid re-gating:**

1. ✅ **CR-009** (yfinance) — DONE 2026-05-08.
2. ✅ **CR-010** (sector rotation) — DONE 2026-05-08.
3. 🟡 **B1** (Regime Detector) — Create CR-013; 2-3 days SRS/SDS/SDD cycle + 1 day code.
4. 🟡 **B3** (Backtest archive — temp solution) — 1 day (placeholder until CR-008).
5. 🟡 **B5** (Fundamentals seed data) — Create CR-013.5; 1 day (CSV seed).
6. 🟡 **CR-008** (Persistence) — Proposed; 5–7 days SRS/SDS/SDD/Test-Plan cascade + 3–5 days code (SQLite + migrations).
7. 🟡 **B4** (Registry promotion workflow) — SRS amendment; 3 days SRS cycle + 1 day code.
8. 🟡 **B2** (Regime transition KS trigger) — SRS amendment; 1 day (amendment + code).

**Estimated Phase 5 extension: 10–15 additional days** (currently 2 days remaining after CR-009/010 completion).

### **Phase 6 Critical Path**

**Must be gated before Phase 6 starts:**

1. 🟡 **CR-001** (Notifications) — SRS/SDS/SDD/Test-Plan: 5–7 days. Code: 3–5 days. *Blocks trade-approval UX.*
2. 🟡 **CR-004** (Web UI) — SRS/SDS/SDD/Test-Plan: 5–7 days. Code: 5–7 days. *Depends on CR-001 for auth.*
3. 🟡 **CR-006** (Multi-account) — **Largest refactor.** SRS/SDS/SDD/Test-Plan: 7–10 days. Code: 10–15 days. *Foundational for Phase 6 scope.*
4. 🟡 **CR-011** (Currency hedging) — SRS/SDS/SDD/Test-Plan: 5 days. Code: 3 days. *Phase 5 requirement per spec, but deferred if time-boxed.*
5. 🟡 **CR-007** (Monte Carlo) — Python-only v1: 3–5 days SDD + 2–3 days code. Rust backend: +10 days.

**Estimated Phase 6 gate hold: 5–10 days** (to finalize CR-006 acceptance SRS amendment).

---

## Part E: Recommended CR Accept/Defer Decisions

| CR | Recommendation | Rationale |
|---|---|---|
| **CR-008** | ✅ **Accept immediately** | Load-bearing for CR-010 state durability; unblocks CR-009 cache persistence; enables web UI (CR-004). **Gate Phase-5 extension.** |
| **CR-001** | ✅ **Accept for Phase 6 gate** | Brings operator into loop; no blocking (fail-open). Needed for trade-approval UX if Phase 5 scales beyond demo. |
| **CR-004** | ✅ **Accept for Phase 6 gate** | Natural follow-up to CR-001; web UI is the dashboard transport. No blocking on CR-001 reading. |
| **CR-006** | ⚠️ **Accept SRS amendment only; defer code to Phase 6** | Massive refactor. Accepting the SRS now lets Phase-5 scope be frozen (no surprise multi-account feature creep). Implementation in Phase 6. |
| **CR-002** | ✅ **Accept for Phase 6** | Lightweight; auditability win. **Requires validator layer** (see design clarification above) to gate hypotheses before backtest — prevents hallucination-driven backtest spam. |
| **CR-007** | ⚠️ **Defer Python-only v1 to Phase 6; Rust to Phase 7** | Nice-to-have post-Phase-5. Python-only v1 is low-risk; Rust adds build complexity. |
| **CR-011** | ⚠️ **Defer to Phase 6** | Phase 5 *spec* requires hedging, but Phase 5 demo can punt (single-EUR portfolio OK). Phase 6 is where hedging scales. Depends on CR-008 anyway. |
| **CR-003** | ❌ **Defer to Phase 7** | Secondary signal; fail-open (news unavailable = no impact). Lowest priority. |
| **CR-005** | ❌ **Defer to Phase 7** | Architectural nicety; existing rebalancing logic works. Post-Phase-5 refactor. |
| **CR-012** | ❌ **Defer to Phase 7** | Phase 6 enhancement only; depends on CR-011. |

### **Design-Gap Decisions**

| Gap | Recommendation |
|---|---|
| **B1 (Regime Detector)** | ✅ **Create CR-013; accept for Phase 5** — Critical for CR-010, STP gating, KS detection. |
| **B2 (Regime transition KS trigger)** | ✅ **SRS amendment; 1-day code** — Quick safety win. |
| **B3 (Backtest archive)** | ✅ **Placeholder JSON-lines until CR-008** — Unblock Phase 5 demo. |
| **B4 (Registry promotion)** | ✅ **SRS amendment for Phase 5 gate** — Critical clarity. |
| **B5 (Fundamentals seed)** | ✅ **Create CR-013.5; accept for Phase 5** — Unblock screener in demo. |
| **B6 (Trade rationale audit trail)** | ⚠️ **SDD amendment; defer code to Phase 6** — Nice-to-have; design now, implement post-Phase-5. |
| **B7 (Overfitting detection)** | ⚠️ **SDD amendment; Phase 6 implementation** — Risk-guard enhancement; not critical for Phase 5 demo. |
| **B8 (Broker resilience)** | ⚠️ **SDD amendment; Phase 6 implementation** — Not needed until live broker lands; mock adapter never fails. |
| **B9 (Window sizing by asset)** | ❌ **Defer to Phase 7** — Nice-to-have; existing one-size-fits-all acceptable for Phase 5/6. |
| **B10 (Correlation monitoring)** | ⚠️ **SDD amendment; Phase 6 implementation** — Important for Phase 5+ but backtest with single portfolio is acceptable. |
| **B11 (Forward yield)** | ❌ **Defer to Phase 7** — Backtest uses historical; live market data lands with live broker. |
| **B12 (Sortino/Calmar/Omega)** | ❌ **Defer to Phase 7** | Meta-loop scoring refinement; not critical. |
| **C1 (Operator runbook)** | ✅ **Phase 7 deliverable; start drafting now** — Essential for live deployment. |
| **C2 (Config validation)** | ⚠️ **Phase 5 cleanup task; 1-2 days** — Low priority but clean. |
| **C3 (Logging standard)** | ⚠️ **Phase 5/6 cleanup; 1 day** — Infrastructure hygiene. |

---

## Summary: Phase 5 To-Do (Extended)

**Current Phase 5 checklist:**
- ✅ `models/`, `data/`, `tax/`, `execution/`, `phase_engine/`, `screener/`, `strategies/`, `turbo_selector/`, `backtesting/`, `portfolio/`, `dashboard/`
- ✅ Cross-cutting: `safety/`, `strategy_lab/`, `milestone_controller/`, `structured_products/`, `capital_flow/`, `data/yfinance/`
- ✅ `main.py` demo
- ✅ `analytics/` (Phase 6 NAV/attribution completed)
- ✅ `wealth_ops/tax_harvester/`
- ✅ `wealth_ops/sector_rotator/`

**Extended Phase 5 (to gate Phase 6):**
1. **CR-013** (Regime Detector) — SRS/SDS/SDD/TP: 2–3 days; code: 1 day.
2. **CR-013.5** (Fundamentals seed CSV) — 1 day.
3. **CR-008** (Persistence) — SRS/SDS/SDD/TP: 5–7 days; code: 3–5 days.
4. **B2** (Regime transition KS) — SRS amendment: ½ day; code: ½ day.
5. **B3** (Backtest archive) — Temp JSON-lines: 1 day.
6. **B4** (Registry promotion) — SRS amendment: 1 day; code: 1 day.
7. **Config validation** (C2) — 1–2 days.
8. **Logging cleanup** (C3) — 1 day.
9. **Docs: operations.md** (C1) — 2–3 days (start draft).

**Realistic Phase 5 extension: 15–20 days** to reach a defensible Phase 6 gate.

---

## Appendix: Dependency Graph

```
Phase 5 Core (✅ done) ──┬─→ CR-009 (yfinance) ✅
                        │
                        ├─→ CR-010 (sector rotation) ✅
                        │    └─→ B1 (Regime Detector) 🔴
                        │
                        ├─→ CR-008 (Persistence) 🔴
                        │    └─→ B3 (Backtest archive)
                        │
                        ├─→ B5 (Fundamentals seed) 🔴
                        │
                        ├─→ B2 (Regime transition KS) 🔴
                        │
                        ├─→ B4 (Registry promotion) 🔴
                        │
Phase 6 Gate Hold ◄──────┴─ CR-006 (Multi-account SRS amendment) 🔴
                        │
                        ├─→ CR-001 (Notifications) [for auth reuse]
                        │
                        └─→ CR-004 (Web UI) [depends on CR-001]

Phase 6 Code:
CR-001 ──→ CR-004
CR-008 ──→ CR-011 (Currency hedging)
CR-006 ──→ refactor all modules
CR-002 (Quant hypothesis) [independent]
CR-007 (Monte Carlo) [independent]
```

---

**End of Analysis**
