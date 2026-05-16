# Missing Features & Gaps Analysis
**Date:** 2026-05-16
**Based on:** SRS, SDS, SDD, Test-Plan, TASKS.md, Change-Requests.md
**Status:** Analysis complete — Phase 5 implementation closed; Phase 6 code queue mapped

---

## Executive Summary

Three days after the 2026-05-13 gap analysis, the picture has shifted
substantially. **All 12 of the previously-load-bearing Phase-5 gaps
have closed** — CR-008 / CR-009 / CR-010 / CR-013 / CR-014 / CR-015 /
CR-011 / CR-005 are Done; CR-006 foundation slice landed today; the
five remaining 2026-05-13 B-gaps either folded into shipped CRs
(B1 → CR-013, B2 → CR-013, B3 → CR-008, B4 → CR-008, B5 → CR-014,
B6 → CR-015) or remain design-level enhancements that do not block
the Phase 6 gate.

What's left falls into three buckets:

1. **Phase-6 code queue.** Four CRs have approved design cascades
   (CR-001 / CR-002 / CR-004 / CR-006) waiting for their
   implementation slices. Two more design cascades closed *today*
   (CR-007 Monte Carlo, CR-012 Hedge Overlay) — they enter the same
   Phase-6 code queue.
2. **Design-level enhancements not yet in any CR.** Five carry over
   from 2026-05-13 (broker resilience, walk-forward window sizing,
   correlation monitoring, forward-yield estimates, Sortino /
   Calmar / Omega metrics) plus two new ones surfaced by CR-007 /
   CR-012 (MC → overlay sizing follow-up sub-CR; per-account /
   account-aware overlay sizing).
3. **Operational concerns.** The operator runbook, configuration
   schema validation, and structured-logging standard are still
   missing — same three items as 2026-05-13 and same blocker
   profile (none gate Phase 6, all gate a live deployment).

The Phase 6 gate is conditioned on the four Phase-6 design-only CRs
reaching `TEST` plus CR-006 runtime wiring. CR-007 + CR-012 are
*not* Phase-6-gate-blocking — they ship in Phase 6 but their absence
does not block the gate transition.

---

## Part A: Change Requests Snapshot (CR-001 through CR-015)

### Status: **8 Done · 1 In-Progress · 4 Accepted (design-only, Phase 6) · 2 Accepted (design cascade done today) · 1 Deferred**

Three-day delta vs. 2026-05-13: 7 CRs moved Proposed → Done; the
five Phase-6 design-only CRs (CR-001 / CR-002 / CR-004 / CR-006 /
CR-007 / CR-012) landed their cascades; CR-003 deferred indefinitely.

#### **Done (Phase 5 implementation closed)**

| CR | Title | Status | Closed |
|---|---|---|---|
| **CR-005** | Portfolio management (rebalancing + attribution) | ✅ **Done** | 2026-05-15 — algorithmic core; runtime wiring deferred to Phase-6 follow-up alongside CR-006. |
| **CR-008** | Persistence layer (SQLite + WAL) | ✅ **Done** | 2026-05-14 — 7 tables, every row carries `account_id` so CR-006 multi-account fits without a schema break. |
| **CR-009** | Yahoo Finance backtest data feed (yfinance, cached) | ✅ **Done** | 2026-05-08 — backtest-only; cache is system-of-record for replays. |
| **CR-010** | Sector rotation (Phase 5+) | ✅ **Done** | 2026-05-14 — regime-driven; gated to Phase 5+. |
| **CR-011** | Currency hedging (Phase 5) | ✅ **Done** | 2026-05-15 — separate ledger; deterministic mark formula; tax accessors. |
| **CR-013** | Regime Detector + Transition Trigger | ✅ **Done** | 2026-05-15 — fills the "phantom regime" gap (B1 / B2 in 2026-05-13). |
| **CR-014** | Fundamentals Provider (CSV-seeded v1) | ✅ **Done** | 2026-05-15 — fills the screener seed-data gap (B5 in 2026-05-13). |
| **CR-015** | Trade Rationale Audit Trail | ✅ **Done** | 2026-05-15 — fills the audit-trail gap (B6 in 2026-05-13). |

**Verdict:** the eight Phase-5 implementation CRs are closed. 1248 tests pass; 474 REQs tracked; ~95% of all REQs at status `TEST`.

#### **In-Progress (foundation done, runtime wiring deferred)**

| CR | Title | Status | Note |
|---|---|---|---|
| **CR-006** | Multi-account management | 🟢 **In-Progress** | Foundation slice landed 2026-05-16 (8 modules in `accounts/`; 61 tests). Runtime wiring — tick fan-out + per-account tax dispatch + risk-layer cross-account gate + household drawdown subscriber + persistence call-site rewrites — deferred to the Phase-6 follow-up. Single-account deployments unaffected. |

#### **Design cascade complete; implementation Phase 6**

| CR | Title | Cascade | Phase 6 code estimate |
|---|---|---|---|
| **CR-001** | Remote notification channels | 2026-05-15 (4 wiki commits) | ~5 days (notifications module + LocalLog/Email/WhatsApp adapters + ApprovalGate + SummaryPublisher + NotificationFanOut). |
| **CR-002** | Quant hypothesis layer | 2026-05-15 (4 wiki commits) | ~3 days (`strategy_lab/quant/`; HypothesisValidator with 5 gates; HypothesisLibrary; overfitting-aware StrategyMetrics). |
| **CR-004** | Web UI (monitor, summary, backtest manager) | 2026-05-15 (4 wiki commits) | ~6 days (stdlib HTTP + child-process isolation + canonical-JSON responses + one mutation endpoint = registry promotion). |
| **CR-007** | Monte Carlo simulation in backtest | **2026-05-16** (4 wiki commits, today) | ~5 days (`backtesting/monte_carlo/`; MCGenerator Protocol; BlockBootstrap / GBM / RegimeStitched; MonteCarloResult percentiles only; meta-loop hook). |
| **CR-012** | Hedge overlay manager (Phase 6) | **2026-05-16** (4 wiki commits, today) | ~4 days (`institutional/hedge_overlay/`; index futures only v1; pure compute_portfolio_beta + HedgeOverlay.size; OverlayLedger mirroring CR-011's pattern). |

**Phase-6 code queue total estimate:** ~23 days excluding CR-006 runtime wiring (~6 days). Parallelisation possible across CR-001 / CR-002 / CR-004 (independent surface areas).

#### **Deferred**

| CR | Title | Status | Rationale |
|---|---|---|---|
| **CR-003** | News-feed secondary signal | 🟡 **Deferred** (2026-05-16) | Re-triage after CR-007 + CR-012 implementation slices ship. News-feed coupling sits at the strategy boundary and is genuinely orthogonal to portfolio mechanics; deferring keeps Phase-6 sequencing tight. No REQ ids reserved or withdrawn. |

---

## Part B: Design-Level Gaps (Not Yet in Any CR)

### B1. **Closed since 2026-05-13** — for the audit trail

These five gaps from 2026-05-13 closed via shipped CRs and no longer
appear in this list:

| Old gap | Closed by | Date |
|---|---|---|
| B1 Regime Detector | CR-013 | 2026-05-15 |
| B2 Regime transition KS trigger | CR-013 (TransitionTracker → KS DEGRADE) | 2026-05-15 |
| B3 Backtest result archive | CR-008 BacktestResultRepository | 2026-05-14 |
| B4 Registry promotion workflow | CR-008 RegistryRepository (HMAC-gated promotion + audit row with token hash, never the token) | 2026-05-14 |
| B5 Fundamentals seed data | CR-014 CSVFundamentalsProvider | 2026-05-15 |
| B6 Trade rationale audit trail | CR-015 TradeRationale | 2026-05-15 |
| B7 Overfitting detection in walk-forward | CR-002 design (overfitting-aware StrategyMetrics + adjusted Sharpe + IC) — pending Phase-6 implementation | design 2026-05-15 |

### B2. **Broker Adapter Error Recovery (Medium)**

**Gap (carried over from 2026-05-13 §B8):** the `BrokerAdapter`
Protocol specifies methods but has no retry / backoff policy for
transient broker failures.

- **Impact:**
  - `LocalBrokerAdapter` never fails by design; live brokers will
    have network hiccups, rate limits, 5xx errors.
  - The execution layer can retry, but the policy for a `positions()`
    call that returns `Err` is unspecified — kill switch? Ignore?
    Backoff?
  - REQ_SDD_ERR_005 specifies exponential backoff for alert retries
    but **not for broker retries**.

- **Affected modules:** `execution/`, `backtesting/`, kill-switch
  integration.

- **Recommendation:** new SDD section `REQ_SDD_BRK_*`:
  - REQ_SDD_BRK_001: transient errors (network, 5xx, rate-limit)
    trigger exponential backoff (base 1s, max 60s, jitter).
  - REQ_SDD_BRK_002: permanent errors (4xx auth, bad symbol) log
    + surface to risk engine / kill switch — never retried.
  - REQ_SDD_BRK_003: retry policy configurable in
    `config/execution.yaml`.
  - The policy plumbing exists *now* but is dead code until a live
    broker adapter lands (currently no live adapter is queued).

- **Size:** 2 days (SDD amendment + 1-day implementation). Not
  Phase-6-gate-blocking; sequence alongside the eventual live-broker
  adapter CR.

---

### B3. **Walk-Forward Window Sizing by Asset Class (Medium)**

**Gap (carried over from 2026-05-13 §B9):** walk-forward uses fixed
windows (train 24m / valid 6m / OOS 6m for phases 1–4; train 60m
for phase 5+) but **doesn't adapt to asset class**.

- **Impact:**
  - Dividend stocks have low turnover; 24-month train is reasonable.
  - Tactical strategies (trend-following) have higher turnover;
    6-month train might be too long (regime shifts faster than the
    window).
  - Turbo derivatives have 6–12 month lifetimes; a 24-month backtest
    window is mostly useless.
  - The regime-stitched MC generator (CR-007) inherits this gap —
    its `regime_window` default is 60 days for all strategies.

- **Affected modules:** `backtesting/walk_forward.py`,
  `strategy_lab/backtester.py`, `backtesting/monte_carlo/generator.py`.

- **Recommendation:** extend `Strategy` Protocol with
  `recommended_walk_forward_windows() -> dict[str, (train_months,
  valid_months, oos_months)]` keyed on strategy class
  (core / tactical / turbo). Default keeps the existing `(24, 6, 6)`;
  per-strategy overrides flow into the backtester + MC generator.
  Scope: SDD amendment (REQ_SDD_ALG_*) + ~1 day code.

- **Size:** 1 day. Not Phase-6-gate-blocking; quality-of-life win
  for Phase 6+ research workflows.

---

### B4. **Portfolio-Level Correlation Monitoring (Medium)**

**Gap (carried over from 2026-05-13 §B10):** the risk engine
(REQ_F_RSK_003) mentions "correlation stacking SHALL trigger
rebalancing or rejection" but **no correlation gate is
implemented** in the current `risk/` engine.

- **Impact:**
  - A 20-position portfolio that is 95% correlated (e.g., all tech
    sector during a sector rally) has no effective diversification.
  - The CR-012 hedge overlay (just landed in design) sizes hedges
    on portfolio *beta*; high cross-position correlation amplifies
    the same shock the overlay is sized for, so the correlation
    blind spot interacts with overlay sizing assumptions.
  - The risk engine's post-trade check (REQ_F_RSK_003) is missing
    from the implementation today.

- **Affected modules:** `risk/`, `portfolio/`,
  `institutional/hedge_overlay/` (post-CR-012 implementation).

- **Recommendation:** add the post-trade correlation gate to the
  risk engine:
  - Compute rolling 60-day correlation matrix of returns across all
    open positions (window matches REQ_F_RSK_003 + REQ_F_HOV_002).
  - Pairwise average correlation > 0.70 → flag for review; > 0.85
    → reject trade.
  - Threshold configurable in `config/risk.yaml`.
  - Scope: risk-engine enhancement + SDD amendment. Sequence
    **after** CR-012 implementation so the overlay's beta-based
    sizing can be checked against a known correlation profile.

- **Size:** 1–2 days. Not Phase-6-gate-blocking.

---

### B5. **MC → Hedge Overlay Sizing Sub-CR (Medium — new since 2026-05-13)**

**Gap (new):** CR-012's `HedgeOverlay.size` takes `current_beta`
as an *input* in v1 — the design explicitly defers the
"sizer consumes Monte-Carlo shock distributions" wiring to a
follow-up sub-CR. The CR-007 cascade landed today specifically
ahead of CR-012 to enable this wiring, but no sub-CR exists yet.

- **Impact:**
  - v1 overlay sizing uses historical-vol-only beta; a Phase-6
    operator's tail-risk picture is incomplete without the MC
    integration.
  - The Phase-6 hedge cap (REQ_F_CAP_011, ≤ 10%) is sized to be
    conservative for *historical* shock distributions; under
    fatter-tailed MC paths the cap may need to flex.
  - Without the sub-CR, the Phase-6 deployment has two layers of
    risk machinery (MC + overlay) that don't talk to each other.

- **Affected modules:** `backtesting/monte_carlo/` (CR-007),
  `institutional/hedge_overlay/` (CR-012),
  `strategy_lab/loop_controller.py` (the meta-loop hook).

- **Recommendation:** open a follow-up CR (CR-016 candidate id) once
  CR-007 + CR-012 implementation slices ship. Scope:
  `HedgeOverlay.size_with_mc(*, portfolio, mc_result, policy, phase)`
  reading the MC 5th-percentile drawdown to size the overlay rather
  than the rolling-beta input. Determinism inherited from both
  parents (REQ_NF_MCS_001 + REQ_NF_HOV_001).

- **Size:** ~3 days post both parent implementations. Not
  Phase-6-gate-blocking — additive to CR-012's existing
  historical-vol path.

---

### B6. **Per-Account Hedge Overlay Sizing (Medium — new since 2026-05-13)**

**Gap (new):** CR-012's `HedgeOverlay.size` is account-agnostic;
the SDS notes "the overlay is account-scoped from day one" but the
sizer's signature takes a single `current_beta` + `household_equity`
pair. CR-006 (multi-account) ships per-account `Account.portfolio`
but no per-account beta computation flows through.

- **Impact:**
  - A multi-account household with a CTO sleeve + a PEA sleeve +
    a paper sleeve has very different per-account beta profiles;
    the overlay sized against `household_equity` may over- or
    under-hedge a specific sleeve.
  - CR-006's `PortfolioGroup.household_drawdown` already aggregates
    across accounts; the overlay sizer should consume per-account
    + household views.

- **Affected modules:** `institutional/hedge_overlay/` (CR-012),
  `accounts/` (CR-006).

- **Recommendation:** the CR-012 implementation slice ships the
  account-agnostic sizer first (matches the cascade scope); the
  per-account follow-up opens after CR-006 runtime wiring lands so
  the sizer can read per-account `Account.portfolio` + the
  `PortfolioGroup` household view in one call. Scope: ~2-day
  signature extension + tests.

- **Size:** Sequenced after both CR-006 runtime wiring + CR-012
  implementation. Not Phase-6-gate-blocking.

---

### B7. **Forward Dividend Estimation (Low)**

**Gap (carried over from 2026-05-13 §B11):** the backtest consumes
historical `Dividend` events but a live deployment needs forward
dividend estimates to set expected yield targets.

- **Impact:**
  - The screener filters by historical yield; a stock that paid 5%
    last year might only pay 3% forward (e.g., dividend cut
    announced).
  - The CR-014 `CSVFundamentalsProvider` has a `forward_yield_est`
    column in its template but the screener doesn't consume it.

- **Recommendation:** low priority; tied to live-broker selection.
  When a live `MarketDataProvider` lands, extend `Fundamentals` with
  `forward_dividend_yield_estimate: Decimal | None` and update the
  screener to prefer forward where available. Until then, the CSV
  seed's historical yield is the system-of-record.

- **Size:** ½ day post-live-broker-adapter. Defer to Phase 7.

---

### B8. **Performance Metrics: Sortino / Calmar / Omega (Low)**

**Gap (carried over from 2026-05-13 §B12):** meta-loop scoring uses
Sharpe only (REQ_F_MTO_003); backtest metrics are limited to CAGR /
max DD / Sharpe per the SDD.

- **Impact:**
  - Sortino (downside deviation) ranks strategies penalising tail
    risk — relevant for Phase 6's 12% drawdown cap.
  - Calmar (CAGR / max DD) is more intuitive for a
    drawdown-constrained mandate.
  - Omega captures left-tail risk; useful for comparing strategies
    with the same Sharpe but different skew.
  - CR-007 (Monte Carlo) just landed in design — the MC percentile
    output is a natural place to compute these tail-aware metrics.

- **Recommendation:** add optional metrics in `BacktestResult` +
  `MonteCarloResult` (`sortino_ratio`, `calmar_ratio`,
  `omega_ratio`, `skew_daily_returns`, `kurtosis_daily_returns`).
  Meta-loop scoring is unchanged in v1 — these metrics surface on
  the dashboard / web UI only. Scope: ~2 days SDD amendment + code.

- **Size:** 2 days. Defer to Phase 7.

---

## Part C: Operational & Deployment Gaps (Not in Spec)

### C1. **Operator Runbook / Manual Recovery (Critical)**

**Gap (carried over from 2026-05-13 §C1):**
`Documentations/Operations.md` is still missing entirely. The
2026-05-13 analysis flagged this as Phase-7 deliverable; nothing
changed in three days.

- **Impact (unchanged):**
  - KS recovery (REQ_S_KS_009) requires "manual operator
    confirmation" but the procedure is unspecified.
  - Multi-account edge cases (CR-006) have no documented decision
    tree.
  - A live deployment is impossible without this.

- **What's new in three days:**
  - CR-008 added the `kill_switch_snapshots` table + repository;
    operator recovery now has a backend to query
    (`SELECT * FROM kill_switch_snapshots ORDER BY at DESC LIMIT 10`).
  - CR-006 foundation slice means a multi-account-recovery section
    now has a concrete shape to document.
  - CR-001 design adds the AnomalyAlert payload — the recovery
    runbook needs to cite the categorised AnomalyAlert categories.

- **Recommendation:** start drafting now alongside the CR-001 /
  CR-004 implementation slices; finalise after both ship so the
  operator's notification + web-UI surfaces are documented. Sections:
  - Kill-switch states + transitions (state machine diagram).
  - Recognising each trigger type (financial / strategy / execution
    / integrity / regime — REQ_S_KS_003..006 + the CR-013
    regime-transition trigger).
  - Recovery decision tree + operator-token generation /
    verification (REQ_S_KS_009 + the CR-008 HMAC-gated audit row).
  - Multi-account recovery (CR-006 — per-account
    AccountScopedTokenVerifier + HOUSEHOLD_CLAIM read sentinel).
  - Emergency stop + restore-from-backup (SQLite WAL recovery,
    snapshot recovery).
  - Post-incident audit (CR-008 repositories — what to query when).

- **Size:** 3–4 days (mostly waiting for CR-001 + CR-004 implementations).

---

### C2. **Configuration Schema Validation (Medium)**

**Gap (carried over from 2026-05-13 §C2):** the system loads 16
YAML files (system / phases / risk / kill_switch / sectors / turbos /
fundamentals / regime / notifications / webui / quant / accounts /
fx_hedger / portfolio_manager / monte_carlo / hedge_overlay) but
no centralised schema validator exists.

- **Impact (unchanged):**
  - A typo in `phases.yaml` (e.g., `max_positions: -5`) is not
    caught until runtime.
  - Operator cannot reason about the full config space; docs are
    scattered across 16 files (up from 10 three days ago — six new
    YAMLs landed in CR-001 / CR-002 / CR-004 / CR-007 / CR-011 /
    CR-012 / CR-013 / CR-014 / CR-015).
  - REQ_SDS_CFG_001 specifies "validated at startup" but the
    validation rules are ad-hoc per file.

- **What's new in three days:**
  - The YAML surface area has grown by 60% (10 → 16 files); the
    cost of a typo went up proportionately.
  - CR-006's `accounts.yaml` adds cross-file invariants
    (account_id collisions between accounts and persistence) the
    runtime cannot catch until it loads both.

- **Recommendation:** treat as a Phase-6 cleanup task. Add a
  `config/schema.yaml` meta-schema (or per-file JSON-Schema files)
  + a `config.validate()` runner that fails fast at startup:
  ```yaml
  # config/schema.yaml — one entry per YAML file
  phases.yaml:
    required: [boundaries, hysteresis_pct]
    properties:
      boundaries: {type: array, items: {type: integer, minimum: 0}}
      hysteresis_pct: {type: number, minimum: 0, maximum: 1}
  accounts.yaml:
    required: [accounts]
    properties:
      accounts:
        items:
          required: [id, tax_model, broker, capital, phase]
          # id collides with persistence default DEFAULT_ACCOUNT_ID
          # → categorised "accounts:reserved_default_id" Err
  ```
  Integrate as a startup gate (`python -m trading_system.config
  --validate-all` exits non-zero on any failure). Operator override
  via `--force` is *not* offered — startup panics keep the
  determinism contract.

- **Size:** 1–2 days. Non-blocking for Phase 6 gate; high-value
  hygiene win.

---

### C3. **Structured Logging Standard (Medium)**

**Gap (carried over from 2026-05-13 §C3, now more acute):** each
module logs differently (`print` / `print` to stderr / file / nothing);
no structured-logging standard.

- **Impact:**
  - Debugging multi-account deployments will be impossible once
    CR-006 runtime wiring ships — no cross-account request
    correlation, no `request_id` per tick.
  - CR-001 notifications fan out alerts; without structured logs,
    operator cannot reconstruct what fired and why.
  - REQ_NF_LOG_001 asks for timestamped logs; the implementation is
    ad-hoc per module.

- **What's new in three days:**
  - CR-006's tick fan-out + CR-001's NotificationFanOut both depend
    on a `request_id` / `correlation_id` flowing through the
    pipeline; without a logging standard, that observability gap
    will block CR-006 runtime-wiring debugging.

- **Recommendation:** adopt the stdlib `logging` module + JSON
  formatter:
  ```python
  # trading_system/observability/logger.py (new module)
  @dataclass(frozen=True, slots=True)
  class LogEntry:
      timestamp: datetime          # UTC
      level: str                   # INFO / WARN / ERROR / DEBUG
      request_id: str              # UUID per AccountRegistry.tick
      account_id: str              # default "default" for single-account
      module: str                  # e.g., "trading_system.risk"
      message: str
      context: Mapping[str, Any]   # structured fields, JSON-serialisable

  # Wire into existing modules — REQ_NF_LOG_001 family.
  logger.info("Trade rejected", extra={
      "request_id": ctx.request_id,
      "account_id": ctx.account_id,
      "reason": "risk_per_trade_breach",
      "trade_size": str(proposal.size),
  })
  ```
  Configuration via a new `config/logging.yaml` (17th YAML).
  Audit + replace `print` calls across the codebase
  (currently ~30 lines).

- **Size:** 1–2 days. Sequence *before* CR-006 runtime wiring so
  the wiring inherits the structured-log shape from day one.

---

## Part D: Sequencing Recommendation

### Path to Phase 6 Gate

The Phase 6 gate opens when CR-001 / CR-002 / CR-004 reach `TEST`,
CR-006 runtime wiring lands, and the operator runbook (C1) covers
the new operational surfaces. CR-007 / CR-012 implementation slices
are Phase-6-internal — they do not block the gate transition.

**Recommended sequence:**

1. **C3 (Structured logging)** — 1–2 days. Lands first so CR-006
   runtime wiring + CR-001 fan-out inherit the structured-log shape.
2. **C2 (Config schema validation)** — 1–2 days. Lands second; the
   sixteenth YAML just landed (CR-012 `hedge_overlay.yaml`) so the
   YAML surface is stable.
3. **CR-006 runtime wiring** — ~6 days. Tick fan-out + per-account
   tax dispatch + risk-layer cross-account gate + household drawdown
   subscriber + persistence call-site rewrites. Single-account path
   must stay bit-identical (REQ_NF_ACC_001).
4. **CR-001 / CR-002 / CR-004 implementation slices** — 5 / 3 / 6 days
   in parallel. Independent surface areas; only weak coupling
   (CR-001 AnomalyAlert is consumed by CR-004 mutation
   notifications + CR-002 rejection notifications).
5. **CR-007 / CR-012 implementation slices** — 5 + 4 days, can run
   in parallel with the above. Independent of CR-006 runtime
   wiring (the historical-vol-only v1 doesn't need per-account
   data).
6. **C1 (Operations.md draft)** — 3–4 days. Drafted in parallel
   with CR-001 / CR-004; finalised after both ship.
7. **B5 + B6 follow-up sub-CRs** — 5 days total. **After** CR-007 +
   CR-012 + CR-006 runtime wiring all land. Not gate-blocking.

**Total path to Phase 6 gate:** ~25–30 days end-to-end with
parallelisation, ~40 days serial. Calendar target end of June 2026
assuming no scope surprises.

### Outside the critical path

These items do NOT block Phase 6 gate and can be worked on
opportunistically:

- **B2 (Broker resilience)** — 2 days; sequence alongside the
  eventual live-broker adapter CR.
- **B3 (Walk-forward window sizing by asset)** — 1 day; quality-of-life
  win for Phase 6+ research.
- **B4 (Correlation monitoring)** — 1–2 days; pair with CR-012
  implementation so overlay sizing has correlation context.
- **B7 (Forward yield)** — ½ day; tied to live-broker selection.
- **B8 (Sortino / Calmar / Omega)** — 2 days; nice-to-have on the
  dashboard.

---

## Part E: Recommended CR Accept/Defer Decisions

### Existing CRs

| CR | Recommendation | Rationale |
|---|---|---|
| **CR-001 / CR-002 / CR-004** | ✅ **Proceed with Phase-6 code in parallel** | Designs approved 2026-05-15; independent surface areas; CR-001 AnomalyAlert is the weak coupling to wire through. |
| **CR-006** | ✅ **Proceed with runtime wiring** | Foundation slice done 2026-05-16; single-account path must stay bit-identical. The follow-up is the single largest Phase-6 risk. |
| **CR-007 / CR-012** | ✅ **Proceed with Phase-6 code** | Cascades closed today; Phase-6-internal so they don't block the gate. CR-007 ships first so CR-012's follow-up MC integration (B5) has a target. |
| **CR-003** | 🟡 **Hold (Deferred 2026-05-16)** | Re-triage post-CR-012; news-feed coupling is orthogonal to portfolio mechanics. |

### Carried-over design gaps

| Gap | Recommendation |
|---|---|
| **B2 (Broker resilience)** | ⚠️ **SDD amendment now; code with live-broker CR** — REQ_SDD_BRK_001..003 reservable. |
| **B3 (Walk-forward window sizing)** | ⚠️ **SDD amendment; Phase-6 implementation** — small enhancement to the Strategy Protocol. |
| **B4 (Correlation monitoring)** | ⚠️ **SDD amendment; pair with CR-012 implementation** — completes REQ_F_RSK_003. |
| **B7 (Forward yield)** | ❌ **Defer to Phase 7** — tied to live-broker selection. |
| **B8 (Sortino / Calmar / Omega)** | ❌ **Defer to Phase 7** — surface on dashboard; meta-loop scoring unchanged in v1. |

### New gaps (this analysis)

| Gap | Recommendation |
|---|---|
| **B5 (MC → overlay sub-CR)** | ✅ **Open as CR-016 after CR-007 + CR-012 implementation** — sub-CR; small surface. |
| **B6 (Per-account overlay sizing)** | ✅ **Open after CR-006 runtime + CR-012 implementation** — sub-CR; small surface. |

### Operational gaps

| Gap | Recommendation |
|---|---|
| **C1 (Operator runbook)** | ✅ **Phase-6 deliverable; start draft alongside CR-001 / CR-004** — essential for live deployment. |
| **C2 (Config schema validation)** | ✅ **Phase-6 cleanup task; 1–2 days** — 16 YAMLs now; the cost of typos is rising. |
| **C3 (Structured logging)** | ✅ **Land *before* CR-006 runtime wiring + CR-001 fan-out** — both depend on `request_id` correlation. |

---

## Summary: Phase 6 To-Do

**Current Phase 6 checklist:**
- 🟢 CR-006 foundation slice — DONE 2026-05-16.
- 🟢 CR-001 / CR-002 / CR-004 / CR-007 / CR-012 — design cascades complete; implementation queued.
- 🟢 CR-008 persistence layer — DONE 2026-05-14.

**To land before Phase 6 gate:**
1. **C3 (structured logging)** — 1–2 days.
2. **C2 (config schema validation)** — 1–2 days.
3. **CR-006 runtime wiring** — ~6 days.
4. **CR-001 / CR-002 / CR-004 implementation** — 14 days parallelised.
5. **CR-007 / CR-012 implementation** — 9 days parallelised (Phase-6-internal; not gate-blocking).
6. **C1 (operations runbook)** — 3–4 days; in parallel with CR-001 / CR-004.

**Phase 6 follow-ups (after gate):**
7. **B5 (MC → overlay sub-CR)** — ~3 days.
8. **B6 (per-account overlay sizing sub-CR)** — ~2 days.
9. **B2 / B3 / B4** — 4–5 days bundled; alongside the live-broker CR.

**Realistic Phase 6 calendar:** ~25–30 days to gate open with parallelisation; end of June 2026 target.

---

## Appendix: Dependency Graph

```
Phase 5 Closed (1248 tests; 474 REQs; ~95% TEST):
  CR-005 ✅  CR-008 ✅  CR-009 ✅  CR-010 ✅
  CR-011 ✅  CR-013 ✅  CR-014 ✅  CR-015 ✅

Phase 5 → Phase 6 boundary:
  CR-006 foundation ✅ (2026-05-16; runtime wiring pending)

Phase 6 Design-Cascade Done:
  CR-001 (notifications) ┐
  CR-002 (quant)         │
  CR-004 (web UI)        ├─→ Phase-6 code queue
  CR-007 (Monte Carlo)   │   (~23 days parallelised)
  CR-012 (hedge overlay) ┘

Phase 6 Critical Path to Gate:
  C3 (logging)  ──┐
                  ├─→ CR-006 runtime wiring
  C2 (config)  ──┘     │
                       ├─→ CR-001 (notifications)
                       ├─→ CR-002 (quant)
                       └─→ CR-004 (web UI)
                              │
                              ├─→ C1 (operations.md)
                              │
                              └─→ ✅ Phase 6 Gate Open

Phase 6 Internal (not gate-blocking):
  CR-007 (MC) ─→ CR-007 code
  CR-012 (overlay) ─→ CR-012 code
       │
       ├─→ B5 sub-CR (MC → overlay sizing)
       │       │
       │       └─→ requires CR-007 code + CR-012 code
       │
       └─→ B6 sub-CR (per-account overlay)
               │
               └─→ requires CR-006 runtime + CR-012 code

Phase 7 / Live-Broker Track:
  Live broker CR (no candidate yet)
       │
       ├─→ B2 (broker resilience)
       └─→ B7 (forward yield)

Deferred indefinitely:
  CR-003 (news feed) — 2026-05-16
```

---

**End of Analysis**
