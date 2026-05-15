# Software Requirements Specification (SRS)

**Project:** trading-bot
**Lifecycle phase:** Phase 1 — SRS
**Status:** Approved — Phase 2 (SDS) gate is open
**References:** [`trading-bot.md`](https://github.com/lfazio/trading-bot/blob/main/trading-bot.md) (original spec, in main repo), [`CLAUDE.md`](https://github.com/lfazio/trading-bot/blob/main/CLAUDE.md), [`TASKS.md`](https://github.com/lfazio/trading-bot/blob/main/TASKS.md), [Home](Home)

> **Lifecycle rule.** No design or code is permitted at this stage. Each requirement
> below carries an ID. Once approved, the IDs are immutable; new requirements are
> appended, never renumbered. Any change after approval restarts the lifecycle from
> the affected phase.

---

## 1. Introduction

### 1.1 Purpose
Define WHAT the system must do — the complete set of functional, non-functional,
safety, and constraint requirements for a Python trading system that optimizes
**after-tax** returns under France CTO taxation and scales capital through gated
phases.

### 1.2 Scope
The system covers: configurable starting capital → phase-driven scaling; broker
abstraction (an in-process `LocalBrokerAdapter` as reference; live-broker
adapters deferred until a broker is selected); EU dividend/swing stock investing;
tactical trading; phase-gated turbo (CFD) usage; structured-products overlay
(≤ 10%); deterministic backtesting; bounded meta-optimization; and a global
kill-switch safety layer.

The system is **not** an autonomous trader. Claude assists in strategy generation
and refactoring; Python deterministically simulates and decides.

### 1.3 Verification methods
Each requirement is verified by one or more of:
- **T** — Test (unit / integration / property)
- **A** — Analysis (proof, formal, calculation, review of derivation)
- **I** — Inspection (code or document review)
- **D** — Demonstration (end-to-end run, drill, observable behavior)

### 1.4 Glossary
- **Phase** — Capital tier (1–6) determining position/trade limits, allocation, drawdown caps.
- **CTO** — *Compte-Titres Ordinaire*; French taxable brokerage account; 30% flat tax (PFU).
- **Turbo** — Knockout-leveraged certificate; risk = invested capital only.
- **Knockout distance** — Distance from current price to barrier, as % of underlying.
- **Walk-forward** — Train / validation / out-of-sample evaluation method.
- **BrokerAdapter** — Interface abstracting any broker. The reference implementation is `LocalBrokerAdapter` (in-process, simulates fills, fees, slippage). Live-broker adapters are deferred until a broker is selected.
- **Injection** — External capital deposit; excluded from performance metrics.
- **Milestone** — Configured equity threshold that may unlock controlled scaling.

---

## 2. Stakeholders & Roles

| Role | Responsibility |
|---|---|
| Operator | Sole human user; approves phase gates, kill-switch recoveries, broker selection. |
| System (Python) | Deterministic decisioning, simulation, execution, safety enforcement. |
| Claude (LLM) | Generate strategy candidates, propose filters, refactor logic, explain failures. **Forbidden** from simulating results, bypassing risk, or overriding the backtest engine. |

---

## 3. Functional Requirements

### 3.1 Capital & Phase Engine — `REQ_F_CAP`

- **REQ_F_CAP_001** — Starting capital SHALL be read from configuration; no hardcoded value. *V: I, T*
- **REQ_F_CAP_002** — The phase engine SHALL select the active phase from `equity + injected_capital`. *V: T*
- **REQ_F_CAP_003** — The system SHALL define six phases: Capital Builder, Stability, Systematic, Capital Acceleration, Wealth Preservation, Scale/Institutional. *V: I*
- **REQ_F_CAP_004** — Phase boundary thresholds SHALL be configurable in `config/phases.yaml`. *V: I, T*
- **REQ_F_CAP_005** — Phase transitions SHALL apply hysteresis on downgrades to prevent flapping near a boundary. *V: T*
- **REQ_F_CAP_006** — Phase 1 (Capital Builder) SHALL enforce: ≤ 3 positions, ≤ 4 trades/month, allocation 90% dividend / 10% tactical, turbos disabled, max drawdown 15%. *V: T*
- **REQ_F_CAP_007** — Phase 2 (Stability) SHALL enforce: ≤ 6 positions, ≤ 8 trades/month, allocation 70% stocks / 30% tactical, ≤ 1 turbo position with ≤ 5% exposure, max drawdown 15%. *V: T*
- **REQ_F_CAP_008** — Phase 3 (Systematic) SHALL enforce: ≤ 12 positions, ≤ 20 trades/month, allocation 60% core / 40% tactical, turbos enabled with 10–15% exposure cap, max drawdown 20%. *V: T*
- **REQ_F_CAP_009** — Phase 4 (Capital Acceleration) SHALL enforce: ≥ 20 positions, ≥ 40 trades/month, allocation 50% core / 30% tactical / 20% structured (turbos), turbo exposure ≤ 20%, hedging permitted, max drawdown 20%. *V: T*
- **REQ_F_CAP_010** — Phase 5 (Wealth Preservation) SHALL enforce: ≥ 30 positions, ≥ 60 trades/month, allocation tilted to lower-vol core (≈55%) with 15% tactical / 15% structured / 10% turbos / 5% cash, turbo exposure ≤ 15%, hedging required, max drawdown 15%, risk/trade 0.5–1%. *V: T*
- **REQ_F_CAP_011** — Phase 6 (Scale/Institutional) SHALL enforce: ≥ 50 positions, ≥ 100 trades/month, allocation ≈60% diversified core / 15% tactical / 10% structured / 10% turbos / 5% alternatives, turbo exposure ≤ 10%, hedge overlay mandatory, max drawdown 12%, risk/trade 0.25–0.75%. *V: T*
- **REQ_F_CAP_012** — Phases 5–6 SHALL enforce a portfolio-level volatility cap in addition to per-trade limits. *V: T*
- **REQ_F_CAP_013** — Risk per trade limits SHALL be: phases 1–3 = 1–2%, phase 4 = 1–1.5%, phase 5 = 0.5–1%, phase 6 = 0.25–0.75%. *V: T*
- **REQ_F_CAP_014** — Stop-loss SHALL be mandatory in every phase. *V: T*

### 3.2 Capital Flow — `REQ_F_CFL`

- **REQ_F_CFL_001** — The system SHALL track initial capital, every external injection (amount + timestamp), total deployed capital, and equity. *V: T*
- **REQ_F_CFL_002** — Performance metrics SHALL exclude external injections (no inflated returns from deposits). *V: T, A*
- **REQ_F_CFL_003** — Risk sizing SHALL scale with total available capital (initial + injections + retained equity). *V: T*
- **REQ_F_CFL_004** — Backtests SHALL accept and simulate an injection timeline explicitly. *V: T*

### 3.3 Tax Engine — `REQ_F_TAX`

- **REQ_F_TAX_001** — Realized capital gains SHALL be taxed at 30% flat (France CTO / PFU): `net_profit = gross_profit × 0.70`. *V: T*
- **REQ_F_TAX_002** — Dividends SHALL be taxed at 30% flat: `net_dividend = dividend × 0.70`. *V: T*
- **REQ_F_TAX_003** — A trade SHALL be valid only if `expected_net_profit > 5 × total_fees` AFTER tax. *V: T*
- **REQ_F_TAX_004** — All optimizations SHALL target net-after-tax return; gross-return optimization is forbidden. *V: I, A*
- **REQ_F_TAX_005** — Backtests SHALL apply taxes; no exception. *V: T*
- **REQ_F_TAX_006** — Phase 5+ SHALL support tax-loss harvesting (offsetting realized gains with realized losses within the fiscal year). *V: T*

### 3.4 Broker Adapter & Execution — `REQ_F_BRK`

- **REQ_F_BRK_001** — The execution layer SHALL define a `BrokerAdapter` interface covering: order submission, order cancellation, position retrieval, account state, leveraged-instrument support, market-data subscription. *V: I, T*
- **REQ_F_BRK_002** — The system SHALL ship a `LocalBrokerAdapter` — an in-process deterministic adapter that simulates fills, fees, and slippage — capable of full end-to-end runs without any live broker. It is the reference conformance baseline for any future live-broker adapter. *V: D, T*
- **REQ_F_BRK_003** — Live-broker adapters are deferred until a broker is selected. Once selected, the corresponding adapter SHALL be added through the full lifecycle (SRS amendment → SDS → SDD → Test Plan → implementation) and SHALL pass the same `BrokerAdapter` conformance suite as `LocalBrokerAdapter`. *V: T*
- **REQ_F_BRK_004** — The active adapter SHALL be selected by configuration (`broker.adapter`). *V: T*
- **REQ_F_BRK_005** — Non-execution modules SHALL NOT depend on any concrete broker; only on `BrokerAdapter`. *V: I*

### 3.5 Stock Screener — `REQ_F_SCR`

- **REQ_F_SCR_001** — The screener SHALL filter EU equities by: dividend yield 3–7%, payout ratio < 70%, free cash flow > 0, debt/equity < 1.5, ≥ 5 years dividend history. *V: T*
- **REQ_F_SCR_002** — The screener SHALL output a scored ranking with components: stability, yield quality, valuation. *V: T*

### 3.6 Strategy Engine — `REQ_F_STR`

- **REQ_F_STR_001** — The system SHALL implement a *core* strategy: long-term holding, dividend compounding, low turnover. *V: T*
- **REQ_F_STR_002** — The system SHALL implement a *tactical* strategy: trend following, breakout confirmation, pullback entries. *V: T*
- **REQ_F_STR_003** — Every shipped strategy SHALL pass walk-forward validation (train / validation / out-of-sample). *V: T*
- **REQ_F_STR_004** — Phase 6 SHALL operate strategies as a multi-strategy ensemble with vol-targeting and risk-parity allocation. *V: T*

### 3.7 Turbo Selection — `REQ_F_TRB`

- **REQ_F_TRB_001** — The turbo selector SHALL implement a 3-step pipeline: filter → score → select. *V: T*
- **REQ_F_TRB_002** — The filter SHALL reject candidates with knockout distance < 5%, spread > 1.5%, leverage above the phase cap, low liquidity, or extreme volatility. *V: T*
- **REQ_F_TRB_003** — The score SHALL be `0.35·knockout_distance_score + 0.25·leverage_efficiency + 0.20·cost_score + 0.20·expected_move_capture`. *V: T*
- **REQ_F_TRB_004** — If the best score is below threshold, the selector SHALL emit *no trade*. *V: T*
- **REQ_F_TRB_005** — Risk on a turbo position SHALL equal invested capital only; margin assumptions are forbidden. *V: I, T*
- **REQ_F_TRB_006** — Each turbo candidate SHALL declare: underlying, direction, leverage, knockout, spread. *V: I, T*

### 3.8 Structured Products — `REQ_F_STP`

- **REQ_F_STP_001** — Total structured-product allocation SHALL be ≤ 10% of portfolio. *V: T*
- **REQ_F_STP_002** — Every product SHALL be decomposed into: equity-equivalent exposure, hidden leverage estimate, worst-case loss, break-even probability. Non-decomposable products SHALL be rejected. *V: T*
- **REQ_F_STP_003** — Structured products SHALL be deployed only in low-vol / sideways / stable-macro regimes. *V: T*
- **REQ_F_STP_004** — Structured products SHALL be blocked in high-vol / crisis / liquidity-stress regimes. *V: T*
- **REQ_F_STP_005** — Each candidate SHALL pass stress tests (crash, vol expansion, correlation spike) and a liquidity check (exit constraints, early-redemption risk). *V: T*
- **REQ_F_STP_006** — The system SHALL enforce issuer diversification across structured products. *V: T*
- **REQ_F_STP_007** — Stacking a structured product and a turbo on the same underlying SHALL be forbidden. *V: T*

### 3.9 Risk Engine — `REQ_F_RSK`

- **REQ_F_RSK_001** — The risk engine SHALL enforce per-phase max drawdown (15/15/20/20/15/12%). *V: T*
- **REQ_F_RSK_002** — Single-asset exposure SHALL be capped at 25–35% (phase-dependent). *V: T*
- **REQ_F_RSK_003** — Portfolio correlation SHALL be monitored; correlation stacking SHALL trigger rebalancing or rejection. *V: T*
- **REQ_F_RSK_004** — Phase 5+ SHALL enforce a portfolio-level volatility cap. *V: T*
- **REQ_F_RSK_005** — Risk-engine failure or inconsistent output SHALL trip the kill switch. *V: T, D*

### 3.10 Backtesting Engine — `REQ_F_BCT`

- **REQ_F_BCT_001** — The backtest engine SHALL be deterministic given a seed and inputs. *V: T*
- **REQ_F_BCT_002** — Backtests SHALL simulate broker fees parameterized by adapter (spreads + commissions). *V: T*
- **REQ_F_BCT_003** — Backtests SHALL simulate slippage. *V: T*
- **REQ_F_BCT_004** — Backtests SHALL simulate turbo knockouts. *V: T*
- **REQ_F_BCT_005** — Backtests SHALL simulate dividends. *V: T*
- **REQ_F_BCT_006** — Backtests SHALL apply 30% CTO tax. *V: T*
- **REQ_F_BCT_007** — Backtests SHALL simulate the explicit external-capital-injection timeline. *V: T*
- **REQ_F_BCT_008** — Walk-forward (train/validation/OOS) SHALL be required for every strategy candidate; OOS collapse SHALL cause rejection. *V: T*
- **REQ_F_BCT_009** — Phase 5+ SHALL use extended walk-forward windows covering multiple regime crossings. *V: T*

### 3.11 Portfolio System — `REQ_F_PRT`

- **REQ_F_PRT_001** — The portfolio SHALL track: cash, positions, realized gains, dividends, after-tax equity curve. *V: T*
- **REQ_F_PRT_002** — Phase 6 SHALL produce NAV-style reporting and P&L attribution. *V: T*
- **REQ_F_PRT_003** — Diversification SHALL be enforced; single-asset dominance SHALL be rejected. *V: T*

### 3.12 Dashboard — `REQ_F_DSH`

- **REQ_F_DSH_001** — The dashboard SHALL display: current phase, allocation, turbo exposure, after-tax performance, drawdown, trade history. *V: D*

### 3.13 Milestone Controller — `REQ_F_MIL`

- **REQ_F_MIL_001** — The system SHALL define a configurable milestone list (default: 2k, 5k, 10k, 20k, 50k, 100k, 200k, 500k, 1M, 2M, 5M €). *V: I, T*
- **REQ_F_MIL_002** — A milestone SHALL only validate when all conditions hold: stable returns AND low drawdown AND strategy consistency AND no recent kill-switch events. *V: T*
- **REQ_F_MIL_003** — Milestone scaling SHALL be gradual (≤ +10–20% exposure increase); exponential or leverage-explosion scaling SHALL be forbidden. *V: T*
- **REQ_F_MIL_004** — The controller SHALL reject "fake growth" signals (overfitting gains, vol-spike profits, single-trade anomalies). *V: T*

### 3.14 Meta-Optimization Loop — `REQ_F_MTO`

- **REQ_F_MTO_001** — The meta-loop SHALL be a bounded research engine, not autonomous trading. *V: I*
- **REQ_F_MTO_002** — The loop SHALL run an 8-step pipeline: generate → backtest → risk filter → overfitting test → score → select → registry → deployment gate. *V: T*
- **REQ_F_MTO_003** — Final candidate score SHALL be `0.4·net_return_after_tax + 0.3·sharpe + 0.2·stability + 0.1·drawdown_penalty`. *V: T*
- **REQ_F_MTO_004** — A candidate SHALL pass walk-forward validation; OOS performance collapse SHALL cause rejection. *V: T*
- **REQ_F_MTO_005** — The strategy registry SHALL version candidates; validated entries SHALL be immutable. *V: T*
- **REQ_F_MTO_006** — A new strategy SHALL be accepted only if `new_risk ≤ baseline_risk` AND `new_return / new_risk > baseline`. *V: T, A*
- **REQ_F_MTO_007** — Each cycle SHALL emit an `ImprovementReport` with best strategy id, deltas (return/drawdown/sharpe), risk assessment, rejected candidates, rejection reasons. *V: T*
- **REQ_F_MTO_008** — Strategies SHALL be evaluated across regimes (bull / bear / sideways / high-vol); failure in any regime SHALL cause rejection or downgrade. *V: T*

### 3.15 Historical-Data Feed (Backtest) — `REQ_F_DAT`

This group derives from CR-009 (accepted 2026-05-08). It introduces a real-history `MarketDataProvider` adapter for backtest use only; the live data path is out of scope and uses a separate adapter chosen alongside the live broker.

- **REQ_F_DAT_001** — A backtest historical-data adapter SHALL exist alongside `MockMarketDataProvider`, satisfying the `MarketDataProvider` Protocol with no Protocol changes. *V: I, T*
- **REQ_F_DAT_002** — The adapter SHALL source OHLCV bars from Yahoo Finance via the `yfinance` library. *V: T*
- **REQ_F_DAT_003** — The adapter SHALL source dividend events at **per-share** granularity; the dividend simulator multiplies by holdings at apply time (per the Phase 5 step 10 SDD §6.3 contract). *V: T*
- **REQ_F_DAT_004** — Every `(symbol, timeframe, start, end)` fetch SHALL be persisted to a local cache before being returned to the caller. *V: T*
- **REQ_F_DAT_005** — On cache hit the adapter SHALL NOT open a network connection; reads are pure-disk. *V: T*
- **REQ_F_DAT_006** — A constructor flag `allow_network` (default `False`) SHALL gate live network fetches; CI / replay runs SHALL run with `allow_network=False` so the test suite is hermetic. *V: T, I*
- **REQ_F_DAT_007** — All numeric fields SHALL cross the adapter boundary as `Decimal`; float-typed values from `yfinance` / `pandas` SHALL be converted at the mapper layer and SHALL NOT propagate inward. *V: I, T*
- **REQ_F_DAT_008** — `Bar.close` SHALL carry the **unadjusted** close as reported by Yahoo; split / dividend adjustments SHALL be surfaced via the dividend event stream so the simulator does not double-count. *V: T*
- **REQ_F_DAT_009** — The adapter SHALL be forbidden from being instantiated when the system runs in `live` mode; the constructor SHALL panic if `run_mode == "live"`. (Mirrors the `REQ_C_CLA_002` spirit for execution: unofficial scrapers SHALL NOT drive live decisions.) *V: I, T*
- **REQ_F_DAT_010** — The adapter SHALL NOT introduce a new fundamentals source; `Fundamentals` continues to come from explicit registration (mock provider for tests; deferred CR for production use). *V: I*

### 3.16 Sector Rotation (Phase 5+) — `REQ_F_SCT`

This group derives from CR-010 (accepted 2026-05-08). It introduces a sector-rotation engine under `wealth_ops/sector_rotator/` that tilts equity exposure across sectors as the market regime evolves. The engine is off by default for phases 1-4 and active only from phase 5 (Wealth Preservation) onward, where the SRS already mandates a sector-aware allocation tilt (REQ_F_CAP_010).

- **REQ_F_SCT_001** — The system SHALL ship a sector rotator under `wealth_ops/sector_rotator/`. The rotator SHALL be off by default for phases 1-4 and SHALL be activated only when the resolved phase is 5 or higher. *V: I, T*
- **REQ_F_SCT_002** — The rotator SHALL maintain a regime-to-sector-tilt table mapping each `MarketRegime` (BULL / BEAR / SIDEWAYS / HIGH_VOL) to a relative weight per sector. The table SHALL be loaded from configuration at startup; runtime mutation SHALL be forbidden. *V: T*
- **REQ_F_SCT_003** — Every rotation proposal SHALL respect a minimum holding period per sector (default 60 days, configurable). A sector exited within the holding window SHALL NOT be re-entered before the window closes. *V: T*
- **REQ_F_SCT_004** — A whipsaw guard SHALL reject rotation proposals that would re-enter a sector within the configured holding window or that flip direction within a single regime episode (configurable dampener — default: at most one direction-change per regime). *V: T*
- **REQ_F_SCT_005** — Sector identifiers SHALL come from the screener's `Fundamentals.sector` field. An operator-supplied taxonomy SHALL register the canonical sector vocabulary at startup; sectors emitted by the screener that do not appear in the taxonomy SHALL be rejected as `data:unknown_sector:<sector>` rather than silently passed through. *V: T*
- **REQ_F_SCT_006** — A rotation cap SHALL bound the per-period rotation count (default: at most one full rotation per quarter; configurable). The cap is enforced at the rotator boundary; downstream consumers SHALL NOT be able to override it. *V: T*
- **REQ_F_SCT_007** — Every emitted rotation proposal SHALL carry provenance: source regime, source sector weights snapshot, destination sector weights, decision timestamp, and the rotator's policy id. The provenance SHALL flow through the trade-decision pipeline so the audit log can reconstruct any rotation. *V: T*
- **REQ_NF_SCT_001** — The rotator SHALL be deterministic given the tuple `(regime, screener output, holding-period state, clock)`; replays under identical inputs SHALL produce bit-identical proposals (derives from REQ_NF_DET_001 / REQ_NF_REP_001 — sector tilts are part of the registry-replay surface). *V: T*

### 3.17 Persistence Layer (SQLite) — `REQ_F_PER`

This group derives from CR-008 (Accepted 2026-05-14, full cascade). The persistence layer is the durable system-of-record for portfolio state, capital flow, kill-switch snapshots, the strategy registry, backtest results, and CR-013/014/015's stateful sub-systems. Single SQLite database file under `data/state.sqlite` (configurable); WAL mode for concurrent reader / single-writer access. The schema is account-aware from day one (see CR-006) so that no migration is needed when CR-006 lands.

- **REQ_F_PER_001** — The system SHALL persist its state to a single SQLite database via a `persistence/` layer-2 module. The DB file location SHALL be configurable in `system.yaml` (default `data/state.sqlite`); the directory SHALL be auto-created at startup. *V: I, T*
- **REQ_F_PER_002** — The persistence layer SHALL expose one repository per aggregate root: `PortfolioRepository`, `CapitalFlowRepository`, `RegistryRepository`, `KillSwitchSnapshotRepository`, `BacktestResultRepository`, `TradeRationaleRepository` (CR-015), `HoldingStateRepository` (CR-010 sector rotator), `FundamentalsRepository` (CR-014), `HypothesisRepository` (CR-002). Every repository SHALL return `Result[T, str]` at the public surface. *V: T*
- **REQ_F_PER_003** — Writes SHALL be wrapped in explicit transactions (`BEGIN ... COMMIT` / `ROLLBACK` on `Err`). A repository call SHALL never leave the database in a partially-updated state. *V: T*
- **REQ_F_PER_004** — On startup, the system SHALL run any pending forward migrations under `persistence/migrations/` in lexicographic order, recording applied migrations in a `schema_migrations` table. Migrations SHALL be plain SQL files; the runner SHALL refuse to start if a previously-applied migration's SHA-256 has changed. *V: T*
- **REQ_F_PER_005** — Every persisted row carrying monetary or ratio data SHALL store `Decimal` values as `TEXT` and `datetime` values as ISO-8601 strings with explicit UTC offset. The repository layer SHALL parse to `Decimal` / `datetime` on read; no `float` SHALL cross the persistence boundary. *V: T*
- **REQ_F_PER_006** — `RegistryRepository` SHALL implement the operator-token-authenticated promotion flow: `request_promotion(strategy_id, operator_token, rationale)` SHALL verify the token (HMAC, same scheme as `REQ_S_KS_009`), then mark the entry validated, then write an audit row carrying `promoted_by`, `promoted_at`, `promoter_token_hash` (SHA-256, the token itself never persisted), and `promotion_rationale`. Token verification failure SHALL surface as `Err("registry:token_invalid")`. *V: T*
- **REQ_F_PER_007** — `BacktestResultRepository` SHALL archive every `BacktestResult` keyed on `(strategy_id, git_sha, config_hash, seed)`. The repository SHALL accept the same shape that the strategy registry references (REQ_NF_REP_001) so a replay can be performed by re-running the backtest engine against an archived seed and comparing the metrics. *V: T*
- **REQ_F_PER_008** — `KillSwitchSnapshotRepository` SHALL replace the existing `FileSnapshotSink` (REQ_NF_AUD_001 default backend) without breaking the `AlertChannel` / `SnapshotSink` Protocol surface. The migration SHALL be transparent to consumers; the old JSON-lines path SHALL be supported in parallel as an export option. *V: T*
- **REQ_F_PER_009** — Every persisted aggregate SHALL carry an `account_id` column (CR-006). For the single-account default the column SHALL hold a sentinel value (`"default"`); CR-006's Phase-6 implementation SHALL be a code-only change with no further schema migration. *V: T*
- **REQ_F_PER_010** — The persistence layer SHALL be the ONLY component that imports `sqlite3`. Engine modules SHALL depend on the repository Protocols only (REQ_SDS_ARC_002 pure-engine invariant); a graph check SHALL flag any direct `sqlite3` import outside `persistence/`. *V: I, T*
- **REQ_NF_PER_001** — The persistence layer SHALL preserve replay determinism: writing then re-reading any aggregate root SHALL yield an object equal under structural comparison (frozen dataclass equality) to the source. Schema migrations SHALL preserve this invariant — a migration that changes the serialised shape SHALL include a forward + reverse pair that round-trips losslessly. *V: T*

---

### 3.18 Multi-Account Management — `REQ_F_ACC`

This group derives from CR-006 (Accepted 2026-05-14, design-only — code deferred to Phase 6). The system today is built around a single account; production operators run several in parallel (taxable CTO, tax-advantaged PEA, paper / live split, per-sleeve book-keeping). The amendment introduces an `Account` aggregate that owns its broker, portfolio, capital flow, phase engine, tax model, and risk overrides; an `AccountRegistry` that fans the runtime tick out across accounts; and a household-level overlay (`PortfolioGroup`) for cross-account reporting and risk gates. The single-account deployment SHALL remain the default and the legacy behaviour SHALL NOT regress (REQ_NF_ACC_001) — the existing single-account `Portfolio` / `CapitalFlow` / `PhaseEngine` instances become the contents of a sentinel `Account("default")`. CR-008's persistence schema already carries `account_id` columns (REQ_F_PER_009 / REQ_SDD_PER_008) so the Phase-6 implementation is a pure code change with no migration.

- **REQ_F_ACC_001** — The system SHALL define an `Account` aggregate that owns, for that account only: a `BrokerAdapter` reference, a `Portfolio`, a `CapitalFlow`, a `PhaseEngine` instance, a `TaxModel`, and a per-account `RiskConfig` overlay. Cross-account leakage of state SHALL be a programmer-error invariant (panic). *V: T*
- **REQ_F_ACC_002** — The system SHALL define an `AccountRegistry` that owns the runtime's collection of accounts and dispatches each market-data tick to each account's decisioning pipeline. Tick ordering across accounts SHALL be deterministic (lexicographic by `account_id`) so backtests with two or more accounts remain reproducible under REQ_NF_DET_001. *V: T*
- **REQ_F_ACC_003** — Single-account deployments SHALL continue to work without configuration changes. When `accounts.yaml` is absent, the runtime SHALL build a single `Account` named `"default"` from the existing `system.yaml` / `phases.yaml` / `risk.yaml` files. The legacy `main.py` orchestration SHALL be reachable through the registry without operator action. *V: D, T*
- **REQ_F_ACC_004** — Each account SHALL carry its own phase, resolved from its own `equity + injected_capital` pool. The household-level overlay does not impose a single household phase — accounts may sit on different rungs of the ladder simultaneously. *V: T*
- **REQ_F_ACC_005** — The tax engine SHALL be reached through a `TaxModel` Protocol. France CTO (REQ_C_TAX_001) SHALL remain the default implementation; additional models (PEA, foreign tax-holiday, paper / zero-tax) SHALL be addable by registering a new implementation under the Protocol, without amending any other module. Account-to-`TaxModel` binding SHALL be loaded from `accounts.yaml`. *V: T*
- **REQ_F_ACC_006** — A `RiskConfig` overlay SHALL be definable per account. Unset fields SHALL inherit from the system-wide `RiskConfig`. Phase-derived caps (drawdown, per-trade band) SHALL be the floor; per-account overrides SHALL NOT relax them, only tighten them (e.g., a paper sleeve cannot exceed a live sleeve's risk band). *V: T*
- **REQ_F_ACC_007** — A `PortfolioGroup` aggregator SHALL expose household-level views over the per-account `Portfolio` set: total equity (after-tax), drawdown, exposure by class, exposure by instrument, equity-curve aggregated under each account's currency normalisation. The aggregator SHALL be read-only — household-level mutation does not exist. *V: T*
- **REQ_F_ACC_008** — A cross-account single-asset concentration cap SHALL be enforced before order submission. When the proposed trade would push the household's aggregate position in `Instrument I` (across every account) above the configured cap percentage of household equity, the trade SHALL be rejected with a categorised `Err("risk:cross_account_concentration:<symbol>")`. The cap SHALL be configurable per instrument and defaults to the system-wide single-asset cap. *V: T*
- **REQ_F_ACC_009** — A household-level drawdown cap SHALL be enforced as an additional kill-switch trigger. When the `PortfolioGroup`'s household drawdown exceeds the configured cap (default 12%), the kill switch SHALL transition to `DEGRADED`; exceeding the per-phase floor of the most conservative active phase SHALL transition to `KILL`. *V: T*
- **REQ_F_ACC_010** — Operator tokens (REQ_S_KS_009 / REQ_F_PER_006) SHALL scope per account for write actions (KS recovery, registry promotion, capital injection). The presented token SHALL carry the target `account_id`; the verifier SHALL reject a token whose `account_id` does not match the targeted account. Read actions (dashboard, household reports) SHALL be authorised at the household level. *V: T*
- **REQ_NF_ACC_001** — Single-account deployments SHALL be 100% backwards-compatible: the existing `system.yaml`, `phases.yaml`, and `risk.yaml` files SHALL keep working without edit, the existing CLI invocation SHALL keep working, and the dashboard SHALL render the same single-account view it does today. The persistence layer's `account_id` columns (REQ_F_PER_009) SHALL hold the sentinel `"default"` for every row created by a legacy single-account deployment. *V: T, D*

---

### 3.19 Remote Notification Channels — `REQ_F_NOT`

This group derives from CR-001 (Accepted 2026-05-14, design-only — code deferred to Phase 6). The existing `AlertChannel` Protocol (REQ_SDS_INT_003) is scoped to kill-switch state transitions; the amendment generalises it into a multi-payload `NotificationChannel` and adds an operator-in-the-loop trade-approval gate, scheduled digests, and anomaly alerts short of a KS trip. The trade-approval flow inherits CR-006's per-account operator-token surface (REQ_F_ACC_010) and CR-008's persistence-backed audit trail (REQ_F_PER_006-style HMAC verification reused for approval signatures).

- **REQ_F_NOT_001** — The system SHALL define a `NotificationChannel` Protocol with one method, `deliver(payload) -> Result[None, str]`, accepting one of the closed payload union `{KillSwitchEvent, TradeApprovalRequest, Summary, AnomalyAlert, Error}`. The legacy `AlertChannel` SHALL become a sub-Protocol restricted to the `KillSwitchEvent` payload; existing implementations SHALL continue to satisfy the safety contract unchanged. *V: T, I*
- **REQ_F_NOT_002** — Channels SHALL be selected from `config/notifications.yaml`; the runtime SHALL NOT hard-code transports. The bundled adapter set SHALL include `LocalLogChannel` (always available, JSON-lines to disk, the conformance baseline), `EmailNotificationChannel` (SMTP), and `WhatsAppNotificationChannel` (WhatsApp Cloud API). Operators SHALL be able to register additional channels by adding their Python class to the registry without touching `notifications/`. *V: T*
- **REQ_F_NOT_003** — Every `KillSwitchEvent` payload SHALL continue to be delivered through the configured KS channel set with the same semantics REQ_S_KS_007 already defines; CR-001 SHALL NOT regress the KS alert path. The migration SHALL be transparent — operators with an existing `AlertChannel`-only config SHALL continue to work without edit. *V: T, D*
- **REQ_F_NOT_004** — A trade-approval gate SHALL be interposed between the per-account `RiskEngine.pre_trade` and order submission for proposals whose `expected_loss > approval_threshold` (configurable per phase). The gate SHALL emit a `TradeApprovalRequest` to every configured approval-capable channel and SHALL block the proposal until either a signed `ApprovalResponse` arrives within `approval_timeout_seconds` or the timeout elapses. On timeout the proposal SHALL be rejected with `Err("notifications:approval_timeout:<request_id>")` — **default-deny** per REQ_C_BHV_004. *V: T*
- **REQ_F_NOT_005** — Approval responses SHALL be signed via the same HMAC scheme used by KS recovery (REQ_S_KS_009) and extended to embed CR-006's `account_id` claim (REQ_F_ACC_010 / REQ_SDD_ACC_007). A response whose embedded `account_id` does not equal the proposal's target account SHALL be rejected with `Err("registry:token_invalid")` — the same categorised code already in the closed Err set. The raw operator token SHALL NEVER be persisted; only its SHA-256 hash SHALL appear in the audit trail (mirrors REQ_F_PER_006). *V: T*
- **REQ_F_NOT_006** — A summary publisher SHALL deliver routine digests on `daily`, `weekly`, and `monthly` schedules (configurable per channel + per account). Each digest SHALL carry the after-tax equity snapshot, the exposure breakdown, the top N realizations, pending milestones, and the most recent `ImprovementReport` digest. Schedules SHALL be deterministic against `(now, portfolio_state, registry_state, account_id)`. *V: T*
- **REQ_F_NOT_007** — The system SHALL emit `AnomalyAlert` payloads for events short of a kill-switch trip: DEGRADED entries (REQ_S_KS_008), broker-rejection-rate spikes (REQ_S_KS_005), validator slow-paths, repeated walk-forward collapses below the strategy-lab risk-guard floor. Anomaly alerts SHALL carry severity (`INFO` / `WARN` / `URGENT`) and SHALL NOT bypass the kill-switch path — they are notifications, not triggers. *V: T*
- **REQ_F_NOT_008** — Channel fan-out SHALL be multi-channel with per-channel retry. The retry policy SHALL mirror REQ_SDD_ERR_005 (exponential backoff up to 3 attempts per channel). A channel failure SHALL NEVER block trading, NEVER abort another channel's delivery, and SHALL be surfaced as a structured log line so operators can detect chronic delivery failures. *V: T*
- **REQ_NF_NOT_001** — `notifications/` SHALL NOT sit on the trade-execution critical path. The risk engine and order-submission path SHALL produce trade decisions without waiting on notification delivery, with the **single exception** of the trade-approval gate (REQ_F_NOT_004) which is explicitly synchronous. All other deliveries SHALL be async / fire-and-forget from the engine's perspective. *V: T, A*
- **REQ_NF_NOT_002** — Digest content SHALL be deterministic: identical `(now, portfolio_state, registry_state, account_id)` tuples SHALL produce byte-identical digest bodies after canonicalisation (sorted keys, fixed timestamp format). Reproducibility SHALL be verifiable in tests by snapshotting a seeded scenario and re-running it (REQ_NF_DET_001 family). *V: T*
- **REQ_NF_NOT_003** — Outbound notification payloads SHALL carry only the minimum necessary fields. The full trade rationale (CR-015's audit trail) SHALL NOT be embedded in remote notifications — channels carry a digest line with the proposal id; operators retrieve the full rationale through the persistence layer when needed. Channel adapters SHALL NOT log raw credentials, SMTP passwords, API tokens, or operator approval tokens. *V: I, T*

---

### 3.20 Web Interface — `REQ_F_WEB`

This group derives from CR-004 (Accepted 2026-05-14, design-only — code deferred to Phase 6). The existing `dashboard/` plan (REQ_F_DSH_001 / REQ_SDS_MOD_015) is a read-only view layer with no defined transport; CR-004 introduces `webui/` as the HTTP transport plus a small SPA so operators can monitor a running deployment, read after-tax performance summaries, browse the strategy registry / backtest archive, run new backtests offline, and promote validated strategies. The HTTP layer SHALL preserve the existing "no execution actions from the read surface" invariant (REQ_SDS_MOD_015) — the ONLY mutating endpoint is operator-token-gated registry promotion, which already exists in the persistence layer (REQ_F_PER_006).

- **REQ_F_WEB_001** — The system SHALL expose a `webui/` HTTP API serving JSON over HTTPS. The API SHALL be implemented using the Python stdlib (`http.server` / `wsgiref`) by default; introducing a third-party HTTP framework SHALL require a separate CR. The runtime SHALL serve a small SPA bundle from the same process so operators access the UI through a single endpoint. *V: T*
- **REQ_F_WEB_002** — Read endpoints SHALL expose: (a) live state — kill-switch state, current phase per account, open positions, mark-to-market equity, recent decisions; (b) financial summary — after-tax equity curve, drawdown series, realized vs unrealized PnL, dividend stream; (c) strategy registry — validated + experimental entries with metric vectors; (d) backtest archive — every `BacktestResult` keyed on `(strategy_id, git_sha, config_hash, seed)`; (e) `ImprovementReport` history. Every read endpoint SHALL be account-scoped (CR-006); household-level views aggregate across the operator's permitted accounts. *V: T*
- **REQ_F_WEB_003** — A backtest-invocation endpoint SHALL enqueue an offline backtest run against the registry's strategies on operator-chosen windows + capital schedules. Submissions return a `job_id`; status + result endpoints expose progress. The backtest job SHALL run outside the trade-execution critical path and SHALL persist its result through `BacktestResultRepository` (REQ_F_PER_007) when complete. *V: T*
- **REQ_F_WEB_004** — Mutation surface SHALL be limited to: (a) `POST /registry/{strategy_id}/promote` — operator-token-gated registry promotion (REQ_F_PER_006). All other endpoints SHALL be read-only. The HTTP layer SHALL NEVER expose `BrokerAdapter.submit`, `cancel`, `place_order`, or any other trade-execution method — verified by import-graph audit (mirrors REQ_F_PER_010 pattern). *V: T, I*
- **REQ_F_WEB_005** — Authentication SHALL reuse `HmacOperatorTokenVerifier` (REQ_S_KS_009) extended with CR-006's `account_id` claim (REQ_F_ACC_010 / REQ_SDD_ACC_007). Read endpoints SHALL accept either an account-scoped token (returning that account's view) or a household-scoped token (returning the household aggregate). Mutation endpoints SHALL require an account-scoped token whose claim matches the targeted resource; a mismatch SHALL surface as the existing `Err("registry:token_invalid")`. *V: T*
- **REQ_F_WEB_006** — Every mutation SHALL emit a CR-001 `AnomalyAlert` payload through `NotificationFanOut` so operators receive a remote notification. Mutation audit rows SHALL persist through the existing `RegistryRepository.promotion_audit` (REQ_F_PER_006) — no new audit table is added. The raw operator token SHALL NEVER be persisted by the HTTP layer; only the SHA-256 hash already captured by the persistence layer. *V: T*
- **REQ_F_WEB_007** — The HTTP layer SHALL NEVER import `execution/` or call `BrokerAdapter` methods. The runtime's trade-execution path SHALL be unreachable from `webui/` — verified by an import-graph audit similar to REQ_F_PER_010 (no `from trading_system.execution import ...` in any file under `webui/`). *V: T, I*
- **REQ_F_WEB_008** — Mutation endpoints SHALL accept an `Idempotency-Key` HTTP header (recommended UUID). Retries with the same key SHALL return the original response without re-executing the mutation. Idempotency records SHALL persist for a configurable TTL (default 24 hours) and SHALL survive process restarts (CR-008 persistence). *V: T*
- **REQ_F_WEB_009** — Backtest jobs SHALL be asynchronous: submission SHALL return immediately with a `job_id` and pending status. A polling endpoint SHALL expose the job's lifecycle (`queued → running → succeeded | failed`). Job results SHALL be retrievable through the same `BacktestResultRepository` keyed on the replay tuple; failed jobs SHALL record their `Err` reason. *V: T*
- **REQ_F_WEB_010** — The persistence layer SHALL be the single system of record for every web-UI response. The HTTP layer SHALL NOT maintain a parallel cache or data store; computed views (equity curves, exposure breakdowns) SHALL flow from `analytics/` reading the CR-008 repositories. Cross-process consistency SHALL come from SQLite's WAL semantics (REQ_SDS_PER_004) — a fresh read after a committed write SHALL observe the new state. *V: T*
- **REQ_NF_WEB_001** — The trade-execution critical path SHALL NOT depend on `webui/`. If the HTTP process is down, restarting, or unreachable, the trading process SHALL continue to operate unaffected — verified by a kill-the-webui regression test. *V: T, A*
- **REQ_NF_WEB_002** — Read-response determinism: for fixed `(account_id, as_of)` query parameters and a fixed persistence-state snapshot, the JSON body of every read endpoint SHALL be byte-identical across invocations after canonicalisation (sorted keys, fixed timestamp format, canonical Decimal serialisation). The HTTP envelope's request-id / server-timestamp fields are exempt from the determinism contract. *V: T*

---

### 3.21 Quant Hypothesis Layer — `REQ_F_QNT`

This group derives from CR-002 (Accepted 2026-05-14, design-only — code deferred to Phase 6). The existing meta-loop (`strategy_lab/`, REQ_F_MTO_001..008) is implicit about how Claude arrives at a candidate strategy: the generator emits parameter / logic / filter tweaks with no intermediate artifact between operator intent and the deterministic backtest. CR-002 formalises a **hypothesis layer** with three discriminator gates — a validator that rejects malformed / unfalsifiable / out-of-bounds claims before the backtester runs, an overfitting-aware scoring extension on `StrategyMetrics`, and a persistent `HypothesisLibrary` so every shipped strategy traces back to at least one VALIDATED hypothesis.

- **REQ_F_QNT_001** — The system SHALL define a `Hypothesis` frozen dataclass with fields `id`, `claim`, `falsification_criterion`, `dataset_window` (start + end + frequency), `metric` (the success metric — e.g., `"adjusted_sharpe"` / `"net_after_tax_return"`), `expected_direction` (`positive` | `negative` | `two_tailed`), `operator_rationale`, `created_at`, and `state` (`PENDING` | `VALIDATED` | `REJECTED`). The dataclass SHALL be persisted through CR-008's `HypothesisRepository` (REQ_F_PER_002). *V: T*
- **REQ_F_QNT_002** — `HypothesisLibrary` SHALL be the read/write surface over `HypothesisRepository`. Insertion SHALL be append-only — hypotheses never disappear from the library; state transitions are recorded as new audit rows linked to the original `Hypothesis.id`. The library SHALL support compaction at operator's discretion (a CLI command, not an automatic policy) to archive old rejected hypotheses outside the hot path while preserving them for audit. *V: T*
- **REQ_F_QNT_003** — Strategy generation (REQ_F_MTO_002 step 1, "generator") SHALL consume only `VALIDATED` hypotheses from the library. A `PENDING` hypothesis SHALL transition to `VALIDATED` only via the validator → backtester → evaluator pipeline (REQ_F_QNT_004 + REQ_F_MTO_002 steps 2-4); a `REJECTED` hypothesis SHALL never produce a candidate strategy. Skipping the validator gate SHALL be rejected at runtime as a programmer-error invariant. *V: T*
- **REQ_F_QNT_004** — A `HypothesisValidator` SHALL run BEFORE the backtester (REQ_F_MTO_002 step 2) and apply five gates in this order: (a) **structural** — every required field of `Hypothesis` is non-empty; (b) **bounds** — every numeric parameter cited in the claim falls in operator-configured plausible ranges (e.g., dividend-yield band ∈ [0%, 50%]); (c) **falsifiable** — the `falsification_criterion` is testable against the engine's metric vocabulary (no "the market is bullish" claims); (d) **metric alignment** — the claim's metric matches `Hypothesis.metric` (no "claim is yield-related, metric is Sharpe"); (e) **dataset sanity** — the `dataset_window` is non-empty, ends on or before `now()`, and is long enough for the strategy's stated timescale (intraday-claim windows under one trading day SHALL be rejected as too short). Failure SHALL surface as `Err("hypothesis:<gate>:<detail>")` from the closed Err set `{hypothesis:structural, hypothesis:bounds, hypothesis:not_falsifiable, hypothesis:metric_mismatch, hypothesis:bad_window}`. A rejected hypothesis SHALL be persisted with the rejection reason and SHALL NOT trigger a backtest run. *V: T*
- **REQ_F_QNT_005** — `ImprovementReport` (REQ_F_MTO_007) SHALL gain a `hypothesis_ids: tuple[HypothesisId, ...]` field. Every shipped (VALIDATED in registry) strategy SHALL trace to at least one VALIDATED hypothesis; the traceability tool's `--check` mode SHALL flag a registry entry whose hypothesis trail is empty (CR-002 amendment to the existing matrix discipline). Multi-hypothesis cycles SHALL produce a `hypothesis_ids` tuple containing every contributing hypothesis. *V: T*
- **REQ_F_QNT_006** — `StrategyMetrics` SHALL be extended with three overfitting-aware fields: (a) `n_params` — count of free parameters in the candidate strategy; (b) `n_train_periods` — sample size of the training window; (c) `information_coefficient` — Spearman / Pearson IC between train and OOS metrics. The optimizer SHALL reject candidates with `n_params / n_train_periods > 0.10` (REQ_F_MTO_006 safe-self-improvement gate addendum). The evaluator SHALL compute `adjusted_sharpe = sharpe / sqrt(1 + 0.5 × n_params / n_train_periods)` and SHALL use the adjusted value in the score (REQ_F_MTO_003 weights unchanged). Low IC (`< 0.3`) SHALL surface as a high `parameter_sensitivity` score on the existing field. *V: T*
- **REQ_NF_QNT_001** — `strategy_lab/quant/` SHALL be offline-only and SHALL match the existing `strategy_lab/` runtime boundary (REQ_SDS_MOD_014 / REQ_SDS_FLO_004) — the live trading pipeline SHALL NOT import any module under `strategy_lab/quant/`. Verified by import-graph audit. *V: I, T*
- **REQ_NF_QNT_002** — Hypothesis-result determinism: identical `(hypothesis, dataset, seed)` triples SHALL produce identical `HypothesisResult` rows (REQ_NF_DET_001 family). Validator gates SHALL be deterministic functions of `Hypothesis` content; bounds tables SHALL be loaded from `config/quant.yaml` once at startup and frozen (REQ_SDS_INT_004). *V: T*

---

### 3.22 Regime Detection — `REQ_F_RGM`

This group derives from CR-013 (Accepted 2026-05-14, full Phase-5 cascade). The system already references `MarketRegime` (`BULL` / `BEAR` / `SIDEWAYS` / `HIGH_VOL`) throughout — the sector rotator (REQ_F_SCT_002), structured-products admission gate (REQ_F_STP_003 / REQ_F_STP_004), and risk-engine regime gate — but no canonical detector ships. Tests hand-set the regime; production wiring is undefined. CR-010's sector rotator is effectively dead-on-arrival without a runtime regime source. CR-013 closes that gap with a deterministic detector plus a transition tracker that escalates the kill switch to `DEGRADED` on a confirmed regime shift.

- **REQ_F_RGM_001** — The system SHALL define a `regime/` module exposing a single canonical `RegimeDetector.evaluate(bars: Sequence[Bar]) -> MarketRegime`. The detector SHALL be the ONLY source of `MarketRegime` consumed by the runtime; other modules (sector rotator, structured products admission, risk-engine regime gate) SHALL receive the regime as an input rather than computing their own. *V: I, T*
- **REQ_F_RGM_002** — Regime classification SHALL apply an MA-crossover + vol-band rule over the input bar history: **BULL** iff `MA(short) > MA(long)` AND `realized_volatility < vol_high_percentile`; **BEAR** iff `MA(short) < MA(long)`; **SIDEWAYS** iff `|MA(short) - MA(long)| < sideways_threshold × price`; **HIGH_VOL** iff `realized_volatility > vol_high_percentile`. Default windows: `short=50`, `long=200`, `vol_window=60` periods; default thresholds: `sideways_threshold=0.02`, `vol_high_percentile=0.90` (90th), `vol_low_percentile=0.75` (75th — used by the BULL gate). All thresholds SHALL be configurable in `config/regime.yaml`. *V: T*
- **REQ_F_RGM_003** — Regime tie-break order on conflicting signals SHALL be strict: `HIGH_VOL > BEAR > BULL > SIDEWAYS`. The detector SHALL apply the rules in tie-break order and SHALL return the first matching regime; subsequent rules SHALL NOT execute. This ordering SHALL be observable from outside (e.g., a documented constant tuple) so tests can assert on it without instrumenting the detector. *V: T*
- **REQ_F_RGM_004** — The system SHALL define a `TransitionTracker` that consumes successive `(regime, at)` observations and emits a `TransitionEvent(from_regime, to_regime, at, confirmation_periods)` only when the new regime persists for `confirmation_periods` consecutive evaluations (default 2). A regime that flips back before reaching the confirmation threshold SHALL NOT emit a transition — the tracker SHALL reset its window. *V: T*
- **REQ_F_RGM_005** — Each confirmed `TransitionEvent` SHALL raise a `KillSwitchTrigger(category=STRATEGY, code="regime_transition", severity="DEGRADE", trigger_message="regime transitioned from <from> to <to> at <at>", snapshot_id=...)`. Severity is **DEGRADED only** — KILL is reserved for irrecoverable conditions per REQ_S_KS_002. The existing KS-recovery flow (REQ_S_KS_009) SHALL clear the trigger after operator confirmation. The transition trigger SHALL go through the existing `safety.SafetyLayer.raise_trigger` Protocol with no Protocol changes. *V: T*
- **REQ_F_RGM_006** — `RegimeConfig` SHALL carry the parameters enumerated in REQ_F_RGM_002 plus `confirmation_periods` (default 2). The config SHALL be loaded from `config/regime.yaml` once at startup via `RegimeConfig.load_or_exit` (REQ_SDS_INT_004 pattern) and SHALL be frozen — runtime mutation is forbidden. An absent file SHALL synthesise the documented defaults so backtests / tests work without operator configuration. The bar source — the benchmark index whose history feeds the detector — SHALL be operator-selectable in `regime.yaml` and SHALL default to a synthetic "EU equity composite" derived from the screener's universe (no extra data dependency for v1). *V: T*
- **REQ_NF_RGM_001** — Replay determinism: for identical bar history + identical `RegimeConfig`, the detector SHALL return identical `MarketRegime` values across runs (REQ_NF_DET_001 family). The transition tracker SHALL be deterministic given an identical sequence of regime observations. Persisted transition events through CR-008 (`TransitionRepository` slot) SHALL round-trip bit-identically (REQ_NF_PER_001 family). *V: T*

---

### 3.23 Fundamentals Provider — `REQ_F_FND`

This group derives from CR-014 (Accepted 2026-05-14, full Phase-5 cascade). The screener (REQ_F_SCR_001) needs `Fundamentals` per instrument; `MockMarketDataProvider.register_fundamentals(...)` works for tests + the `main.py` demo, but operator-driven backtests against a real EU universe have no production-grade source today (CR-009 explicitly deferred fundamentals — `yfinance.Ticker.info` is unreliable and free-form). CR-014 ships a CSV-seeded provider so the Phase-5 dividend-aristocrat backtest can run end-to-end against a hand-curated universe; live-API integration (financialmodelingprep, EOD Historical Data, ...) is deferred to a future CR. The CSV is the system of record for replay — same CSV ⇒ same screener output (REQ_F_FND_005 / REQ_NF_FND_001).

- **REQ_F_FND_001** — The system SHALL ship a `CSVFundamentalsProvider` under `trading_system/data/fundamentals/` that loads its snapshot from `data/seed_fundamentals.csv` at construction. The CSV columns SHALL be `instrument_id, yield_, payout_ratio, free_cash_flow_amount, free_cash_flow_currency, debt_equity, dividend_history_years, as_of_date`. The provider SHALL implement `MarketDataProvider.fundamentals(instr)` only; `bars` / `latest` / `dividends` SHALL return `Err("data:not_supported:csv_only")` so a mis-wired caller fails fast rather than receiving silent empties. *V: T*
- **REQ_F_FND_002** — `CSVFundamentalsProvider` SHALL keep `Decimal` as the boundary type for every numeric column. Parsing SHALL go through `Decimal(str(...))` on read; no `float` SHALL cross into the `Fundamentals` instance. A row whose numeric field fails to parse SHALL be rejected at load time with `Err("data:csv_malformed:<instrument_id>:<column>")`. *V: T*
- **REQ_F_FND_003** — Every CSV row SHALL carry an `as_of_date` field (ISO-8601 date). Rows whose `as_of_date` is older than `cfg.max_age_days` (default 547 days ≈ 18 months) SHALL be rejected at load time with `Err("data:stale:<instrument_id>:<as_of_date>")`. The operator SHALL be able to override `max_age_days` per deployment in `config/fundamentals.yaml`. *V: T*
- **REQ_F_FND_004** — The system SHALL ship a `CompositeFundamentalsProvider` that chains two or more `MarketDataProvider` instances. `fundamentals(instr)` SHALL try each delegate in registration order and return the first `Ok`; if every delegate returns `Err`, the composite SHALL return the **last** delegate's `Err` (so the operator sees the most-specific error, not the first). Other methods SHALL behave the same way. The composite SHALL satisfy the `MarketDataProvider` Protocol so callers (screener, backtester) consume it through the existing surface. *V: T*
- **REQ_F_FND_005** — The CSV is the system of record for replay (REQ_NF_REP_001 family): for an identical CSV file + identical operator configuration, the provider SHALL return identical `Fundamentals` objects across runs. Schema drift SHALL fail at load time, not at query time — the provider SHALL refuse to start if any required column is missing or mistyped. *V: T*
- **REQ_NF_FND_001** — CSV cache-pin: once loaded, the in-memory snapshot SHALL be frozen — runtime mutation forbidden. `CSVFundamentalsProvider.refresh()` SHALL be the only way to re-read the file (intended for operator tooling / tests). The loaded snapshot SHALL be a `frozenset`-keyed mapping so iteration order is deterministic across runs. *V: T*

---

### 3.24 Trade Rationale Audit Trail — `REQ_F_RAT`

This group derives from CR-015 (Accepted 2026-05-14, full Phase-5 cascade). Today every trade is logged but the *reasoning* behind it isn't — an operator debugging a loss ("why did the system buy ASML on 2026-03-12?") has no audit trail beyond "CoreStrategy emitted a proposal". REQ_NF_LOG_001 covers the timestamping; CR-015 fills in the content. A new `TradeRationale` frozen dataclass captures the strategy version, the strategy's free-form signal reason, the per-gate verdicts from the risk engine, the tax-gate math, and the originating ImprovementReport so a Phase-6 deployment with 30+ open positions has a structured audit trail to triage.

- **REQ_F_RAT_001** — Every `Trade` emitted by the system SHALL carry an associated `TradeRationale`. The backtest engine SHALL emit one `TradeRationale` per `Trade`; live execution SHALL emit one through the persistence layer. A `Trade` without a paired `TradeRationale` SHALL be a programmer-error invariant (panic) — the audit trail is non-optional. *V: T*
- **REQ_F_RAT_002** — `TradeRationale` SHALL be a `@dataclass(frozen=True, slots=True)` with the fields: `trade_id: TradeId`, `strategy_id: StrategyId`, `strategy_version: str` (git SHA or registry-entry id), `signal_reason: str` (strategy's free-form rationale), `risk_approval: Mapping[str, str]` (gate-name → verdict reason), `tax_gate_decision: str` (the `expected_net_profit > 5 × fees` math result), `improvement_report_id: str` (link back to the meta-loop output, possibly empty for hand-curated strategies), `decided_at: datetime`. All string fields SHALL be allowed-empty EXCEPT `trade_id` and `strategy_id` which SHALL be non-empty. *V: T*
- **REQ_F_RAT_003** — `TradeRationale` SHALL be frozen + audit-immutable. The dataclass SHALL reject runtime mutation (`FrozenInstanceError`). Once a rationale has been emitted alongside its trade, the system SHALL NOT rewrite, edit, or rebuild it — fixing a bug means emitting a new trade with a new rationale, never amending the old. *V: T, I*
- **REQ_F_RAT_004** — `BacktestResult` SHALL carry a `rationales: tuple[TradeRationale, ...]` field aligned to `trades` — `len(rationales) == len(trades)` (where rationales-emitting paths supply them; the field defaults to an empty tuple for backwards compatibility with strategies that haven't opted in yet). Live execution SHALL persist rationales through CR-008's `TradeRationaleRepository` slot (REQ_F_PER_002). `Analytics.rationale_for(trade_id)` SHALL return `Some(rationale)` when present and `Nothing()` when absent. *V: T*
- **REQ_F_RAT_005** — `TradeRationale.improvement_report_id` SHALL link back to the `ImprovementReport` (REQ_F_MTO_007) that produced the originating strategy version. When the strategy was hand-curated outside the meta-loop, the field SHALL be empty (not the literal string `"None"`). For multi-hypothesis cycles (CR-002 — REQ_F_QNT_005), the field SHALL be the comma-joined sorted tuple of `hypothesis_ids` so the trace remains a single-string token. *V: T*

---

### 3.25 Currency Hedging — `REQ_F_FXH`

This group derives from CR-011 (Accepted 2026-05-15, full Phase-5 cascade). CLAUDE.md's Phase-5 wealth-preservation list explicitly cites "currency hedging on non-EUR exposure"; without CR-011 the requirement was a phantom. A Phase-5 portfolio with 30+ positions across EU + UK + Swiss + US tickers carries meaningful FX risk that the existing `risk/` engine doesn't model — the portfolio-level vol cap (REQ_F_RSK_004) treats every position as if it shared a single base currency. CR-011 closes the gap with a v1 forward-currency hedger: identify non-base exposure above a threshold, propose forward hedges at a configurable hedge ratio, settle deterministically against a daily FX mark. Design choices pinned per the acceptance log: **separate ledger** (no `InstrumentClass.FX` enum extension — keeps existing consumers unchanged), **FX forwards** as the v1 instrument with a deterministic daily mark.

- **REQ_F_FXH_001** — The system SHALL ship a `wealth_ops/fx_hedger/` module containing: an `FXExposureCalculator` (computes per-currency exposure share against base), an `FXHedger` (proposes hedges from exposure + policy), an `FXHedgeLedger` (tracks open hedge positions parallel to `Portfolio`), and a frozen `FXForward` row shape. The module SHALL satisfy the existing wealth-ops Phase-5 boundary — no runtime dependency on the meta-loop. *V: T*
- **REQ_F_FXH_002** — `compute_fx_exposure(portfolio, *, base_currency, fx_rates) -> Mapping[Currency, Decimal]` SHALL return the share of household equity (post-mark-to-market in `base_currency`) held in each non-base currency, expressed as `Decimal` fractions in `[0, 1]`. Currencies whose share is zero SHALL be omitted from the result so consumers iterate over non-zero entries deterministically. *V: T*
- **REQ_F_FXH_003** — `FXHedger.propose_hedges(exposures, policy, *, base_currency) -> tuple[HedgeProposal, ...]` SHALL emit one `HedgeProposal` per non-base currency whose exposure fraction strictly exceeds `policy.threshold_pct` (default `Decimal("0.05")` — 5% of household equity). Currencies at or below the threshold SHALL NOT produce a proposal. The proposal's notional SHALL be `exposure × policy.target_hedge_ratio` (default `Decimal("0.80")`); below-threshold currencies SHALL be ignored, not down-sized. *V: T*
- **REQ_F_FXH_004** — `HedgePolicy(threshold_pct, target_hedge_ratio, rebalance_frequency)` SHALL be a frozen dataclass loaded from `config/fx_hedger.yaml` with the defaults above and `rebalance_frequency = "monthly"`. `target_hedge_ratio` SHALL be in `(0, 1]`; `threshold_pct` SHALL be in `[0, 1]`. The policy SHALL be loaded once at startup and SHALL NOT be mutable at runtime (REQ_SDS_INT_004 pattern). Operators MAY override defaults per deployment. *V: T*
- **REQ_F_FXH_005** — FX hedge positions SHALL live in a separate `FXHedgeLedger` (NOT in `Portfolio.positions`); `InstrumentClass` SHALL NOT gain an `FX` value in this CR. The ledger SHALL be append-only — every open + close operation SHALL produce a new `FXForward` row whose lifecycle state moves `OPEN → CLOSED`. The daily mark-to-market SHALL be deterministic: the mark formula SHALL be `notional × (current_fx_rate / entry_fx_rate - 1)` expressed in the base currency, giving identical marks for identical `(notional, entry_rate, current_rate)` triples (REQ_NF_FXH_001 family). *V: T*
- **REQ_F_FXH_006** — FX hedge P&L SHALL be tax-treated as a separate line item under REQ_C_TAX_001 / REQ_F_TAX_001. Realised hedge gains SHALL be taxed at 30% (France CTO); losses SHALL pass through pre-tax. The tax engine SHALL surface hedge P&L distinctly from equity P&L so the dashboard reports them separately (REQ_F_PRT_002 attribution); the v1 in-memory ledger SHALL expose a `realized_pnl_gross()` / `realized_pnl_after_tax()` accessor pair so analytics consumers stay decoupled from the tax-engine internals. *V: T*
- **REQ_NF_FXH_001** — Deterministic hedge sizing: identical `(portfolio_snapshot, fx_rates, policy)` triples SHALL produce identical `HedgeProposal` tuples (REQ_NF_DET_001 family). The exposure calculator SHALL be a pure function; the hedger SHALL be pure modulo the policy lookup. Ledger marks SHALL be deterministic for the same fixed-tick fx-rate series. Persistence joins via CR-008's `FXHedgeLedgerRepository` slot in a follow-up; v1 ships in-memory. *V: T*

---

### 3.26 Portfolio Management — `REQ_F_PMG`

This group derives from CR-005 (Accepted 2026-05-15, full Phase-5 cascade — algorithmic core; runtime wiring Phase 6). Today's `portfolio/` is a bookkeeping module: it tracks cash, positions, realised gains, dividends, and the after-tax equity curve. Several SRS requirements imply *portfolio-level* decisions that no module currently makes: REQ_F_PRT_003 (diversification mandatory — enforced today per-trade by the risk engine), REQ_F_CAP_010 (Phase-5 sector rotation — CR-010 ships the rotator but it never reaches the runtime trade flow), REQ_F_TAX_006 (tax-loss harvester — `tax/harvest.py` ships `HarvestSuggestion` rows but no module converts them to `TradeProposal`). CR-005 introduces a `portfolio_manager/` package that **generates** structured proposals; the risk engine continues to gate every proposal. v1 ships the algorithmic core only — the strategies→risk runtime wiring follows in a Phase-6 sub-CR alongside CR-006.

- **REQ_F_PMG_001** — The system SHALL ship a `portfolio_manager/` module containing four proposal generators: `Rebalancer` (drift-from-target → rebalance proposals), `SectorRotatorFacade` (wraps CR-010's `wealth_ops/sector_rotator/` to emit phase-gated `TradeProposal`-shaped proposals from `RotationProposal` rows), `TaxHarvesterFacade` (wraps `tax/harvest.py.HarvestSuggestion` → `TradeProposal`), and an attribution computer that decomposes the equity curve by strategy / sector / class. Each generator SHALL be a pure function over its inputs (REQ_NF_REP_001 family). *V: T*
- **REQ_F_PMG_002** — `Rebalancer.propose(portfolio, *, phase_targets, drift_band)` SHALL emit one `RebalanceProposal` per allocation bucket whose current exposure strictly deviates from the target by more than `drift_band` (default `Decimal("0.05")` — 5 percentage points). Below-band drift SHALL be left alone (not down-sized). Each proposal SHALL carry `(bucket, current_pct, target_pct, drift, direction, cadence)`; the operator's scheduler honours `cadence` at runtime. *V: T*
- **REQ_F_PMG_003** — `SectorRotatorFacade.propose(rotation_proposals, *, portfolio, instrument_lookup)` SHALL convert CR-010's `tuple[RotationProposal, ...]` into a `tuple[TradeProposal, ...]` by computing per-sector target weights vs current sector weights and emitting BUY / SELL proposals for the instruments in each sector whose weight diverges. The facade SHALL be a no-op (return `()`) when `rotation_proposals` is empty so callers handle phase-1..4 deployments uniformly. *V: T*
- **REQ_F_PMG_004** — `TaxHarvesterFacade.propose(harvest_suggestions, *, portfolio)` SHALL convert `tax/harvest.py.HarvestSuggestion` rows into matching SELL `TradeProposal` rows (carrying the original cost basis + the projected harvest amount). The facade SHALL only emit proposals for instruments the portfolio actually holds; suggestions for non-held instruments SHALL be silently dropped — a stale-suggestion case the operator's audit log surfaces but the runtime ignores. *V: T*
- **REQ_F_PMG_005** — `attribution_decomposition(portfolio, *, scopes)` SHALL extend the existing `portfolio.attribution()` API with multi-scope decomposition: by strategy (group trades by `Order.source_strategy`), by sector (group positions by `Stock.sector`; non-equity buckets under `"other"`), by class (group by `Instrument.cls`), by region (group by `Stock.country`). Each scope SHALL sum back to the household NAV `± 1e-9` per REQ_SDD_ALG_020 family. *V: T*
- **REQ_F_PMG_006** — Every proposal SHALL carry a `cadence: Literal["intraday", "daily", "weekly", "monthly", "quarterly"]` field so the runtime scheduler can fan proposals out at the right frequency. v1 default cadences: rebalance = `"monthly"`, sector rotation = `"quarterly"` (matches CR-010 `max_rotations_per_quarter` cap), tax harvest = `"monthly"`. Operators MAY override per-deployment. *V: T*
- **REQ_F_PMG_007** — The `portfolio_manager/` package SHALL be **read-only** with respect to the underlying `Portfolio` — proposal generators consume an immutable `Portfolio` view; mutating writes happen exclusively through the existing trade-execution path after the risk engine approves each proposal. This boundary keeps the package side-effect-free and easy to unit-test (REQ_NF_REP_001 family). *V: T, I*
- **REQ_F_PMG_008** — The runtime wiring (`strategies/` → `portfolio_manager/` → `risk/` → execution) SHALL land in a Phase-6 follow-up alongside CR-006 multi-account; the Phase-5 deliverable for CR-005 is the algorithmic core (proposal generators + attribution helpers) plus an integration test that exercises the public API without claiming runtime wiring. The shipped REQs reach status `TEST` via the algorithmic core; full runtime wiring closes the file in Phase 6. *V: D*

---

## 4. Safety Requirements — `REQ_S_KS` (Kill Switch)

- **REQ_S_KS_001** — The kill switch SHALL define three states: ACTIVE, DEGRADED, KILL. *V: I*
- **REQ_S_KS_002** — Override priority SHALL be `KillSwitch > RiskEngine > StrategyLogic > ExecutionLayer`. No component may override the kill switch. *V: I, A*
- **REQ_S_KS_003** — Financial triggers SHALL include: drawdown > phase limit, single-day loss > threshold, rapid equity decline (X% in Y days). *V: T*
- **REQ_S_KS_004** — Strategy-instability triggers SHALL include: persistent backtest degradation, walk-forward collapse, optimizer reward collapse, unstable regime variance. *V: T*
- **REQ_S_KS_005** — Execution-anomaly triggers SHALL include: repeated broker order rejection, abnormal slippage / spread expansion, missing or corrupted data feeds. *V: T*
- **REQ_S_KS_006** — System-integrity triggers SHALL include: risk-engine failure, validator no-response, registry corruption, anomalous meta-optimizer behavior. *V: T*
- **REQ_S_KS_007** — On KILL, the system SHALL: cancel pending orders, freeze new execution, disable auto-execution, freeze strategy updates, log a full state snapshot, alert the operator. *V: T, D*
- **REQ_S_KS_008** — DEGRADED mode SHALL: reduce position sizes by ≥ 50%, disable turbos, restrict to top-tier confidence trades, increase validation strictness, enforce extra risk buffer. *V: T*
- **REQ_S_KS_009** — Recovery from KILL SHALL require all of: drawdown back below threshold, system integrity restored, backtests stable, **manual operator confirmation**. *V: T, D*
- **REQ_S_KS_010** — Kill-switch conditions SHALL NOT be modifiable at runtime. *V: I, T*
- **REQ_S_KS_011** — No module SHALL execute trades while KILL is active. *V: T, A*
- **REQ_S_KS_012** — The system SHALL prefer stopping incorrectly over trading incorrectly when in doubt. *V: A, I*

---

## 5. Non-Functional Requirements — `REQ_NF`

- **REQ_NF_DET_001** — The backtest engine SHALL be fully deterministic given the same seed and inputs. *V: T*
- **REQ_NF_REP_001** — Strategy versions SHALL be reproducible from the registry (same inputs → same outputs). *V: T*
- **REQ_NF_AUD_001** — A full state snapshot SHALL be persisted on every kill-switch event. *V: T, D*
- **REQ_NF_TRC_001** — Every requirement SHALL be traceable to design (SDS), detailed design (SDD), code, and test. *V: I*
- **REQ_NF_DAT_001** — Once a `(symbol, timeframe, start, end)` tuple is cached by the historical-data adapter, subsequent backtests SHALL produce bit-identical results regardless of upstream Yahoo revisions; the cache is the system of record for replays (derives from REQ_F_DAT_004 / REQ_F_DAT_005, satisfies REQ_NF_DET_001 / REQ_NF_REP_001). *V: T*
- **REQ_NF_LIF_001** — Development SHALL follow the DO-178C-inspired phase-gated lifecycle (SRS → SDS → SDD → Test Plan → Implementation → Test Execution → Validation). *V: I*
- **REQ_NF_LIF_002** — Any change to an upstream artifact SHALL restart the lifecycle from the affected phase. *V: I*
- **REQ_NF_LOG_001** — All trades, kill-switch events, and meta-loop reports SHALL be logged with timestamps. *V: T*

---

## 6. Constraints — `REQ_C`

### 6.1 Tax model
- **REQ_C_TAX_001** — France CTO (PFU) 30% flat on realized gains and dividends SHALL be the **default** tax model and the single model required by the lifecycle's Phase-5 deliverable. CR-006 (Accepted 2026-05-14, design-only) opens this to a `TaxModel` Protocol so additional models (PEA, foreign tax-holiday) may be registered per account in Phase 6 (REQ_F_ACC_005); adding a model SHALL NOT amend or weaken the France-CTO contract. Out-of-scope models remain so until they reach the lifecycle through their own CR. *V: I*

### 6.2 Claude (LLM) role
- **REQ_C_CLA_001** — Claude SHALL be limited to: generating strategy candidates, refactoring logic, proposing filters/regime detection, explaining failures, **and (per CR-002) emitting structured `Hypothesis` objects with operator-readable rationales** (REQ_F_QNT_001). The outcome of every hypothesis SHALL come from the deterministic Python backtester (REQ_F_QNT_004), never from Claude — REQ_C_CLA_002's "Claude SHALL NOT simulate results" remains the load-bearing forbidden action. *V: I*
- **REQ_C_CLA_002** — Claude SHALL NOT: simulate results, bypass risk constraints, override the backtest engine, modify kill-switch conditions, or execute trades. *V: I, A*

### 6.3 Behavioral
- **REQ_C_BHV_001** — The system SHALL prefer stocks over turbos unless a strong, validated edge exists. *V: I*
- **REQ_C_BHV_002** — The system SHALL avoid overtrading, especially in early phases. *V: T*
- **REQ_C_BHV_003** — Marginal trades SHALL be auto-rejected. *V: T*
- **REQ_C_BHV_004** — The system SHALL prioritize survival over return. *V: A, I*
- **REQ_C_BHV_005** — Forbidden behaviors: aggressive leverage scaling after milestone, continuous risk increase, overfitting-driven optimization loops, kill-switch bypass, "all-in" trades. *V: I, T*

---

## 7. Acceptance / Output Requirements — `REQ_O`

- **REQ_O_001** — The repository SHALL deliver a runnable Python project with no pseudo-code and no missing modules. *V: D*
- **REQ_O_002** — `main.py` SHALL demonstrate end-to-end: connect (mock or selected broker adapter) → run screener → generate trades → apply phase logic → simulate portfolio → display after-tax results. *V: D*
- **REQ_O_003** — Starting capital, broker selection, and phase thresholds SHALL be read from configuration. *V: I, T*

---

## 8. Approval

This document is **APPROVED**. The Phase 1 → Phase 2 (SDS) gate is open. Per
`REQ_NF_LIF_002`, any change to a requirement after this point restarts the
lifecycle from the affected phase; new requirements are appended (never
renumbered) and re-approved.

| Date       | Reviewer       | Revision (git SHA)         | Outcome  |
|------------|----------------|----------------------------|----------|
| 2026-04-29 | Laurent Fazio  | 7424909 (main repo)        | Approved |
| 2026-04-30 | Laurent Fazio  | wiki against `72e38c0`     | Re-approved (XTB removed; reference adapter is `LocalBrokerAdapter`; live broker deferred) |
| 2026-05-08 | Laurent Fazio  | wiki against `44f63f0`     | Re-approved (CR-009 cascade: §3.15 added with REQ_F_DAT_001..010 introducing a backtest-only Yahoo Finance historical-data adapter with mandatory on-disk cache, Decimal-only at the boundary, and a panic guard against live-mode instantiation; REQ_NF_DAT_001 added to §5 pinning the cache as the system of record for replay determinism). No existing REQ ids were renumbered. The SRS gate to SDS reopens for the data-layer cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-08 | Laurent Fazio  | wiki against `a9b1c7d`     | Re-approved (CR-010 cascade: §3.16 added — Sector Rotation. New `REQ_F_SCT_001..007` introduce a Phase-5+ sector rotator under `wealth_ops/sector_rotator/`: regime-to-sector-tilt table (REQ_F_SCT_002), 60-day default holding period (REQ_F_SCT_003), whipsaw guard (REQ_F_SCT_004), screener-driven sector taxonomy with operator registration (REQ_F_SCT_005), one-rotation-per-quarter cap (REQ_F_SCT_006), provenance on every emitted proposal (REQ_F_SCT_007). Off by default for phases 1-4 (REQ_F_SCT_001) so it does not disturb the existing CoreStrategy / TacticalStrategy paths. `REQ_NF_SCT_001` pins replay determinism. No existing REQ ids renumbered. SRS gate to SDS reopens for the sector-rotation cascade only. |
| 2026-05-14 | Laurent Fazio  | wiki against `e9c80ff`     | Re-approved (CR-008 cascade: §3.17 added — Persistence Layer. New `REQ_F_PER_001..010` introduce a SQLite-backed persistence layer at `persistence/` (L2) covering portfolio / capital_flow / registry / KS snapshots / backtest results / trade rationales / sector-rotator HoldingState / fundamentals / hypotheses; one repository per aggregate root (REQ_F_PER_002); explicit transactions (REQ_F_PER_003); forward-only migrations with SHA-locked replay (REQ_F_PER_004); Decimal-as-TEXT + ISO-8601 datetimes at the boundary (REQ_F_PER_005); operator-token-authenticated registry promotion (REQ_F_PER_006 — folds in FEATURE_PROPOSAL B4); backtest-result archive keyed on (sha, config_hash, seed) (REQ_F_PER_007 — folds in B3); migration of `FileSnapshotSink` (REQ_F_PER_008); `account_id` columns on every aggregate ready for CR-006's Phase-6 code (REQ_F_PER_009); persistence-layer-only `sqlite3` import (REQ_F_PER_010). `REQ_NF_PER_001` pins write/read round-trip determinism. CR-006 / CR-001 / CR-004 / CR-002 design-only SRS amendments follow in subsequent commits. SRS gate to SDS reopens for the persistence cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-14 | Laurent Fazio  | wiki against `cfe748f`     | Re-approved (CR-006 cascade — design-only, code Phase 6: §3.18 added — Multi-Account Management. New `REQ_F_ACC_001..010` introduce an `Account` aggregate (REQ_F_ACC_001) owned by an `AccountRegistry` (REQ_F_ACC_002), with the single-account deployment preserved as the default backwards-compatible path (REQ_F_ACC_003 / REQ_NF_ACC_001); per-account phase resolution (REQ_F_ACC_004); a `TaxModel` Protocol that keeps France CTO as the canonical implementation while allowing additional models to be registered without amendment (REQ_F_ACC_005); per-account `RiskConfig` overlays floored by the phase-derived caps (REQ_F_ACC_006); a household-level `PortfolioGroup` read-only aggregator (REQ_F_ACC_007); cross-account single-asset concentration cap (REQ_F_ACC_008); household drawdown cap as an additional KS trigger (REQ_F_ACC_009); operator-token scoping — per-account for writes, household for reads (REQ_F_ACC_010). REQ_NF_ACC_001 pins backwards compatibility. §6.1 REQ_C_TAX_001 amended in-place to cite REQ_F_ACC_005 — France CTO remains the **default** tax model; additional models register through the Protocol without weakening the CTO contract. CR-006 is the second of five 2026-05-14 acceptances; CR-001 / CR-004 / CR-002 design-only SRS amendments follow in subsequent commits. SRS gate to SDS reopens for the multi-account cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `324f99f`     | Re-approved (CR-001 cascade — design-only, code Phase 6: §3.19 added — Remote Notification Channels. New `REQ_F_NOT_001..008` introduce a `NotificationChannel` Protocol with the closed payload union `{KillSwitchEvent, TradeApprovalRequest, Summary, AnomalyAlert, Error}` (REQ_F_NOT_001); pluggable channels via `config/notifications.yaml` with `LocalLogChannel` / `EmailNotificationChannel` / `WhatsAppNotificationChannel` bundled (REQ_F_NOT_002); KS-event delivery semantics preserved (REQ_F_NOT_003); a default-deny trade-approval gate interposed between per-account risk and order submission with configurable timeout (REQ_F_NOT_004); HMAC-signed approval responses extended with CR-006's `account_id` claim — raw tokens never persisted (REQ_F_NOT_005); scheduled digests with deterministic content (REQ_F_NOT_006); `AnomalyAlert` payloads for events short of a KS trip (REQ_F_NOT_007); multi-channel fan-out with per-channel retry mirroring REQ_SDD_ERR_005 (REQ_F_NOT_008). `REQ_NF_NOT_001` pins the trade-execution critical path off the notification fan-out (the approval gate is the only synchronous exception); `REQ_NF_NOT_002` pins digest determinism; `REQ_NF_NOT_003` pins privacy / minimum-necessary content + no-credential logging. CR-004 / CR-002 design-only SRS amendments follow in subsequent commits. SRS gate to SDS reopens for the notifications cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `44156b1`     | Re-approved (CR-004 cascade — design-only, code Phase 6: §3.20 added — Web Interface. New `REQ_F_WEB_001..010` introduce a stdlib-based `webui/` HTTP API (REQ_F_WEB_001) exposing account-scoped read endpoints for live state / summary / registry / backtest archive / ImprovementReport history (REQ_F_WEB_002), an offline backtest-invocation surface returning a job_id (REQ_F_WEB_003), and a single mutating endpoint — operator-token-gated registry promotion (REQ_F_WEB_004) — with no other write surface (REQ_F_WEB_007 import-graph audit forbids reaching `BrokerAdapter`). Authentication reuses `HmacOperatorTokenVerifier` extended with CR-006's account-id claim (REQ_F_WEB_005); mutations emit a CR-001 `AnomalyAlert` for remote notification (REQ_F_WEB_006); `Idempotency-Key` retries return the original response without re-executing (REQ_F_WEB_008); backtest jobs run asynchronously through `BacktestResultRepository` (REQ_F_WEB_009); the persistence layer is the single system of record — no parallel cache (REQ_F_WEB_010). `REQ_NF_WEB_001` pins the trade-execution critical path off the HTTP surface; `REQ_NF_WEB_002` pins read-response determinism for `(account_id, as_of)`. CR-002 design-only SRS amendment closes the batch next. SRS gate to SDS reopens for the web-UI cascade only. |
| 2026-05-15 | Laurent Fazio  | wiki against `799939b`     | Re-approved (CR-002 cascade — design-only, code Phase 6: §3.21 added — Quant Hypothesis Layer. New `REQ_F_QNT_001..006` introduce a `Hypothesis` frozen dataclass with PENDING / VALIDATED / REJECTED lifecycle persisted through CR-008's `HypothesisRepository` (REQ_F_QNT_001); a `HypothesisLibrary` append-only registry with operator-discretion compaction (REQ_F_QNT_002); a discipline that only VALIDATED hypotheses produce candidate strategies (REQ_F_QNT_003); a five-gate `HypothesisValidator` (structural / bounds / falsifiable / metric-alignment / dataset-sanity) with the closed `Err` category set `{hypothesis:structural, hypothesis:bounds, hypothesis:not_falsifiable, hypothesis:metric_mismatch, hypothesis:bad_window}` (REQ_F_QNT_004); an `ImprovementReport.hypothesis_ids` tuple so every shipped strategy traces back to at least one hypothesis (REQ_F_QNT_005); and an overfitting-aware extension to `StrategyMetrics` — `n_params` / `n_train_periods` / `information_coefficient` plus a parameter-to-data ratio reject gate and the Sharpe degrees-of-freedom adjustment (REQ_F_QNT_006). `REQ_NF_QNT_001` pins `strategy_lab/quant/` offline-only (no runtime import); `REQ_NF_QNT_002` pins hypothesis-result determinism. §6.2 REQ_C_CLA_001 amended in-place to cite CR-002's hypothesis-emitting role; REQ_C_CLA_002 "Claude SHALL NOT simulate results" remains load-bearing. CR-002 closes the design-only batch — the next batch is Phase-5 implementation for CR-011 / CR-013 / CR-014 / CR-015. SRS gate to SDS reopens for the quant-hypothesis cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `9ea3637`     | Re-approved (CR-005 cascade Phase 1 — full Phase-5 cascade, algorithmic core: §3.26 added — Portfolio Management. New `REQ_F_PMG_001..008` introduce a `portfolio_manager/` module with four proposal generators — `Rebalancer` (drift-from-target above a configurable band, default 5pp), `SectorRotatorFacade` (wraps CR-010's wealth_ops/sector_rotator/ — phase-gated TradeProposal conversion), `TaxHarvesterFacade` (wraps tax/harvest.py HarvestSuggestion → TradeProposal; silently drops stale suggestions for non-held instruments), and an attribution computer that decomposes equity by strategy / sector / class / region. Every proposal carries a `cadence` field (intraday | daily | weekly | monthly | quarterly) so the runtime scheduler fans them out at the right frequency; v1 defaults: rebalance monthly, sector quarterly (matches CR-010's max_rotations_per_quarter), tax-harvest monthly. The package is read-only with respect to Portfolio — generators consume immutable views; mutating writes go through the existing trade-execution path after risk approval. The Phase-5 deliverable ships the algorithmic core only; the strategies→portfolio_manager→risk runtime wiring is deferred to a Phase-6 follow-up alongside CR-006 multi-account. SRS gate to SDS reopens for the portfolio-management cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `0575943`     | Re-approved (CR-011 cascade Phase 1 — full Phase-5 cascade: §3.25 added — Currency Hedging. New `REQ_F_FXH_001..006` introduce a `wealth_ops/fx_hedger/` module with `FXExposureCalculator` + `FXHedger` + `FXHedgeLedger` + `FXForward` rows (REQ_F_FXH_001); per-currency exposure share computation against the base currency (REQ_F_FXH_002); threshold-gated proposals — `target_hedge_ratio × exposure` for currencies STRICTLY above `threshold_pct` (defaults: 5% / 80%, monthly rebalance) (REQ_F_FXH_003 / REQ_F_FXH_004); separate ledger — NO `InstrumentClass.FX` enum extension; append-only OPEN→CLOSED row lifecycle with deterministic mark formula `notional × (current_rate / entry_rate - 1)` (REQ_F_FXH_005); tax treatment under REQ_C_TAX_001 with distinct `realized_pnl_gross() / _after_tax()` accessors (REQ_F_FXH_006). `REQ_NF_FXH_001` pins deterministic hedge sizing — identical inputs ⇒ identical proposals. v1 ships in-memory; CR-008's `FXHedgeLedgerRepository` slot is the live-mode target. CR-011 closes the Phase-5 wealth-preservation hedging gap from CLAUDE.md. SRS gate to SDS reopens for the FX-hedger cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `6cd233b`     | Re-approved (CR-015 cascade Phase 1 — full Phase-5 cascade: §3.24 added — Trade Rationale Audit Trail. New `REQ_F_RAT_001..005` introduce a `TradeRationale` frozen dataclass paired one-for-one with every emitted `Trade` (REQ_F_RAT_001); fixed shape — trade_id / strategy_id / strategy_version / signal_reason / risk_approval (gate→verdict mapping) / tax_gate_decision / improvement_report_id / decided_at; trade_id + strategy_id non-empty, other strings allowed-empty (REQ_F_RAT_002); audit-immutable — no rewrite-after-emit (REQ_F_RAT_003); `BacktestResult.rationales` tuple field aligned to `trades` + `Analytics.rationale_for(trade_id)` lookup; live-mode persistence joins via CR-008's `TradeRationaleRepository` slot (REQ_F_RAT_004); `improvement_report_id` empty when hand-curated; comma-joined sorted hypothesis_ids tuple for CR-002 multi-hypothesis cycles (REQ_F_RAT_005). CR-015 closes the Phase-5 audit-trail gap so Phase-6 deployments have structured triage data; v1 is in-memory on `BacktestResult` (the live-mode SQLite path follows CR-008's existing repository pattern). SRS gate to SDS reopens for the rationale cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against the latest CR-013 SRS commit (`92f909f` chronologically follows this row) | Re-approved (CR-014 cascade Phase 1 — full Phase-5 cascade: §3.23 added — Fundamentals Provider. New `REQ_F_FND_001..005` introduce a `CSVFundamentalsProvider` reading `data/seed_fundamentals.csv` at construction with the documented column set; `Decimal`-only at the boundary; `as_of_date` field with `max_age_days` default 547 (18 months); `CompositeFundamentalsProvider` chains 2+ Protocol implementations and returns the LAST `Err` so the operator sees the most-specific error; CSV is system-of-record (same CSV ⇒ same screener output). `REQ_NF_FND_001` pins the loaded snapshot as frozen — `refresh()` is the only mutation hook. CR-014 unblocks the first credible Phase-5 dividend-aristocrat backtest (yfinance OHLCV + CSV fundamentals + simulated dividends). SRS gate to SDS reopens for the fundamentals cascade only — all prior groups remain at their previously-approved revisions. |
| 2026-05-15 | Laurent Fazio  | wiki against `8c4bcc7`     | Re-approved (CR-013 cascade Phase 1 — full Phase-5 cascade: §3.22 added — Regime Detection. New `REQ_F_RGM_001..006` introduce a canonical `RegimeDetector.evaluate(bars) -> MarketRegime` (REQ_F_RGM_001) using the MA-crossover + vol-band rule (REQ_F_RGM_002: MA50/MA200 + 60-period vol; BULL / BEAR / SIDEWAYS / HIGH_VOL); the strict tie-break order `HIGH_VOL > BEAR > BULL > SIDEWAYS` is observable as a documented constant (REQ_F_RGM_003); a `TransitionTracker` emits `TransitionEvent` only after `confirmation_periods` consecutive same-regime observations (REQ_F_RGM_004); a confirmed transition raises a `KillSwitchTrigger(STRATEGY, "regime_transition", severity=DEGRADED)` through the existing `SafetyLayer.raise_trigger` Protocol — no Protocol changes; KILL reserved for irrecoverable per REQ_S_KS_002 (REQ_F_RGM_005); `RegimeConfig` is loaded once and frozen, with a default synthetic "EU equity composite" bar source so v1 needs no extra data dependency (REQ_F_RGM_006). `REQ_NF_RGM_001` pins replay determinism — identical bar history + config produces identical regime; transition events round-trip bit-identically through CR-008 (REQ_NF_PER_001 family). CR-013 unblocks CR-010's sector rotator runtime regime input (previously dead-on-arrival) and provides the structured-products admission gate (REQ_F_STP_003 / REQ_F_STP_004) with a live source. SRS gate to SDS reopens for the regime cascade only — all prior groups remain at their previously-approved revisions. |
