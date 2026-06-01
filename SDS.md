# System Design Specification (SDS)

**Project:** trading-bot
**Lifecycle phase:** Phase 2 — SDS
**Status:** Approved — Phase 3 (SDD) gate is open
**SRS revision under design:** 7424909 (approved 2026-04-29)
**References:** [SRS](SRS), [`CLAUDE.md`](https://github.com/lfazio/trading-bot/blob/main/CLAUDE.md), [`TASKS.md`](https://github.com/lfazio/trading-bot/blob/main/TASKS.md), [Home](Home)

> **Lifecycle rule.** No low-level code is permitted at this stage. Every component
> below references the SRS requirement IDs it satisfies; absence of a reference is
> a defect. The SDS itself is the artifact required by the DO-178C-inspired
> lifecycle (REQ_NF_LIF_001). After approval, any change re-opens the lifecycle
> from this phase (REQ_NF_LIF_002).

---

## 1. Introduction

### 1.1 Purpose
Define the system architecture: the layers, modules, data flows, and external
interfaces that together satisfy the SRS. The SDS does not specify algorithms,
class internals, or APIs at the function level — those are deferred to Phase 3
(SDD).

### 1.2 Design principles
- **Layered, downward dependencies only.** Higher layers depend on lower; lower
  layers never import from higher (REQ_NF_TRC_001).
- **Pure-core, side-effects-at-edges.** Engines (tax, risk, phase, screener,
  turbo, scoring, backtest) are pure functions of inputs. I/O lives in adapters.
  This is what makes determinism (REQ_NF_DET_001) and reproducibility
  (REQ_NF_REP_001) achievable.
- **Broker- and data-source-agnostic core.** Only the execution and data
  adapter modules know about any concrete broker / data provider
  (REQ_F_BRK_001, REQ_F_BRK_005).
- **Safety as a first-class layer.** The kill switch sits *above* execution and
  cannot be bypassed; no other module may call execution without first checking
  it (REQ_S_KS_002, REQ_S_KS_011).
- **Configuration over code.** Starting capital, phase thresholds, broker
  selection, risk limits, KS triggers — all from `config/`, none hardcoded
  (REQ_F_CAP_001, REQ_F_CAP_004, REQ_F_BRK_004, REQ_O_003).

### 1.3 Notation
- `REQ_xxx_yyy_NNN` — SRS requirement reference; the traceability tool harvests
  these to populate `docs/traceability.csv`.
- `module/` — directory in the source tree.
- `Type` — a domain entity defined in `models/`.
- `~Iface` — a Python `Protocol` / abstract interface.

---

## 2. Architectural Overview

### 2.1 Layer cake (top depends on bottom; never the reverse)

```
                ┌──────────────────────────────────────────────────┐
  L7 Glue       │ main.py · dashboard/ · analytics/                │
                ├──────────────────────────────────────────────────┤
  L6 Research   │ strategy_lab/ (meta-optimization, bounded)       │
                ├──────────────────────────────────────────────────┤
  L5 Sim        │ backtesting/ (deterministic, tax-aware)          │
                ├──────────────────────────────────────────────────┤
  L4 Decision   │ strategies/ · portfolio/ · milestone_controller/ │
                ├──────────────────────────────────────────────────┤
  L3 Engines    │ tax/ · risk/ · phase_engine/ · screener/         │
                │ turbo_selector/ · structured_products/           │
                │ capital_flow/ · safety/ (kill switch)            │
                ├──────────────────────────────────────────────────┤
  L2 Adapters   │ data/ (MarketDataProvider) ·                     │
                │ execution/ (BrokerAdapter)                       │
                ├──────────────────────────────────────────────────┤
  L1 Models     │ models/ (pure data; no I/O)                      │
                ├──────────────────────────────────────────────────┤
  L0 Config     │ config/ (YAML, validated at startup)             │
                └──────────────────────────────────────────────────┘
```

**Override.** `safety/` is logically L3 but enforces a **veto** over L2 and L4:
no execution call proceeds while the kill switch is in `KILL`, and risk-engine
inconsistency raises a kill-switch trigger (REQ_S_KS_002, REQ_F_RSK_005).

### 2.2 Process model
Single-process, event-driven loop. The runtime alternates between:

1. **Tick** — receive market update from `MarketDataProvider`.
2. **Decide** — strategies produce candidate trades (no execution yet).
3. **Filter** — tax gate, risk engine, phase engine, kill switch.
4. **Execute** — surviving trades go to `BrokerAdapter`.
5. **Account** — portfolio updates; capital flow updates; equity curve recorded.
6. **Audit** — log entry; KS monitors evaluate triggers.

Backtests run the same loop with simulated `MarketDataProvider` and `BrokerAdapter`,
which is what guarantees that backtest behavior matches live behavior
(REQ_F_BCT_001, REQ_NF_DET_001).

---

## 3. Module Decomposition

Each module entry lists: **purpose · inputs · outputs · key REQ ids**. Internal
algorithms are deferred to the SDD.

### 3.1 `config/` — L0
- **Purpose:** load, validate, and freeze configuration at startup. Single
  source of all tunables.
- **Files:** `system.yaml`, `phases.yaml`, `risk.yaml`, `tax.yaml`,
  `turbos.yaml`, `structured.yaml`, `kill_switch.yaml`, `meta_loop.yaml`.
- **Inputs:** YAML files; environment variables for secrets (broker credentials).
- **Outputs:** typed `Config` object passed to every module that needs it.
- **Validates:** schema, value ranges (e.g., percentages in `[0, 1]`), cross-field
  invariants (e.g., phase-N upper bound = phase-(N+1) lower bound), mandatory
  fields (REQ_F_CAP_004, REQ_F_BRK_004, REQ_O_003).
- **Covers:** REQ_F_CAP_001, REQ_F_CAP_004, REQ_F_BRK_004, REQ_O_003.

### 3.2 `models/` — L1
- **Purpose:** pure domain types; no I/O, no logic beyond validation.
- **Types (non-exhaustive):** `Money`, `Currency`, `Instrument`, `Stock`,
  `Turbo`, `StructuredProduct`, `Position`, `Order`, `Trade`, `Dividend`,
  `Account`, `Phase` (enum 1–6), `MarketRegime` (enum), `Injection`,
  `EquityPoint`, `KillSwitchState` (enum), `ImprovementReport`.
- **Covers:** scaffolds for all REQ_F_xxx, REQ_S_KS_xxx, REQ_F_MTO_xxx, etc.

### 3.3 `data/` — L2 — `MarketDataProvider`
- **Purpose:** abstract market-data access (historical and live).
- **Interface (`MarketDataProvider`):** `bars(instrument, timeframe, start, end)`,
  `latest(instrument)`, `dividends(instrument, year)`, `fundamentals(instrument)`.
- **Implementations:**
  - `MockProvider` — synthetic series, deterministic seed; the conformance
    baseline.
  - `YFinanceMarketDataProvider` (CR-009 cascade, REQ_F_DAT_001..010) — backtest
    historical-data adapter sitting at L2 in a `data/yfinance/` sub-package
    (`provider`, `cache`, `mappers`, `symbols`). Cache-first reads; live-mode
    instantiation panics by construction. Sub-components:
    - `cache.YFinanceCache` — local persistence keyed on
      `(symbol, timeframe, start, end)`; system of record for replay
      determinism (REQ_NF_DAT_001). **CR-021 (2026-05-23):** lookup
      is two-pass — exact-key first, then an envelope scan that
      reads bars from any cached file whose stored window contains
      the requested range, sliced to `start <= bar.at <= end`.
      Widest envelope wins; output is bit-identical to an exact-key
      recorder run for `[start, end]`. **CR-022 (2026-05-23):** the
      provider also exposes `fetch_live_bars(...)` — bypass-cache
      network fetch the paper bar source uses on its post-backfill
      poll; falls back to the envelope cache on network failure or
      `allow_network=False`. **CR-023 (2026-05-30):** the
      fallback path goes through `YFinanceCache.get_bars_overlap`
      — a third-pass overlap-tolerant scan that returns the
      cached prefix sliced to the intersection of
      `[file_start, file_end]` and `[key.start, key.end]` even
      when `file_end < key.end`. Backtest replays
      (REQ_NF_DAT_001) keep using the strict envelope — overlap
      tolerance is live-poll-fallback-only.
    - `mappers` — pure `yfinance.DataFrame -> list[Bar]` and
      `yfinance.Series -> list[Dividend]` converters; Decimal-only at the
      boundary (REQ_F_DAT_007).
    - `symbols` — Yahoo-suffix lookup (`ASML.AS`, `BNP.PA`, `.L`).
  - One or more future concrete providers (broker-feed, public CSVs, etc.).
- **Covers:** REQ_F_BCT_001 (deterministic feed), REQ_F_SCR_001 (fundamentals),
  REQ_F_BCT_005 (dividends), REQ_NF_DET_001, REQ_F_DAT_001, REQ_F_DAT_002,
  REQ_F_DAT_003, REQ_F_DAT_004, REQ_F_DAT_005, REQ_F_DAT_006, REQ_F_DAT_007,
  REQ_F_DAT_008, REQ_F_DAT_009, REQ_F_DAT_010, REQ_NF_DAT_001.

### 3.4 `execution/` — L2 — `BrokerAdapter`
- **Purpose:** abstract every broker operation; isolate broker-specific code.
- **Interface (`BrokerAdapter`):** `submit(order)`, `cancel(order_id)`,
  `positions()`, `account_state()`, `instrument(symbol)`, `subscribe(symbols)`.
- **Implementations:**
  - `LocalBrokerAdapter` — in-process deterministic broker that
    simulates fills, fees, and slippage from operator-supplied
    ticks. The conformance baseline for every other adapter
    (REQ_F_BRK_002).
  - **CR-025 (2026-05-30):** `PaperBrokerAdapter` — paper-trading
    adapter that simulates fills against **live** market prices.
    Same surface as `LocalBrokerAdapter` but takes a
    `MarketDataProvider` slot (typically
    `YFinanceMarketDataProvider`) + fee/slippage models +
    starting cash; calls `market_data.latest(instrument)`
    inside `submit()` to seed the fill price. No credentials.
    Passes the same conformance suite (REQ_F_PAP_012). The
    legacy `webapp/runtimes/paper_trading.py` wrapper is
    deprecated and scheduled for removal once operators have
    migrated to running paper sessions through
    `LiveTradingRuntime + PaperBrokerAdapter`.
  - Live-broker adapters remain deferred per REQ_F_BRK_003 +
    enter the lifecycle through their own SRS amendment + the
    conformance gate.
- **Selection:** `config.broker.adapter` chooses the active
  implementation; v1 closed set is `{"local", "paper"}` +
  whatever live-broker selectors land via REQ_F_BRK_003
  amendments (REQ_F_BRK_004 + REQ_F_PAP_013).
- **No upstream module** (L3+) imports a concrete broker; only `BrokerAdapter`
  (REQ_F_BRK_005).
- **Covers:** REQ_F_BRK_001 … REQ_F_BRK_005, REQ_F_PAP_011..014.

### 3.5 `tax/` — L3
- **Purpose:** France CTO (PFU) tax engine plus the tax-aware trade gate.
- **Inputs:** gross gain/dividend, fees, expected profit; tax rate from config.
- **Outputs:** net amount; boolean trade-validity verdict.
- **Operations:** `net_gain(gross)`, `net_dividend(gross)`, `trade_passes_gate(expected_net_profit, fees)`.
- **Phase 5+:** tax-loss harvester operates on realized PnL ledger.
- **Covers:** REQ_F_TAX_001, REQ_F_TAX_002, REQ_F_TAX_003, REQ_F_TAX_004,
  REQ_F_TAX_005, REQ_F_TAX_006, REQ_C_TAX_001.

### 3.6 `phase_engine/` — L3
- **Purpose:** decide the active phase from `equity + injected_capital` and
  expose the phase-specific constraints to all dependent modules.
- **State machine:** monotone upgrades, hysteresis on downgrades (configurable
  buffer, default 10% below the upper boundary of the lower phase).
- **Outputs:** `Phase`, plus a `PhaseConstraints` record (max positions,
  trades/month, allocation targets, turbo cap, risk-per-trade band, max DD).
- **Covers:** REQ_F_CAP_002, REQ_F_CAP_003, REQ_F_CAP_004, REQ_F_CAP_005,
  REQ_F_CAP_006, REQ_F_CAP_007, REQ_F_CAP_008, REQ_F_CAP_009, REQ_F_CAP_010,
  REQ_F_CAP_011, REQ_F_CAP_013.

### 3.7 `capital_flow/` — L3
- **Purpose:** track initial capital, every external injection, total deployed
  capital, equity. Provide the canonical "performance excluding injections"
  series.
- **Outputs:** `total_capital()`, `equity_excl_injections_curve()`,
  `injection_timeline()`.
- **Consumers:** `phase_engine/`, `risk/`, `backtesting/`, `analytics/`.
- **Covers:** REQ_F_CFL_001, REQ_F_CFL_002, REQ_F_CFL_003, REQ_F_CFL_004.

### 3.8 `screener/` — L3
- **Purpose:** EU dividend equity screener.
- **Pipeline:** universe → filter (yield 3–7%, payout < 70%, FCF > 0,
  D/E < 1.5, ≥ 5 y dividend history) → score (stability, yield quality,
  valuation) → ranked list.
- **Inputs:** fundamentals via `MarketDataProvider`.
- **Covers:** REQ_F_SCR_001, REQ_F_SCR_002.

### 3.9 `strategies/` — L4
- **Purpose:** generate trade candidates.
- **Interface:** `Strategy.evaluate(state) -> list[TradeProposal]`. State =
  market snapshot + portfolio + phase constraints.
- **Implementations:**
  - `CoreStrategy` — long-term holding, dividend compounding, low turnover
    (REQ_F_STR_001).
  - `TacticalStrategy` — trend following, breakout confirmation, pullback
    entries (REQ_F_STR_002).
  - `EnsembleStrategy` — Phase 6 multi-strategy harness with vol-targeting and
    risk-parity weights (REQ_F_STR_004).
- **Validation:** every shipped strategy carries a walk-forward validation
  certificate produced by `strategy_lab/` (REQ_F_STR_003).
- **Covers:** REQ_F_STR_001 … REQ_F_STR_004.

### 3.10 `turbo_selector/` — L3
- **Purpose:** select turbo candidates under hard rules.
- **Pipeline:** filter (knockout < 5%, spread > 1.5%, leverage above phase cap,
  low liquidity, extreme vol) → score (`0.35·KO + 0.25·LE + 0.20·cost +
  0.20·move`) → select; below-threshold → no trade.
- **Constraints:** risk = invested capital only; phase-capped exposure.
- **Inputs:** turbo universe via `MarketDataProvider`; current phase from
  `phase_engine/`.
- **Covers:** REQ_F_TRB_001, REQ_F_TRB_002, REQ_F_TRB_003, REQ_F_TRB_004,
  REQ_F_TRB_005, REQ_F_TRB_006.

### 3.11 `structured_products/` — L3
- **Purpose:** evaluate, gate, and size structured-product allocations.
- **Components:** `Classifier` (autocallable / barrier / capital-protected /
  leveraged certificate), `Decomposer` (equity-equiv, hidden leverage,
  worst-case loss, BE probability — non-decomposable products are rejected),
  `RegimeGate` (allowed: low-vol / sideways / stable-macro; forbidden:
  high-vol / crisis / liquidity stress), `IssuerDiversification`,
  `StressTester` (crash / vol expansion / correlation spike).
- **Allocation cap:** ≤ 10% portfolio; no stacking with turbos on the same
  underlying.
- **Covers:** REQ_F_STP_001, REQ_F_STP_002, REQ_F_STP_003, REQ_F_STP_004,
  REQ_F_STP_005, REQ_F_STP_006, REQ_F_STP_007.

### 3.12 `risk/` — L3
- **Purpose:** enforce all risk limits before a trade reaches execution.
- **Pre-trade checks:** per-trade size band (phase-dependent), single-asset
  exposure cap, correlation guard (with current portfolio), regime
  compatibility, stop-loss attached.
- **Post-trade checks (continuous):** drawdown, portfolio-level vol cap (Phase
  5+), correlation drift.
- **Failure mode:** any internal inconsistency → raise a kill-switch
  integrity trigger.
- **Covers:** REQ_F_RSK_001, REQ_F_RSK_002, REQ_F_RSK_003, REQ_F_RSK_004,
  REQ_F_RSK_005, REQ_F_CAP_012, REQ_F_CAP_014.

### 3.13 `safety/` — L3 (with veto over L2/L4) — Kill Switch
- **Purpose:** non-bypassable global override.
- **Components:**
  - `state_manager.py` — owns the `KillSwitchState` (ACTIVE / DEGRADED / KILL).
    Single writer; readers everywhere.
  - `monitor.py` — periodic evaluation of registered triggers.
  - `anomaly_detector.py` — feeds (financial, strategy, execution, integrity).
  - `kill_switch.py` — public façade: `must_halt() -> bool`,
    `current_state()`, `request_recovery(operator_token)`.
  - `alert_system.py` — operator notification on state transitions.
- **Override priority:** `KillSwitch > RiskEngine > Strategy > Execution`;
  encoded by mandatory `must_halt()` check in the execution path.
- **Recovery:** all-conditions-met **and** explicit operator confirmation
  (cryptographic token) — never auto-recovers.
- **Audit:** every state transition writes a full snapshot
  (positions, pending orders, equity, recent decisions) — REQ_NF_AUD_001.
- **Runtime immutability:** trigger thresholds load at startup and are not
  re-readable until restart (REQ_S_KS_010).
- **Covers:** REQ_S_KS_001, REQ_S_KS_002, REQ_S_KS_003, REQ_S_KS_004,
  REQ_S_KS_005, REQ_S_KS_006, REQ_S_KS_007, REQ_S_KS_008, REQ_S_KS_009,
  REQ_S_KS_010, REQ_S_KS_011, REQ_S_KS_012, REQ_NF_AUD_001.

### 3.14 `portfolio/` — L4
- **Purpose:** authoritative portfolio state.
- **State:** cash, positions, realized gains, dividends, **after-tax equity
  curve** (REQ_F_PRT_001 — the after-tax curve is the primary one; gross is a
  derived view, never the optimization target).
- **Phase 6 add-on:** NAV-style reporting + P&L attribution
  (REQ_F_PRT_002).
- **Diversification:** rejects new positions that would breach single-asset
  dominance limits (REQ_F_PRT_003).
- **Covers:** REQ_F_PRT_001, REQ_F_PRT_002, REQ_F_PRT_003.

### 3.15 `milestone_controller/` — L4
- **Purpose:** validate milestone crossings and unlock controlled scaling.
- **Inputs:** equity, capital flow, recent KS history, performance stability
  metrics.
- **Conditions to validate a milestone:** stable returns AND low drawdown AND
  strategy consistency AND no recent KS event.
- **Effect on success:** ≤ +10–20% exposure unlock (gradual, never
  exponential).
- **Fake-growth detector:** rejects scaling triggered by overfitting gains,
  vol-spike profits, or single-trade anomalies.
- **Covers:** REQ_F_MIL_001, REQ_F_MIL_002, REQ_F_MIL_003, REQ_F_MIL_004.

### 3.16 `backtesting/` — L5
- **Purpose:** deterministic simulation; the *only* sanctioned way to evaluate
  strategy performance.
- **Sub-components:**
  - `clock.py` — discrete event clock (no wall-clock dependency).
  - `market_replay.py` — reads from `MarketDataProvider`; supports synthetic
    regime stitching for stress runs.
  - `fee_model.py` — broker-parameterized fees & spreads.
  - `slippage_model.py`.
  - `knockout_simulator.py` — turbo barrier checks.
  - `dividend_simulator.py`.
  - `tax_apply.py` — calls `tax/` to convert gross to net at realization.
  - `injection_scheduler.py` — replays the explicit injection timeline.
  - `walk_forward.py` — train/validation/OOS harness; Phase 5+ uses extended
    windows covering multiple regime crossings.
- **Determinism:** seeded; same inputs → identical outputs (REQ_NF_DET_001).
- **Covers:** REQ_F_BCT_001, REQ_F_BCT_002, REQ_F_BCT_003, REQ_F_BCT_004,
  REQ_F_BCT_005, REQ_F_BCT_006, REQ_F_BCT_007, REQ_F_BCT_008, REQ_F_BCT_009,
  REQ_F_CFL_004, REQ_NF_DET_001, REQ_F_TAX_005.

### 3.17 `strategy_lab/` — L6 — Meta-Optimization
- **Purpose:** bounded research engine. Runs only offline; never executes
  trades (REQ_F_MTO_001, REQ_C_CLA_002).
- **8-step pipeline (REQ_F_MTO_002):**
  1. **`generator.py`** — Claude proposes N candidate variants
     (parameter / logic / filter / regime tweaks) under the rule
     *no structural risk increase* (REQ_C_CLA_001).
  2. **`backtester.py`** — wraps `backtesting/` for batch runs.
  3. **`evaluator.py`** — computes CAGR (net after tax), max DD, Sharpe,
     turnover, exposure profile, tail risk.
  4. **`risk_guard.py`** — hard rejection on DD breach, turnover excess,
     unstable cross-regime performance, leverage drift, parameter
     sensitivity (overfitting proxy).
  5. **walk-forward gate** — OOS collapse → reject (REQ_F_MTO_004).
  6. **scoring** — `0.4·net_after_tax + 0.3·sharpe + 0.2·stability +
     0.1·dd_penalty` (REQ_F_MTO_003).
  7. **`optimizer.py`** — pick top 1–3 only if they outperform baseline
     **and** do not raise risk profile; safe-self-improvement check:
     `new_risk ≤ baseline_risk` AND `new_return / new_risk > baseline`
     (REQ_F_MTO_006).
  8. **`registry.py`** — versioned, immutable storage of validated
     strategies; experimental ones flagged separately (REQ_F_MTO_005).
- **Output per cycle:** `ImprovementReport` (best id, deltas, risk
  assessment, rejected candidates, reasons) — REQ_F_MTO_007.
- **Regime evaluation:** strategies run across bull / bear / sideways /
  high-vol; failure in any → reject or downgrade (REQ_F_MTO_008).
- **Covers:** REQ_F_MTO_001 … REQ_F_MTO_008, REQ_C_CLA_001, REQ_C_CLA_002.

### 3.18 `analytics/` — L7
- **Purpose:** performance and monitoring computations.
- **Outputs:** equity curve (after-tax), drawdown series, exposure by class,
  attribution (Phase 6).
- **Logging:** trades, KS events, ImprovementReports — timestamped
  (REQ_NF_LOG_001).
- **Covers:** REQ_F_PRT_002, REQ_NF_LOG_001.

### 3.19 `dashboard/` — L7
- **Purpose:** display current phase, allocation, turbo exposure,
  after-tax performance, drawdown, trade history.
- **Implementation note (deferred to SDD):** read-only view of `analytics/`;
  no trading actions.
- **Covers:** REQ_F_DSH_001.

### 3.20 `main.py` — L7
- **Purpose:** end-to-end demo / runtime entry point. Connects (mock or
  selected `BrokerAdapter`) → runs screener → generates trades → applies
  phase logic → simulates portfolio → displays after-tax results.
- **Covers:** REQ_O_001, REQ_O_002, REQ_O_003.

### 3.21 `wealth_ops/sector_rotator/` — L4 (Phase 5+) (CR-010)
- **Purpose:** Phase-5+ sector-rotation engine. Tilts equity exposure
  across sectors as `MarketRegime` evolves; off by default for phases
  1-4 so the existing `CoreStrategy` / `TacticalStrategy` paths stay
  undisturbed.
- **Sub-components:**
  - `regime_sector_bias` — config-loaded mapping `MarketRegime -> dict[Sector, RelativeWeight]` (REQ_F_SCT_002).
  - `policy` — `RotationPolicy(min_holding_days, max_rotations_per_quarter, whipsaw_dampener)` (REQ_F_SCT_003 / 004 / 006).
  - `rotator` — `SectorRotator.evaluate(state) -> list[RotationProposal]`; consumed by the strategy layer alongside other proposals (REQ_F_SCT_007 carries provenance through).
  - `taxonomy` — operator-registered canonical sector vocabulary (REQ_F_SCT_005); unknown sectors emitted by the screener surface `Err("data:unknown_sector:<sector>")`.
- **State:** holding-period state per sector; persistence joins via CR-008 once that lands.
- **Inputs:** `MarketRegime`, screener output (`tuple[ScoredStock, ...]`), live `Clock`, current portfolio weights.
- **Outputs:** `tuple[RotationProposal, ...]` carrying source / dest weights, source regime, decision timestamp, policy id (REQ_F_SCT_007).
- **Determinism:** REQ_NF_SCT_001 — bit-identical proposals for identical `(regime, screener output, holding-state, clock)` tuples; replay shares the engine's RNG seed via the registry.
- **Covers:** REQ_F_SCT_001, REQ_F_SCT_002, REQ_F_SCT_003, REQ_F_SCT_004, REQ_F_SCT_005, REQ_F_SCT_006, REQ_F_SCT_007, REQ_NF_SCT_001.

### 3.22 `persistence/` — L2 — SQLite system-of-record (CR-008)
- **Purpose:** durable storage for every aggregate root the engine
  produces; replaces the in-memory + JSON-lines defaults shipped in
  Phase 5. Single SQLite database file (default
  `data/state.sqlite`), WAL mode, single-writer / many-reader so
  the trading process writes and CR-004's web UI / external
  inspection tools can read concurrently.
- **Sub-components:**
  - `schema.py` — Python definitions of every table the
    repositories map onto; one frozen dataclass per row shape;
    references CR-006's `account_id` column on every aggregate
    (REQ_F_PER_009).
  - `mappers.py` — pure converters between domain dataclasses
    (e.g., `EquityPoint`, `Trade`, `RegistryEntry`,
    `KillSwitchTrigger`, `RotationProposal`, `Hypothesis`) and
    row tuples. Decimal-as-TEXT and ISO-8601 datetimes at the
    boundary (REQ_F_PER_005).
  - `repositories.py` — one repository per aggregate root
    (REQ_F_PER_002):
    - `PortfolioRepository` — equity-curve points, realized /
      dividend totals, positions snapshot.
    - `CapitalFlowRepository` — initial + injection ledger.
    - `RegistryRepository` — strategy entries + the operator-
      token-authenticated promotion flow (REQ_F_PER_006).
    - `KillSwitchSnapshotRepository` — replaces the
      `FileSnapshotSink` default backend behind the same
      `SnapshotSink` Protocol (REQ_F_PER_008).
    - `BacktestResultRepository` — backtest archive keyed on
      `(strategy_id, git_sha, config_hash, seed)` (REQ_F_PER_007).
    - `TradeRationaleRepository` — CR-015 audit trail target.
    - `HoldingStateRepository` — CR-010 sector-rotator cursor
      durability.
    - `FundamentalsRepository` — CR-014 cache target.
    - `HypothesisRepository` — CR-002 PENDING / VALIDATED /
      REJECTED state.
  - `migrations/` — plain SQL files numbered `0001_*.sql`,
    `0002_*.sql`, ...; applied in lexicographic order at startup
    (REQ_F_PER_004).
  - `connection.py` — `Connection` wrapper that opens SQLite with
    WAL + `foreign_keys=ON`; the ONLY place `sqlite3` is imported
    (REQ_F_PER_010).
- **Transactions:** every repository call wraps its writes in
  `BEGIN IMMEDIATE ... COMMIT` (or `ROLLBACK` on `Err`). No
  partial-update window (REQ_F_PER_003).
- **Determinism:** `REQ_NF_PER_001` — write a frozen dataclass,
  read it back, equality holds. Migrations carry forward + reverse
  pairs so a round-trip across schema versions preserves shape.
- **Configuration:** `config/persistence.yaml` carries the DB path,
  WAL journal-mode toggle, busy-timeout, and the operator-token
  HMAC seed (loaded once at startup; REQ_SDS_INT_004 frozen).
- **Covers:** REQ_F_PER_001, REQ_F_PER_002, REQ_F_PER_003,
  REQ_F_PER_004, REQ_F_PER_005, REQ_F_PER_006, REQ_F_PER_007,
  REQ_F_PER_008, REQ_F_PER_009, REQ_F_PER_010, REQ_NF_PER_001.

### 3.23 `accounts/` — L7 — Multi-account orchestration (CR-006)
- **Purpose:** the runtime's account fan-out. Owns the collection of
  `Account` aggregates (each holding its own broker / portfolio /
  capital_flow / phase_engine / tax_model / risk-overlay), dispatches
  every market-data tick to every account's decisioning pipeline, and
  surfaces household-level read views for the dashboard and the
  cross-account risk gate. Sits at L7 alongside `main.py` because it
  composes lower layers without owning their algorithms.
- **Backwards compatibility:** a deployment with no `accounts.yaml`
  SHALL run as a single `Account("default")` constructed from the
  existing `system.yaml` + `phases.yaml` + `risk.yaml` files;
  `main.py`'s orchestration loop SHALL traverse the registry without
  the operator needing to touch any config. The dashboard SHALL render
  the same single-account view it does today (REQ_F_ACC_003 /
  REQ_NF_ACC_001).
- **Sub-components:**
  - `account.py` — the `Account` aggregate (frozen identity; mutable
    cursor for the broker handle, portfolio, capital_flow). Carries
    the canonical `AccountId` from `models/identifiers.py` so the
    persistence layer's `account_id` columns join cleanly (REQ_F_ACC_001).
  - `registry.py` — `AccountRegistry`; owns the collection, dispatches
    ticks in lexicographic-by-`account_id` order so multi-account
    backtests stay deterministic under REQ_NF_DET_001 (REQ_F_ACC_002).
  - `tax_model.py` — `TaxModel` Protocol plus `FranceCTOTaxModel` as
    the default implementation. The tax engine (`tax/`) gains a
    per-account dispatch so future models (PEA, foreign tax-holiday,
    paper / zero-tax) register without amending `tax/`'s public
    surface (REQ_F_ACC_005). REQ_C_TAX_001 stays the canonical default.
  - `group.py` — `PortfolioGroup`, the read-only household aggregator;
    exposes `household_equity()`, `household_drawdown()`,
    `exposure_by_instrument()`, currency-normalised equity series.
    No write methods (REQ_F_ACC_007).
  - `cross_account_risk.py` — single-asset concentration gate that
    runs before order submission; consults the household's aggregate
    position in the candidate instrument across all accounts and
    rejects with categorised `Err("risk:cross_account_concentration:<symbol>")`
    when the configured cap is breached (REQ_F_ACC_008).
  - `household_drawdown_trigger.py` — kill-switch trigger producer
    that watches `PortfolioGroup.household_drawdown()` and emits
    `KillSwitchTrigger` rows on cap breach. Wires into `safety/`'s
    existing trigger surface (REQ_F_ACC_009).
- **Configuration:** new `config/accounts.yaml` lists every account
  with its `account_id`, broker adapter selection, starting capital,
  tax model id, phase config overlay (or inherits system default),
  risk overlay, and operator-token public material. Absent file =
  single-account legacy mode.
- **Persistence:** the persistence layer's `account_id` columns
  (REQ_F_PER_009 / REQ_SDD_PER_008) already exist; no schema migration
  is required when CR-006's code lands in Phase 6 — repositories
  simply start passing real `account_id` values instead of the
  `"default"` sentinel.
- **Operator-token scope:** token verification at write boundaries
  (KS recovery, registry promotion, capital injection) consumes the
  embedded `account_id` claim and rejects mismatches; the existing
  `HmacOperatorTokenVerifier` gains an `account_id` slot. Read paths
  authorise at the household level (REQ_F_ACC_010).
- **Operator-token lifecycle (CR-024 amendment, 2026-05-26):**
  the `AccountScopedTokenVerifier` ships with the
  `REQ_F_ACC_010` HMAC-SHA256 envelope. The CR-024 cascade adds
  five lifecycle slices documented as new sub-components:
  - `token_revocation_list.py` — in-memory `TokenRevocationList`
    backed by the new `OperatorTokenRevocationRepository`. The
    list is loaded once at startup + a callback rehydrates it
    on every write through the repository. Lookups are O(1)
    (set semantics); the revocation check precedes the TTL
    check inside `verify()` (REQ_F_TOK_002).
  - Token format change — every newly-issued token carries a
    `jti = uuid4().hex` segment between the `account_id` and
    signature: `<iso_timestamp>:<account_id>:<jti>:<hex_signature>`.
    Legacy three-segment tokens continue to verify (no `jti`
    ⇒ no revocation possible; the verifier treats them as
    pre-CR-024 grandfathered tokens — REQ_F_TOK_001).
  - Multi-secret slot — `previous_secret: bytes | None = None`
    on the verifier constructor; `verify()` tries `secret` then
    `previous_secret` in order; `issue()` ALWAYS signs with
    `secret`; `rotate_secret(new_secret)` atomically moves
    `secret → previous_secret` + installs the new value
    (REQ_F_TOK_003).
  - Expiry-warning accessor —
    `seconds_until_expiry(token) -> Option[int]` returns the
    remaining lifetime, or `Nothing()` for expired / invalid
    tokens. The dashboard's auth banner consumes this with a
    `warn_below_seconds` knob (default 60 s) per REQ_F_TOK_004.
  - Persistence — new migration `0007_token_revocations.sql`
    adds the `operator_token_revocations` table with
    `(account_id, jti)` primary key + `revoked_at` + `reason`
    columns. New `OperatorTokenRevocationRepository` follows
    the CR-008 repository shape (write-once append; idempotent
    re-add); falls under REQ_F_PER_002 / 003 / 009 invariants.
  - Structured audit — every lifecycle event (`issue` /
    `verify_ok` / `verify_failed` / `revoke` / `rotate_secret`)
    SHALL emit a `LogCategory.SECURITY` structured-log line
    carrying `account_id` + `jti` (when present) + categorised
    outcome (`"ok"` / `"expired"` / `"revoked"` /
    `"bad_signature"` / `"bad_format"`). The audit SHALL NOT
    include the raw secret nor the raw token — only the `jti`
    and a `token_hash = sha256(token)` for cross-reference with
    persisted audit rows (REQ_NF_TOK_001).
  - Operator CLI — `trading-bot issue-token --account-id <id>
    [--ttl <s>] [--secret-env <var>]` delegates to
    `AccountScopedTokenVerifier.issue` and emits the token on
    stdout. The secret SHALL be read from an environment variable
    (default `TRADING_BOT_OPERATOR_SECRET`); raw secrets SHALL
    NEVER reach argv (REQ_F_TOK_005).
- **Determinism / replay:** REQ_NF_ACC_001 — replays across multiple
  accounts SHALL produce bit-identical results given the same
  per-account inputs (broker fixture, capital-flow seed, screener
  output). Tick fan-out order is deterministic per REQ_F_ACC_002.
- **Covers:** REQ_F_ACC_001..010, REQ_NF_ACC_001, REQ_F_TOK_001..005,
  REQ_NF_TOK_001.

### 3.24 `notifications/` — L3 — Remote channels & operator approval (CR-001)
- **Purpose:** generalise the KS-scoped `AlertChannel` (REQ_SDS_INT_003) into a
  multi-payload notification surface and add the operator-in-the-loop pieces
  (trade-approval gate, scheduled digests, anomaly alerts). Code lands in
  Phase 6; this section pins the design surface.
- **Sub-components:**
  - `channel.py` — `NotificationChannel` Protocol (REQ_F_NOT_001) with one
    method `deliver(payload) -> Result[None, str]`. `AlertChannel` becomes a
    narrowed sub-Protocol (`AlertChannel(NotificationChannel[KillSwitchEvent])`)
    so the safety layer keeps its tight contract.
  - `payloads.py` — frozen dataclasses for the closed payload union:
    `KillSwitchEvent`, `TradeApprovalRequest`, `Summary`, `AnomalyAlert`,
    `Error`. Each carries the minimum-necessary fields (REQ_NF_NOT_003).
  - `approval.py` — `ApprovalGate(channels, threshold, timeout, verifier)`
    interposed between the per-account `RiskEngine` and order submission. The
    gate's `await_response(proposal) -> Result[ApprovalResponse, str]` blocks
    on a signed response or times out with `notifications:approval_timeout:
    <request_id>` (REQ_F_NOT_004 default-deny). Response verification reuses
    `HmacOperatorTokenVerifier` extended with CR-006's `account_id` claim
    (REQ_F_NOT_005 / REQ_SDD_ACC_007).
  - `digest.py` — `SummaryPublisher` with `daily` / `weekly` / `monthly`
    schedules; canonical-key + fixed-timestamp serialisation so identical
    inputs produce byte-identical bodies (REQ_NF_NOT_002).
  - `fanout.py` — `NotificationFanOut(channels, retry_policy)` dispatches a
    payload to every configured channel; per-channel retry with exponential
    backoff up to 3 attempts (mirrors REQ_SDD_ERR_005); a failing channel
    SHALL NOT block other channels or the trade-execution path (REQ_NF_NOT_001).
  - `channels/local_log.py`, `channels/email.py`, `channels/slack.py` —
    bundled adapters; `LocalLogChannel` is the conformance baseline (always
    available, JSON-lines to disk).
- **Wiring:** `safety/alert_system.py` switches from owning its own channel
  list to consuming `NotificationFanOut`; existing operator configs (KS-only)
  continue to work because the fan-out treats a single registered channel as a
  degenerate case (REQ_F_NOT_003 backwards compatibility).
- **Configuration:** new `config/notifications.yaml` — channel list, per-channel
  credentials (sourced from `.env` per existing secrets discipline), schedule
  table, `approval_threshold` (per phase), `approval_timeout_seconds`.
  `REQ_SDS_CFG_001` is amended in-place to "nine YAMLs" (the `system / phases
  / risk / kill_switch / sectors / turbos / persistence / accounts /
  notifications` set).
- **Persistence:** approval-flow audit rows persist through
  `RegistryRepository`-style audit semantics (REQ_F_PER_006 pattern), keyed
  on `(account_id, request_id, decided_at)`; the raw operator token is never
  persisted, only `SHA-256(token)`. Schema slot is reserved in CR-008's
  Phase-6 follow-up migration (TradeApprovalAuditRepository under
  `persistence.repositories.approvals` — design only; table created when CR-001
  Phase-6 code lands).
- **Determinism / replay:** `REQ_NF_NOT_002` — `SummaryPublisher.render(now,
  portfolio_state, registry_state, account_id)` returns a deterministic body.
  Channel `deliver` calls are inherently non-deterministic (network); tests
  use `LocalLogChannel` as the deterministic surface.
- **Operator-token scope:** Approval responses inherit CR-006's per-account
  scoping. A response whose embedded `account_id` does not match the
  proposal's target account SHALL be rejected with the existing
  `registry:token_invalid` (no new error category; REQ_F_NOT_005).
- **Covers:** REQ_F_NOT_001..008, REQ_NF_NOT_001..003.

### 3.25 `webui/` — L7 — HTTP transport for monitoring, summary, registry promotion (CR-004)
- **Purpose:** HTTP API + small SPA at L7 alongside `main.py` / `accounts/`.
  Read access over the existing `analytics/` / `portfolio/` /
  `strategy_lab/registry/` / `backtesting/` reads (mediated by the CR-008
  persistence repositories); the sole mutating endpoint is operator-token-
  gated registry promotion, which already exists in the persistence layer
  (REQ_F_PER_006). Code lands in Phase 6; this section pins the L7
  placement, the route catalogue, the auth wiring, and the job-queue
  shape so the Phase-6 slice opens against a settled surface.
- **Sub-components:**
  - `api.py` — HTTP server. The bundled implementation SHALL be stdlib
    (`wsgiref.simple_server` for blocking dev / single-operator MVP;
    `http.server` for a thin worker). Introducing FastAPI / Flask /
    Starlette is a separate CR (REQ_F_WEB_001).
  - `auth.py` — wraps `HmacOperatorTokenVerifier` with the CR-006
    `account_id` claim parser (REQ_SDD_ACC_007); exposes a
    `require_token(account_id_or_household)` middleware decorator.
  - `schemas.py` — frozen-dataclass request / response shapes; one
    schema per endpoint; JSON serialisation goes through the same
    canonicalisation helper used by `notifications/digest` (REQ_NF_WEB_002).
  - `routes/live.py` — KS state, current phase, open positions,
    mark-to-market equity, recent decisions; account-scoped.
  - `routes/summary.py` — after-tax equity curve, drawdown series,
    realized vs unrealized PnL, dividend stream; account- or
    household-scoped via `PortfolioGroup`.
  - `routes/registry.py` — list / get registry entries (read);
    `POST /registry/{strategy_id}/promote` (the sole mutation,
    delegates to `RegistryRepository.request_promotion`).
  - `routes/backtests.py` — list archived results from
    `BacktestResultRepository`; submit a new offline backtest job
    (`POST /backtests`), poll status, retrieve result.
  - `routes/improvements.py` — read-only access to ImprovementReport
    history (CR-008 stores them through the registry promotion
    audit + meta-loop archive).
  - `routes/accounts.py` — household + per-account metadata for the
    SPA's account-picker.
  - `job_queue.py` — async backtest scheduler. v1 is in-process
    (single-operator MVP) — `JobQueue` with `submit(job) -> JobId`,
    `status(job_id) -> JobStatus`, `result(job_id) -> Result[...]`.
    Jobs persist through CR-008 so a restart doesn't lose them.
  - `idempotency.py` — `IdempotencyStore` keyed on
    `(account_id, idempotency_key)`; TTL configurable (default 24 h);
    persisted through CR-008 so retries across restarts work.
  - `spa/` — small static bundle (HTMX + Jinja templates by default;
    React MVP optional via a follow-up CR). Served from `api.py`.
- **Wiring:**
  - HTTP layer never imports `execution/` or `BrokerAdapter` —
    enforced by an import-graph audit mirroring REQ_F_PER_010
    (REQ_F_WEB_007).
  - Mutation endpoints emit a CR-001 `AnomalyAlert` through
    `NotificationFanOut` so operators receive a remote notification
    (REQ_F_WEB_006).
- **Configuration:** `config/webui.yaml` — bind host / port, TLS cert
  paths, operator-token TTL, idempotency-store TTL, job-queue size,
  CORS origins (default: same-origin only). 10th YAML — REQ_SDS_CFG_001
  is amended in this cascade.
- **Persistence:** v1 reuses CR-008's repositories — `PortfolioRepository`
  for equity curves, `RegistryRepository` for strategy entries +
  promotions, `BacktestResultRepository` for the archive,
  `KillSwitchSnapshotRepository` for the audit timeline. A new
  `IdempotencyRepository` joins the persistence package when CR-004
  Phase-6 code lands (schema slot reserved; no Phase-5 migration runs).
- **Operator-token scope:** `auth.py` consumes the same
  account_id-aware HMAC verifier introduced by CR-006 / CR-001.
  Read endpoints accept either account-scoped or household-scoped
  tokens; the mutating endpoint requires account-scoped + matching
  claim (REQ_F_WEB_005).
- **Determinism / replay:** REQ_NF_WEB_002 — read responses are
  byte-identical for fixed `(account_id, as_of)` after canonicalisation;
  the HTTP envelope's `request_id` / `server_timestamp` fields are
  the only allowed differences across replays.
- **Trade-execution decoupling:** REQ_NF_WEB_001 — the trading process
  SHALL keep operating if `webui/` is down. The HTTP server runs in a
  separate child process (or thread) so an HTTP-side crash does not
  propagate. A kill-the-webui regression test SHALL prove the
  invariant.
- **Covers:** REQ_F_WEB_001..010, REQ_NF_WEB_001..002.

### 3.26 `strategy_lab/quant/` — L6 — Hypothesis-driven research (CR-002)
- **Purpose:** the formal hypothesis stage of the meta-loop. Sits at L6
  inside `strategy_lab/` so it inherits the existing offline-only
  boundary (REQ_SDS_MOD_014 / REQ_SDS_FLO_004) — the runtime SHALL never
  import `strategy_lab/quant/`. Closes the gap between Claude's
  qualitative reasoning (which can produce overfitted or unfalsifiable
  claims) and the deterministic Python backtester by interposing a
  validator + overfitting-aware scorer.
- **Sub-components:**
  - `hypothesis.py` — `Hypothesis` frozen dataclass with the fields
    enumerated in REQ_F_QNT_001; `HypothesisId` newtype; `HypothesisState`
    StrEnum (`PENDING` / `VALIDATED` / `REJECTED`); `HypothesisResult`
    frozen dataclass carrying `(hypothesis_id, outcome, confidence_band,
    decided_at, rejection_reason)`.
  - `library.py` — `HypothesisLibrary` over CR-008's
    `HypothesisRepository`; insertion is append-only, state transitions
    record audit rows; reads are sorted by `created_at` for deterministic
    iteration.
  - `validator.py` — `HypothesisValidator` runs the five gates in order
    (structural → bounds → falsifiable → metric-alignment →
    dataset-sanity); each gate is a pure function over `Hypothesis`
    content + the operator-loaded bounds tables (`config/quant.yaml`).
    Errors surface as the closed set defined in REQ_F_QNT_004.
  - `runner.py` — `HypothesisRunner` orchestrates validator → backtester
    → evaluator → library state update. Wraps the existing
    `strategy_lab/backtester` so the runtime view of the meta-loop is
    unchanged.
  - `generator_v2.py` — extends the existing generator (REQ_F_MTO_002
    step 1) to consume VALIDATED hypotheses instead of raw operator
    intent. The legacy generator path stays available behind a config
    flag during Phase 6 migration.
  - `overfitting.py` — pure functions: `n_params_count(strategy)`,
    `parameter_to_data_ratio(metrics)`, `adjusted_sharpe(metrics)`,
    `information_coefficient(train, oos)`. The optimizer's
    safe-self-improvement gate (REQ_F_MTO_006) consumes the adjusted
    Sharpe and the IC.
- **Wiring:**
  - `strategy_lab/loop_controller.py` SHALL gain a step-zero hook:
    every cycle starts by polling `HypothesisLibrary` for any PENDING
    hypotheses, running them through `HypothesisRunner`, and then
    proceeding into the existing pipeline with the now-VALIDATED set.
  - `ImprovementReport` (REQ_F_MTO_007) SHALL carry the
    `hypothesis_ids` tuple introduced by REQ_F_QNT_005.
- **Configuration:** new `config/quant.yaml` — the 11th YAML
  (REQ_SDS_CFG_001 amended). Schema: `bounds_table` (mapping field
  names to plausible ranges, e.g., `dividend_yield: [0.0, 0.5]`);
  `parameter_to_data_max` (default `0.10`); `ic_floor` (default `0.30`).
  Loaded once at startup; frozen (REQ_SDS_INT_004).
- **Persistence:** v1 consumes CR-008's `HypothesisRepository` slot
  reserved in §3.22; the table schema (hypothesis row + state-transition
  audit rows) is finalised by the Phase-6 migration `0004_quant.sql`.
  No Phase-5 migration runs now — design-only.
- **Determinism / replay:** REQ_NF_QNT_002 — `HypothesisRunner.run(
  hypothesis, dataset, seed)` SHALL produce a `HypothesisResult` that
  is bit-identical across replays for the same triple. Validator
  outcomes are pure functions of `Hypothesis` content + the frozen
  bounds tables.
- **Offline-only invariant:** REQ_NF_QNT_001 — no runtime module SHALL
  import `strategy_lab/quant/`. Enforced by an import-graph audit
  mirroring REQ_F_PER_010 / REQ_F_WEB_007.
- **Operator visibility:** rejected hypotheses surface to operators
  through the existing `ImprovementReport.rejection_reasons` channel
  AND the CR-001 notification fan-out (an `AnomalyAlert` with
  `severity="INFO"` is emitted when a hypothesis is rejected by the
  validator). The wiki Traceability report SHALL display the
  hypothesis-to-strategy linkage as part of the auto-generated table.
- **Covers:** REQ_F_QNT_001..006, REQ_NF_QNT_001..002.
- **CR-027 amendment (2026-05-30) — Operator hypothesis-filing
  surface:** the existing offline package gains a thin operator-
  facing wrapper via the FastAPI webapp. **Strategy_lab/quant/
  itself remains offline-only** (REQ_NF_QNT_001 unchanged); the
  operator surface lives under `trading_system/webapp/routers/
  views/hypotheses.py` (view route — REQ_F_QNT_007) +
  `trading_system/webapp/routers/api/hypotheses.py` (JSON write +
  read endpoints — REQ_F_QNT_008..009 +
  `/api/strategies/{strategy_id}/hypotheses` REQ_F_QNT_010). The
  routes call into the existing `HypothesisValidator` +
  `HypothesisRepository` via the FastAPI `app.state` slots; no new
  authentication primitives — every write is gated by the existing
  `require_account_token(account_id)` dependency (REQ_F_TOK_001..005
  / REQ_F_ACC_010). Household-scope tokens SHALL be REJECTED on
  every write — verified by the same structural test pattern the
  CR-019 step 2 routes use (REQ_SDD_LIV_005). The hypothesis form
  template + browse panel live under the existing `templates/`
  directory + use HTMX `hx-post` for the form submit + `hx-get`
  for the paginated list — no SPA / no Node toolchain
  (REQ_NF_WEB2_001).

### 3.27 `regime/` — L3 — Market-regime detector + transition tracker (CR-013)
- **Purpose:** the canonical source of `MarketRegime` for the runtime. Sits at L3
  alongside `phase_engine/` / `capital_flow/` (consumers at L3+ — sector rotator,
  structured-products admission gate, risk-engine regime gate — read from here
  rather than computing their own classification).
- **Sub-components:**
  - `detector.py` — `RegimeDetector.evaluate(bars) -> MarketRegime`. Pure
    function of the input bar history + the frozen `RegimeConfig`; no
    portfolio / broker / time-of-day dependencies (REQ_SDS_RGM_002). The
    tie-break order tuple `RULE_ORDER = ("HIGH_VOL", "BEAR", "BULL", "SIDEWAYS")`
    SHALL be a public module-level constant so tests can assert on it without
    instrumenting the implementation.
  - `transition.py` — `TransitionTracker` carries a `(current_regime,
    consecutive_count)` cursor; `observe(regime, at)` increments the count
    when the regime matches the cursor, resets the count + cursor when it
    flips, and emits `TransitionEvent(from_regime, to_regime, at, confirmation_periods)`
    when the count reaches `confirmation_periods`. The cursor SHALL be the
    single mutable element of the package; the rest is pure.
  - `config.py` — `RegimeConfig` frozen dataclass; `load_or_exit` returns
    documented defaults when `config/regime.yaml` is absent (REQ_F_RGM_006).
  - `bar_source.py` — `BarSource` Protocol returning `Sequence[Bar]` for the
    detector. v1 ships `SyntheticEUComposite` (derives from screener output;
    no extra data dep) and consumes the existing `MarketDataProvider` for
    benchmark-index series (operator-configurable in `regime.yaml`).
- **Wiring:**
  - The main loop calls `detector.evaluate(bars)` once per tick boundary
    (after market-data ingestion, before strategies). The resulting
    `MarketRegime` flows to existing consumers (sector_rotator,
    structured_products.admit, risk-engine regime gate) unchanged — they
    just stop receiving hand-set inputs.
  - `TransitionTracker.observe(regime, at)` runs in the same loop step;
    any emitted `TransitionEvent` is handed to `safety.SafetyLayer.raise_trigger`
    with `category=STRATEGY` / `severity="DEGRADE"` / `code="regime_transition"`.
    No Protocol changes to `SafetyLayer`.
- **Persistence:** transition history persists through CR-008. A new
  `TransitionRepository` slot reserved under `persistence.repositories.regime`
  for the Phase-5 implementation; schema is `transitions(account_id,
  from_regime, to_regime, at, confirmation_periods, snapshot_id)` and lands
  via migration `0002_regime.sql`.
- **Configuration:** new `config/regime.yaml` — the 12th YAML (REQ_SDS_CFG_001
  amended in this cascade). Schema: `ma_short` (default 50), `ma_long`
  (default 200), `vol_window` (default 60), `vol_high_percentile` (default
  0.90), `vol_low_percentile` (default 0.75), `sideways_threshold` (default
  0.02), `confirmation_periods` (default 2), `bar_source` (`"synthetic_eu"`
  default; alternatives loaded from a benchmark-index symbol when
  CR-009-cached). Loaded once and frozen (REQ_SDS_INT_004).
- **Determinism / replay:** REQ_NF_RGM_001 — `detector.evaluate(bars)` is a
  pure function; `TransitionTracker.observe` is deterministic given an
  identical observation sequence. Round-tripping a `TransitionEvent` through
  `TransitionRepository` preserves structural equality (REQ_NF_PER_001 family).
- **Covers:** REQ_F_RGM_001..006, REQ_NF_RGM_001.

### 3.28 `data/fundamentals/` — L2 — CSV-seeded fundamentals provider (CR-014)
- **Purpose:** the operator-curated `Fundamentals` source consumed by the
  screener (REQ_F_SCR_001). Sits at L2 inside `data/` alongside
  `data/yfinance/` (which deferred fundamentals per REQ_F_DAT_010). Loaded
  once at construction; in-memory mapping is frozen for replay determinism.
- **Sub-components:**
  - `csv_provider.py` — `CSVFundamentalsProvider`:
    - `__init__(path, *, max_age_days=547)` reads `data/seed_fundamentals.csv`;
      validates header columns; rejects stale / malformed rows; freezes the
      result.
    - `fundamentals(instr) -> Result[Fundamentals, str]` returns the cached
      snapshot for the instrument id, or `Err("data:not_found:<instr_id>")`.
    - `bars` / `latest` / `dividends` return `Err("data:not_supported:csv_only")`
      so a mis-wired caller fails fast (REQ_F_FND_001).
    - `refresh()` re-reads the file; the only mutation hook (REQ_NF_FND_001).
  - `composite.py` — `CompositeFundamentalsProvider`:
    - Wraps an ordered tuple of `MarketDataProvider` delegates.
    - For each method: try each delegate; return the first `Ok`; if all fail,
      return the LAST delegate's `Err` so the operator sees the most-specific
      reason (REQ_F_FND_004).
    - Used by the demo / Phase-5 backtests to chain yfinance OHLCV + CSV
      fundamentals.
  - `config.py` — `FundamentalsConfig` frozen dataclass loaded from
    `config/fundamentals.yaml`. Schema: `csv_path` (default
    `data/seed_fundamentals.csv`), `max_age_days` (default 547).
    `load_or_exit` synthesises the defaults when the YAML is absent.
- **Configuration:** new `config/fundamentals.yaml` — the 13th YAML (REQ_SDS_CFG_001
  amended in this cascade). Loaded once at startup and frozen
  (REQ_SDS_INT_004).
- **Seed CSV:** the bundled `data/seed_fundamentals.csv` ships ~50 EU
  dividend stocks; the operator extends it via the
  `tools/fundamentals_csv_template.py` script that emits a header-only
  CSV for a given universe.
- **Persistence:** CR-008's `FundamentalsRepository` slot (already
  reserved in §3.22) becomes the long-term home in a follow-up CR; the
  v1 CSV path remains canonical for replay determinism (REQ_F_FND_005).
- **Determinism / replay:** REQ_NF_FND_001 — once the CSV is loaded, the
  in-memory mapping is frozen. Two providers constructed from the same
  CSV + same config produce identical `Fundamentals` for every
  instrument id. Schema-drift errors land at construction time, not at
  query time.
- **Covers:** REQ_F_FND_001..005, REQ_NF_FND_001.

### 3.29 Trade Rationale Audit Trail (CR-015)
- **Purpose:** structured audit trail tying each emitted `Trade` to
  the strategy reasoning + per-gate risk verdicts + tax-gate math +
  meta-loop provenance. Not a new module — touches `models/` for the
  dataclass, `analytics/` for the lookup, and `backtesting/` for the
  aligned tuple on `BacktestResult`. CR-008's `TradeRationaleRepository`
  slot is the live-mode persistence target.
- **Sub-components:**
  - `models/rationale.py` — `TradeRationale` frozen dataclass with the
    REQ_F_RAT_002 fields; invariants enforced at construction.
  - `backtesting/result.py` — `BacktestResult.rationales: tuple[
    TradeRationale, ...]` (default empty tuple for backwards
    compatibility). When non-empty, `len(rationales) == len(trades)`.
  - `analytics/` — `Analytics.rationale_for(trade_id)` lookup over
    `BacktestResult.rationales`; `Option[TradeRationale]` return.
  - Persistence: CR-008's `TradeRationaleRepository` slot (already
    reserved in §3.22) becomes the live-mode store in a follow-up
    migration.
- **Boundaries:**
  - Strategies opt in to rationale text via an optional `rationale_for`
    helper (default returns the empty string). The trade-decision
    pipeline still produces a `TradeRationale` — just with an empty
    `signal_reason` until the strategy opts in.
  - The risk engine's structured `gates: Mapping[str, str]` mapping
    feeds `TradeRationale.risk_approval`. Gate-name vocabulary is
    pinned in the SDD (REQ_SDD_RAT_002) so audit consumers can rely
    on a stable taxonomy.
  - The tax engine produces a one-line decision string (REQ_SDD_RAT_003)
    captured in `TradeRationale.tax_gate_decision`.
- **Determinism / replay:** REQ_NF_REP_001 family — identical
  `(strategy, market_data, seed)` inputs produce identical
  `TradeRationale` rows. The dataclass is frozen; no fields contain
  non-deterministic content (no timestamps from `time.time()` outside
  the decision boundary; `decided_at` comes from the deterministic
  backtest clock).
- **Covers:** REQ_F_RAT_001..005.

### 3.30 `wealth_ops/fx_hedger/` — L3 — Currency hedging (CR-011)
- **Purpose:** v1 forward-currency hedger covering the Phase-5
  "currency hedging on non-EUR exposure" requirement. Sits at L3
  inside `wealth_ops/` alongside `sector_rotator/` (CR-010). Pure
  computation modulo the frozen policy; the ledger is the single
  mutable element of the package.
- **Sub-components:**
  - `exposure.py` — `compute_fx_exposure(portfolio, *, base_currency,
    fx_rates) -> Mapping[Currency, Decimal]`. Pure function over the
    portfolio's marked positions + a snapshot of FX rates. Returns
    non-base exposure fractions in `[0, 1]`; zero-share currencies
    omitted for deterministic iteration.
  - `policy.py` — `HedgePolicy` frozen dataclass (threshold_pct,
    target_hedge_ratio, rebalance_frequency). Loaded from
    `config/fx_hedger.yaml` once at startup; invariants enforced.
  - `hedger.py` — `FXHedger.propose_hedges(exposures, policy, *,
    base_currency) -> tuple[HedgeProposal, ...]`. Pure function over
    `(exposures, policy)`; one proposal per currency strictly above
    threshold; notional = `exposure × target_hedge_ratio`.
  - `ledger.py` — `FXHedgeLedger` append-only store of `FXForward`
    rows. Single mutable element of the package. Supports
    `open(proposal, *, entry_fx_rate, opened_at) -> FXForward`,
    `close(forward_id, *, exit_fx_rate, closed_at) -> Result[Decimal, str]`
    (returns realised P&L in base currency), and the analytics
    accessors `realized_pnl_gross()` / `realized_pnl_after_tax()`.
    Daily mark uses the deterministic formula `notional × (current /
    entry - 1)`.
  - `forward.py` — `FXForward` frozen row + `HedgeProposal` frozen
    row + `FXForwardState` StrEnum (`OPEN`, `CLOSED`).
- **Wiring:**
  - The portfolio remains unchanged — FX hedges live in a separate
    ledger. Existing consumers (risk engine, dashboard, persistence
    layer) are untouched until the operator wires the ledger into
    them. v1 is the in-memory algorithmic core; live integration
    follows in a CR-011-companion or CR-012 (Phase-6 hedge overlay).
  - The risk engine consumes the ledger via a future read accessor
    (e.g., `hedge_book.fx_vol_offset()`) — that's a Phase-6 hook;
    CR-011 v1 ships the data shape.
- **Configuration:** new `config/fx_hedger.yaml` — the 14th YAML
  (REQ_SDS_CFG_001 amended in this cascade). Schema: `threshold_pct`
  (Decimal default `0.05`), `target_hedge_ratio` (Decimal default
  `0.80`), `rebalance_frequency` (`"daily" | "weekly" | "monthly"`,
  default `"monthly"`). Loaded once and frozen.
- **Persistence:** CR-008's `FXHedgeLedgerRepository` slot is the
  live-mode persistence target (reserved as part of the
  Phase-6 follow-up cascade); v1 stays in-memory. The
  `FXForward` row shape is already compatible with the SQLite
  schema convention (Decimal-as-TEXT, datetime as ISO-8601).
- **Determinism / replay:** REQ_NF_FXH_001 — exposure +
  proposals + marks are pure functions of their inputs; identical
  `(portfolio_snapshot, fx_rates, policy)` ⇒ identical proposal
  tuples. The ledger's append-only history is the deterministic
  audit trail.
- **Tax treatment:** REQ_F_FXH_006 — realised hedge gains taxed at
  30% (France CTO via the existing `tax/` engine); losses pass
  through pre-tax. The ledger exposes both gross and after-tax
  accessors so analytics consumers don't reach into the tax
  internals.
- **Covers:** REQ_F_FXH_001..006, REQ_NF_FXH_001.

### 3.31 `portfolio_manager/` — L4 — Proposal generators + attribution (CR-005)
- **Purpose:** sits at L4 between `strategies/` and `risk/`,
  generating structured proposals (rebalance, sector rotation, tax
  harvest) and extending the existing `portfolio.attribution()` API
  with multi-scope decomposition. The runtime trade-decision flow
  treats every proposal identically — the risk engine continues to
  gate each one (no Protocol or invariant change).
- **Sub-components:**
  - `rebalancer.py` — `Rebalancer.propose(portfolio, *, phase_targets,
    drift_band)`. Pure function over the immutable Portfolio view +
    phase allocation targets. Emits one `RebalanceProposal` per
    bucket whose drift strictly exceeds the band.
  - `sector_rotator_facade.py` — `SectorRotatorFacade.propose(
    rotation_proposals, *, portfolio, instrument_lookup)`. Wraps
    CR-010's `wealth_ops/sector_rotator/.RotationProposal` rows
    into runtime-shaped `TradeProposal` rows. No-op when the input
    tuple is empty (phase-1..4 deployments).
  - `tax_harvester_facade.py` —
    `TaxHarvesterFacade.propose(harvest_suggestions, *, portfolio)`.
    Wraps `tax/harvest.py.HarvestSuggestion` rows into matching
    SELL `TradeProposal` rows. Suggestions for non-held instruments
    silently dropped — the audit log captures them; the runtime
    doesn't act on them.
  - `attribution.py` — `attribution_decomposition(portfolio, *,
    scopes)` extends the existing `portfolio.attribution()` API
    with `by_strategy` / `by_sector` / `by_class` / `by_region`
    scopes; each scope sums to household NAV `± 1e-9`.
  - `proposal.py` — frozen row shapes for `RebalanceProposal` +
    `Cadence` Literal. The existing `TradeProposal` is reused for
    sector / harvest output so the risk engine consumes a single
    union; the rebalance proposal carries higher-level intent that
    a downstream sizer would convert into per-instrument
    `TradeProposal` rows in the Phase-6 runtime wiring.
- **Boundaries:**
  - Read-only with respect to `Portfolio` (REQ_F_PMG_007); proposal
    generators receive an immutable view, never a mutating handle.
  - The Phase-5 deliverable ships these generators as a
    standalone package; the trade-decision pipeline (`strategies/`
    → `portfolio_manager/` → `risk/` → execution) is NOT yet
    rewired. The Phase-6 follow-up alongside CR-006 closes that
    rewire (the multi-account picture is the natural moment to
    redo the strategies→risk plumbing — REQ_F_PMG_008).
- **Configuration:** new `config/portfolio_manager.yaml` — the 15th
  YAML (REQ_SDS_CFG_001 amended in this cascade). Schema:
  `drift_band` (Decimal, default `0.05` — 5pp), per-cadence defaults
  for the three proposal generators, `attribution.scopes` (the list
  of decomposition axes the dashboard renders by default).
- **Persistence:** v1 in-memory; proposals are transient — they
  appear on each generator invocation. The Phase-6 runtime wiring
  may opt into a `ProposalRepository` slot under CR-008 for audit
  replay; not in the v1 scope.
- **Determinism / replay:** REQ_NF_REP_001 family — identical
  `(portfolio_snapshot, phase_targets, drift_band)` triples produce
  identical `RebalanceProposal` tuples. The sector + tax facades
  inherit determinism from their underlying CR-010 / `tax/harvest.py`
  outputs.
- **Covers:** REQ_F_PMG_001..008.

---

### 3.32 `backtesting/monte_carlo/` — L5 — Monte Carlo simulation (CR-007)
- **Purpose:** path-axis robustness check that composes the existing
  deterministic backtest engine (REQ_F_BCT_001) over N synthetic
  price paths drawn from a `MCGenerator` and emits **summary
  percentiles only** (P5 / P25 / P50 / P75 / P95 for equity,
  drawdown, Sharpe + KS trip rate). The runner SHALL NOT modify
  `backtesting/engine.py`; it consumes the public `Backtest`
  surface like any other caller.
- **Placement:** L5 alongside `backtesting/engine.py` and
  `backtesting/walk_forward.py` — the runner sits *above* the
  deterministic engine and *below* the meta-loop
  (`strategy_lab/loop_controller.py`) that calls it as an optional
  post-walk-forward step.
- **Sub-components:**
  - `runner.py` — `MonteCarloRunner.run(strategy, data_source,
    mc_config) -> Result[MonteCarloResult, MonteCarloError]`.
    Owns the per-path RNG seeding loop: each path's seed is
    derived as `seed_for_path(MCConfig.seed, path_index)` via a
    documented hash (SHA-256 of the two ints) so two parallel
    callers with the same `(seed, path_index)` see identical
    bytes. Composes the existing deterministic engine — never
    touches global RNG state.
  - `generator.py` — `MCGenerator` Protocol +
    `BlockBootstrapGenerator` (i.i.d. resampling of fixed-length
    blocks from historical returns; default `block_length=20`)
    + `GBMGenerator` (closed-form one-step transition under
    `(mu, sigma)` estimated from historical returns) +
    `RegimeStitchedGenerator` (concatenates per-regime sub-blocks
    using the CR-013 detector's regime labels on the historical
    series). Generators are pure modulo the seeded RNG.
  - `config.py` — frozen `MCConfig(generator, n_paths, seed,
    block_length, gbm_params, regime_window)` with `n_paths` in
    `[100, 100_000]` and `RNGSeed` NewType-tagged seed.
    Construction-time validator rejects generator/field
    mismatches with `mc:config_mismatch:<field>` (REQ_F_MCS_003).
  - `result.py` — frozen `MonteCarloResult(equity_percentiles,
    drawdown_percentiles, sharpe_percentiles, kill_switch_trip_rate,
    n_paths, config_hash)`. The percentile maps share the closed
    keyset `{Decimal("0.05"), Decimal("0.25"), Decimal("0.50"),
    Decimal("0.75"), Decimal("0.95")}`; monotonicity invariant
    enforced at construction.
  - `errors.py` — categorised `MonteCarloError`:
    `mc:config_mismatch:<field>`, `mc:n_paths_out_of_bounds`,
    `mc:bad_block_length`, `mc:gbm_params_missing`,
    `mc:regime_window_missing`.
- **Boundaries:**
  - The runner depends *only* on the public `Backtest` surface +
    the CR-013 regime detector + the `MarketDataProvider` Protocol
    for the historical return series — no other module imports
    `backtesting/monte_carlo/` (REQ_SDS_MOD_015 family).
  - Per-path histories are NOT exposed and NOT archived
    (REQ_F_MCS_004) — the in-memory cost would dominate the
    Python-only v1's running cost; operators audit through
    percentiles + KS trip rate.
- **Configuration:** new `config/monte_carlo.yaml` (16th YAML,
  REQ_SDS_CFG_001 amended in this cascade): generator default
  (`"block_bootstrap"`), `n_paths_default` (typical: 1 000),
  `block_length_default` (`20`), `gbm_params_window` (rolling
  window for the GBM `(mu, sigma)` estimate, default 252 trading
  days), `regime_window` (rolling window for the regime detector
  per-regime sub-distribution, default 60 trading days),
  `mc_archive` toggle (`"memory" | "persistence"` —
  REQ_F_MCS_006 / REQ_F_PER_008 toggle pattern).
- **Persistence:** CR-008 follow-up adds
  `MonteCarloResultRepository` keyed on
  `(strategy_sha, config_hash, seed, n_paths)`; mapper round-trips
  the percentile maps as JSON-encoded `Decimal`-as-TEXT under the
  CR-008 boundary rules (REQ_F_PER_005). v1 may ship the
  repository against the persistence-only SQLite import boundary
  (REQ_F_PER_010), with the runtime gateway toggleable to
  in-memory archive only.
- **Determinism / replay:** REQ_NF_MCS_001 — `(strategy,
  data_source, MCConfig)` triples produce identical path sets and
  identical `MonteCarloResult` rows. Each path's RNG is seeded
  from `(MCConfig.seed, path_index)` deterministically — never
  from process-global RNG. The regime-stitched generator's
  regime labels come from the CR-013 detector's deterministic
  output on the same historical bars (REQ_NF_RGM_001 family).
  Archive round-trip via CR-008 is bit-identical (REQ_NF_PER_001
  family).
- **Meta-loop integration:** `strategy_lab/loop_controller.py`
  consumes the runner as an optional post-walk-forward step when
  `MCConfig` is provided in the loop's config; rejects candidates
  whose 5th-percentile drawdown exceeds the **applicable floor**
  for the cycle's `(phase, regime)` context, looked up through
  the `MCDrawdownFloor` value object (REQ_F_MCS_005 / REQ_F_MCS_007).
  Below-config (no `MCConfig`) the loop bypasses the MC step —
  additive, not load-bearing.
- **CR-031 — MC floor matrix (§3.32b).** The
  `MCDrawdownFloor` value object at
  `trading_system/strategy_lab/mc_drawdown_floor.py` is a frozen
  dataclass carrying the `(Phase, MarketRegime) → Decimal`
  matrix + `default: Decimal` fallback. Constructors: `.fixed(
  value)` (backwards-compat single-value path),
  `.from_matrix(matrix, *, default)` (test injection),
  `.from_yaml(path)` (loader against `config/mc_drawdown_floor.yaml`
  — the 11th typed-config YAML per the existing
  REQ_SDS_CFG_001 discipline). Lookup `floor_for(phase, regime)`
  returns the matrix entry when present, otherwise the
  documented `default`. Missing `default` at construction
  raises `ValueError`. The shipped sample YAML pins an initial
  grid against CLAUDE.md's phase scaling table — Phase 1..3
  carry wider floors in BEAR / HIGH_VOL (regime-conditional
  tail tolerance), Phase 5+ ratchet tighter across all regimes
  (Wealth Preservation). The legacy `Decimal | None` argument
  shape on `LoopController.mc_drawdown_floor` is widened to
  `Decimal | MCDrawdownFloor | None`; the loop matches on
  `isinstance(self.mc_drawdown_floor, MCDrawdownFloor)` to
  dispatch into the matrix path; `Decimal` callers route
  through the legacy single-floor path so the back-compat
  contract is the type signature itself, not a runtime branch
  the operator has to remember to set.
- **CR-031 — LoopController context binding.** Two new
  optional fields `phase: Phase | None`, `regime: MarketRegime
  | None` join `LoopController`. The matrix-path gate consults
  both; legacy callers (single-floor path) leave them unset
  and the floor lookup short-circuits to the fixed value.
  Telemetry: every rejection emits a `LogCategory.IMPROVEMENT_REPORT`
  structured-log envelope carrying `{phase, regime, applied_floor,
  p5_drawdown}` as canonical-decimal strings so the audit trail
  bytes are stable across replays (REQ_NF_MCS_002).
- **Covers:** REQ_F_MCS_001..007, REQ_NF_MCS_001..002.

---

### 3.33 `institutional/hedge_overlay/` — L4 — Hedge overlay manager (CR-012)
- **Purpose:** portfolio-level hedge overlay (CLAUDE.md Phase-6
  "Mandatory hedging overlay") sized to bring household beta into
  the policy band before the risk engine's post-trade vol cap
  (REQ_F_RSK_004) escalates to DEGRADE. v1 ships **index futures
  only** (linear delta hedge); option overlays defer to a
  follow-up CR. The overlay is **EUR-denominated only** in v1 to
  side-step coordination with CR-011 (currency hedging).
- **Placement:** L4 alongside `wealth_ops/sector_rotator/` and
  `wealth_ops/fx_hedger/`. The module is consumed by the strategy
  layer (`strategies/ensemble.py` invokes the overlay sizer when
  the Phase-6 ensemble runs); proposals go through the existing
  risk engine like any other `TradeProposal`-shaped row. Below
  Phase 6 the sizer is a no-op (REQ_F_CAP_011) so phase-1..5
  deployments are unaffected.
- **Sub-components:**
  - `exposure.py` — `compute_portfolio_beta(portfolio_returns, *,
    benchmark_returns, window=60) -> Result[Decimal, OverlayError]`
    (REQ_F_HOV_002). Pure function over equal-length return tuples; emits
    `hov:insufficient_history:<observed>/<required>` when
    `len(portfolio_returns) < window`; emits
    `hov:degenerate_benchmark` when `var(benchmark) == 0`.
  - `overlay.py` — `HedgeOverlay.size(*, portfolio, current_beta,
    policy, phase, household_equity)`. Pure function; emits at
    most one `OverlayProposal`; in-band beta or `phase < 6`
    returns `Ok(())`.
  - `policy.py` — `OverlayPolicy` frozen dataclass +
    `load_or_exit(path)` helper mirroring CR-011's pattern.
    Construction-time invariants enforce REQ_F_HOV_004's bounds.
  - `instruments.py` — frozen `IndexFuturePosition` row shape
    (entry_index_level, current_notional, entry_at, exit_index_level
    optional, closed_at optional) + `OverlayPositionState` StrEnum
    (`OPEN | CLOSED`) + frozen `OverlayProposal`
    (benchmark, side, notional, target_beta_delta, cadence).
  - `ledger.py` — `OverlayLedger` (single mutable cursor; append-only
    `IndexFuturePosition` rows; `open(...)` / `close(...)` / `mark(...)`
    / `realized_pnl_gross()` / `realized_pnl_after_tax()`). Closing
    a non-existent or already-closed id surfaces `hov:not_found:<id>`
    / `hov:already_closed:<id>`.
  - `errors.py` — categorised `OverlayError`:
    `hov:insufficient_history:<observed>/<required>`,
    `hov:degenerate_benchmark`, `hov:phase_below_6`,
    `hov:band_satisfied`, `hov:cap_exceeded`, `hov:not_found:<id>`,
    `hov:already_closed:<id>`.
- **Boundaries:**
  - The module SHALL import only from `models`, `portfolio` (for
    the read-only `PortfolioView` Protocol), `tax` (for the
    France-CTO 30% rate), and `result`. It SHALL NOT import
    `risk`, `execution`, `safety`, `strategy_lab`, `accounts`,
    `notifications`, or `webui` — AST-audited.
  - `InstrumentClass` SHALL NOT gain an `OVERLAY` value
    (REQ_F_HOV_005). Existing consumers stay untouched; the
    overlay ledger is the system of record for overlay positions.
  - The proposal is consumed by the strategy layer (a Phase-6
    sub-CR wires `EnsembleStrategy` to invoke the sizer) — the
    overlay module SHALL NOT touch broker / execution surfaces
    itself (REQ_S_KS hierarchy preserved).
- **Configuration:** new `config/hedge_overlay.yaml` (17th YAML,
  REQ_SDS_CFG_001 amended in this cascade): `target_beta`
  (default `0.5`), `target_vol` (`0.12`), `beta_band` (`0.05`),
  `hedge_ratio` (`1.0`), `rebalance_frequency` (`"weekly"`),
  `max_overlay_pct` (`0.10`), `benchmark` (`"EUROSTOXX50"`),
  `carry_pct_per_year` (`0.005`). All `Decimal`-typed at the
  boundary. `load_or_exit` fails fast if `max_overlay_pct > 0.10`
  (REQ_F_CAP_011 hard ceiling).
- **Persistence:** CR-008 follow-up adds `OverlayLedgerRepository`
  via migration `0006_overlay.sql` (mirroring CR-011's
  `FXHedgeLedgerRepository` shape). The mapper round-trips
  `IndexFuturePosition` rows as `Decimal`-as-TEXT + ISO-8601
  datetimes per REQ_F_PER_005. v1 ships in-memory; the runtime
  gateway is toggleable to in-memory through
  `institutional.overlay_archive: memory | persistence`.
- **Determinism / replay:** REQ_NF_HOV_001 — `compute_portfolio_beta`
  is a pure function; `HedgeOverlay.size` is pure modulo the
  policy lookup. Identical
  `(portfolio_returns, benchmark_returns, household_equity, policy,
  phase, current_beta)` tuples produce identical proposals.
  Ledger marks are deterministic for the same fixed-tick
  benchmark series; carry-cost accrual is deterministic given
  the elapsed-days input. CR-007 feeds `current_beta` from MC
  shock distributions in a follow-up — the determinism contract
  still holds per-MC-path.
- **CR coupling:**
  - CR-007 (Monte Carlo) — the sizer's `current_beta` input is
    historical-vol-only in v1; the MC integration ships in a
    later sub-CR after CR-007's runner code lands.
  - CR-011 (FX hedger) — orthogonal v1 (EUR-denominated overlays
    only). A non-EUR overlay coordination CR opens after both
    land.
  - CR-006 (multi-account) — the overlay is account-scoped from
    day one: per-account `current_beta` + per-account `equity` ⇒
    per-account `OverlayProposal`s; household-level netting is
    a follow-up.
- **Covers:** REQ_F_HOV_001..005, REQ_NF_HOV_001.

---

### 3.34 `analytics/report.py` — L7 — Report artifacts (CR-016)
- **Purpose:** end-of-run plumbing that takes a `BacktestResult` +
  the run's config-hash payload and emits the five-file
  versioned report directory `var/reports/<utc-iso-timestamp>/`
  (REQ_F_RPT_001). Read-only over `BacktestResult` /
  `CapitalFlow` / `Analytics`; never reaches a broker / risk
  engine / strategy module.
- **Placement:** L7 alongside `dashboard/` — the report is a
  dashboard-class output (read-only, snapshot-shaped, operator-
  facing). Other modules SHALL NOT import it.
- **Sub-components:**
  - `report.py` — `write_report(result, config_hash, out_dir,
    seed, start_at, end_at, data_provider) -> Result[Path,
    ReportError]`. Returns the written directory on success;
    categorised `Err` on any I/O failure.
  - `trades_csv.py` — pure renderer for `trades.csv`. Sort key
    `(at, instrument_id)`; UTF-8 + ISO-8601 + Decimal-as-TEXT
    (REQ_F_PER_005 family).
  - `equity_chart.py` — **Plotly + Kaleido renderer per CR-020**.
    `render_equity_html(curve)` returns a self-contained
    interactive Plotly page with the Plotly JS bundle inlined
    (`include_plotlyjs="inline"`; no CDN reference); the file
    opens in any browser without network access. The interactive
    surface includes zoom, hover tooltips, range slider, and
    download-PNG/SVG controls from Plotly's default toolbar.
    `render_equity_png(curve)` calls Kaleido's static-export
    backend for a deterministic 1000 × 400 px @ 100 DPI PNG.
    A `render_equity_comparison_html(curves)` helper overlays
    two curves on a single Plotly figure with a legend toggle —
    consumed by the CR-019 compare-two-runs panel.
  - `summary_json.py` + `manifest_json.py` — canonical-JSON
    writers reusing `notifications.canonical.canonical_json_line`
    for byte-identical replay (REQ_NF_RPT_001).
- **Boundaries:** `analytics/report.py` SHALL import from
  `models`, `backtesting.result`, `analytics`, `notifications.canonical`,
  `result`, plus plotly + kaleido + stdlib only (CR-020 — was
  matplotlib + stdlib pre-CR-020). AST-audited.
- **Configuration:** no new YAML; the `--report-dir` CLI flag +
  the default `var/reports/<utc-iso-timestamp>/` cover the
  operator surface.
- **Persistence:** none — the report directory is the artefact.
  The `BacktestResultRepository` archive remains the canonical
  replay path (REQ_F_PER_007).
- **Determinism:** REQ_NF_RPT_001 — identical
  `(config_hash, seed, start_at, end_at, data_provider)` tuples
  produce byte-identical `trades.csv` + `summary.json` +
  `manifest.json`. PNG pixel determinism is Plotly + Kaleido-
  version-deterministic (per CR-020); the PNG SHA-256 is
  recorded in `manifest.json` for verification. The HTML's
  inlined Plotly JS is bundled with a pinned version stamp so
  the content-hash of the HTML chrome surface is NOT pinned
  (only the rendered figure-JSON is canonicalised).
- **Covers:** REQ_F_RPT_001..003, REQ_NF_RPT_001.

---

### 3.35 `trading_system/cli.py` — L7 — Operator CLI (CR-016)
- **Purpose:** thin argparse dispatcher registered as the
  `trading-bot` console script via `pyproject.toml`'s
  `[project.scripts]`. Replaces `python -m
  trading_system.<long.path> ...` for operator workflows.
- **Placement:** L7. The CLI imports the public surfaces of
  every consumed module (`main.run` for `backtest`,
  `tools.yfinance_recorder` for `record-data`,
  `config.validator.validate_all` for `validate-config`) but
  SHALL NOT inline any decisioning semantics (REQ_O_004 plumbing-
  only invariant).
- **Sub-commands (MVP-v1):**
  - `trading-bot backtest --universe <name> --start <iso> --end
    <iso> [--report-dir <path>] [--with-slippage]`
  - `trading-bot record-data --universe <name> --start <iso>
    --end <iso> [--cache-root <path>]`
  - `trading-bot validate-config [--config-dir <path>] [-v]`
- **Phase-B stretch (CR-016 follow-up):**
  - `trading-bot status` — reads `var/state.sqlite` (requires
    CR-006 runtime persistence wiring).
  - `trading-bot strategy {list, promote, reject}` — operator-
    signed registry actions.
- **Boundaries:** `cli.py` SHALL NOT import `execution.*` /
  `safety.*` / any decisioning module directly — every
  subcommand delegates to an existing higher-level entry point.
- **Covers:** REQ_O_004.

---

### 3.36 `trading_system/webapp/` — L7 — FastAPI webapp (CR-017)
- **Purpose:** opt-in graduation of the CR-004 stdlib
  `webui/` HTTP surface to a **FastAPI + uvicorn + pydantic**
  application paired with a **server-rendered HTMX frontend**.
  The webapp exposes every CR-004 Phase A + Phase B endpoint
  route-for-route + a Jinja2-templated browser dashboard +
  SSE live-state push + auto-generated OpenAPI docs.
- **Placement:** L7 alongside `webui/`, `accounts/`, and
  `main.py`. Two webapp surfaces coexist: CR-004 stdlib (default,
  zero deps) + CR-017 FastAPI (opt-in via
  `config/webapp.yaml`'s `enabled: true` flag + the
  `[webapp]` pip extra). Operators who don't want the heavy deps
  keep the stdlib path; the FastAPI path is for operators who
  want a modern dashboard.
- **Sub-components:**
  - `app.py` — `create_app(config) -> FastAPI`. Builds the
    FastAPI application with `lifespan` for startup/shutdown
    hooks (warm caches; close persistence connections cleanly).
  - `routers/api/` — one router per concern matching the CR-004
    routes: `live_state.py`, `summary.py`, `registry.py`,
    `backtests.py`, `improvement_reports.py`. Every route
    returns a Pydantic response model and serialises via
    `model_dump_json(sort_keys=True)` so REQ_NF_WEB_002 +
    `REQ_NF_FAS_001` byte-identical-replay holds.
  - `routers/views/` — HTMX-driven page handlers returning
    `HTMLResponse` from Jinja2 templates. Pages: `dashboard.html`
    (main `/`), `equity_curve.html` (`/equity-curve/{run_id}`),
    `registry.html`, `backtests.html`. Each template uses
    HTMX `hx-get` / `hx-post` for interactivity + `hx-sse` for
    the live-state push channel.
  - `templates/` — Jinja2 templates. Single shared `base.html`
    with the navigation chrome; per-page partials extend it.
    Templates SHALL NOT import Python modules; data is passed
    in via FastAPI's `templates.TemplateResponse(...)`.
  - `static/` — `htmx.min.js` (bundled offline), optional
    `tailwind.css`, the equity-curve PNG renderer's output
    cache. No node_modules; no build step.
  - `sse.py` — `live_state_stream(request) -> EventSourceResponse`
    (via `sse-starlette`). Emits an event per portfolio tick;
    event id is the monotonic `as_of` ISO-8601 timestamp so
    HTMX `hx-sse` can resume after disconnect.
  - `auth_deps.py` — FastAPI dependency-injection wrappers
    around `AccountScopedTokenVerifier`. Two dependencies:
    `require_account_token` (accepts Bearer or cookie session)
    + `require_household_token`. Cookie session SHALL set
    `HttpOnly` + `Secure` + `SameSite=Strict` + a short TTL
    matching the existing token expiry.
  - `job_queue.py` — Protocol-shaped queue + `InProcessJobQueue`
    v1 implementation. `submit(job_spec) -> Result[JobId, str]`
    returns an opaque job id; `status(job_id) -> Option[JobState]`
    polls; `stream(job_id) -> AsyncIterator[JobEvent]` feeds SSE.
    Jobs run in a child process pool (concurrent.futures.ProcessPoolExecutor)
    so REQ_NF_WEB_001 (HTTP crash SHALL NOT propagate to trading)
    holds — the FastAPI worker process is distinct from the job
    workers.
  - `lifespan.py` — async context manager wired into FastAPI's
    `lifespan` hook. Opens the persistence read connections + the
    JobQueue worker pool on startup; closes them on shutdown.
  - `schemas.py` — pydantic v2 request/response models. Decimal
    fields SHALL be serialised as strings (`json_encoders =
    {Decimal: str}`); datetimes as ISO-8601 with timezone.
  - `health.py` — `GET /health` returns `{"status": "ok",
    "as_of": <iso8601>, "version": <git_sha>}`. The container's
    `HEALTHCHECK` directive consumes this endpoint.
- **Configuration:** new 18th YAML `config/webapp.yaml`
  (REQ_SDS_CFG_001 amended) with `enabled: false` default,
  `host`, `port` (default 8000), `tls_cert_path` / `tls_key_path`
  optional, `session_secret_key`, `session_ttl_seconds`,
  `job_workers` (default 2).
- **Boundaries:** import-graph audit forbids
  `trading_system.webapp.*` from importing
  `trading_system.execution.*` / `safety.*` / `risk.*` /
  `strategy_lab.*` — the FastAPI surface reads through CR-008
  repositories + the CR-006 `AccountRegistry` + the existing
  promotion entry, never inlines decisioning code.
- **Persistence:** reuses CR-008 repositories (every read
  endpoint is a repository query); the JobQueue persists
  job headers through `BacktestResultRepository` so a process
  restart resumes pending work.
- **Determinism:** REQ_NF_FAS_001 — every CR-004 invariant
  holds: read-response determinism via canonical Pydantic
  serialisation; child-process isolation via the ProcessPoolExecutor;
  import-graph audit catches reach into decisioning modules.
- **Covers:** REQ_F_FAS_001..006, REQ_NF_FAS_001.

---

### 3.37 `Dockerfile` + `compose.yaml` — root — Container deployment (CR-017)
- **Purpose:** ship a reproducible container image so the
  FastAPI webapp deploys with one `docker run` (or
  `docker compose up`). The container is the production deploy
  mechanism; `pip install` stays the local-dev path.
- **Placement:** repository root — alongside `pyproject.toml`,
  `README.md`. The image bundles the entire Python package + the
  HTMX `static/` assets + the bundled fixtures so it runs offline.
- **Sub-components:**
  - `Dockerfile` — **multi-stage**. Stage 1 (`builder`): base
    `python:3.12-slim-bookworm@sha256:<digest>`; installs
    build deps (gcc, libssl-dev) via `apt-get`; runs `pip wheel
    --no-deps --wheel-dir /wheels -e ".[webapp,reports]"` to
    pre-compile every dependency into wheels. Stage 2
    (`runtime`): same base image; `apt-get install` runtime deps
    only (no compilers); `useradd --no-create-home --shell
    /usr/sbin/nologin trading`; `COPY --from=builder /wheels
    /wheels`; `pip install --no-index /wheels/*`; `COPY src/
    /app/`; `WORKDIR /app`; `USER trading`; `EXPOSE 8000`;
    `HEALTHCHECK CMD python -c "import urllib.request,sys;
    sys.exit(0 if urllib.request.urlopen('http://localhost:8000/health',
    timeout=2).status==200 else 1)"`; `ENTRYPOINT ["uvicorn"]`;
    `CMD ["trading_system.webapp.app:app", "--host", "0.0.0.0",
    "--port", "8000"]`.
  - `.dockerignore` — excludes `.git/`, `.venv/`, `var/`,
    `__pycache__/`, `tests/`, `Documentations/`, `tools/` to
    keep the build context lean (target < 50 MB).
  - `compose.yaml` — one service (`webapp`) + one named volume
    (`trading-data:/data` for `var/state.sqlite` +
    `var/reports/`). Exposes 8000 → host; injects
    `TRADING_BOT_CONFIG_DIR=/config` env var; bind-mounts a
    `./config:/config:ro` for operator configs.
  - `requirements.lock` — pip-tools / uv-generated lockfile
    pinning every transitive dependency by version + SHA-256
    hash; the Dockerfile installs from this exclusively (no
    `[webapp]` resolution at build time).
- **Configuration:** the container reads `config/system.yaml` etc.
  from `$TRADING_BOT_CONFIG_DIR` (default `/config`). Operators
  bind-mount their config directory at runtime.
- **Boundaries:** the container SHALL NOT bake in operator
  secrets (HMAC keys, broker credentials) — those are injected
  via env vars or bind-mounted secret files at runtime. The
  baked-in `static/` and `templates/` are immutable; runtime
  modifications require a new image build.
- **Persistence:** `compose.yaml`'s `trading-data` volume mounts
  at `/data`; the persistence layer's SQLite database SHALL be
  written there so it survives container restarts.
- **Determinism:** REQ_NF_FAS_002 — `docker build` against the
  same Dockerfile + `requirements.lock` + base-image digest
  produces the same image digest (modulo build-time metadata).
  CI builds the image on every push and asserts the resulting
  digest equals the previous CI build's digest when no Dockerfile
  / lockfile / source change touched the image surface.
- **Covers:** REQ_F_FAS_007, REQ_NF_FAS_002.

### 3.38 `trading_system/webapp/` — L7 — Operator-grade webapp expansion (CR-019)
- **Purpose:** extend the CR-017 FastAPI surface with the
  operator-grade UX described in `REQ_F_WEB2_001..010`. The
  goal is functional accessibility — every shipped feature
  reachable from the browser without writing a wiring script.
- **Placement:** existing `trading_system/webapp/` package;
  CR-019 adds modules under `webapp/routers/views/` and a new
  `webapp/runtimes/` sub-package for the paper-trading runtime.
- **Sub-modules added (REQ_SDS_WEB2_001):**
  - `webapp/routers/views/onboarding.py` — first-boot wizard
    (REQ_F_WEB2_001). Three Jinja2 pages stitched by HTMX
    fragments; final submit lands the operator on the
    paper-trading panel with a populated session.
  - `webapp/routers/views/paper_trading.py` — paper-trading
    dashboard panel (REQ_F_WEB2_003). Subscribes to the
    paper-trading runtime's SSE channel; emits a `mode-switch`
    fragment so the dashboard's chrome stays consistent across
    paper / backtest / live screens.
  - `webapp/routers/views/backtests_workflow.py` — backtest
    workflow expansion (REQ_F_WEB2_004). Replaces CR-017's
    minimal submit form with inline universe + strategy + range
    selectors sourced from the existing config + registry;
    side-by-side compare page diffs two `BacktestResult`s.
  - `webapp/routers/views/reports.py` — reports panel
    (REQ_F_WEB2_005). Streams the CR-016 5-file bundle from
    `var/reports/<utc-iso-timestamp>/` directly; PNG inlined
    via base64; downloads served via `StaticFiles` mount.
  - `webapp/routers/views/strategies.py` — registry panel
    (REQ_F_WEB2_006). Reads through the
    `strategy_lab.registry` Protocol; promote button posts to
    the existing CR-004 promotion endpoint with the
    operator-token cookie.
  - `webapp/routers/views/operator.py` — kill-switch recovery
    wizard (REQ_F_WEB2_007). Three-step Jinja2 flow:
    state-snapshot view, conditions-checkbox form, recovery
    submission. Refuses to enable the submit button until every
    checkbox is checked (DOM-level + server-side double-check).
  - `webapp/routers/views/accounts.py` — multi-account
    switcher (REQ_F_WEB2_008). Conditionally rendered;
    single-account deployments see a hidden div (no chrome
    drift per REQ_NF_ACC_001).
  - `webapp/routers/views/notifications.py` — inbox panel
    (REQ_F_WEB2_009). Reads from a small in-memory ring buffer
    `webapp.state.notification_inbox: deque[NotificationPayload]`
    populated by a side-channel `InboxChannel` registered on the
    `NotificationFanOut`.
  - `webapp/routers/views/dashboard.py` (expanded) — the
    expanded live-state surface (REQ_F_WEB2_010). New
    Jinja2 partials per gauge (regime, drawdown, per-strategy
    attribution, FX positions, SP positions, safety timeline,
    token expiry) loaded as HTMX fragments so the chrome stays
    light.
- **HTMX fragment Protocol (REQ_SDS_WEB2_002):** every panel's
  route SHALL accept a `?fragment=1` query param that returns
  the partial without the surrounding chrome. Default
  (`?fragment=0` or absent) returns the full page. The
  dashboard's mode-switch + tab navigation uses `hx-get` +
  `?fragment=1` for in-page swaps without full reloads.
- **Configuration:** no new YAML. The CR-016 universes,
  CR-009 yfinance bundle paths, and CR-008 persistence paths
  are read through the existing `config/system.yaml` +
  `config/webapp.yaml` surfaces.
- **Boundaries:**
  - No SPA bundle (REQ_NF_WEB2_001 / REQ_SDS_FAS_003 /
    REQ_NF_FAS_001 — anchored by the existing structural test).
  - No new persistence schema; reuses every CR-008 repository.
  - No new market-data source; CR-009 yfinance is the v1
    paper-trading feed.
  - No live-broker reach (REQ_F_BRK_003 — deferred).
- **Determinism:** the dashboard fragments read through the
  existing `RuntimeStateBag` Protocol; byte-identical replay
  on `(account_id, as_of)` tuples continues to hold per
  REQ_NF_WEB_002 / REQ_NF_FAS_001.
- **Accessibility surface (REQ_SDS_WEB2_003):**
  - Color tokens in `static/app.css` SHALL be verified at
    contrast ≥ 4.5:1 (body) or 3:1 (large + non-text) via a
    test-suite computation against the WCAG luminance formula.
  - Every interactive element SHALL be reachable via Tab; the
    onboarding wizard + recovery wizard SHALL trap focus
    inside the modal until the operator advances or cancels.
  - `prefers-reduced-motion` media query gates the SSE auto-
    refresh + spinner animations.
- **Covers:** REQ_F_WEB2_001..010, REQ_NF_WEB2_001..005.

### 3.39 `trading_system/webapp/runtimes/paper_trading.py` — L7 — Paper-trading runtime (CR-019)
- **Purpose:** the runtime mode that wraps the existing
  `LocalBrokerAdapter` (simulation surface) with the live CR-009
  yfinance `MarketDataProvider` so the operator runs a session
  against real market data without putting money at risk.
- **Placement:** new `webapp/runtimes/` sub-package. The
  package SHALL NOT introduce new `BrokerAdapter` concrete
  classes; the paper-trading mode is a **runtime wrapper**, not
  an adapter (preserves REQ_F_BRK_003).
- **Top-level shape (REQ_SDS_WEB2_004):**
  - `PaperTradingSession` — frozen dataclass: `account_id`,
    `universe`, `strategy_id`, `started_at`, `mode_tag="paper"`.
  - `PaperTradingRuntime` — class composing:
    - the existing `LocalBrokerAdapter` (fills + fees + slippage),
    - the CR-009 `YFinanceMarketDataProvider` (cached bars),
    - the existing `Backtest` engine's tick loop, but driven by
      polled live bars instead of a pre-recorded window,
    - the CR-008 `PortfolioRepository` for session-persistence.
  - `RuntimeRegistry` — keyed on `account_id`, holds one
    live-ticking `PaperTradingRuntime` at a time per CR-006
    discipline + REQ_F_PAP_005. Saved sessions sit in the
    persistence repository's history.
- **Tick stream:** the runtime polls yfinance at the configured
  cadence (default 60 s — matches CR-009's documented
  rate-limit discipline). Each polled bar drives the Backtest
  engine's existing tick step; the resulting `EquityPoint` is
  appended to the persisted equity curve + pushed through the
  SSE channel to the dashboard.
- **Graceful degradation (REQ_F_PAP_002):** when yfinance returns
  `data:upstream_blocked` or `network:timeout`, the runtime
  SHALL surface a banner on the dashboard (operator-visible) and
  fall back to **cached-only** mode. Cached-only mode keeps the
  session alive against the most recent bars in the CR-009 cache
  so the operator's session doesn't silently halt.
- **Persistence (REQ_F_PAP_003):**
  - Each `PaperTradingSession` is persisted on creation with
    `account_id="paper-<utc-iso-timestamp>"`.
  - The portfolio + equity curve + audit-snapshot rows live in
    the existing CR-008 tables with the documented `account_id`
    column.
  - Webapp restart: the `RuntimeRegistry` reads the most recent
    session per `account_id` from the repository and resumes
    the tick loop. The dashboard renders the resumed session
    transparently — no operator action needed beyond logging
    back in.
- **Boundaries:**
  - One live-ticking session per `account_id` (REQ_F_PAP_005);
    the registry rejects concurrent ticks on the same id.
  - No mutation of the live-trading `account_id` namespace
    (REQ_F_PAP_004); paper ids are prefixed `paper-*` so the
    persistence schema's `account_id` column trivially
    partitions paper vs. (future) live data.
- **Determinism:** paper-trading sessions are NOT byte-identical
  across runs because the upstream yfinance bars change.
  Replay determinism (REQ_NF_REP_001 / REQ_TP_GAT_003) is
  preserved against the **cached bar series** — given the same
  yfinance cache + same starting capital + same strategy + same
  random seed for slippage, two replays produce equal equity
  curves.
- **Test surface:**
  - Unit tests against a stub `MarketDataProvider` + the live
    `LocalBrokerAdapter` (no yfinance dep at test time; the
    bundled CR-009 fixture is the test data source).
  - Integration drill exercising boot → 10 bars → stop → resume
    after webapp restart.
- **Covers:** REQ_F_PAP_001..005.
- **CR-026 amendment (2026-05-30) — multi-instrument fan-out:**
  - The runtime SHALL accept a `universe_id` (string — e.g.
    `"cac40"`, `"eu-dividend-starter"`) and resolve it through the
    existing `UniverseLoader` to a tuple of `Stock` instances.
    The legacy single `instrument` constructor parameter is
    deprecated; for backwards-compat the runtime accepts EITHER a
    universe id OR a single instrument (the single-instrument
    path constructs a degenerate universe of one).
  - On each tick cycle the runtime SHALL construct
    `MarketState(universe=tuple(universe.stocks), as_of=tick.at,
    bars=..., screener_ranking=..., regime=...)` so
    `Strategy.evaluate(state)` sees the full set. The strategy's
    `TradeProposal` tuple may now target any instrument in the
    universe; the runtime fans out submission through the
    existing per-proposal `broker.submit(...)` path.
  - The bar-source fan-out (REQ_F_PAP_016) is the responsibility
    of `yfinance_bar_source.py` (CR-026 amendment, §3.39c
    below) — the runtime consumes a single `BarSource`-shaped
    object whose `poll()` returns a `{InstrumentId: Bar}` mapping.
    Replay determinism (REQ_NF_DAT_001) extends to multi-instrument
    sessions because the fan-out order is lex-sorted by symbol.
  - The SSE channel SHALL emit a `PaperStateResponse` payload
    carrying `per_instrument: tuple[InstrumentRow, ...]` (one row
    per symbol, sorted lex; fields per REQ_F_PAP_017) in addition
    to the legacy `latest_bar` field (now the **pinned**
    instrument's latest bar, default = first symbol in lex order).
  - **Covers (CR-026):** REQ_F_PAP_015..017 (REQ_F_PAP_018 covered
    by the dashboard template — §8.24).

### 3.39c `trading_system/webapp/runtimes/yfinance_bar_source.py` — L7 — Per-instrument bar fan-out (CR-026)
- **Purpose (CR-026, 2026-05-30):** wrap the CR-009
  `YFinanceMarketDataProvider` so a single `poll()` call returns
  the **latest bar for every instrument in the configured
  universe** with a single batched upstream request.
- **Shape:**
  - `MultiInstrumentBarSource` — frozen dataclass holding the
    `universe: tuple[Stock, ...]` (already lex-sorted by symbol at
    construction; mis-sorted input is normalised), the wrapped
    `MarketDataProvider` slot, and the polling cadence.
  - `poll() -> Result[Mapping[InstrumentId, Bar], str]` — single
    batched call. v1 implementation: for each symbol, call the
    wrapped provider's `latest(instrument)`; future optimisation
    aggregates into a single `yfinance.download(symbols=[…])`
    call inside the provider. The Result is `Err("data:no_bars")`
    iff EVERY symbol fails; partial fan-out returns `Ok({…})`
    with the successful subset (matching CR-021 graceful-degrade
    semantics).
- **Determinism:** the returned mapping iterates in lex-sorted
  symbol order so byte-equal replay is preserved across runs that
  hit the same cache (REQ_NF_DAT_001 / REQ_F_PAP_016).
- **Network discipline:** the source SHALL respect the wrapped
  provider's rate-limit budget. v1 ships per-symbol calls (≤ 40
  symbols × 1 call / tick cycle / 2 s = 20 req/s peak); a follow-up
  CR may batch this into a single `yfinance.download(...)` if the
  per-symbol load proves measurable.
- **Covers:** REQ_F_PAP_016.

### 3.40 `trading_system/webapp/runtimes/live_trading.py` — L7 — Live-trading runtime (CR-019 step 2)
- **Purpose:** the runtime composition layer for live trading.
  Mirrors §3.39's `paper_trading.py` but the broker is the
  operator-configured concrete `BrokerAdapter` implementation
  (REQ_F_BRK_003), not `LocalBrokerAdapter`. The concrete adapter
  is loaded via the existing `config.broker.adapter` factory
  selector (REQ_F_BRK_004); the runtime SHALL NOT branch on
  adapter identity (REQ_F_LIV_001).
- **Placement:** new file under `webapp/runtimes/`. The
  structural audit's existing carve-out for `webapp/runtimes/`
  (REQ_SDD_FAS_001 amendment from CR-019 step 1) covers this
  module — it MAY reach `execution.*` / `backtesting.*` /
  `data.*` / `portfolio.*` / `tax.*` / `strategies.*`; the
  router + view layers remain tight.
- **Top-level shape (REQ_SDS_WEB2_005, new):**
  - `LiveTradingSession` — frozen dataclass: `account_id`,
    `universe`, `strategy_id`, `started_at`, `mode_tag="live"`,
    `broker_selector` (the `config.broker.adapter` value at
    construction; pinned so a config rewrite mid-session doesn't
    silently swap brokers).
  - `LiveTradingRuntime` — class composing:
    - the operator-configured concrete `BrokerAdapter`,
    - the operator-configured `MarketDataProvider` (live OR the
      operator-named recorder feed),
    - the existing per-account decisioning pipeline (screener
      → strategy → risk → execution),
    - the CR-008 `BacktestResultRepository`-shaped audit slot
      (NEW migration `0008_live_orders.sql` adds the
      `live_orders` table; see §3.22 amendment below).
  - `RuntimeRegistry` (existing) — extended with a `live-*`
    prefix partition (REQ_F_LIV_004). `live_account_ids()`
    returns only `live-*` ids; `paper_account_ids()` returns
    only `paper-*` ids. Paper + live sessions can coexist for
    the same `AccountId` (REQ_F_PAP_004 / REQ_F_LIV_004
    discipline) — they are distinct sessions in the registry.
- **Order persistence (REQ_F_LIV_007):** every order SHALL be
  persisted to the new `live_orders` table BEFORE
  `BrokerAdapter.submit` is called. The pre-submit row carries
  `(account_id, order_id, broker_selector, submitted_order,
  submitted_at, corr_id, status="pending")`. The post-submit
  update sets `status="submitted"` + `broker_order_id` on
  success or `status="rejected"` + `rejection_reason` on Err.
  A process crash between the pre-submit row and the broker
  call leaves the row in `status="pending"` — operators
  reconcile via the dashboard's "pending orders" panel.
- **Per-account kill switch (REQ_F_LIV_006):** the runtime
  SHALL consult the existing `SafetyLayer.must_halt(account_id)`
  surface before every order submission. The per-account KS is
  the same `safety/state_manager.py` aggregate as for paper
  trading; the discriminator is the `account_id` prefix
  (`live-*`). Drawdown calculation uses the account's
  per-phase floor (REQ_F_CAP_011).
- **Audit-trail replay determinism (REQ_NF_LIV_001):** the
  persisted order rows SHALL be byte-identical across two runs
  against the same `(adapter mock returning a fixed sequence of
  responses, market-data fixture, operator inputs, clock)`
  tuple. Network-jitter against a real broker is, by nature,
  non-deterministic and is OUT OF SCOPE for this invariant —
  the conformance test uses a mock adapter that returns fixed
  responses.
- **Boundaries:**
  - One live-ticking session per `(account_id)` (REQ_F_PAP_005
    extended to live; the registry partitions by id prefix).
  - The runtime SHALL NOT issue orders when the per-account KS
    is DEGRADED or KILL.
  - The runtime SHALL NOT issue orders when the operator
    pre-flight (REQ_F_LIV_005) reported a failure within the
    last 30 seconds (the `var/live-preflight.json` artefact
    carries a timestamp; the runtime checks freshness).
- **Test surface:**
  - Unit tests against `LocalBrokerAdapter` as the adapter
    stand-in (every test passes against the broker conformance
    suite, so a mock that satisfies it is the right test
    double).
  - Integration drill exercising boot → 10 ticks → submit →
    persistence audit row + post-submit update.
  - `TC_LIV_REPLAY` audit-trail determinism (REQ_NF_LIV_001).
- **Covers:** REQ_F_LIV_001, REQ_F_LIV_004, REQ_F_LIV_006,
  REQ_F_LIV_007, REQ_NF_LIV_001.

### 3.41 `trading_system/cli.py` — Operator pre-flight subcommand (CR-019 step 2)
- **Purpose:** the `trading-bot live-preflight` subcommand that
  verifies every precondition listed in REQ_F_LIV_005 before
  the operator flips the dashboard's mode switch to `live`.
- **Surface:** `trading-bot live-preflight [--config-dir <path>]
  [--out <path>]`. Default `--out` is `var/live-preflight.json`.
- **Gates run in this order** (short-circuit on the first
  failure; every gate's outcome is logged):
  1. Broker adapter selector is a concrete live adapter (NOT
     `local`).
  2. Broker adapter authenticates + reaches `account_state()`
     successfully (`Ok`).
  3. Operator-token secret + revocation list are provisioned
     (`TRADING_BOT_OPERATOR_SECRET` set + `0007_token_revocations.sql`
     applied).
  4. Kill-switch state is `ACTIVE` (no in-flight DEGRADE /
     KILL).
  5. Persistence WAL integrity check passes (`PRAGMA
     integrity_check` = `ok`).
  6. Configured `MarketDataProvider.latest()` returns `Ok` for
     every instrument in the active universe.
- **Output JSON shape** (the dashboard reads this artefact to
  decide whether the `live` chip is enabled per REQ_F_LIV_002):
  ```json
  {
    "checked_at": "<iso-8601 UTC>",
    "outcome": "ok" | "failed",
    "gates": [
      {"name": "broker_selector", "outcome": "ok", "message": "..."},
      {"name": "broker_authenticate", "outcome": "failed", "message": "..."},
      ...
    ]
  }
  ```
- **Audit:** every gate emits a structured-log entry under
  `category="system"` carrying the gate name + outcome. The
  CLI does NOT log secret material.
- **Covers:** REQ_F_LIV_002, REQ_F_LIV_005.

### 3.42 Webapp routes for live-mode operator actions (CR-019 step 2)
- **Purpose:** the FastAPI surface for the four authorised
  live-mode operator actions enumerated in REQ_F_LIV_008.
- **Routes (all per-account-token gated; household claim
  REJECTED):**
  - `POST /api/accounts/{account_id}/live-mode/enable` — flip
    the dashboard's `live` chip on for the targeted account.
    Re-runs the pre-flight (`REQ_F_LIV_005`) inline; rejects
    with `403 + live:preflight_failed:<gate>` on any gate fail.
  - `POST /api/accounts/{account_id}/live-mode/disable` — flip
    the chip off; existing in-flight live session SHALL be
    stopped gracefully (pending orders cancelled via the
    `BrokerAdapter.cancel(order_id)` Protocol method).
  - `POST /api/accounts/{account_id}/emergency-stop` — KILL
    the per-account kill switch (REQ_F_LIV_003 / REQ_F_LIV_006).
  - `POST /api/accounts/{account_id}/broker-reconnect` —
    re-attempt the broker authentication flow when a
    `broker:not_authenticated` error has tripped the KS
    (REQ_F_LIV_006 case b).
- **Every authorised action SHALL emit a `LogCategory.SECURITY`
  audit entry** (REQ_F_LIV_008) with `event`, `account_id`,
  `outcome`, and `token_hash` (NEVER the raw token).
- **Covers:** REQ_F_LIV_002, REQ_F_LIV_003, REQ_F_LIV_008.

### 3.22 amendment — `persistence/migrations/0008_live_orders.sql` (CR-019 step 2)
The CR-008 persistence layer (§3.22) gains a new migration
`0008_live_orders.sql` adding the `live_orders` table that
REQ_F_LIV_007 backs. Schema:

```sql
CREATE TABLE live_orders (
    account_id          TEXT NOT NULL DEFAULT 'default',
    order_id            TEXT NOT NULL,
    broker_selector     TEXT NOT NULL,
    broker_order_id     TEXT,                 -- NULL until adapter returns
    submitted_at        TEXT NOT NULL,
    submitted_order_json TEXT NOT NULL,        -- canonical-JSON snapshot
    corr_id             TEXT NOT NULL,
    status              TEXT NOT NULL,         -- 'pending'/'submitted'/'rejected'
    rejection_reason    TEXT,
    PRIMARY KEY (account_id, order_id)
);

CREATE INDEX idx_live_orders_submitted_at
    ON live_orders (submitted_at);
```

New `LiveOrderRepository` (CR-008 follow-up under
`persistence/repositories/`) provides `record_submit_intent`
(pre-submit insert), `record_submitted` (post-submit
broker_order_id update), `record_rejected` (post-submit
rejection update), and `list_pending` (operator-visible
reconciliation surface for crash-recovery).

**Covers:** REQ_F_LIV_007.

### 3.22 amendment — `persistence/migrations/0009_instrument_bars.sql` (CR-029)

The CR-008 persistence layer (§3.22) gains a new migration
`0009_instrument_bars.sql` adding the `instrument_bars` table that
REQ_F_PER_011 backs:

```sql
CREATE TABLE instrument_bars (
    account_id    TEXT NOT NULL,
    instrument_id TEXT NOT NULL,
    bar_at        TEXT NOT NULL,   -- ISO-8601 UTC
    open          TEXT NOT NULL,   -- Decimal-as-TEXT
    high          TEXT NOT NULL,
    low           TEXT NOT NULL,
    close         TEXT NOT NULL,
    volume        TEXT NOT NULL,
    PRIMARY KEY (account_id, instrument_id, bar_at)
);

CREATE INDEX idx_instrument_bars_by_account_at
    ON instrument_bars (account_id, bar_at);
```

New `InstrumentBarRepository` (CR-008 follow-up under
`persistence/repositories/`) provides:

- `append_bar(bar, *, account_id, instrument_id)` — single-row
  write inside an explicit transaction (REQ_F_PER_003). Duplicate
  PK on the same key is **idempotent**: the cached bar produces
  byte-equal Decimals, so the existing row is left in place and
  the call returns `Ok(None)` (REQ_F_PER_012).
- `append_bars(rows: Iterable[(InstrumentId, Bar)], *, account_id)`
  — batched write inside a single transaction so a 40-symbol
  fan-out per tick is one COMMIT, not 40.
- `bars_for(account_id, instrument_id, start, end) -> Result[
  tuple[Bar, ...], str]` — per-symbol range query, ordered by
  `bar_at ASC`.
- `bars_at(account_id, at) -> Result[Mapping[InstrumentId, Bar],
  str]` — cross-symbol slice for a single timestamp (the
  operator's "what was the universe doing at time X" query).

Categorised `Err` strings from the closed
`persistence:{integrity,locked,corrupt}:instrument_bars:*` set,
matching the LiveOrderRepository pattern (REQ_SDD_PER_003).

The runtime fan-out lives at `webapp/runtimes/paper_trading.py`'s
`_apply_bar` step: after the existing
`Portfolio.mark({...latest_close})` write, the multi-symbol bar
mapping from `MultiInstrumentBarSource.poll()` is forwarded to
`InstrumentBarRepository.append_bars(rows, account_id=session
.account_id)`. The slot is optional — `None` ⇒ no persistence
(legacy single-instrument sessions / tests without a repository
keep working). Persistence failures DO NOT halt the tick; they
surface as the tick's `Err` so the dashboard's "saving disabled"
banner becomes operator-visible.

**Covers:** REQ_F_PER_011, REQ_F_PER_012, REQ_F_PER_014.

### 3.22b webapp read endpoint — `webapp/routers/api/bars.py` (CR-029)

- **Route:** `GET /api/accounts/{account_id}/bars`
- **Query params:**
  - `instrument` — required `InstrumentId` literal.
  - `start` — required ISO-8601 UTC.
  - `end` — required ISO-8601 UTC.
- **Auth:** `require_account_token(account_id)`; household claim
  REJECTED with `registry:household_claim_rejected` (mirrors
  REQ_SDD_LIV_005's per-account pattern). Per-account scoping
  per REQ_F_PER_009.
- **Response:** canonical-JSON `{"bars": [{"at": "<iso>",
  "open": "<dec>", "high": "<dec>", "low": "<dec>",
  "close": "<dec>", "volume": "<dec>"}, ...]}` — sorted-keys +
  Decimal-as-string preserves REQ_NF_WEB_002 byte-identical
  replay across two calls against identical repository state.
- **Errors:** missing repository slot ⇒ 500
  `webapp:instrument_bar_repository_missing`; repository Err ⇒
  500 with the categorised reason; malformed query param ⇒ 400.

**Covers:** REQ_F_PER_013.

### 3.43 `trading_system/quant/indicators/` — L3 — Technical-indicator library (CR-028)
- **Purpose (CR-028, 2026-05-30):** the canonical closed set of
  technical-analysis primitives strategies + the hypothesis runner
  consume — SMA-N / RSI / ATR / OBV / ADX. Pure-function helpers
  with Decimal-only arithmetic so backtest + live runtime see
  byte-identical signals.
- **Placement:** `trading_system/quant/indicators/` — a NEW
  top-level `quant/` package (NOT under `strategy_lab/quant/` —
  the offline-only REQ_NF_QNT_001 boundary stays untouched).
  Runtime modules (`backtesting/`, `webapp/runtimes/`,
  `strategies/`) MAY import freely.
- **Top-level shape (REQ_F_IND_001):**
  - `sma(closes: Sequence[Decimal], n: int) -> tuple[Decimal | None, ...]`
  - `rsi(closes: Sequence[Decimal], n: int = 14) -> tuple[Decimal | None, ...]`
  - `atr(bars: Sequence[Bar], n: int = 14) -> tuple[Decimal | None, ...]`
  - `obv(bars: Sequence[Bar]) -> tuple[Decimal, ...]`
  - `adx(bars: Sequence[Bar], n: int = 14) -> tuple[Decimal | None, ...]`
- **Return-shape contract (REQ_F_IND_002):** parallel series of
  the same length as the input. Warm-up indices (`i < n - 1` for
  SMA; the Wilder warm-up window for RSI/ATR/ADX) hold `None`.
  OBV is cumulative from index 0 — no `None` element ever
  appears in its output.
- **Wilder smoothing (REQ_F_IND_004):** RSI / ATR / ADX use the
  recurrence `new = ((n-1) × prev + current) / n` after the
  initial simple-average seed at index `n-1`. The function
  docstring SHALL cite the recurrence + reference Welles Wilder's
  *New Concepts in Technical Trading Systems* (1978) so operators
  can audit against a textbook implementation.
- **Determinism (REQ_F_IND_006 / REQ_NF_DET_001):** each function
  is a pure-Decimal computation — no `math.*` floats, no `random`,
  no module-level state. Two calls with identical inputs produce
  identical output tuples.
- **Boundaries:**
  - NO numpy / pandas / scipy dependency (REQ_F_IND_003).
    Pure-Python `decimal` only.
  - NO module-level config / cache — every call is stateless.
    Tests SHALL NOT need a fixture-setup teardown.
  - NO I/O — indicator functions read their inputs from the
    caller; they don't reach `MarketDataProvider`. Strategies
    fetch the bar window once + pass it to the indicator.
- **`VolatilityIndexProvider` (REQ_F_IND_005):** lives at
  `trading_system/data/volatility_index.py` — a Protocol with
  `latest(symbol: str) -> Result[Bar, str]`. Concrete
  `YFinanceVolatilityIndexProvider` wraps the existing CR-009
  `YFinanceMarketDataProvider` against `^VIX` / `^VSTOXX`. The
  bar series replays bit-identically through the CR-021 envelope
  cache.
- **Strategy integration (REQ_F_IND_001 follow-on):** strategies
  consume indicators via straight function calls — no Strategy
  Protocol changes. A future `IndicatorAwareStrategy` mixin may
  formalise the indicator-window-fetch pattern; v1 doesn't ship
  it because the existing `MarketDataProvider.bars(...)` accessor
  already gives strategies the input series.
- **`StrategyMetrics` extension (CR-028 / CR-015 follow-on):** the
  existing `StrategyMetrics` frozen dataclass gains optional
  `*_signal` fields — `sma_200_signal`, `rsi_signal`, `atr_signal`,
  `obv_signal`, `adx_signal`, `vix_signal` — each a
  `Decimal | None`. Strategies that consume the indicators at
  decision time SHALL populate the relevant `*_signal` so
  CR-015's `TradeRationale.signal_reason` carries the reading.
- **Test surface:**
  - Golden-value tests against hand-computed series for a
    5-to-10-bar fixture per indicator (NIST-style golden vectors).
  - Determinism tests: each indicator called twice on the same
    input produces tuple-equal output (REQ_F_IND_006).
  - Warm-up tests: assert `None` at every index `< n-1` for SMA;
    same for RSI/ATR/ADX after their respective warm-up.
  - VolatilityIndexProvider integration: a stub
    `MarketDataProvider` returning a pinned bar series + the
    wrapped concrete returns the same Bar shape (REQ_F_IND_005).
- **Covers:** REQ_F_IND_001..006, REQ_NF_IND_001.

### 3.44 `trading_system/safety/srd_settlement_scheduler.py` — L3 — SRD settlement scheduler (CR-030)
- **Purpose (CR-030, 2026-05-31):** the monthly-settlement
  "liquidation" cycle for SRD positions. Fires on the last
  business day of each calendar month; iterates every open
  `SRDPosition`, books cash settlement + CRD fee + optional
  rollover.
- **Placement:** `trading_system/safety/srd_settlement_scheduler.py`
  alongside the kill switch. The scheduler is a cross-cutting
  service — it reaches `Portfolio.apply_srd_settlement(...)` +
  the CR-030 tax engine row + the CR-021 cached bar for the
  settlement-day price. NOT under `webapp/runtimes/` because it
  fires on a calendar, not per tick.
- **Top-level shape (REQ_F_SRD_005):**
  - `SRDSettlementCalendar` — frozen dataclass holding the
    list of last-business-days for each month (operator-tunable
    via `config/srd.yaml` to handle Euronext early-close days).
  - `SRDSettlementScheduler` — class composing:
    - the `SRDSettlementCalendar`,
    - the `Portfolio` reference (read open `srd_positions`,
      apply settlement),
    - the `MarketDataProvider` reference (settlement-day price),
    - the `TaxEngine` reference (settlement-row tagging),
    - the `SafetyLayer` (DEGRADED trigger on insufficient
      coverage at settlement-day mark — the "couverture appel"
      brokers issue when the daily mark wipes the margin
      cushion).
  - `tick(at: datetime) -> Result[list[SRDSettlement], str]` —
    called from the main runtime loop on every tick. Returns
    `Ok([])` when `at` isn't the last business day; on a
    settlement day returns the list of booked settlements.
- **Settlement formula (REQ_F_SRD_005 / REQ_NF_SRD_001):**
  ```python
  for pos in open_srd_positions:
      settlement_price = provider.bars(pos.instrument, D1,
                                       settlement_day, settlement_day)[-1].close
      pnl_per_share = (settlement_price - pos.entry_price) * (1 if LONG else -1)
      gross_pnl     = pnl_per_share * pos.quantity
      crd_fee       = pos.quantity * pos.entry_price * pos.carry_fee_rate_monthly
      net_pnl       = gross_pnl - crd_fee + dividend_adjustment
      tax           = TaxEngine.net_gain(net_pnl) if net_pnl > 0 else net_pnl
      portfolio.apply_srd_settlement(pos, settlement_price,
                                     gross_pnl, crd_fee, net_pnl, tax)
  ```
- **Determinism (REQ_NF_SRD_001):** the algorithm is a pure
  function of `(calendar, open_positions, market_prices,
  dividend_events)`. Two paired runs against the same inputs
  produce byte-identical `SRDSettlement` rows + CRD-fee values.
- **Boundaries:**
  - Settlement-day price goes through `MarketDataProvider.bars()`
    so REQ_NF_DAT_001 cache-as-system-of-record holds.
  - The scheduler SHALL NOT call `BrokerAdapter.submit` (no
    new orders) — settlement is purely accounting + tax.
  - Early liquidation (operator-initiated pre-settlement close)
    is a regular `OrderType.SRD_LONG/SHORT` submit with the
    opposite direction — it flows through `BrokerAdapter.submit`
    and bypasses the scheduler.
- **Test surface:**
  - Golden-cycle test: 3 open SRD positions (1 LONG with gain,
    1 LONG with loss, 1 SHORT with gain) on the same
    settlement day; hand-computed expected `(gross_pnl, crd_fee,
    net_pnl, tax)` per row.
  - Determinism: same fixture replayed twice produces tuple-equal
    settlement rows.
  - Non-settlement-day no-op: `tick(at=mid-month-Wednesday)`
    returns `Ok([])`.
  - Rollover: position with `auto_rollover=True` ⇒ scheduler
    rolls (closes the entry-month position + opens a new one for
    the next month at the settlement-day price, charges CRD fee).
- **Covers:** REQ_F_SRD_005, REQ_NF_SRD_001.

### 3.45 `trading_system/backtesting/srd_simulator.py` — L3 — SRD backtest simulator (CR-030)
- **Purpose (CR-030, 2026-05-31):** model the SRD monthly
  settlement cycle inside the deterministic backtest engine so
  operators backtest SRD strategies against the cached bar
  series without a live broker. v1 composes the existing
  `Backtest.run()` tick loop with the `SRDSettlementScheduler`
  step.
- **Shape:**
  - `SRDSimulator(scheduler, portfolio, provider, tax_engine)` —
    instantiated by the backtest builder when the strategy emits
    SRD orders.
  - Per-tick hook: invoke `scheduler.tick(at)` before the
    strategy step so settlement-day cash flows already update
    `Portfolio.equity_after_tax` for the strategy's next read.
- **Determinism (REQ_NF_SRD_001 + REQ_F_BCT_001):** the simulator
  inherits determinism from the wrapped scheduler — same
  `(seed, cached_bars, settlement_calendar)` ⇒ same byte-identical
  `BacktestResult.srd_settlements` tuple.
- **Strategy library entry — `SRDPairsStrategy`:** v1 reference
  strategy at `trading_system/strategies/srd_pairs.py`
  demonstrating the SRD long/short hedge: long the
  outperforming stock + short the underperformer of a sector
  pair. Reference-only; not promoted to validated (operators
  validate via the CR-002 hypothesis flow + the meta-loop).
- **Covers:** REQ_F_SRD_005 (backtest integration),
  REQ_NF_SRD_001 (replay determinism extends to backtest).

### 3.4 amendment — `BrokerAdapter` SRD surface (CR-030)
- The `BrokerAdapter` Protocol's `submit(order: Order)` method
  surface is **UNCHANGED**; the new `OrderType.SRD_LONG` /
  `OrderType.SRD_SHORT` variants flow through it. Concrete
  adapters route SRD orders to the SRD venue. `LocalBrokerAdapter`
  simulates SRD fills against operator-supplied ticks the same
  way it does cash equity — the SRD-specific accounting lives
  in the Portfolio + the SRDSettlementScheduler, NOT the broker.
- The `Order.__post_init__` validator rejects SRD orders against
  non-eligible instruments at construction time (REQ_F_SRD_002).
  The eligibility check is a single membership test against the
  `data/universes/srd-eligible.yaml` loaded list — the loader is
  shared with `webapp/runtimes/universe_loader.py`.
- **Covers (amendment):** REQ_F_SRD_002.

### 3.5 amendment — `Portfolio` SRD accounting (CR-030)
- `Portfolio` gains:
  - `srd_positions: dict[InstrumentId, SRDPosition]` — parallel
    to the existing cash `positions` map.
  - `apply_srd_open(order, fill)` — opens a new SRDPosition
    from an `OrderType.SRD_*` fill.
  - `apply_srd_close(position, settlement_price, gross_pnl,
    crd_fee, net_pnl, tax)` — closes the position + updates
    cash balance + writes the tax row.
  - `apply_srd_settlement(position, ...)` — called by the
    `SRDSettlementScheduler` on the monthly cycle.
- The mark-to-market path (`Portfolio.mark`) is unchanged — it
  marks BOTH cash + SRD positions from the same
  `{InstrumentId: price}` mapping. The `equity_after_tax`
  accumulator sums cash equity + SRD unrealized PnL.
- Per REQ_F_SRD_008, SRD positions count toward
  `AllocationBucket.STOCK` exposure at notional (not cash
  deployed). v1's conservative choice — adds to the cash STOCK
  budget so the existing per-phase cap covers the leveraged
  exposure too.
- **Covers (amendment):** REQ_F_SRD_003, REQ_F_SRD_006, REQ_F_SRD_008.

### 3.46 `trading_system/webapp/routers/views/settings.py` — L7 — Operator settings surface (CR-032)
- **Purpose (CR-032, 2026-06-01):** browser-facing surface
  for editing the operator-tunable `config/*.yaml` files
  without SSHing onto the box. v1 ships the notifications
  sub-page as the wedge case; future YAMLs (risk / phases /
  persistence / webui) land via follow-up CRs that extend
  the routing surface under `/operator/settings/*` without
  touching the writer / banner / user-menu infrastructure.
- **Routing shape:**
  - `GET /operator/settings` — landing view with a
    left-nav of sub-pages + the active sub-page rendered
    inline. v1 lists one entry: "Notifications".
  - `GET /operator/settings/notifications` — render the
    notifications form. Reads the current YAML through
    `load_notifications_config` so the form pre-fills
    the operator's existing config.
  - `POST /operator/settings/notifications/<section>` —
    per-section save handler. `<section>` is one of
    `{channels, retry, approval, slack, email, paths}`.
    HTMX `hx-post` from each form section so a validation
    failure under `email` doesn't lose the operator's
    in-flight edits to `retry`.
  - All routes are gated by `require_account_token`;
    household-claim tokens are accepted (settings are
    household-scoped, NOT per-account).
- **Atomic YAML writer (`trading_system/webapp/settings_writer.py`):**
  - Single public function `write_notifications_yaml(
    config_dir: Path, cfg: NotificationsConfig) ->
    Result[None, str]`.
  - Writes through `ruamel.yaml.YAML(typ='rt')` so
    operator-authored comments + key ordering round-trip.
    The writer reads the existing file (if any), patches the
    fields that changed, and serialises back through the
    same loader's emitter — never `yaml.safe_dump` (which
    drops comments).
  - Atomic write: serialise to a sibling tempfile in the
    same directory, `os.fsync`, then `os.rename` over the
    target. Concurrent readers always see a consistent
    file because POSIX `rename` is atomic; partial-write
    states are impossible.
  - Categorised Errs: `webapp:settings:io:<details>`
    (read / write failure), `webapp:settings:invariant:
    <details>` (the round-trip through
    `load_notifications_config` no longer validates —
    operator hand-edited the file to a state the writer
    can't recover from).
- **Reload-pending state:**
  - `app.state.reload_pending` is a small dataclass:
    `(modified_at: datetime, sections_changed: tuple[str, ...],
    env_vars_referenced: tuple[str, ...])`.
  - Save handler sets the slot on success; the dashboard's
    `base.html` chrome reads it on every render and shows
    the banner when non-None.
  - Banner copy lists every env-var the operator's edits
    depend on (e.g., `TRADING_BOT_SLACK_WEBHOOK_URL` if
    Slack got enabled) so the operator verifies the
    secrets are exported before the restart.
  - NOT persisted across restarts — restart IS the reload
    + the new on-disk config IS the actual config, so a
    surviving "reload pending" banner post-restart would
    be a lie.
- **User-menu dropdown (`base.html` chrome amendment):**
  - Three entries: Settings (links `/operator/settings`),
    Logout (no-op + tooltip "logout requires clearing the
    browser cookie for this site"), About (placeholder
    for a future modal).
  - Keyboard-navigable per REQ_NF_WEB2_003: focus trap +
    Escape closes; first item gets focus on open.
- **Secret discipline (REQ_NF_SET_001):**
  - Form fields take env-var NAMES only. Each text input
    shows a server-rendered status indicator next to it:
    `os.environ.get(name)` truthy ⇒ "set" badge; absent
    ⇒ "unset" warning. The value itself is never returned
    to the client + never written to the YAML.
  - Slack `webhook_url_env` + Email `password_env` are
    the only "name of env-var" form fields. The smtp_host
    / smtp_port / user / from_addr / recipients fields
    take literal values per the existing
    `EmailChannelConfig` shape — those are configuration
    surface, not secrets.
- **Covers:** REQ_F_SET_001..005, REQ_NF_SET_001.

---

## 4. External Interfaces

### 4.1 `BrokerAdapter`
| Method | Description | REQ |
|---|---|---|
| `submit(order)` | Submit an order; returns broker order id. | REQ_F_BRK_001 |
| `cancel(order_id)` | Cancel a pending order. | REQ_F_BRK_001 |
| `positions()` | Return all open positions. | REQ_F_BRK_001 |
| `account_state()` | Cash, equity, margin, realized/unrealized PnL. | REQ_F_BRK_001 |
| `instrument(symbol)` | Static metadata (turbo: knockout, leverage, spread). | REQ_F_BRK_001, REQ_F_TRB_006 |
| `subscribe(symbols)` | Stream market updates. | REQ_F_BRK_001 |

Selection at startup: `config.broker.adapter ∈ {"mock", "xtb", ...}` →
factory returns the matching implementation (REQ_F_BRK_002, REQ_F_BRK_003,
REQ_F_BRK_004).

### 4.2 `MarketDataProvider`
| Method | Description | REQ |
|---|---|---|
| `bars(...)` | OHLCV history. | REQ_F_BCT_001 |
| `latest(symbol)` | Most recent quote. | — |
| `dividends(symbol, year)` | Dividend events. | REQ_F_BCT_005, REQ_F_SCR_001 |
| `fundamentals(symbol)` | Yield, payout, FCF, D/E, dividend history. | REQ_F_SCR_001 |

### 4.3 `AlertChannel`
Operator notification on KS state transitions (log + push). Multiple channels
allowed (file, email, webhook).

### 4.4 `Config` (read-only at runtime)
Frozen dataclass produced by `config/`. All other modules accept it as a
constructor argument; nothing reads files directly.

---

## 5. Key Data Flows

### 5.1 Trade decision flow

```
MarketDataProvider ──► strategies/  ──┐
                                       ├─► tax-aware trade gate (tax/)
phase_engine/ ─────► PhaseConstraints ─┤
                                       ├─► risk/ pre-trade checks
portfolio/ ───────► portfolio state ───┤
                                       ├─► safety/ must_halt()
                                       ▼
                              execution/ BrokerAdapter
                                       │
                                       ▼
                              portfolio/ update
                                       │
                                       ▼
                              capital_flow/ update
                                       │
                                       ▼
                              analytics/ log + monitor
```

Every arrow into `execution/` is gated by `safety.must_halt()` and the
risk-engine verdict; either *halts* the flow (REQ_S_KS_011, REQ_F_RSK_005).

### 5.2 Phase resolution flow

```
capital_flow.total_capital() ──► phase_engine.resolve()
                                      │
                                      ▼
                              Phase + PhaseConstraints
                                      │
                       ┌──────────────┼─────────────────┐
                       ▼              ▼                 ▼
                    risk/         strategies/       turbo_selector/
                                                        │
                                                        ▼
                                               structured_products/
```

Hysteresis applied on downgrade (REQ_F_CAP_005).

### 5.3 Backtest flow

```
config/  ──► backtesting/ harness
              │     │     │      │       │       │
              │     │     │      │       │       └─► injection_scheduler
              │     │     │      │       └─► tax_apply (uses tax/)
              │     │     │      └─► dividend_simulator
              │     │     └─► knockout_simulator
              │     └─► slippage_model
              └─► fee_model
              │
              ▼
         simulated tick stream  ─►  same Trade Decision Flow as §5.1
              │                                (with mock adapters)
              ▼
         walk_forward harness  ─►  Train | Validation | OOS report
              │
              ▼
         deterministic equity curve (after tax) ─► analytics/
```

### 5.4 Meta-optimization flow

```
generator (Claude) ─► candidates ─► backtester ─► evaluator
                                                     │
                                                     ▼
                                                risk_guard ──► reject?
                                                     │             │
                                                     ▼             ▼
                                              walk-forward    rejection log
                                                     │
                                                     ▼
                                                 scoring
                                                     │
                                                     ▼
                                                 optimizer ─► safe-improvement check
                                                     │
                                                     ▼
                                                 registry (immutable)
                                                     │
                                                     ▼
                                            ImprovementReport
```

The runtime never imports from `strategy_lab/`; only `registry/` (read-only).
This is what keeps the meta-loop *bounded* (REQ_F_MTO_001).

### 5.5 Kill-switch flow

```
financial monitor    ─┐
strategy monitor      │
execution monitor     ├─► state_manager  ─►  KillSwitchState
integrity monitor     │         │
                      ┘         └─► alert_system + audit snapshot
                                          │
                                          ▼
            execution/.submit() must_halt()? if KILL → reject; if DEGRADED → derate
            strategies/.evaluate() must_halt()? if KILL → no proposals
            optimizer/.deploy() must_halt()? if KILL → no deployment
```

### 5.6 yfinance historical-data fetch flow (CR-009)

```
backtest engine ─► YFinanceMarketDataProvider.bars(instr, tf, start, end)
                              │
                              ▼
                       YFinanceCache.get(key)
                              │
                  ┌─────hit?──┴──miss?─────┐
                  ▼                         ▼
              Ok(list[Bar])         allow_network==False?
                                        │
                          ┌────yes──────┴────no─────┐
                          ▼                          ▼
                  Err("data:cache_miss_offline") yfinance.download(...)
                                                     │
                                                     ▼
                                              mappers.bars_from_df
                                                     │
                                                     ▼
                                              YFinanceCache.put(key, bars)
                                                     │
                                                     ▼
                                                 Ok(bars)
```

The cache is the system of record (REQ_NF_DAT_001). Two consequences:

1. Subsequent reads of the same `(symbol, timeframe, start, end)` tuple are
   bit-identical regardless of upstream Yahoo revisions — the comparison
   for replay determinism is against the cache content, not against
   Yahoo's live response.
2. CI / replay runs configure `allow_network=False`; cache misses fail
   loudly rather than silently calling Yahoo, so the test suite is
   hermetic.

The live data path is forbidden: `YFinanceMarketDataProvider.__init__`
panics if `system.yaml`'s `run_mode == "live"` (REQ_F_DAT_009). Live
trading consumes a separate concrete provider chosen alongside the
live broker.

---

## 6. Configuration Model

| File | Purpose | Validates / enforces |
|---|---|---|
| `system.yaml` | Currency, starting capital, log level, broker selection, run mode (live / backtest / paper). | REQ_F_CAP_001, REQ_F_BRK_004, REQ_O_003 |
| `phases.yaml` | Phase boundaries, per-phase constraints (positions, trades, allocation, turbo cap, risk band, max DD, vol cap from Phase 5). | REQ_F_CAP_004 … REQ_F_CAP_013 |
| `risk.yaml` | Single-asset cap, correlation thresholds, vol-cap params, stop-loss policy. | REQ_F_RSK_001 … REQ_F_RSK_004 |
| `tax.yaml` | Tax rate (default 0.30), gate multiplier (default 5×). | REQ_F_TAX_001 … REQ_F_TAX_005, REQ_C_TAX_001 |
| `turbos.yaml` | Filter cutoffs and scoring weights. | REQ_F_TRB_002, REQ_F_TRB_003, REQ_F_TRB_004 |
| `structured.yaml` | Allocation cap, regime allow/deny lists, stress scenarios. | REQ_F_STP_001 … REQ_F_STP_007 |
| `kill_switch.yaml` | Trigger thresholds; loaded once at startup, immutable thereafter. | REQ_S_KS_003 … REQ_S_KS_010 |
| `meta_loop.yaml` | Candidate count, scoring weights, walk-forward windows, regime split. | REQ_F_MTO_002 … REQ_F_MTO_008 |

Schema validation runs at startup; any failure → fail-fast exit before any
decisioning module initializes.

---

## 7. Cross-Cutting Concerns

### 7.1 Determinism & reproducibility
- All randomness is seeded; the seed is part of `Config`.
- Strategy registry stores: code revision (git SHA), config hash, seed,
  resulting metrics. Replay produces identical numbers (REQ_NF_DET_001,
  REQ_NF_REP_001).

### 7.2 Logging & audit
- One structured log stream, JSON lines.
- Categories: `trade`, `decision`, `ks_event`, `phase_change`,
  `improvement_report`, `error`. Every record carries a timestamp and a
  correlation id (REQ_NF_LOG_001).
- KS state transitions also write a full snapshot artifact (REQ_NF_AUD_001).

### 7.3 Time
- Single `Clock` interface; `WallClock` for live, `EventClock` for backtests.
  No `datetime.now()` calls outside `data/` or `dashboard/`.

### 7.4 Behavioral defaults (constraints, not algorithms)
The system rejects rather than executes when in doubt (REQ_C_BHV_004,
REQ_S_KS_012). Phase 1–2 defaults are biased toward fee minimization and
low turnover (REQ_C_BHV_002). Stocks are preferred over turbos absent a
validated edge (REQ_C_BHV_001). Marginal trades fail the tax gate by
construction (REQ_C_BHV_003, REQ_F_TAX_003). Forbidden behaviors —
aggressive leverage scaling, KS bypass, "all-in" trades — are
unrepresentable in the API surface (REQ_C_BHV_005).

---

## 8. Design Requirements (SDS-level)

The SDS introduces design-level requirements (`REQ_SDS_*`) the SDD and code
must satisfy. Each is derived from one or more SRS requirements and refines
them with an explicit architectural decision. IDs are immutable after this
SDS is approved (per REQ_NF_LIF_002).

### 8.1 Architecture — `REQ_SDS_ARC`

- **REQ_SDS_ARC_001** — The system SHALL be organized into eight layers (L0–L7) with strict downward-only dependencies; higher layers MAY import from lower, lower MUST NOT import from higher. *Derives from: REQ_NF_TRC_001.* *V: I*
- **REQ_SDS_ARC_002** — Engines (tax, risk, phase, screener, turbo, scoring, backtest) SHALL be implemented as pure functions of inputs; all I/O SHALL live in adapters (data, execution). *Derives from: REQ_NF_DET_001, REQ_NF_REP_001.* *V: I*
- **REQ_SDS_ARC_003** — The safety layer SHALL act as a veto over execution; every call to `BrokerAdapter.submit()` SHALL be preceded by a `safety.must_halt()` check, and no module SHALL be able to bypass that check. *Derives from: REQ_S_KS_002, REQ_S_KS_011.* *V: I, T*
- **REQ_SDS_ARC_004** — The runtime SHALL be a single-process event-driven loop; the same loop logic SHALL execute in live and backtest modes (only the adapters differ). *Derives from: REQ_F_BCT_001.* *V: I, T*
- **REQ_SDS_ARC_005** — All randomness SHALL be seeded; the seed SHALL be part of `Config` so it is captured in registry entries. *Derives from: REQ_NF_DET_001, REQ_NF_REP_001.* *V: T*
- **REQ_SDS_ARC_006** — Time SHALL be abstracted via a `Clock` interface; no module outside `data/` and `dashboard/` SHALL call wall-clock primitives directly. *Derives from: REQ_NF_DET_001.* *V: I, T*

### 8.2 Module-level design decisions — `REQ_SDS_MOD`

- **REQ_SDS_MOD_001** — `config/` SHALL run schema validation at startup including cross-field invariants (e.g., adjacent phase boundary continuity); any failure SHALL be a fail-fast exit. *Derives from: REQ_F_CAP_004, REQ_O_003.* *V: T*
- **REQ_SDS_MOD_002** — `models/` SHALL contain only data types with input validation; it SHALL contain no I/O, no business logic, no module-level state. *Derives from: REQ_NF_TRC_001.* *V: I*
- **REQ_SDS_MOD_003** — The tax module's public functions (`net_gain`, `net_dividend`, `trade_passes_gate`) SHALL be pure; the tax rate SHALL be sourced exclusively from `tax.yaml`. *Derives from: REQ_F_TAX_001, REQ_F_TAX_002, REQ_F_TAX_003, REQ_C_TAX_001.* *V: T*
- **REQ_SDS_MOD_004** — The phase engine's state machine SHALL be monotone-up by default and SHALL apply a configurable hysteresis buffer (default ≥ 10%) before downgrading. *Derives from: REQ_F_CAP_002, REQ_F_CAP_005.* *V: T*
- **REQ_SDS_MOD_005** — `capital_flow/` SHALL expose an "equity excluding injections" series as the canonical performance series; downstream metrics SHALL consume this, not the raw equity. *Derives from: REQ_F_CFL_001, REQ_F_CFL_002.* *V: T*
- **REQ_SDS_MOD_006** — Every concrete strategy SHALL implement a single `evaluate(state) -> list[TradeProposal]` entry point; strategies SHALL NOT hold module-level state. *Derives from: REQ_F_STR_001, REQ_F_STR_002, REQ_F_STR_003.* *V: I, T*
- **REQ_SDS_MOD_007** — The turbo selector SHALL emit "no trade" when the best candidate's score is below the configured threshold; the threshold SHALL be configurable. *Derives from: REQ_F_TRB_004.* *V: T*
- **REQ_SDS_MOD_008** — Structured products that cannot be decomposed into equity-equiv exposure, hidden leverage, worst-case loss, and break-even probability SHALL be rejected at admission, before any allocation logic runs. *Derives from: REQ_F_STP_002.* *V: T*
- **REQ_SDS_MOD_009** — Risk-engine internal inconsistencies (e.g., contradictory limit evaluations) SHALL escalate to a kill-switch integrity trigger rather than fail silently. *Derives from: REQ_F_RSK_005, REQ_S_KS_006.* *V: T*
- **REQ_SDS_MOD_010** — `safety/state_manager` SHALL be the single writer for `KillSwitchState`; no other module SHALL hold a write reference. *Derives from: REQ_S_KS_001, REQ_S_KS_002, REQ_S_KS_010.* *V: I, T*
- **REQ_SDS_MOD_011** — The portfolio's primary equity curve SHALL be after-tax; any gross view SHALL be derived (computed, not stored as truth). *Derives from: REQ_F_PRT_001, REQ_F_TAX_004.* *V: T*
- **REQ_SDS_MOD_012** — The milestone controller SHALL include a fake-growth detector that rejects scaling driven by overfitting metrics, vol-spike profits, or single-trade anomalies. *Derives from: REQ_F_MIL_004.* *V: T*
- **REQ_SDS_MOD_013** — The backtesting engine SHALL accept an explicit seed and SHALL produce identical equity curves and trade logs for identical (seed, config, data) tuples. *Derives from: REQ_F_BCT_001, REQ_NF_DET_001, REQ_NF_REP_001.* *V: T*
- **REQ_SDS_MOD_014** — `strategy_lab/` SHALL be offline-only; runtime modules SHALL import only `strategy_lab/registry/` (read-only) — never the generator, optimizer, or backtester. *Derives from: REQ_F_MTO_001, REQ_C_CLA_002.* *V: I*
- **REQ_SDS_MOD_015** — `dashboard/` SHALL be a read-only view over `analytics/`; it SHALL NOT expose any trade-execution actions. *Derives from: REQ_F_DSH_001, REQ_C_CLA_002.* *V: I*

### 8.3 Interfaces — `REQ_SDS_INT`

- **REQ_SDS_INT_001** — The `BrokerAdapter` interface SHALL specify `submit`, `cancel`, `positions`, `account_state`, `instrument`, `subscribe` (per §4.1); concrete implementations SHALL conform via a shared conformance test suite. *Derives from: REQ_F_BRK_001, REQ_F_BRK_002, REQ_F_BRK_003.* *V: T*
- **REQ_SDS_INT_002** — The `MarketDataProvider` interface SHALL specify `bars`, `latest`, `dividends`, `fundamentals` (per §4.2); a `MockProvider` SHALL support deterministic synthetic series. *Derives from: REQ_F_BCT_001, REQ_F_SCR_001.* *V: T*
- **REQ_SDS_INT_003** — The `AlertChannel` interface SHALL deliver kill-switch state-change notifications to at least one configured channel; failure to deliver SHALL be retried and logged. *Derives from: REQ_S_KS_007.* *V: T*
- **REQ_SDS_INT_004** — `Config` SHALL be a frozen, dependency-injected object; no runtime module SHALL re-read configuration files after startup. *Derives from: REQ_F_CAP_001, REQ_F_CAP_004, REQ_S_KS_010.* *V: I, T*

### 8.4 Data flows — `REQ_SDS_FLO`

- **REQ_SDS_FLO_001** — Every trade decision SHALL traverse the order: tax-aware gate → risk pre-trade checks → phase constraints → kill-switch check, in that order, before reaching `BrokerAdapter.submit()`. *Derives from: REQ_F_TAX_003, REQ_F_RSK_001, REQ_F_CAP_002, REQ_S_KS_011.* *V: T*
- **REQ_SDS_FLO_002** — `phase_engine` SHALL distribute `PhaseConstraints` to `risk/`, `strategies/`, `turbo_selector/`, and `structured_products/` consistently within a single tick; downstream modules SHALL NOT cache stale constraints across phase transitions. *Derives from: REQ_F_CAP_002, REQ_F_CAP_005.* *V: T*
- **REQ_SDS_FLO_003** — Backtests SHALL use the same trade-decision pipeline as live runs, swapping only the adapters; this is verified by an integration test that runs identical strategy code against both modes. *Derives from: REQ_F_BCT_001, REQ_NF_DET_001.* *V: T*
- **REQ_SDS_FLO_004** — The runtime SHALL never invoke `strategy_lab/` modules other than the registry; meta-optimization runs SHALL be triggered by an out-of-band tool, not the runtime loop. *Derives from: REQ_F_MTO_001, REQ_C_CLA_002.* *V: I, T*
- **REQ_SDS_FLO_005** — Kill-switch monitors (financial, strategy, execution, integrity) SHALL feed the state manager via a single asynchronous channel; manual recovery SHALL require an explicit operator token validated at the channel boundary. *Derives from: REQ_S_KS_003, REQ_S_KS_004, REQ_S_KS_005, REQ_S_KS_006, REQ_S_KS_009.* *V: T*

### 8.5 Configuration — `REQ_SDS_CFG`

- **REQ_SDS_CFG_001** — Configuration SHALL be split across eight YAML files (`system`, `phases`, `risk`, `tax`, `turbos`, `structured`, `kill_switch`, `meta_loop`); no runtime parameter SHALL live outside this set. *Derives from: REQ_F_CAP_004, REQ_F_BRK_004.* *V: I*
- **REQ_SDS_CFG_002** — Schema validation SHALL run before any decisioning module initializes; on failure the process SHALL exit non-zero and SHALL NOT enter degraded mode. *Derives from: REQ_O_003.* *V: T*
- **REQ_SDS_CFG_003** — Kill-switch trigger thresholds SHALL be loaded once at startup and SHALL be unreachable to runtime mutation paths (no setters; immutable dataclass). *Derives from: REQ_S_KS_010.* *V: T*

### 8.6 Cross-cutting — `REQ_SDS_CRS`

- **REQ_SDS_CRS_001** — All logs SHALL be JSON-line records with categories (`trade`, `decision`, `ks_event`, `phase_change`, `improvement_report`, `error`) and a per-tick correlation id. *Derives from: REQ_NF_LOG_001.* *V: T*
- **REQ_SDS_CRS_002** — Every kill-switch state transition SHALL persist a snapshot artifact (positions, pending orders, equity, recent decisions) to a tamper-evident audit log. *Derives from: REQ_NF_AUD_001, REQ_S_KS_007.* *V: T*
- **REQ_SDS_CRS_003** — The strategy registry SHALL store, for every validated entry: code revision (git SHA), config hash, RNG seed, and metric vector; replay using the same triple SHALL produce bit-identical metrics. *Derives from: REQ_NF_REP_001, REQ_F_MTO_005.* *V: T*
- **REQ_SDS_CRS_004** — Behavioral defaults (preferring stocks, rejecting marginal trades, blocking KS bypass, forbidding "all-in" sizing) SHALL be encoded as unrepresentable in the API surface, not merely discouraged in documentation. *Derives from: REQ_C_BHV_001, REQ_C_BHV_003, REQ_C_BHV_005, REQ_S_KS_011.* *V: I*

### 8.7 Data layer — `REQ_SDS_DAT`

CR-009 cascade. These design REQs constrain the `data/yfinance/`
sub-package introduced in §3.3 and the cache-first flow in §5.6.

- **REQ_SDS_DAT_001** — `data/yfinance/` SHALL sit at L2 alongside `MockProvider`; runtime modules SHALL depend only on the `MarketDataProvider` Protocol — no module SHALL import a concrete yfinance class directly. The Protocol surface is unchanged. *Derives from: REQ_F_DAT_001, REQ_SDS_INT_002.* *V: I, T*
- **REQ_SDS_DAT_002** — The local cache SHALL be the system of record for replay determinism: cache hits SHALL be pure-disk; the constructor flag `allow_network` (default `False`) SHALL gate any network access; cache misses with `allow_network=False` SHALL return `Err("data:cache_miss_offline:...")`. *Derives from: REQ_F_DAT_004, REQ_F_DAT_005, REQ_F_DAT_006, REQ_NF_DAT_001.* *V: T*
- **REQ_SDS_DAT_003** — The mapper layer SHALL convert every numeric field from yfinance / pandas to `Decimal` once at the boundary; downstream code SHALL NOT see floats from this provider. The mapper SHALL preserve the unadjusted close on `Bar.close` and surface adjustments via the dividend stream. *Derives from: REQ_F_DAT_007, REQ_F_DAT_008.* *V: T*
- **REQ_SDS_DAT_004** — The provider SHALL panic at construction if `system.yaml`'s `run_mode == "live"`; live trading uses a different concrete adapter selected with the live broker. *Derives from: REQ_F_DAT_009, REQ_C_CLA_002.* *V: T, I*

### 8.8 Sector rotation — `REQ_SDS_SCT`

CR-010 cascade. These design REQs constrain the
`wealth_ops/sector_rotator/` sub-package introduced in §3.21.

- **REQ_SDS_SCT_001** — `wealth_ops/sector_rotator/` SHALL sit at L4 alongside `strategies/`; it SHALL produce `RotationProposal` rows that the strategy layer consumes the same way it consumes `TradeProposal` rows — runtime modules SHALL NOT import the rotator's internals (config loaders, policy, taxonomy) directly. *Derives from: REQ_F_SCT_001, REQ_SDS_ARC_001.* *V: I, T*
- **REQ_SDS_SCT_002** — The phase engine SHALL be the single authority that activates the rotator: when `phase < 5` the rotator's `evaluate` SHALL return `()` without consulting the regime / screener / taxonomy, regardless of configuration; the rotator SHALL NOT carry an `enabled` knob outside the phase-engine surface. *Derives from: REQ_F_SCT_001, REQ_F_CAP_002, REQ_SDS_FLO_002.* *V: I, T*
- **REQ_SDS_SCT_003** — Holding-period and rotation-cap state SHALL live on the rotator's frozen-config + a single mutable cursor (`HoldingState`); no other module SHALL hold a write reference. The cursor SHALL be persistable so a process restart does not whipsaw freshly-rotated sectors (persistence joins on CR-008). *Derives from: REQ_F_SCT_003, REQ_F_SCT_004, REQ_F_SCT_006, REQ_SDS_MOD_010.* *V: T*

### 8.9 Persistence layer — `REQ_SDS_PER`

CR-008 cascade. These design REQs constrain the `persistence/`
sub-package introduced in §3.22.

- **REQ_SDS_PER_001** — `persistence/` SHALL sit at L2 alongside `data/` and `execution/`; engine modules (L3+) SHALL depend on the repository Protocols only and SHALL NOT import `persistence.connection`, `persistence.schema`, or `sqlite3` directly. The import-graph check tool SHALL flag any violation. *Derives from: REQ_F_PER_001, REQ_F_PER_010, REQ_SDS_ARC_001.* *V: I, T*
- **REQ_SDS_PER_002** — Every repository SHALL expose: a constructor that takes the `Connection`; one read method per aggregate query the engine actually issues (no speculative methods); one write method per state transition the engine performs (e.g., `append_equity_point` not generic `put`). Methods SHALL return `Result[T, str]`; exceptions SHALL be caught at the repository boundary and translated to categorised `Err` strings (`persistence:locked`, `persistence:integrity`, `persistence:not_found`, `persistence:corrupt`). *Derives from: REQ_F_PER_002, REQ_F_PER_003, REQ_SDD_ERR_001, REQ_SDD_ERR_002.* *V: T*
- **REQ_SDS_PER_003** — The migration runner SHALL be invoked once at process startup, before any repository accepts traffic. It SHALL be idempotent (re-running with no new migration files SHALL be a no-op) and SHALL refuse to proceed if a previously-applied migration's SHA-256 has changed (the file was edited post-hoc); the only legal way to evolve an applied migration is a new forward file. The runner SHALL also support `--dry-run` so the operator can inspect pending migrations before commit. *Derives from: REQ_F_PER_004, REQ_NF_PER_001, REQ_SDS_CFG_002.* *V: T*
- **REQ_SDS_PER_004** — The DB connection SHALL be opened with `journal_mode=WAL`, `synchronous=NORMAL`, `foreign_keys=ON`, and a configurable `busy_timeout` (default 5 seconds). The trading process SHALL hold one writer connection and one reader connection; web-UI / inspection processes SHALL open their own reader connections (CR-004). *Derives from: REQ_F_PER_001, REQ_F_PER_003.* *V: T*

### 8.10 Multi-account orchestration — `REQ_SDS_ACC`

CR-006 cascade (design-only — code Phase 6). These design REQs
constrain the `accounts/` sub-package introduced in §3.23.

- **REQ_SDS_ACC_001** — `accounts/` SHALL sit at L7 alongside `main.py`; it SHALL compose lower-layer instances (`BrokerAdapter` L2, `Portfolio` / `MilestoneController` L4, `PhaseEngine` L3, `CapitalFlow` L3, `TaxModel` L3) without owning any of their algorithms. Lower layers SHALL remain account-unaware; the per-account dispatch SHALL happen at L7. The L7 dependency on a fan-out helper SHALL be the only structural change for CR-006; existing L0..L6 modules SHALL NOT gain an `account_id` parameter beyond the persistence boundary already covered by REQ_F_PER_009. *Derives from: REQ_F_ACC_001, REQ_F_ACC_002, REQ_SDS_ARC_001, REQ_F_PER_009.* *V: I, T*
- **REQ_SDS_ACC_002** — `AccountRegistry.tick(now)` SHALL iterate accounts in lexicographic order of `account_id` and dispatch the tick to each account's pipeline sequentially. A multi-account backtest SHALL produce bit-identical results to a sequence of single-account backtests run in that same order against the same inputs. The household-level `PortfolioGroup` aggregation SHALL be computed after every account's pipeline completes, never interleaved, so cross-account state observable inside a tick is the *previous* tick's snapshot. *Derives from: REQ_F_ACC_002, REQ_F_ACC_007, REQ_NF_DET_001.* *V: T*
- **REQ_SDS_ACC_003** — The `TaxModel` Protocol SHALL define `apply_realized(gain, position_meta) -> Money` and `apply_dividend(amount, position_meta) -> Money` with `Result`-typed error returns for boundary failures. France CTO SHALL be the default implementation (REQ_C_TAX_001) and SHALL retain its existing tax-engine algorithm unchanged. Additional models register through the Protocol — implementing the two methods SHALL be sufficient; no other module SHALL be touched to admit a new model. The per-account binding SHALL be loaded from `accounts.yaml` once at startup and SHALL NOT be mutable at runtime (REQ_SDS_INT_004). *Derives from: REQ_F_ACC_005, REQ_C_TAX_001, REQ_SDS_INT_004.* *V: T*
- **REQ_SDS_ACC_004** — `cross_account_risk.gate(proposal, registry)` SHALL run BEFORE order submission and AFTER per-account risk gates. It SHALL aggregate the household's open position in the candidate instrument across every account, compute the household exposure percentage against `PortfolioGroup.household_equity()`, and reject with `Err("risk:cross_account_concentration:<symbol>")` when the configured cap is exceeded. The gate SHALL be a no-op (skipped) in a single-account deployment where the registry holds exactly one account — backwards compatibility per REQ_NF_ACC_001. *Derives from: REQ_F_ACC_008, REQ_NF_ACC_001, REQ_SDS_FLO_001.* *V: T*

### 8.11 Remote notifications — `REQ_SDS_NOT`

CR-001 cascade (design-only — code Phase 6). These design REQs constrain the `notifications/` sub-package introduced in §3.24.

- **REQ_SDS_NOT_001** — `notifications/` SHALL sit at L3 alongside `safety/`; engine modules (L4+) SHALL depend on the `NotificationChannel` Protocol only and SHALL NOT import transport adapters directly. The legacy `AlertChannel` Protocol SHALL be a narrowed sub-Protocol whose payload union contains exactly `{KillSwitchEvent}`; `safety/alert_system.py` SHALL continue to consume the narrower contract so the kill-switch audit surface remains tight. *Derives from: REQ_F_NOT_001, REQ_F_NOT_003, REQ_SDS_INT_003, REQ_SDS_ARC_001.* *V: I, T*
- **REQ_SDS_NOT_002** — The trade-approval gate SHALL run **after** the per-account `RiskEngine.pre_trade` and **before** CR-006's `cross_account_risk.gate`. Order of evaluation: per-account risk → trade-approval (only if `expected_loss > approval_threshold`) → cross-account risk → order submission. The approval gate SHALL be the only synchronous notification path (REQ_NF_NOT_001); all other channel deliveries SHALL be async / fire-and-forget. The gate's timeout default SHALL be 60 seconds; timeout SHALL surface as `Err("notifications:approval_timeout:<request_id>")` (default-deny per REQ_F_NOT_004). *Derives from: REQ_F_NOT_004, REQ_NF_NOT_001, REQ_SDS_FLO_001, REQ_SDS_ACC_004.* *V: T*
- **REQ_SDS_NOT_003** — Approval-response verification SHALL reuse `HmacOperatorTokenVerifier` (REQ_S_KS_009 / REQ_SDD_PER_005) extended with CR-006's account-id claim (REQ_SDD_ACC_007). A response whose embedded `account_id` does not equal the proposal's target account SHALL be rejected with the existing `Err("registry:token_invalid")` — no new error category is added to REQ_SDD_PER_003's closed Err set. The raw operator token SHALL NEVER be persisted; only `SHA-256(token)` SHALL appear in the approval audit trail (mirrors REQ_F_PER_006). *Derives from: REQ_F_NOT_005, REQ_S_KS_009, REQ_SDD_PER_005, REQ_SDD_ACC_007.* *V: T*
- **REQ_SDS_NOT_004** — `NotificationFanOut.dispatch(payload)` SHALL invoke every configured channel's `deliver` with per-channel exponential backoff up to 3 attempts (mirrors REQ_SDD_ERR_005). A channel failure SHALL NEVER abort another channel's delivery and SHALL NEVER propagate to the engine's trade-execution path; failures SHALL surface as a structured log line keyed `(channel, payload_kind, attempt, error_category)` so chronic delivery loss is observable. Fan-out SHALL be parallel (one task per channel) but ordered observation (sorted by channel name) for deterministic logs in tests. *Derives from: REQ_F_NOT_008, REQ_NF_NOT_001, REQ_SDD_ERR_005.* *V: T*

### 8.12 Web interface — `REQ_SDS_WEB`

CR-004 cascade (design-only — code Phase 6). These design REQs constrain the `webui/` sub-package introduced in §3.25.

- **REQ_SDS_WEB_001** — `webui/` SHALL sit at L7 alongside `main.py` and `accounts/`. The HTTP layer SHALL depend on the CR-008 repository Protocols for read access (no direct SQL, no parallel data store) and SHALL NEVER import `execution/` or `BrokerAdapter` — enforced by an import-graph audit. The bundled HTTP server SHALL be stdlib-based; admitting a third-party HTTP framework requires a separate CR. *Derives from: REQ_F_WEB_001, REQ_F_WEB_007, REQ_F_WEB_010, REQ_SDS_ARC_001, REQ_F_PER_010.* *V: I, T*
- **REQ_SDS_WEB_002** — The mutating endpoint `POST /registry/{strategy_id}/promote` SHALL delegate to `RegistryRepository.request_promotion` (REQ_F_PER_006) without inlining the promotion semantics; the HTTP layer SHALL only translate JSON ⇄ Python and surface categorised `Err` strings back to the client. The token verifier SHALL be the same `HmacOperatorTokenVerifier` extended with CR-006's `account_id` claim — token verification failures SHALL surface as the existing `Err("registry:token_invalid")` (no new error category). *Derives from: REQ_F_WEB_004, REQ_F_WEB_005, REQ_F_PER_006, REQ_SDD_ACC_007, REQ_SDD_PER_003.* *V: T*
- **REQ_SDS_WEB_003** — Backtest jobs SHALL be enqueued via `JobQueue.submit(job)` which persists the job header through CR-008 so a process restart does not lose pending work. Job execution SHALL run outside the HTTP request thread (background worker) and SHALL write its result through `BacktestResultRepository.archive` (REQ_F_PER_007) keyed on `(strategy_id, git_sha, config_hash, seed)`. The HTTP `GET /backtests/{job_id}` endpoint SHALL serve status + result by reading the same repositories — no duplicate state in `webui/`. *Derives from: REQ_F_WEB_003, REQ_F_WEB_009, REQ_F_PER_007.* *V: T*
- **REQ_SDS_WEB_004** — Idempotency SHALL persist through CR-008. `IdempotencyStore` SHALL be keyed on `(account_id, idempotency_key)`; retries with the same key within the TTL SHALL return the original response body byte-identically without re-executing the mutation. The HTTP envelope (server timestamp, request id) SHALL be the only allowed difference across replays — REQ_NF_WEB_002 covers the canonical-body invariant. Read responses SHALL also be canonicalised so a fixed `(account_id, as_of)` produces byte-identical bodies. *Derives from: REQ_F_WEB_008, REQ_NF_WEB_002, REQ_F_PER_010.* *V: T*

### 8.13 Quant hypothesis layer — `REQ_SDS_QNT`

CR-002 cascade (design-only — code Phase 6). These design REQs constrain the `strategy_lab/quant/` sub-package introduced in §3.26.

- **REQ_SDS_QNT_001** — `strategy_lab/quant/` SHALL sit at L6 inside `strategy_lab/`. The runtime (L7 `main.py` + L7 `webui/` + lower layers) SHALL NEVER import any module under `strategy_lab/quant/` — verified by an import-graph audit mirroring REQ_F_PER_010 / REQ_F_WEB_007. The package SHALL inherit the existing meta-loop's offline-only contract (REQ_SDS_MOD_014 / REQ_SDS_FLO_004). *Derives from: REQ_F_QNT_003, REQ_NF_QNT_001, REQ_SDS_MOD_014, REQ_SDS_ARC_001.* *V: I, T*
- **REQ_SDS_QNT_002** — `HypothesisRunner.run(hypothesis, dataset, seed)` SHALL invoke the five validator gates in the strict order `structural → bounds → falsifiable → metric_alignment → dataset_sanity`. The first failing gate SHALL short-circuit; subsequent gates SHALL NOT execute. A rejected hypothesis SHALL transition `PENDING → REJECTED` and persist with the rejection reason; the backtester SHALL NOT run. A passing hypothesis SHALL move to the backtester + evaluator pipeline (REQ_F_MTO_002 steps 3-7) and SHALL transition `PENDING → VALIDATED` only if the evaluator's overfitting gates (REQ_F_QNT_006) also pass. *Derives from: REQ_F_QNT_003, REQ_F_QNT_004, REQ_F_MTO_002.* *V: T*
- **REQ_SDS_QNT_003** — `HypothesisLibrary` SHALL be the read/write surface over CR-008's `HypothesisRepository`. Mutating methods: `store(hypothesis) -> Result[None, str]` (PENDING insertion only — a duplicate id SHALL surface as `Err("hypothesis:duplicate_id:<id>")`); `transition(hypothesis_id, new_state, reason) -> Result[None, str]` (records an audit row). Reading methods: `get(id)`, `list_by_state(state)`, `list_for_strategy(strategy_id)` returning the hypotheses contributing to a shipped strategy. All reads SHALL be sorted by `created_at` ASC for deterministic iteration (REQ_NF_QNT_002). *Derives from: REQ_F_QNT_001, REQ_F_QNT_002, REQ_F_QNT_005, REQ_F_PER_002.* *V: T*
- **REQ_SDS_QNT_004** — Overfitting gates SHALL be pure functions exposed by `overfitting.py` and consumed by the existing optimizer (`strategy_lab/optimizer.py`). The parameter-to-data ratio cap SHALL be configurable via `config/quant.yaml` (default `0.10`); the IC floor SHALL be configurable (default `0.30`). The optimizer's safe-self-improvement contract (REQ_F_MTO_006) SHALL evaluate gates in this order: existing `new_risk ≤ baseline_risk` + `new_return/risk > baseline` → CR-002's `n_params/n_train_periods ≤ ratio_max` → IC floor → adjusted Sharpe substituted into the score (REQ_F_MTO_003 weights unchanged). *Derives from: REQ_F_QNT_006, REQ_F_MTO_003, REQ_F_MTO_006.* *V: T*

### 8.14 Regime detection — `REQ_SDS_RGM`

CR-013 cascade (full Phase-5 cascade). These design REQs constrain the `regime/` sub-package introduced in §3.27.

- **REQ_SDS_RGM_001** — `regime.RegimeDetector` SHALL be the SOLE source of `MarketRegime` consumed by the runtime. The sector rotator (REQ_F_SCT_002 / `wealth_ops/sector_rotator/`), structured-products admission (REQ_F_STP_003 / REQ_F_STP_004 / `structured_products/`), and the risk-engine regime gate (`risk/regime_gate.py`) SHALL receive `MarketRegime` as an input rather than computing their own classification. The detector SHALL NOT be imported by L1 / L2 modules; only L3+ runtime layers consume it. *Derives from: REQ_F_RGM_001, REQ_SDS_ARC_001.* *V: I, T*
- **REQ_SDS_RGM_002** — `RegimeDetector.evaluate(bars)` SHALL be a pure function — no portfolio reference, no broker handle, no clock access. Inputs SHALL be exactly `(bars: Sequence[Bar], config: RegimeConfig)`. The transition tracker's mutable cursor SHALL be the single mutable element of the package; restart-resumability uses CR-008's `TransitionRepository` slot (the cursor is rehydrated from the latest persisted transition + the bars since). *Derives from: REQ_F_RGM_001, REQ_F_RGM_004, REQ_NF_RGM_001, REQ_SDS_MOD_010.* *V: T*

### 8.15 Fundamentals provider — `REQ_SDS_FND`

CR-014 cascade (full Phase-5 cascade). These design REQs constrain the `data/fundamentals/` sub-package introduced in §3.28.

- **REQ_SDS_FND_001** — `data/fundamentals/` SHALL sit at L2 inside `data/` and SHALL satisfy the `MarketDataProvider` Protocol (REQ_SDS_INT_002). Runtime modules (screener, backtester, strategies) SHALL consume fundamentals exclusively through `MarketDataProvider.fundamentals(instr)` — no module SHALL import `CSVFundamentalsProvider` or its CSV reader directly. The `CompositeFundamentalsProvider` SHALL be the public composition point for "yfinance OHLCV + CSV fundamentals" wirings. The loaded fundamentals mapping SHALL be a frozen, deterministic-iteration-ordered structure (REQ_NF_FND_001). *Derives from: REQ_F_FND_001, REQ_F_FND_004, REQ_F_FND_005, REQ_SDS_INT_002, REQ_SDS_ARC_001.* *V: I, T*

### 8.16 Trade rationale audit trail — `REQ_SDS_RAT`

CR-015 cascade. Constrains the cross-layer rationale flow.

- **REQ_SDS_RAT_001** — The rationale SHALL flow through the trade-decision pipeline as each layer writes its slice: strategies write `signal_reason`, the risk engine writes `risk_approval` (the structured `gates: Mapping[str, str]`), the tax engine writes `tax_gate_decision`, the backtest engine assembles + emits the `TradeRationale` alongside the `Trade`. No single layer SHALL own the full rationale; the audit row is composed at the trade-emission boundary. `Analytics.rationale_for(trade_id) -> Option[TradeRationale]` is the public read surface; consumers (dashboard, web UI, persistence-layer adapters) go through analytics rather than reading `BacktestResult.rationales` directly so the lookup stays stable across persistence transitions (in-memory v1 → CR-008's `TradeRationaleRepository` live-mode). *Derives from: REQ_F_RAT_001, REQ_F_RAT_002, REQ_F_RAT_004, REQ_SDS_FLO_001.* *V: T*

### 8.17 Currency hedging — `REQ_SDS_FXH`

CR-011 cascade. Constrains the `wealth_ops/fx_hedger/` sub-package introduced in §3.30.

- **REQ_SDS_FXH_001** — `wealth_ops/fx_hedger/` SHALL sit at L3 inside `wealth_ops/` alongside `sector_rotator/` (CR-010). The FX-hedge `FXForward` rows SHALL live in a **separate** `FXHedgeLedger` — NOT in `Portfolio.positions`. `InstrumentClass` SHALL NOT gain an `FX` value in this CR; existing consumers (risk-engine class caps, allocation buckets, screener filters, structured-products gate) SHALL remain unchanged. The ledger SHALL expose read-only accessors (`open_forwards()`, `closed_forwards()`, `realized_pnl_gross()`, `realized_pnl_after_tax()`) that callers consume; mutation goes through `open()` / `close()` only. *Derives from: REQ_F_FXH_001, REQ_F_FXH_005, REQ_SDS_ARC_001.* *V: I, T*
- **REQ_SDS_FXH_002** — `compute_fx_exposure` and `FXHedger.propose_hedges` SHALL be pure functions of their inputs; identical `(portfolio_snapshot, fx_rates, policy)` triples SHALL produce identical proposal tuples (REQ_NF_FXH_001). The ledger's `mark(forward, current_fx_rate)` SHALL be a pure function `notional × (current / entry - 1)` so the daily mark is deterministic. The ledger MAY mutate its own cursor (open/close history) — the single mutable element of the package. Persistence joins via CR-008's `FXHedgeLedgerRepository` slot in a follow-up cascade; v1 is in-memory. *Derives from: REQ_F_FXH_002, REQ_F_FXH_003, REQ_F_FXH_005, REQ_NF_FXH_001, REQ_SDS_MOD_010.* *V: T*

### 8.18 Portfolio management — `REQ_SDS_PMG`

CR-005 cascade. Constrains the `portfolio_manager/` sub-package introduced in §3.31.

- **REQ_SDS_PMG_001** — `portfolio_manager/` SHALL sit at L4 between `strategies/` (L4 / L5) and `risk/` (L3) in the runtime topology. The package SHALL hold no mutable state; every proposal generator SHALL be a pure function over its inputs. The Phase-5 deliverable is the algorithmic core — the package's public surface is callable end-to-end against an immutable Portfolio view, with the Phase-6 follow-up landing the actual `strategies/` → `portfolio_manager/` → `risk/` wiring in `Backtest.assemble` and `main.py`. The risk engine's pre/post-trade gates SHALL continue to fire on every emitted proposal — no Protocol or invariant change. *Derives from: REQ_F_PMG_001, REQ_F_PMG_007, REQ_F_PMG_008, REQ_SDS_ARC_001.* *V: I, T*
- **REQ_SDS_PMG_002** — `attribution_decomposition(portfolio, *, scopes)` SHALL extend the existing `portfolio.attribution()` API with multi-scope decomposition. Each scope SHALL be implemented as a pure aggregator over the portfolio's positions + trade log; the per-scope dictionaries SHALL sum back to household NAV within `1e-9` per REQ_SDD_ALG_020. The function SHALL be the canonical attribution surface the dashboard / web UI consume; the in-place `portfolio.attribution()` stays available for backwards compat but new consumers SHALL use the multi-scope helper. *Derives from: REQ_F_PMG_005, REQ_F_PRT_002, REQ_SDD_ALG_020.* *V: T*

### 8.19 Monte Carlo simulation — `REQ_SDS_MCS`

CR-007 cascade — design-only, code Phase 6/7. Constrains the `backtesting/monte_carlo/` sub-package introduced in §3.32.

- **REQ_SDS_MCS_001** — `backtesting/monte_carlo/` SHALL sit at L5 between `backtesting/engine.py` (L5) and `strategy_lab/loop_controller.py` (L6). The package SHALL depend *only* on the public `Backtest` surface, the CR-013 `RegimeDetector`, and the `MarketDataProvider` Protocol — never on `risk/`, `execution/`, or `safety/`. The runner SHALL NOT modify or fork `backtesting/engine.py` (REQ_F_MCS_001); the per-path backtest SHALL be the same deterministic call the walk-forward harness uses. *Derives from: REQ_F_MCS_001, REQ_F_BCT_001, REQ_SDS_ARC_001.* *V: I, T*
- **REQ_SDS_MCS_002** — Per-path RNG seeding SHALL be derived as `seed_for_path(MCConfig.seed, path_index) = SHA256(seed.to_bytes(8, "big") || path_index.to_bytes(8, "big"))[:8]` interpreted as a big-endian unsigned 64-bit integer. The runner SHALL pass this derived seed to every generator's `generate(seed) -> Iterable[Bar]` entry point — no generator SHALL read process-global RNG state. Two parallel callers with the same `(seed, path_index)` SHALL observe byte-identical bar sequences. *Derives from: REQ_F_MCS_002, REQ_NF_MCS_001, REQ_NF_DET_001.* *V: T*
- **REQ_SDS_MCS_003** — `MonteCarloResult.equity_percentiles` (and the drawdown / sharpe siblings) SHALL be a `Mapping[Decimal, Decimal]` whose keyset is the closed quintile set `{Decimal("0.05"), Decimal("0.25"), Decimal("0.50"), Decimal("0.75"), Decimal("0.95")}` — no additional keys are permitted in v1. The construction-time invariant SHALL reject results whose percentile sequence is not monotonically non-decreasing (`equity[5%] <= equity[25%] <= ... <= equity[95%]`) with a categorised `mc:percentile_invariant` panic. Additional percentiles enter through a future SRS amendment. *Derives from: REQ_F_MCS_004.* *V: T*
- **REQ_SDS_MCS_004** — The `MCGenerator` Protocol surface SHALL be exactly one method: `generate(historical_bars: tuple[Bar, ...], *, seed: int, n_steps: int) -> Result[tuple[Bar, ...], MonteCarloError]`. The historical bar tuple SHALL be the read-only context the generator estimates parameters from (mu/sigma for GBM, block draws for the bootstrap, regime labels for the stitched variant); the generator SHALL NOT mutate it. `n_steps` SHALL be the length of the path the runner expects. Adding a new generator SHALL require a new SRS amendment (REQ_F_MCS_002's closed set). *Derives from: REQ_F_MCS_002, REQ_NF_MCS_001.* *V: T, I*

### 8.20 Hedge overlay manager — `REQ_SDS_HOV`

CR-012 cascade — design-only, code Phase 6. Constrains the `institutional/hedge_overlay/` sub-package introduced in §3.33.

- **REQ_SDS_HOV_001** — `institutional/hedge_overlay/` SHALL sit at L4 alongside `wealth_ops/sector_rotator/` and `wealth_ops/fx_hedger/`. The package SHALL hold no mutable state outside the `OverlayLedger`'s single cursor. `InstrumentClass` SHALL NOT gain an `OVERLAY` value (REQ_F_HOV_005); the ledger is a parallel record-keeping surface mirroring CR-011's `FXHedgeLedger` so the existing `Portfolio` consumers stay untouched. The import-graph audit SHALL forbid reaching `risk`, `execution`, `safety`, `strategy_lab`, `accounts`, `notifications`, or `webui`. *Derives from: REQ_F_HOV_001, REQ_F_HOV_005, REQ_SDS_ARC_001.* *V: T, I*
- **REQ_SDS_HOV_002** — `HedgeOverlay.size` SHALL be a pure function: the only mutable state in the package is the `OverlayLedger`'s append cursor, which the sizer SHALL NOT touch. Phase gating SHALL be the first check in `size` — `phase < 6` returns `Ok(())` before the policy or beta inputs are read, so the rest of the sizer code remains untested below Phase 6 and the Phase-6 caller is the single entry point. Identical `(portfolio_returns, benchmark_returns, household_equity, policy, phase, current_beta)` tuples SHALL produce identical proposal tuples — verified by a determinism TC that runs the sizer twice and asserts byte-identical results. *Derives from: REQ_F_HOV_003, REQ_NF_HOV_001, REQ_NF_DET_001.* *V: T*

### 8.21 Report artifacts — `REQ_SDS_RPT`

CR-016 cascade — MVP-v1 plumbing. Constrains the `analytics/report.py` sub-package introduced in §3.34.

- **REQ_SDS_RPT_001** — `analytics/report.py` SHALL sit at L7 alongside `dashboard/`. The package SHALL import only from `models`, `backtesting.result`, `analytics`, `notifications.canonical`, `result`, plus matplotlib + stdlib. It SHALL NOT import `execution`, `safety`, `strategy_lab`, `risk`, `webui` — the report is a read-only end-of-run artefact, not a decisioning hook. Import-graph audit (TC_RPT_009) catches violations. *Derives from: REQ_F_RPT_001, REQ_SDS_ARC_001.* *V: T, I*
- **REQ_SDS_RPT_002** — `write_report(result, *, config_hash, out_dir, seed, start_at, end_at, data_provider)` SHALL be the single public entry. The function SHALL be pure modulo the filesystem write — given identical inputs it produces byte-identical `trades.csv` + `summary.json` + `manifest.json` (REQ_NF_RPT_001). The function SHALL create intermediate directories under `out_dir` automatically + SHALL NOT overwrite an existing manifest (operators get an explicit `webui:report_dir_exists` Err if the directory is already populated; protects against accidental double-writes). *Derives from: REQ_F_RPT_001, REQ_NF_RPT_001.* *V: T*

### 8.22 Operator CLI — `REQ_SDS_CLI`

CR-016 cascade — operator entry point.

- **REQ_SDS_CLI_001** — `trading_system/cli.py` SHALL be a thin argparse dispatcher. Each subcommand SHALL be implemented as a `(args: Namespace) -> int` callable that returns the process exit code. Subcommand handlers SHALL delegate to existing public entry points (`trading_system.main.run`, `tools.yfinance_recorder.record`, `trading_system.config.validate_all`) — they SHALL NOT inline decisioning code paths. *Derives from: REQ_O_004, REQ_SDS_ARC_001.* *V: T*
- **REQ_SDS_CLI_002** — The `trading-bot` console script SHALL be registered via `pyproject.toml`'s `[project.scripts]`. Bad / missing subcommand SHALL print the usage banner + exit non-zero (REQ_SDS_CFG_002 fail-fast pattern). Each subcommand's flag list SHALL match the documented Quickstart guide byte-for-byte (TC_CLI_005). *Derives from: REQ_O_004.* *V: T, I*

### 8.23 FastAPI webapp + container — `REQ_SDS_FAS`

CR-017 cascade. Constrains the `trading_system/webapp/` sub-package introduced in §3.36 and the `Dockerfile` + `compose.yaml` introduced in §3.37.

- **REQ_SDS_FAS_001** — `trading_system/webapp/` SHALL sit at L7 alongside `webui/` / `accounts/` / `main.py`. The package SHALL import only from `models`, `analytics`, `notifications.canonical`, the CR-008 repository Protocols, the CR-006 `AccountRegistry`, `accounts.token_verifier.AccountScopedTokenVerifier`, `result`, plus FastAPI + uvicorn + pydantic + jinja2 + sse-starlette + stdlib. It SHALL NOT import `execution`, `safety`, `risk`, `strategy_lab` directly — every read flows through repositories; the single mutation (registry promotion) flows through the existing CR-004 promotion entry. Import-graph audit (TC_FAS_010) catches violations. *Derives from: REQ_F_FAS_001, REQ_NF_FAS_001, REQ_F_WEB_007, REQ_SDS_ARC_001.* *V: T, I*
- **REQ_SDS_FAS_002** — Pydantic response models SHALL serialise via `model_dump_json(sort_keys=True)` with `Decimal` ⇒ string + datetime ⇒ ISO-8601 + timezone. Two responses from the same `(account_id, as_of)` SHALL be byte-identical (REQ_NF_WEB_002 / REQ_NF_FAS_001). The HTTP envelope (request id, server-timestamp header) is the only allowed difference across replays — the response body SHALL be byte-identical. *Derives from: REQ_F_FAS_001, REQ_NF_FAS_001, REQ_NF_WEB_002.* *V: T*
- **REQ_SDS_FAS_003** — The HTMX frontend SHALL be **server-rendered Jinja2 only** — no client-side JavaScript bundle beyond `htmx.min.js` shipped from `static/`. Templates SHALL be located under `trading_system/webapp/templates/`; static assets under `trading_system/webapp/static/`. No node_modules directory, no Vite / webpack / esbuild config, no `package.json` SHALL appear in the repository (audited by a structural test). The SSE channel SHALL use `text/event-stream` via `sse-starlette`; events SHALL be canonical-JSON payloads matching the equivalent REST endpoint shape. *Derives from: REQ_F_FAS_002, REQ_F_FAS_003.* *V: T, I*
- **REQ_SDS_FAS_004** — The `Dockerfile` SHALL be multi-stage with a `builder` stage producing wheels into `/wheels` and a `runtime` stage installing exclusively from `/wheels` (`pip install --no-index /wheels/*`). The runtime base SHALL be `python:3.12-slim-bookworm` pinned by digest; ubuntu-based images SHALL NOT be used. The runtime image SHALL run as a non-root user; expose port 8000 only; include a `HEALTHCHECK` hitting `GET /health`; target ≤ 200 MB compressed. `requirements.lock` SHALL be the single source of pinned versions + SHA-256 hashes — `pip install` at build time SHALL use `--require-hashes`. *Derives from: REQ_F_FAS_007, REQ_NF_FAS_002.* *V: T, A*

### 8.24 Operator-grade webapp + paper-trading runtime — `REQ_SDS_WEB2` (CR-019)

CR-019 cascade. Constrains the `trading_system/webapp/` expansion introduced in §3.38 and the new `webapp/runtimes/paper_trading.py` introduced in §3.39.

- **REQ_SDS_WEB2_001** — The CR-019 view-router expansion SHALL sit under `trading_system/webapp/routers/views/` alongside the CR-017 routers. New files: `onboarding.py`, `paper_trading.py`, `backtests_workflow.py`, `reports.py`, `strategies.py`, `operator.py`, `accounts.py`, `notifications.py`, plus an expanded `dashboard.py`. Each router SHALL be a thin Jinja2-template-rendering wrapper over the existing repository Protocols; no router SHALL import `execution`, `safety.state_manager` (write surface), `risk`, `strategy_lab` outside `strategy_lab.registry`. Import-graph audit (TC_WEB2_011) catches violations. *Derives from: REQ_F_WEB2_001..010, REQ_SDS_FAS_001, REQ_NF_FAS_001.* *V: T, I*
- **REQ_SDS_WEB2_002** — Every view route SHALL accept a `fragment: bool = False` query parameter. `fragment=True` returns the partial template without the surrounding `base.html` chrome; default returns the full page. The dashboard's mode-switch + tab navigation SHALL use `hx-get` + `?fragment=1` for in-page swaps; every `<a href>` SHALL be a real navigation target so the dashboard works without HTMX (graceful degradation). *Derives from: REQ_F_WEB2_002, REQ_NF_WEB2_001, REQ_SDS_FAS_003.* *V: T*
- **REQ_SDS_WEB2_003** — The CR-019 accessibility surface SHALL be auditable from the test suite: (a) color tokens in `static/app.css` SHALL clear WCAG 2.1 AA contrast ratios (4.5:1 body, 3:1 large + non-text + status badges) via a closed-dict luminance audit (`AUDITED_PAIRS`); (b) every interactive element SHALL be Tab-reachable; modal dialogs SHALL trap focus and release it to the trigger on close; (c) `prefers-reduced-motion` SHALL fall back to event-driven SSE updates (no spinner animations); (d) every status badge SHALL carry an `aria-label`. *Derives from: REQ_NF_WEB2_002..005.* *V: T*
- **REQ_SDS_WEB2_004** — The paper-trading runtime SHALL ship three top-level types under `trading_system/webapp/runtimes/paper_trading.py`: `PaperTradingSession` (frozen dataclass: `account_id` / `universe` / `strategy_id` / `started_at` / `mode_tag="paper"`); `PaperTradingRuntime` (composes `LocalBrokerAdapter` + `MarketDataProvider` + `Backtest` engine + `PortfolioRepository`; surface `tick_once()` / `stop()` / `is_alive()`); `RuntimeRegistry` (keyed on `account_id`; rejects duplicate live ticks via `paper:already_live:<id>` Err per REQ_F_PAP_005; `start` / `stop` / `status` / `resume_from_persistence`). The package SHALL NOT introduce a new `BrokerAdapter` concrete class — paper mode is a runtime wrapper, preserving REQ_F_BRK_003. *Derives from: REQ_F_PAP_001, REQ_F_PAP_003, REQ_F_PAP_005, REQ_F_BRK_003.* *V: T, I*
- **REQ_SDS_WEB2_005** — The live-trading runtime SHALL ship three top-level types under `trading_system/webapp/runtimes/live_trading.py`: `LiveTradingSession` (frozen dataclass: `account_id` / `universe` / `strategy_id` / `broker_selector` (pinned at construction) / `started_at` / `mode_tag="live"`); `LiveTradingRuntime` (composes the operator-configured concrete `BrokerAdapter` + `MarketDataProvider` + the per-account decisioning pipeline + `LiveOrderRepository`; surface `tick_once()` / `stop()` / `is_alive()` — identical to `PaperTradingRuntime`'s Protocol so the dashboard panel swaps runtimes without re-rendering); `LiveRuntimeRegistry` (keyed on `account_id`; rejects duplicate live ticks via `live:already_live:<id>` Err per REQ_F_PAP_005 extended to live; partitions by `live-*` id prefix so paper + live sessions don't collide per REQ_F_LIV_004). The package SHALL NOT branch on concrete-adapter identity — broker semantics live entirely behind the `BrokerAdapter` Protocol. *Derives from: REQ_F_LIV_001, REQ_F_LIV_004, REQ_F_PAP_005, REQ_F_BRK_003.* *V: T, I*

---

## 9. SRS Coverage Summary

| SRS group | # reqs | Covered by SDS sections |
|---|---:|---|
| `REQ_F_CAP` | 14 | §3.1, §3.6, §6 |
| `REQ_F_CFL` | 4 | §3.7, §3.16, §6 |
| `REQ_F_TAX` | 6 | §3.5, §3.16, §6 |
| `REQ_F_BRK` | 5 | §3.4, §4.1, §6 |
| `REQ_F_SCR` | 2 | §3.8 |
| `REQ_F_STR` | 4 | §3.9 |
| `REQ_F_TRB` | 6 | §3.10 |
| `REQ_F_STP` | 7 | §3.11, §6 |
| `REQ_F_RSK` | 5 | §3.12, §6 |
| `REQ_F_BCT` | 9 | §3.16, §6 |
| `REQ_F_PRT` | 3 | §3.14 |
| `REQ_F_DSH` | 1 | §3.19 |
| `REQ_F_MIL` | 4 | §3.15 |
| `REQ_F_MTO` | 8 | §3.17, §5.4, §6 |
| `REQ_S_KS`  | 12 | §3.13, §5.5, §6 |
| `REQ_NF_*`  | 7 | §1.2, §3.13, §3.16, §7 |
| `REQ_C_*`   | 8 | §3.5, §3.17, §7.4 |
| `REQ_O_*`   | 3 | §3.20, §6 |

Verification: run `python tools/traceability-report.py --report` after
approval — every SRS requirement (108) SHALL be referenced from `docs/sds.md`,
and the SDS itself contributes 37 design-level requirements (`REQ_SDS_*`
defined in §8) for a total of 145 tracked items. Coverage summary at this
gate: `reached SDS: 100%` (every requirement has at least an SDS landing
zone). The auto-generated [`Traceability`](Traceability) wiki page is the
human-readable view of the same data.

---

## 10. Approval

This document is **APPROVED**. The Phase 2 → Phase 3 (SDD) gate is open. Per
REQ_NF_LIF_002, any change to a design decision after this point restarts the
lifecycle from this phase; new SDS-level requirements are appended (never
renumbered) and re-approved.

| Date       | Reviewer       | Revision (git SHA)         | Outcome  |
|------------|----------------|----------------------------|----------|
| 2026-04-29 | Laurent Fazio  | 26ce913 (main repo)        | Approved |
| 2026-04-30 | Laurent Fazio  | wiki against `72e38c0`     | Re-approved (XTB removed; reference adapter is `LocalBrokerAdapter`) |
| 2026-05-08 | Laurent Fazio  | wiki against `9f10915`     | Re-approved (CR-009 cascade Phase 2: §3.3 expanded with the `data/yfinance/` sub-package — provider, cache, mappers, symbols; new flow §5.6 documents the cache-first fetch path; new `REQ_SDS_DAT_001..004` in §8.7 pin the design constraints — Protocol-only dependency, cache as system of record, Decimal-only mapper layer, panic-on-live-mode. SRS REQs covered: REQ_F_DAT_001..010, REQ_NF_DAT_001. SDS gate to SDD reopens for the data-layer cascade only.) |
| 2026-05-08 | Laurent Fazio  | wiki against `190d040`     | Re-approved (CR-010 cascade Phase 2: §3.21 added — `wealth_ops/sector_rotator/` as L4, off below phase 5; sub-components `regime_sector_bias`, `policy`, `rotator`, `taxonomy`. New `REQ_SDS_SCT_001..003` in §8.8: rotator emits `RotationProposal` rows consumed by the strategy layer (no internals imported by runtime); phase engine is the single authority that activates the rotator (no rotator-side `enabled` knob); holding / rotation-cap state on a single mutable cursor, persistable to bridge restarts. SRS REQs covered: REQ_F_SCT_001..007, REQ_NF_SCT_001. SDS gate to SDD reopens for the sector-rotation cascade only. |
| 2026-05-14 | Laurent Fazio  | wiki against `fcbaf9d`     | Re-approved (CR-008 cascade Phase 2: §3.22 added — `persistence/` as L2 sub-package; sub-components `schema`, `mappers`, `repositories`, `migrations/`, `connection`. New `REQ_SDS_PER_001..004` in §8.9: import-graph boundary (engine SHALL NOT import sqlite3); per-aggregate repository surface returning `Result[T, str]` with categorised `Err`; migration runner is idempotent + SHA-locked + supports `--dry-run`; connection opened with WAL + foreign_keys=ON + busy_timeout. SRS REQs covered: REQ_F_PER_001..010, REQ_NF_PER_001. SDS gate to SDD reopens for the persistence cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `fc4df1c`     | Re-approved (CR-006 cascade Phase 2 — design-only, code Phase 6: §3.23 added — `accounts/` as L7 multi-account orchestration; sub-components `account`, `registry`, `tax_model` (TaxModel Protocol + FranceCTOTaxModel default), `group` (PortfolioGroup read-only aggregator), `cross_account_risk` (single-asset concentration gate), `household_drawdown_trigger`. Backwards compatibility pinned: no `accounts.yaml` ⇒ single `Account("default")` from existing `system.yaml`/`phases.yaml`/`risk.yaml`; dashboard view unchanged. New `REQ_SDS_ACC_001..004` in §8.10: L7-only placement so lower modules stay account-unaware (REQ_SDS_ACC_001); deterministic lex-by-id tick fan-out with household aggregation computed once per tick boundary (REQ_SDS_ACC_002); `TaxModel` Protocol with France CTO as default and per-account binding loaded at startup (REQ_SDS_ACC_003); cross-account concentration gate runs after per-account risk gates and is a no-op in single-account deployments (REQ_SDS_ACC_004). SRS REQs covered: REQ_F_ACC_001..010, REQ_NF_ACC_001. SDS gate to SDD reopens for the multi-account cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `a243820`     | Re-approved (CR-001 cascade Phase 2 — design-only, code Phase 6: §3.24 added — `notifications/` at L3. Sub-components: `channel` (NotificationChannel Protocol + narrowed AlertChannel sub-Protocol for KS), `payloads` (closed `{KillSwitchEvent, TradeApprovalRequest, Summary, AnomalyAlert, Error}` union), `approval` (ApprovalGate interposed between per-account risk and cross-account risk; default-deny on timeout), `digest` (SummaryPublisher with deterministic canonical body), `fanout` (parallel multi-channel dispatch with per-channel retry mirroring REQ_SDD_ERR_005), `channels/{local_log, email, whatsapp}` adapters. Wiring: `safety/alert_system.py` consumes `NotificationFanOut` so existing KS-only configs keep working (REQ_F_NOT_003). Config: 9th YAML `config/notifications.yaml` (REQ_SDS_CFG_001 amended). Persistence: approval-flow audit slot reserved under `persistence.repositories.approvals` for CR-001 Phase-6. New `REQ_SDS_NOT_001..004` in §8.11: L3 placement with AlertChannel as a narrowed sub-Protocol (REQ_SDS_NOT_001); evaluation order per-account risk → approval → cross-account risk → submit; approval is the only synchronous notification path (REQ_SDS_NOT_002); approval verifier reuses HmacOperatorTokenVerifier with CR-006's account-id claim (REQ_SDS_NOT_003); fan-out parallel + ordered observation + categorised log on failure (REQ_SDS_NOT_004). SRS REQs covered: REQ_F_NOT_001..008, REQ_NF_NOT_001..003. SDS gate to SDD reopens for the notifications cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `dd82381`     | Re-approved (CR-004 cascade Phase 2 — design-only, code Phase 6: §3.25 added — `webui/` at L7 alongside `main.py` / `accounts/`. Sub-components: `api` (stdlib HTTP server — wsgiref or http.server; FastAPI / Flask deferred to a separate CR), `auth` (HmacOperatorTokenVerifier wrapper extended with CR-006 account-id claim), `schemas` (frozen-dataclass request/response shapes; canonical JSON serialisation), `routes/{live, summary, registry, backtests, improvements, accounts}` (one read endpoint per concern; one mutating endpoint — registry promotion), `job_queue` (in-process v1; jobs persisted through CR-008 so restart-safe), `idempotency` (CR-008-backed store keyed on (account_id, idempotency_key)), `spa/` (small HTMX bundle by default). Wiring: import-graph audit forbids reaching `execution/` / `BrokerAdapter` (REQ_F_WEB_007 mirror of REQ_F_PER_010); mutations emit CR-001 AnomalyAlerts. Config: 10th YAML `config/webui.yaml` (REQ_SDS_CFG_001 amended). Persistence: reuses CR-008 repositories; new `IdempotencyRepository` slot reserved for Phase-6. New `REQ_SDS_WEB_001..004` in §8.12: L7 placement + no-`execution/` import + stdlib HTTP only (REQ_SDS_WEB_001); promotion delegates to RegistryRepository — no inlined semantics (REQ_SDS_WEB_002); backtest jobs persist through CR-008 + run outside HTTP thread (REQ_SDS_WEB_003); idempotency persisted; canonical bodies for byte-identical replays (REQ_SDS_WEB_004). SRS REQs covered: REQ_F_WEB_001..010, REQ_NF_WEB_001..002. SDS gate to SDD reopens for the web-UI cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `88f9569`     | Re-approved (CR-002 cascade Phase 2 — design-only, code Phase 6: §3.26 added — `strategy_lab/quant/` at L6 inside `strategy_lab/` so it inherits the existing offline-only boundary (REQ_NF_QNT_001 — no runtime import). Sub-components: `hypothesis` (Hypothesis dataclass + state enum + HypothesisResult), `library` (HypothesisLibrary over CR-008 HypothesisRepository; append-only; deterministic iteration), `validator` (five-gate ordering: structural / bounds / falsifiable / metric-alignment / dataset-sanity; first-fail short-circuit), `runner` (HypothesisRunner orchestrates validator → backtester → evaluator → library state transition), `generator_v2` (extends REQ_F_MTO_002 step 1 to consume VALIDATED hypotheses; legacy generator behind a config flag during Phase 6 migration), `overfitting` (pure functions: n_params_count, parameter_to_data_ratio, adjusted_sharpe, information_coefficient). Wiring: `strategy_lab/loop_controller.py` gains a step-zero hook; `ImprovementReport` carries hypothesis_ids per REQ_F_QNT_005; rejected hypotheses surface via existing ImprovementReport.rejection_reasons + CR-001 AnomalyAlert. Config: 11th YAML `config/quant.yaml` (REQ_SDS_CFG_001 amended) — bounds_table, parameter_to_data_max (default 0.10), ic_floor (default 0.30). Persistence: CR-008 HypothesisRepository slot reserved; Phase-6 migration 0004_quant.sql. New `REQ_SDS_QNT_001..004` in §8.13: L6 placement + import-graph audit (REQ_SDS_QNT_001); strict five-gate ordering + short-circuit on first fail; state transitions only via the validator path (REQ_SDS_QNT_002); HypothesisLibrary surface — store / transition / list_by_state / list_for_strategy with deterministic ordering (REQ_SDS_QNT_003); overfitting gates as pure functions consumed by the existing optimizer with config-driven thresholds (REQ_SDS_QNT_004). SRS REQs covered: REQ_F_QNT_001..006, REQ_NF_QNT_001..002. SDS gate to SDD reopens for the quant-hypothesis cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `3fa884b`     | Re-approved (CR-005 cascade Phase 2 — full Phase-5 cascade, algorithmic core: §3.31 added — `portfolio_manager/` at L4 between strategies and risk. Sub-components: `rebalancer` (drift-from-target proposals when strictly above band — default 5pp), `sector_rotator_facade` (wraps CR-010 RotationProposal rows into TradeProposal rows; no-op when empty for phase-1..4), `tax_harvester_facade` (wraps tax/harvest HarvestSuggestion rows into SELL TradeProposals; silently drops stale non-held suggestions), `attribution` (multi-scope decomposition by strategy / sector / class / region — sums to NAV ± 1e-9), `proposal` (RebalanceProposal frozen row + Cadence Literal). Read-only with respect to Portfolio — generators consume immutable views. Config: 15th YAML `config/portfolio_manager.yaml` (REQ_SDS_CFG_001 amended). Persistence: in-memory v1; Phase-6 runtime wiring is the proper integration moment (alongside CR-006). New `REQ_SDS_PMG_001..002` in §8.18: L4 placement + no mutable state + Phase-6 deferred wiring (REQ_SDS_PMG_001); attribution_decomposition is the canonical multi-scope surface — sums to NAV ± 1e-9 (REQ_SDS_PMG_002). SRS REQs covered: REQ_F_PMG_001..008. SDS gate to SDD reopens for the portfolio-management cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `9ea3637`     | Re-approved (CR-011 cascade Phase 2 — full Phase-5 cascade: §3.30 added — `wealth_ops/fx_hedger/` at L3 alongside `sector_rotator/`. Sub-components: `exposure` (pure compute_fx_exposure), `policy` (HedgePolicy frozen dataclass via load_or_exit), `hedger` (pure propose_hedges; strict-above-threshold; notional = exposure × target_hedge_ratio), `ledger` (FXHedgeLedger — single mutable element; open() / close() / mark() with deterministic formula `notional × (current / entry - 1)`; realized_pnl_gross() / _after_tax() accessors), `forward` (FXForward + HedgeProposal frozen rows + FXForwardState StrEnum). Config: 14th YAML `config/fx_hedger.yaml` (REQ_SDS_CFG_001 amended). Persistence: CR-008's `FXHedgeLedgerRepository` slot in a Phase-6 follow-up; v1 in-memory. Tax: realised gains 30% France CTO via the existing tax engine; losses pass through; ledger exposes gross + after-tax accessors. New `REQ_SDS_FXH_001..002` in §8.17: separate ledger — no InstrumentClass.FX extension (REQ_SDS_FXH_001); pure-function exposure + proposals + mark; ledger mutation cursor + Phase-6 persistence join (REQ_SDS_FXH_002). SRS REQs covered: REQ_F_FXH_001..006, REQ_NF_FXH_001. SDS gate to SDD reopens for the FX-hedger cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `0575943`     | Re-approved (CR-015 cascade Phase 2 — full Phase-5 cascade: §3.29 added — Trade Rationale Audit Trail. Not a new module; cross-layer concern touching `models/rationale.py` (TradeRationale frozen dataclass), `backtesting/result.py` (new `rationales: tuple[TradeRationale, ...]` field, default empty for backwards compat; when non-empty, len(rationales)==len(trades)), `analytics/` (rationale_for(trade_id) -> Option[TradeRationale] lookup). Strategies opt in to signal text via an optional helper; the pipeline still emits a TradeRationale with an empty signal_reason until they do. Risk engine writes structured `gates: Mapping[str, str]` into `risk_approval`; tax engine writes a one-line decision string. CR-008's `TradeRationaleRepository` slot is the live-mode persistence target (in-memory v1 → SQLite live). Determinism: identical inputs ⇒ identical rationale rows; decided_at uses the deterministic backtest clock. New `REQ_SDS_RAT_001` in §8.16: rationale flows through the trade-decision pipeline — no layer owns the full row; analytics is the public read surface so consumers stay stable across persistence transitions. SRS REQs covered: REQ_F_RAT_001..005. SDS gate to SDD reopens for the rationale cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `6cd233b`     | Re-approved (CR-014 cascade Phase 2 — full Phase-5 cascade: §3.28 added — `data/fundamentals/` at L2 alongside `data/yfinance/`. Sub-components: `csv_provider` (CSVFundamentalsProvider: loads + validates + freezes a snapshot on construction; only `fundamentals()` is supported — every other MarketDataProvider method returns `Err("data:not_supported:csv_only")`; `refresh()` is the only mutation hook), `composite` (CompositeFundamentalsProvider: tries delegates in registration order, returns first Ok or LAST Err so the operator sees the most-specific reason), `config` (FundamentalsConfig frozen via `load_or_exit`; defaults when absent). Config: 13th YAML `config/fundamentals.yaml` (REQ_SDS_CFG_001 amended) — csv_path + max_age_days (default 547). Seed: `data/seed_fundamentals.csv` ships ~50 EU dividend stocks; `tools/fundamentals_csv_template.py` emits a stub. Persistence: CR-008's `FundamentalsRepository` slot is the long-term home; v1 CSV path stays canonical for replay. New `REQ_SDS_FND_001` in §8.15: L2 placement + Protocol satisfaction + no-direct-CSV-import rule + frozen deterministic-iteration mapping. SRS REQs covered: REQ_F_FND_001..005, REQ_NF_FND_001. SDS gate to SDD reopens for the fundamentals cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `92f909f`     | Re-approved (CR-013 cascade Phase 2 — full Phase-5 cascade: §3.27 added — `regime/` at L3 alongside `phase_engine/` / `capital_flow/`. Sub-components: `detector` (pure function over bars + RegimeConfig; public RULE_ORDER constant for tie-break observability), `transition` (single mutable cursor; persistable via CR-008), `config` (frozen RegimeConfig with documented defaults), `bar_source` (Protocol with SyntheticEUComposite default — no extra data dep). Wiring: main loop calls detector.evaluate after market-data ingestion; sector rotator + structured-products + risk-engine regime gate consume the result; TransitionTracker.observe emits TransitionEvent into `safety.SafetyLayer.raise_trigger` with no Protocol changes. Config: 12th YAML `config/regime.yaml` (REQ_SDS_CFG_001 amended). Persistence: CR-008 `TransitionRepository` slot reserved; migration 0002_regime.sql lands in the implementation slice. New `REQ_SDS_RGM_001..002` in §8.14: sole runtime regime source — consumers receive `MarketRegime` as input not computed (REQ_SDS_RGM_001); pure-function detector + persistable transition cursor (REQ_SDS_RGM_002). SRS REQs covered: REQ_F_RGM_001..006, REQ_NF_RGM_001. SDS gate to SDD reopens for the regime cascade only. |
| 2026-05-17 | Laurent Fazio  | wiki against `8c1f96f`     | Re-approved (CR-016 cascade Phase 2 — MVP Hardening: §3.34 added — `analytics/report.py` at L7 alongside `dashboard/`. Sub-components: `report` (the `write_report` entry), `trades_csv` (pure CSV renderer with `(at, instrument_id)` sort key), `equity_chart` (matplotlib PNG + base64-embedded HTML wrapper), `summary_json` + `manifest_json` (canonical-JSON writers via `notifications.canonical.canonical_json_line`). Import-graph: `models` / `backtesting.result` / `analytics` / `notifications.canonical` / `result` + matplotlib + stdlib only — no `execution` / `safety` / `strategy_lab` / `risk` / `webui` reach. §3.35 added — `trading_system/cli.py` at L7. Subcommands (`backtest` / `record-data` / `validate-config`) delegate to existing public entry points (`main.run` / `tools.yfinance_recorder.record` / `config.validate_all`). Plumbing only — no new decisioning code path (REQ_O_004 invariant). New `REQ_SDS_RPT_001..002` in §8.21: L7 placement + closed import-graph; pure `write_report` with byte-identical replay + protective `webui:report_dir_exists` Err. New `REQ_SDS_CLI_001..002` in §8.22: thin argparse dispatcher delegating to existing entry points; console script registered via `[project.scripts]`. SRS REQs covered: REQ_F_RPT_001..003, REQ_NF_RPT_001, REQ_O_004. SDS gate to SDD reopens for the MVP-Hardening cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-17 | Laurent Fazio  | wiki against `d5d8537`     | Re-approved (CR-017 cascade Phase 2 — FastAPI webapp + container: §3.36 added — `trading_system/webapp/` at L7 alongside `webui/` / `accounts/` / `main.py`. Sub-components: `app` (FastAPI app factory + lifespan), `routers/api/` (one router per CR-004 concern; Pydantic responses serialise via `model_dump_json(sort_keys=True)` with Decimal-as-string for REQ_NF_FAS_001 byte-identical replay), `routers/views/` (HTMX page handlers returning `HTMLResponse` from Jinja2 templates — dashboard / equity-curve / registry / backtests), `templates/` (Jinja2 base + per-page partials; **no node_modules**), `static/` (bundled `htmx.min.js` + optional Tailwind CDN CSS; offline-self-contained), `sse` (Server-Sent Events for the dashboard live-state push via `sse-starlette`; event id = monotonic `as_of` so HTMX `hx-sse` resumes after disconnect), `auth_deps` (FastAPI DI wrappers around `AccountScopedTokenVerifier`; Bearer + HTTP-only Secure SameSite=Strict cookie sessions), `job_queue` (Protocol-shaped queue + `InProcessJobQueue` v1 running jobs in a ProcessPoolExecutor so REQ_NF_WEB_001 child-process isolation holds under FastAPI), `lifespan` (async context manager for startup/shutdown), `schemas` (Pydantic v2 request/response models), `health` (`/health` for the container HEALTHCHECK). §3.37 added — `Dockerfile` + `compose.yaml` at repo root. Multi-stage Dockerfile (builder ⇒ runtime) on `python:3.12-slim-bookworm` digest-pinned base; non-root `trading` user; port 8000 only; HEALTHCHECK on `/health`; ≤ 200 MB compressed; `requirements.lock` is the single source of pinned versions + SHA-256 hashes — `pip install --require-hashes`. `compose.yaml` defines the `webapp + persistence-volume` topology. **Ubuntu-based images SHALL NOT be used** (deliberately tighter footprint). Config: new 18th YAML `config/webapp.yaml` (REQ_SDS_CFG_001 amended) with `enabled: false` default. Wiring: import-graph audit (TC_FAS_010) forbids `trading_system.webapp.*` from importing `execution` / `safety` / `risk` / `strategy_lab` — every read flows through CR-008 repositories; the single mutation (registry promotion) flows through the existing CR-004 entry. New `REQ_SDS_FAS_001..004` in §8.23: L7 placement + closed import-graph (REQ_SDS_FAS_001); Pydantic canonical-JSON serialisation for byte-identical replays (REQ_SDS_FAS_002); HTMX server-rendered Jinja2 only — no node_modules / Vite / package.json (REQ_SDS_FAS_003); multi-stage Dockerfile on `python:3.12-slim-bookworm` digest-pinned + non-root + HEALTHCHECK + `--require-hashes` (REQ_SDS_FAS_004). SRS REQs covered: REQ_F_FAS_001..007, REQ_NF_FAS_001..002. SDS gate to SDD reopens for the FastAPI + container cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-16 | Laurent Fazio  | wiki against `7b4f2d9`     | Re-approved (CR-012 cascade Phase 2 — design-only, code Phase 6: §3.33 added — `institutional/hedge_overlay/` at L4 alongside `wealth_ops/sector_rotator/` / `wealth_ops/fx_hedger/`. Sub-components: `exposure` (pure `compute_portfolio_beta`; categorised `hov:insufficient_history:<observed>/<required>` / `hov:degenerate_benchmark` Errs), `overlay` (pure `HedgeOverlay.size`; phase gate first; at most one OverlayProposal per call; in-band beta returns `Ok(())`), `policy` (frozen OverlayPolicy with hard ≤ 10% max_overlay_pct ceiling per REQ_F_CAP_011), `instruments` (frozen `IndexFuturePosition` + `OverlayPositionState` StrEnum + frozen `OverlayProposal`), `ledger` (append-only OPEN→CLOSED cursor + deterministic mark formula + tax accessors), `errors` (closed `OverlayError` set). v1: index futures only (linear delta); EUR-denominated overlays only (CR-011 coordination deferred); EuroSTOXX 50 benchmark; 60-day rolling beta matching REQ_F_RSK_003's correlation-guard window. Config: 17th YAML `config/hedge_overlay.yaml` (REQ_SDS_CFG_001 amended). Persistence: CR-008 `OverlayLedgerRepository` slot via migration `0006_overlay.sql` (mirrors CR-011's `FXHedgeLedgerRepository`); `institutional.overlay_archive: memory | persistence` toggle. New `REQ_SDS_HOV_001..002` in §8.20: L4 placement + no `InstrumentClass.OVERLAY` extension + import-graph audit (REQ_SDS_HOV_001); pure `HedgeOverlay.size` with phase-gating-first + determinism (REQ_SDS_HOV_002). SRS REQs covered: REQ_F_HOV_001..005, REQ_NF_HOV_001. SDS gate to SDD reopens for the hedge-overlay cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-16 | Laurent Fazio  | wiki against `2b84446`     | Re-approved (CR-007 cascade Phase 2 — design-only, code Phase 6/7: §3.32 added — `backtesting/monte_carlo/` at L5 alongside `backtesting/engine.py` / `backtesting/walk_forward.py`. Sub-components: `runner` (MonteCarloRunner; owns per-path RNG seeding via SHA-256-derived seeds; composes the existing deterministic engine — never modifies it), `generator` (MCGenerator Protocol + BlockBootstrapGenerator + GBMGenerator + RegimeStitchedGenerator closed set), `config` (frozen MCConfig with `n_paths ∈ [100, 100_000]` + RNGSeed NewType + categorised `mc:config_mismatch:<field>` validator), `result` (frozen MonteCarloResult — percentile maps with closed quintile keyset + monotonicity invariant + KS trip rate + config_hash for CR-008 join), `errors` (MonteCarloError category set). Wiring: import-graph audit forbids reaching `risk/` / `execution/` / `safety/`; only the public `Backtest` surface + CR-013 RegimeDetector + `MarketDataProvider` Protocol are dependencies. Meta-loop hook: `strategy_lab/loop_controller.py` consumes the runner as an optional post-walk-forward step rejecting candidates whose 5th-percentile drawdown exceeds the phase-floor cap (REQ_F_MCS_005 strict-improvement extension). Config: 16th YAML `config/monte_carlo.yaml` (REQ_SDS_CFG_001 amended). Persistence: CR-008 `MonteCarloResultRepository` slot keyed on `(strategy_sha, config_hash, seed, n_paths)`; `backtesting.mc_archive: memory | persistence` toggle. New `REQ_SDS_MCS_001..004` in §8.19: L5 placement + no `engine.py` modification (REQ_SDS_MCS_001); per-path RNG seeding via documented SHA-256 derivation (REQ_SDS_MCS_002); MonteCarloResult percentile maps with closed quintile keyset + monotonicity invariant (REQ_SDS_MCS_003); MCGenerator Protocol single-method surface — `generate(historical_bars, *, seed, n_steps) -> Result` (REQ_SDS_MCS_004). SRS REQs covered: REQ_F_MCS_001..006, REQ_NF_MCS_001. SDS gate to SDD reopens for the Monte-Carlo cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-18 | Laurent Fazio  | wiki against `b6ab608`     | Re-approved (CR-018 amendment Phase 2 — WhatsApp → Slack: §3.24 module-list swap. `channels/whatsapp.py` becomes `channels/slack.py`; the `channels/local_log.py` + `channels/email.py` companions stay. REQ_SDS_NOT_001..004 unchanged — Protocol placement at L3, evaluation-order semantics, approval-gate determinism, fan-out parallel/ordered observation all preserved. The narrowed `AlertChannel` sub-Protocol still admits any `NotificationChannel` that accepts `KillSwitchEvent`; `safety/alert_system.py` keeps consuming `NotificationFanOut` (REQ_F_NOT_003 backwards compat). Config: the 9th YAML `config/notifications.yaml` schema gains a `slack` channel block in the bundled sample; the previously-reserved `whatsapp` selector is dropped from the closed `_CHANNEL_SELECTORS` set. SDS gate to SDD reopens for the CR-018 amendment only — all prior groups remain at their previously-approved revisions. |
| 2026-05-22 | Laurent Fazio  | wiki against the CR-019 SRS commit | Re-approved (CR-019 cascade Phase 2 — operator-grade webapp design): §3.38 added — `trading_system/webapp/` expansion. New view-routers under `webapp/routers/views/` (onboarding.py, paper_trading.py, backtests_workflow.py, reports.py, strategies.py, operator.py, accounts.py, notifications.py + expanded dashboard.py) implement REQ_F_WEB2_001..010. Every panel SHALL expose the HTMX-fragment Protocol (REQ_SDS_WEB2_002: `?fragment=1` returns the partial without chrome; default returns the full page) so the dashboard's mode-switch + tab navigation works as in-page swaps without full reloads. No new YAML; reads through existing `config/system.yaml` + `config/webapp.yaml`. No new persistence schema; reuses CR-008 repositories. No live-broker reach. Accessibility surface (REQ_SDS_WEB2_003): WCAG 2.1 AA contrast verified via a test-suite computation against the design-system palette, keyboard-Tab reachability on every interactive control, focus-trapped modals on the onboarding + recovery wizards, `prefers-reduced-motion` gates SSE auto-refresh + spinner animations. §3.39 added — `trading_system/webapp/runtimes/paper_trading.py` at L7. New `PaperTradingSession` + `PaperTradingRuntime` + `RuntimeRegistry`. The runtime composes the existing `LocalBrokerAdapter` (fills + fees + slippage) with the CR-009 `YFinanceMarketDataProvider` and the existing `Backtest` engine's tick loop, driven by polled live bars instead of a pre-recorded window. Tick cadence default 60 s (matches CR-009's documented rate-limit discipline). Graceful degradation (REQ_F_PAP_002): yfinance `data:upstream_blocked` / `network:timeout` surfaces an operator-visible banner and falls back to cached-only mode against the most recent CR-009 cache rows. Persistence (REQ_F_PAP_003): sessions persist on creation with `account_id="paper-<utc-iso-timestamp>"`; portfolio + equity curve + audit-snapshot rows live in the existing CR-008 tables with the documented `account_id` column; webapp restart re-reads the most recent session per `account_id` and resumes transparently. Boundaries: one live-ticking session per `account_id` (REQ_F_PAP_005); paper id prefix partitions paper vs (future) live data via the persistence schema's `account_id` column (REQ_F_PAP_004); NO new `BrokerAdapter` concrete class — paper mode is a runtime wrapper, preserving the REQ_F_BRK_003 "live adapters deferred" discipline. Determinism: paper sessions are NOT byte-identical across runs (upstream yfinance bars change) but REPLAY against the cached bar series is byte-identical given the same starting capital + strategy + slippage seed (REQ_NF_REP_001 / REQ_TP_GAT_003 family). Test surface: unit tests against the bundled CR-009 fixture (no live yfinance dep at test time); integration drill exercising boot → 10 bars → stop → resume after webapp restart. SDS gate to SDD reopens for the CR-019 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-23 | Laurent Fazio  | wiki against the CR-021/CR-022 SDS commit | Re-approved (CR-021 + CR-022 cascade Phase 2): §3.3 (`data/yfinance/` description) amended in-place. `cache.YFinanceCache` documents the CR-021 two-pass lookup (exact-key first; envelope scan on miss with sliced read byte-identical to an exact-key recorder run; widest envelope wins; corrupted files skipped). `YFinanceMarketDataProvider` documents the CR-022 `fetch_live_bars(...)` surface — bypass-cache fetch consumed by the paper-trading bar source's post-backfill poll path; falls back to the CR-021 envelope cache on network failure or `allow_network=False` so the REQ_F_PAP_002 graceful-degradation contract holds. No new sub-component, no new YAML, no persistence-schema change. The backtest path keeps using `bars(...)` (cache-first) so REQ_NF_DAT_001 replay determinism is unaffected. SDS gate to SDD reopens for the CR-021/CR-022 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-22 | Laurent Fazio  | wiki against the CR-020 SRS commit | Re-approved (CR-020 amendment — matplotlib → Plotly + Kaleido): §3.34 (`analytics/report.py` description) amended in-place. The `equity_chart.py` sub-component now ships a Plotly + Kaleido renderer instead of matplotlib. `render_equity_html(curve)` returns a self-contained interactive Plotly page with the Plotly JS bundle INLINED via `include_plotlyjs="inline"` (no CDN reference; preserves REQ_SDS_FAS_003 / REQ_NF_WEB2_001 no-Node invariant; opens in any browser without network access). The interactive surface includes zoom, hover tooltips, range slider, download-PNG/SVG from Plotly's default toolbar — meaningful UX uplift over the static base64-PNG image. `render_equity_png(curve)` uses Kaleido's static-export backend (~15 MB self-contained binary; canonical headless-chromium-free option) at the same documented 1000 × 400 px @ 100 DPI dims so dashboards embedding the PNG don't shift layout. New `render_equity_comparison_html(curves)` helper overlays two equity curves on a single Plotly figure with the legend toggle — consumed by the CR-019 backtest "compare two runs" panel. Boundaries amended: `analytics/report.py` now imports from `models / backtesting.result / analytics / notifications.canonical / result / plotly / kaleido / stdlib` (was matplotlib pre-CR-020). Determinism clarified: PNG pixel determinism is now Plotly + Kaleido version-deterministic (was matplotlib version-deterministic); HTML inlined Plotly JS is bundled with a pinned version stamp, so the HTML content-hash is NOT pinned (only the rendered figure-JSON is canonicalised — the surrounding HTML chrome's version stamp shifts with each Plotly upgrade). The 5-file bundle shape stays unchanged. SDS gate to SDD reopens for the CR-020 amendment only — all prior groups remain at their previously-approved revisions. |
| 2026-05-26 | Laurent Fazio  | wiki against the CR-024 SDS commit | Re-approved (CR-024 Phase 2 — operator-token rotation + lifecycle): §3.23 `accounts/` expansion. New sub-components documented under "Operator-token lifecycle (CR-024 amendment)" — `token_revocation_list.py` (in-memory denylist over the new `OperatorTokenRevocationRepository`; O(1) lookup; precedes TTL check inside `verify()`); the four-segment token format `<iso_timestamp>:<account_id>:<jti>:<hex_signature>` (legacy three-segment tokens continue to verify, grandfathered); `previous_secret` slot + `rotate_secret(new_secret)` atomic flip; `seconds_until_expiry` accessor + dashboard banner; new migration `0007_token_revocations.sql` + `OperatorTokenRevocationRepository`; structured-audit lifecycle entries under `LogCategory.SECURITY`; operator CLI `trading-bot issue-token`. SRS REQs covered: REQ_F_TOK_001..005 + REQ_NF_TOK_001. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-024 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-26 | Laurent Fazio  | wiki against the CR-019 step 2 SDS commit | Re-approved (CR-019 step 2 Phase 2 — broker-agnostic live-trading SDS). §3.40 added — `trading_system/webapp/runtimes/live_trading.py` at L7 mirroring §3.39's paper_trading.py but the broker is the operator-configured concrete BrokerAdapter; LiveTradingSession (frozen dataclass with `broker_selector` pinned at construction) + LiveTradingRuntime (composes BrokerAdapter + MarketDataProvider + decisioning pipeline + new LiveOrderRepository); RuntimeRegistry partitions by `live-*` vs `paper-*` prefix; order persistence pre-submit (status="pending") then post-submit update (REQ_F_LIV_007 crash-recovery); per-account KS consultation; audit-trail replay determinism (REQ_NF_LIV_001). §3.41 added — `trading-bot live-preflight` CLI subcommand with six gates run in order + JSON artefact under `var/live-preflight.json` (REQ_F_LIV_002 / REQ_F_LIV_005). §3.42 added — four FastAPI live-mode routes: enable/disable/emergency-stop/broker-reconnect, every action emits LogCategory.SECURITY audit (REQ_F_LIV_008). §3.22 amendment — new migration `0008_live_orders.sql` + new LiveOrderRepository providing record_submit_intent / record_submitted / record_rejected / list_pending. SRS REQs covered: REQ_F_LIV_001..008, REQ_NF_LIV_001. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-019 step 2 broker-agnostic cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-025 SRS commit | Re-approved (CR-025 Phase 2 — paper trading as a PaperBrokerAdapter SDS). §3.4 execution gains a new `PaperBrokerAdapter` implementation entry — same surface as LocalBrokerAdapter but takes a MarketDataProvider slot (typically YFinanceMarketDataProvider) + fee/slippage models + starting cash; calls `market_data.latest(instrument)` inside `submit()` to seed the fill price. No credentials. Passes the existing conformance suite (REQ_F_PAP_012). Selection table extended: `config.broker.adapter` closed set is now `{"local", "paper"}` + live-broker selectors via REQ_F_BRK_003 amendments. The legacy `webapp/runtimes/paper_trading.py` wrapper is deprecated and scheduled for removal once operators have migrated to running paper sessions through `LiveTradingRuntime + PaperBrokerAdapter`. SRS REQs covered: REQ_F_PAP_011..014. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-025 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-026 SRS commit | Re-approved (CR-026 Phase 2 — multi-instrument paper-trading runtime SDS). §3.39 `webapp/runtimes/paper_trading.py` amended with a CR-026 sub-section documenting: universe_id parameter (legacy single-instrument constructor accepted for backwards-compat), `MarketState(universe=tuple(universe.stocks), …)` constructed per tick, per-proposal broker.submit fan-out, SSE `PaperStateResponse.per_instrument: tuple[InstrumentRow, …]` extension. New §3.39c — `webapp/runtimes/yfinance_bar_source.py` documents `MultiInstrumentBarSource` (frozen dataclass holding lex-sorted universe + wrapped MarketDataProvider; `poll() -> Result[Mapping[InstrumentId, Bar], str]` with partial-fan-out graceful-degrade — `Err("data:no_bars")` only when EVERY symbol fails). Determinism: lex-sorted iteration preserves byte-equal replay (REQ_NF_DAT_001) across multi-instrument sessions. SRS REQs covered: REQ_F_PAP_015..017. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-026 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-027 SRS commit | Re-approved (CR-027 Phase 2 — operator hypothesis-filing webapp surface SDS). §3.26 `strategy_lab/quant/` amended with a CR-027 sub-section documenting: strategy_lab/quant/ remains offline-only (REQ_NF_QNT_001 unchanged); operator surface lives under `webapp/routers/views/hypotheses.py` (view route — REQ_F_QNT_007) + `webapp/routers/api/hypotheses.py` (write + read + per-strategy lineage — REQ_F_QNT_008..010); routes call into the existing HypothesisValidator + HypothesisRepository via FastAPI `app.state` slots; writes gated by `require_account_token(account_id)`; household-scope tokens REJECTED on every write (same pattern as REQ_SDD_LIV_005); form template + browse panel use HTMX hx-post/hx-get — no SPA, no Node toolchain (REQ_NF_WEB2_001). SRS REQs covered: REQ_F_QNT_007..010. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-027 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-028 SRS commit | Re-approved (CR-028 Phase 2 — technical-indicator library SDS). §3.43 added — `trading_system/quant/indicators/` at L3 documents the closed indicator function set + return-shape contract + Wilder smoothing recurrence + determinism guarantees + boundaries (no numpy/pandas, no I/O, no module state). The `VolatilityIndexProvider` Protocol at `trading_system/data/volatility_index.py` + `YFinanceVolatilityIndexProvider` concrete wraps the existing CR-009 cache against `^VIX` / `^VSTOXX`. StrategyMetrics gains optional `*_signal` fields (sma_200_signal, rsi_signal, atr_signal, obv_signal, adx_signal, vix_signal — each Decimal | None) so CR-015 TradeRationale.signal_reason carries the indicator reading. The package is runtime-safe — both `backtesting/` and `webapp/runtimes/` MAY import it. SRS REQs covered: REQ_F_IND_001..006 + REQ_NF_IND_001. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-028 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-029 SRS commit | Re-approved (CR-029 Phase 2 — multi-instrument bar persistence SDS). §3.22 amended with `persistence/migrations/0009_instrument_bars.sql` schema + new InstrumentBarRepository under `persistence/repositories/`: append_bar (single-row idempotent on duplicate PK — REQ_F_PER_012); append_bars (batched single-transaction fan-out for 40-symbol universes); bars_for (per-symbol range query, ordered by bar_at ASC); bars_at (cross-symbol slice — "what was the universe doing at time X"). Categorised `persistence:{integrity,locked,corrupt}:instrument_bars:*` Err set. PaperTradingRuntime._apply_bar fan-out: after Portfolio.mark, the multi-symbol mapping from MultiInstrumentBarSource.poll() flows to append_bars; optional slot — None ⇒ no persistence. New §3.22b — webapp/routers/api/bars.py adds GET /api/accounts/{aid}/bars with required ?instrument=&start=&end= params, per-account token gating (household REJECTED), canonical-JSON byte-determinism per REQ_NF_WEB_002. SRS REQs covered: REQ_F_PER_011..014. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-029 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-30 | Laurent Fazio  | wiki against the CR-023 SRS commit | Re-approved (CR-023 Phase 2 — overlap-tolerant cache fallback SDS). §3.3 yfinance description amended with a CR-023 sub-bullet documenting the third-pass overlap-tolerant scan inside `YFinanceCache.get_bars_overlap`: returns the cached prefix sliced to the intersection of `[file_start, file_end]` and `[key.start, key.end]` even when `file_end < key.end`. Used only by `fetch_live_bars`'s network-failure fallback; backtest replays (REQ_NF_DAT_001) keep using the strict envelope. SRS REQs covered: REQ_F_PAP_002 amendment. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-023 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-31 | Laurent Fazio  | wiki against the CR-030 SRS commit | Re-approved (CR-030 Phase 2 — SRD margin trading SDS). §3.44 added — SRDSettlementScheduler at L3 alongside the kill switch; calendar + portfolio + provider + tax-engine + safety-layer composition; tick(at) returns Ok([]) on non-settlement days + Ok([SRDSettlement, ...]) on the last business day of each month; settlement formula documented with the pseudo-code reference; deterministic given (calendar, open_positions, market_prices, dividend_events). §3.45 added — SRDSimulator at L3 wraps the scheduler inside the backtest tick loop; SRDPairsStrategy reference strategy demonstrates the long/short hedge use case. §3.4 amendment — BrokerAdapter.submit surface UNCHANGED; new OrderType.SRD_* variants flow through; eligibility validated at Order.__post_init__ via the shared srd-eligible.yaml loader. §3.5 amendment — Portfolio gains srd_positions parallel to cash positions + apply_srd_open/close/settlement methods; mark-to-market covers both maps; SRD positions count toward AllocationBucket.STOCK exposure at notional per REQ_F_SRD_008's conservative choice. SRS REQs covered: REQ_F_SRD_002..006, REQ_F_SRD_008, REQ_NF_SRD_001. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-030 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-31 | Laurent Fazio  | wiki against the CR-031 SRS commit | Re-approved (CR-031 Phase 2 — hard-floor MC gate per phase × regime SDS). §3.32 `backtesting/monte_carlo/` amended with the meta-loop integration bullet rewritten to reference the `MCDrawdownFloor` matrix lookup + a new CR-031 sub-bullet documenting the value object surface (constructors `.fixed`, `.from_matrix`, `.from_yaml`; `floor_for(phase, regime)` lookup; `ValueError` on missing `default`; 11th typed-config YAML). A second CR-031 sub-bullet documents the `LoopController` context binding — two new optional fields `phase`, `regime`; matrix dispatch via `isinstance(self.mc_drawdown_floor, MCDrawdownFloor)`; telemetry envelope under `LogCategory.IMPROVEMENT_REPORT` carrying `{phase, regime, applied_floor, p5_drawdown}`. The legacy `Decimal | None` argument shape on `mc_drawdown_floor` is widened to `Decimal | MCDrawdownFloor | None` — backwards-compat is encoded in the type signature, not a runtime opt-in. SRS REQs covered: REQ_F_MCS_005 amendment + REQ_F_MCS_007 + REQ_NF_MCS_002. No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-031 cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-06-01 | Laurent Fazio  | wiki against the CR-032 SRS commit | Re-approved (CR-032 Phase 2 — operator settings surface SDS). §3.46 added — `webapp/routers/views/settings.py` ships the L7 operator-facing surface for editing `config/*.yaml` files. Routing shape documents `/operator/settings` landing + `/operator/settings/notifications` sub-page (v1 wedge) + per-section POST handlers (`channels/retry/approval/slack/email/paths`) with HTMX `hx-post` so partial edits aren't lost on validation elsewhere. Atomic YAML writer at `webapp/settings_writer.py` ships `write_notifications_yaml(config_dir, cfg) -> Result[None, str]` using `ruamel.yaml` round-trip-safe parsing (preserves operator comments + key ordering per CR-032 question 2) + write-tempfile-fsync-rename atomicity. Reload-pending state lives in-memory on `app.state.reload_pending` (per CR-032 question 4 — restart IS the reload); banner copy lists env-vars per CR-032 question 1. User-menu dropdown in `base.html` chrome carries Settings + Logout + About entries; Logout is no-op + tooltip per CR-032 question 3. REQ_NF_SET_001 secret discipline: env-var NAMES only; live `os.environ.get(name)` indicator next to each input renders truthy/falsy without exposing the value. SRS REQs covered: REQ_F_SET_001..005, REQ_NF_SET_001. New SDS-level dependency: `ruamel.yaml>=0.18` in the webapp install extra (lock file regenerated separately). No existing SDS-level REQ ids renumbered. SDS gate to SDD reopens for the CR-032 cascade only — all prior groups remain at their previously-approved revisions. |
