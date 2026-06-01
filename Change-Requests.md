# Change Requests

This page tracks proposed evolutions of the trading-bot system that have
**not yet entered the lifecycle**. Every approved artifact (SRS, SDS,
SDD, Test Plan) is locked at a specific commit; new functional ideas
sit here as **Change Requests (CRs)** until the operator decides to
admit one into Phase 1 (SRS amendment), at which point the change
cascades through the lifecycle per `REQ_NF_LIF_002`.

## CR Lifecycle

```
Proposed → Accepted → In-Progress → Done
       ↘  Deferred                ↗
       ↘  Rejected
```

- **Proposed** — Recorded here; awaiting operator triage.
- **Accepted** — Operator agreed to admit; SRS amendment is queued.
  This row stays in the log until the SRS amendment lands; new REQ
  ids are then tracked in the main traceability matrix.
- **In-Progress** — SRS amendment merged with re-approval; SDS / SDD
  / Test-Plan / code work proceeds normally under the lifecycle gate
  rules.
- **Done** — All four lifecycle artifacts re-approved and the code +
  tests reach `TEST` status in `docs/traceability.csv`.
- **Deferred** — Acknowledged but parked; revisit on a stated date or
  after a stated milestone.
- **Rejected** — Out of scope; documented reason.

## Format

Each CR uses this template:

```
### CR-NNN — Short title
*Status:* Proposed | Accepted | In-Progress | Done | Deferred | Rejected
*Proposed:* YYYY-MM-DD by <name>
*Last update:* YYYY-MM-DD
*Related approved REQs:* REQ_xxx, REQ_yyy
*Tentative new REQ ids (pending acceptance):* REQ_F_NEW_001, REQ_F_NEW_002

#### Motivation
Why this evolution is desired; concrete operator pain points or risks
the current system does not address.

#### Scope
What the change introduces (modules, data flows, interfaces).

#### Affected artifacts
- SRS: ...
- SDS: ...
- SDD: ...
- Test Plan: ...
- Code modules: ...

#### Open questions
List of things to resolve before acceptance.

#### Notes / discussion
Free-form decision log.
```

CR ids are immutable once assigned. A rejected CR keeps its number; a
follow-up that supersedes it gets a new number with a back-reference.

---

## CR-001 — Remote notification channels (email, WhatsApp, ...)

*Status:* **In-Progress (Phase A implementation landed; Phase B follow-up pending)**
*Proposed:* 2026-05-02 by Laurent Fazio
*Accepted:* 2026-05-14 by Laurent Fazio (design-only — implementation deferred to Phase 6)
*Lifecycle gates re-approved:* SRS @ `a243820`, SDS @ `8738c04`, SDD @ `ba3db40`, Test Plan @ `c803b82` (all 2026-05-15)
*Last update:* 2026-05-16
*Related approved REQs:* REQ_S_KS_007 (KS alert action), REQ_SDS_INT_003
(`AlertChannel` Protocol — KS-scoped today), REQ_SDD_ERR_005 (alert
retry policy), REQ_C_BHV_004 (survival > return — operator approval
is a survival mechanism)
*Tentative new REQ ids (pending acceptance):* `REQ_F_NOT_001` through
`REQ_F_NOT_008` plus matching `REQ_SDS_NOT_*`, `REQ_SDD_NOT_*`,
`REQ_TP_NOT_*` cascades.

### Motivation

The operator needs remote awareness of, and remote control over, a
running trading-bot deployment. The current system has an
`AlertChannel` Protocol scoped to kill-switch state transitions
(REQ_SDS_INT_003 in the approved SDS); it does not cover:

1. **Trade approval requests.** Marginal-but-not-rejected proposals
   above a configurable risk threshold should pause for explicit
   operator approval before execution, with a default-deny timeout.
   This is a softer form of the kill switch — a per-trade gate the
   operator drives remotely.
2. **Routine summaries.** Daily / weekly equity-curve snapshots,
   exposure reports, top winners / losers, pending milestones,
   and meta-loop `ImprovementReport` digests delivered to the
   operator without them having to log into a dashboard.
3. **Anomalies short of a kill-switch trip.** Degraded-mode entries,
   broker-rejection-rate spikes, validator slow-paths, etc.
4. **Multi-channel delivery.** Email is appropriate for digests;
   instant-messaging (WhatsApp / Signal / Telegram) is appropriate
   for time-sensitive approvals; SMS is a fallback for critical
   alerts when other channels are degraded. The system needs a
   pluggable channel registry rather than hard-coding one transport.

The shared theme: bring the operator into the loop for high-stakes
decisions without forcing them to monitor the system continuously.

### Scope

A new layer-3 module `notifications/` with:

- **`NotificationChannel` Protocol** (extends or replaces the
  KS-scoped `AlertChannel`) carrying typed payloads:
  `KillSwitchEvent`, `TradeApprovalRequest`, `Summary`, `AnomalyAlert`,
  `Error`. Each channel implements `deliver(payload) -> Result`.
- **Concrete adapters** (initial set, all configurable, all optional):
  - `EmailNotificationChannel` (SMTP-based; pure stdlib + secrets
    from `.env`).
  - `WhatsAppNotificationChannel` (via a WhatsApp Business / Cloud
    API; requires a credential block).
  - `LocalLogChannel` — always-available fallback that writes
    structured JSON-lines to disk; the conformance baseline for the
    Protocol (REQ_SDD_TST_001-style).
- **Approval flow** in `notifications/approval.py`:
  - `ApprovalGate` interposed between the risk engine and execution.
  - For trade proposals where `expected_loss > approval_threshold`,
    emit a `TradeApprovalRequest` to all configured channels and
    block until either an `ApprovalResponse` arrives (via inbound
    webhook / polled inbox / signed token) or `timeout` elapses.
  - Default-deny on timeout — fail closed (REQ_C_BHV_004).
  - Approvals signed by an `OperatorToken` analogous to the
    KS-recovery flow (REQ_S_KS_009).
- **Summary publisher** in `notifications/digest.py`:
  - Schedules: daily, weekly, monthly.
  - Content: equity-curve snapshot (after-tax), exposure, top
    realizations, pending milestones, last cycle's
    `ImprovementReport`.
- **Inbound channel for approvals**: a small webhook server (HTTP)
  or a polled mailbox; provider-specific. Out of scope for the
  initial CR but called out so the SRS amendment captures it.

The existing `AlertChannel` becomes a special case of
`NotificationChannel` (or is renamed); the migration plan goes in the
SRS amendment.

### Affected artifacts

- **SRS** — new functional group `REQ_F_NOT` (channel interface,
  channel selection in config, KS-event delivery,
  trade-approval-request delivery, default-deny timeout,
  per-payload type contract, daily/weekly summary delivery,
  multi-channel fan-out + retry); new constraints (channel failures
  never block trading; channels are configurable, not hardcoded).
  Tentative count: ~8 functional + ~3 NF (audit, determinism on
  digest content, retry/backoff).
- **SDS** — new module `notifications/` in §3 layout with
  Protocol-only public surface; new flows in §5 (approval flow,
  digest flow); new entries in `REQ_SDS_NOT_*` for design choices
  (channel-selection-by-config, default-deny on timeout, fan-out
  semantics, signed `OperatorToken` reuse).
- **SDD** — `REQ_SDD_NOT_*` group covering: payload types
  (`KillSwitchEvent` / `TradeApprovalRequest` / `Summary` /
  `AnomalyAlert` / `Error`), ApprovalGate state machine, digest
  schedule, retry/backoff (mirrors REQ_SDD_ERR_005), token-signing
  algorithm, inbound webhook interface (deferred sub-section).
- **Test Plan** — `TC_NOT_*` group: channel conformance suite,
  approval timeout fail-closed test, multi-channel fan-out, retry,
  digest reproducibility on a seeded clock + portfolio state,
  signing/verification of approval tokens.
- **Code modules**:
  - `trading_system/notifications/{__init__, channel, payloads,
    approval, digest, channels/{email, whatsapp, local_log}}`
  - Wiring from `safety/alert_system.py` to the broader channel set.
  - New configuration file `config/notifications.yaml` (the
    9th YAML — REQ_SDS_CFG_001 needs amendment to "nine YAMLs").

### Open questions

1. **Single Protocol or two?** Keep `AlertChannel` for KS only and add
   a separate `NotificationChannel` for the broader use, or unify
   under one Protocol with a payload tag? Trade-off: one Protocol
   simplifies the channel registry; two Protocols give the
   safety-critical path a narrower contract that's easier to audit.
2. **Approval inbound channel.** WhatsApp Cloud API supports
   webhooks; email replies require IMAP polling and reply parsing.
   Phase the approval inbound to "v2" if it complicates the initial
   delivery?
3. **Threshold definition for "high-risk trade".** Is it
   `expected_loss > k × max_drawdown × equity` (volume-scaled)? Or
   simpler: `size_pct_of_capital > X`? Or per-phase configurable?
4. **Operator token ergonomics.** A 30-char hex token in a WhatsApp
   message is friction; reuse the KS-recovery token format or
   introduce a per-trade short code?
5. **Privacy / compliance.** Email and WhatsApp payloads contain
   trade rationale, which leaks strategy details. Encryption at
   rest (in the inbox) and minimum-necessary content are open
   questions.
6. **Cost model.** WhatsApp Cloud API has per-conversation pricing.
   The system must rate-limit summaries to avoid surprise bills.

### Notes / discussion

(2026-05-02, Laurent) Initial proposal. Awaiting operator triage.
Acceptance opens an SRS amendment with the cascade outlined above.
The KS-alert path keeps working through the existing `AlertChannel`
until the migration plan is locked.

**2026-05-14 — Accepted (design-only).** Operator decision: design
cascade (SRS → SDS → SDD → Test Plan) lands now; code is held back
to Phase 6. Cascade ordering in the wider batch is
CR-008 → CR-006 → CR-001 → CR-004 → CR-002, so CR-006's
multi-account SRS reshapes the auth-token surface before CR-001's
SRS amendment is written. Once Phase 6 opens, this CR will move to
`In-Progress` and code will follow.

**2026-05-15 — Design cascade complete.** Four wiki commits
landed on top of CR-006's design-cascade closeout:
- **SRS** @ wiki `a243820` — §3.19 added; new
  `REQ_F_NOT_001..008` introduce the `NotificationChannel`
  Protocol with the closed payload union
  `{KillSwitchEvent, TradeApprovalRequest, Summary,
  AnomalyAlert, Error}`, pluggable channels via
  `config/notifications.yaml` (9th YAML), a default-deny
  trade-approval gate, HMAC-signed approval responses extended
  with CR-006's `account_id` claim (raw tokens never persisted),
  scheduled digests (daily / weekly / monthly), anomaly alerts
  short of a KS trip, and multi-channel fan-out with retry.
  `REQ_NF_NOT_001..003` pin the non-critical-path invariant,
  digest determinism, and the minimum-necessary / no-credential-
  logging contract.
- **SDS** @ wiki `8738c04` — §3.24 added; `notifications/` at L3
  with sub-components `channel` / `payloads` / `approval` /
  `digest` / `fanout` / `channels/{local_log, email, whatsapp}`.
  `AlertChannel` becomes a narrowed sub-Protocol so the safety
  layer keeps its tight contract. New `REQ_SDS_NOT_001..004`
  pin: L3 placement; evaluation order per-account risk →
  approval (only if expected_loss > threshold) → cross-account
  risk → submit; approval reuses `HmacOperatorTokenVerifier`
  with the CR-006 account-id claim; fan-out is parallel with
  sorted observation and per-channel exponential-backoff retry.
- **SDD** @ wiki `ba3db40` — §11.8 added with Python pseudo-code
  for every sub-component, plus the bundled adapter trio. New
  `REQ_SDD_NOT_001..008` pin: frozen-dataclass payloads + closed
  `Err` set; gate skips low-stakes proposals; verify uses the
  request's `account_id` and rejects share existing categories
  (`registry:token_invalid` / `notifications:approval_*`); fan-
  out parallel + sorted + backoff + structured per-channel logs;
  canonical digest serialisation pins byte-identical
  determinism; anomaly emitters live with their observed
  subsystem and never trigger a KS transition; credentials via
  env-variable names (never resolved values in logs);
  `LocalLogChannel` is the always-available conformance
  baseline; the new `config/notifications.yaml` is loaded once
  and frozen (absent file ⇒ single `LocalLog` default).
- **Test Plan** @ wiki `c803b82` — §3.15d added; 10 new TCs
  (TC_NOT_001..010) covering Protocol conformance, KS legacy
  backwards-compat, default-deny on timeout, account-id-claim
  mismatch, audit row stores SHA-256(token), digest
  determinism, fan-out retry, channel-failure-never-blocks-
  trading, anomaly alert wiring, and privacy / credential
  safety.

23 new design REQs (`REQ_F_NOT_001..008`, `REQ_NF_NOT_001..003`,
`REQ_SDS_NOT_001..004`, `REQ_SDD_NOT_001..008`) land at status
`TP`. They advance to CODE / TEST when CR-001 Phase-6
implementation lands. CR-001 inherits CR-006's account-aware
operator-token surface (REQ_SDD_ACC_007) and CR-008's persistence
audit pattern (REQ_F_PER_006). No Phase-5 code change is
required.

CR-004 (web UI) cascade follows next; CR-002 (quant hypothesis
layer) closes out the design-only batch.

---

## CR-002 — Quant hypothesis layer

*Status:* **In-Progress (Phase A implementation landed; Phase B follow-up pending)**
*Proposed:* 2026-05-05 by Laurent Fazio
*Accepted:* 2026-05-14 by Laurent Fazio (design-only — implementation deferred to Phase 6; includes the 2026-05-14 validator + overfitting amendments below)
*Lifecycle gates re-approved:* SRS @ `88f9569`, SDS @ `222c83c`, SDD @ `8b78c4a`, Test Plan @ `de0470d` (all 2026-05-15)
*Last update:* 2026-05-16
*Related approved REQs:* REQ_F_MTO_001 (bounded research engine — Claude
proposes strategy candidates, Python tests them), REQ_F_MTO_002 (8-step
pipeline), REQ_F_MTO_003 (scoring), REQ_F_MTO_004 (walk-forward gate),
REQ_F_MTO_006 (safe self-improvement), REQ_C_CLA_001 (Claude allowed
actions), REQ_C_CLA_002 (Claude forbidden actions — must not simulate
results), REQ_SDS_MOD_014 (`strategy_lab/` is offline; runtime imports
only `registry/`)
*Tentative new REQ ids (pending acceptance):* `REQ_F_QNT_001` through
`REQ_F_QNT_006` plus matching `REQ_SDS_QNT_*`, `REQ_SDD_QNT_*`,
`REQ_TP_QNT_*` cascades.

### Motivation

The current `strategy_lab/` design (REQ_F_MTO_001..008) is implicit
about how Claude *arrives* at a candidate strategy: the generator
"proposes parameter / logic / filter / regime tweaks" with no
intermediate artifact between operator intent and the deterministic
backtest. This CR formalizes a **hypothesis layer**:

1. The operator (or a scheduled trigger) supplies a research question
   ("does the dividend yield band shift between 4-7 % outperform 3-7 %
   in low-vol regimes after tax?").
2. Claude produces one or more **structured hypotheses** — explicit
   statements with: a falsifiable claim, the dataset / window the
   claim applies to, the success metric, and an operator-readable
   rationale.
3. The backtest engine consumes each hypothesis as a parameterized
   experiment, runs deterministic simulation, and produces a
   pass/fail result the next pipeline stage can score.

This narrows the gap between qualitative reasoning (Claude's strength)
and quantitative validation (Python's strength), and gives the
operator an auditable trail: every accepted strategy traces back to a
specific hypothesis with a recorded rationale and outcome.

### Scope

A new `strategy_lab/quant/` sub-package with:

- `hypothesis.py` — `Hypothesis` frozen dataclass: id, claim,
  falsification criterion, dataset window, metric, expected
  direction (positive / negative / two-tailed), operator rationale.
- `library.py` — `HypothesisLibrary` registry of accepted /
  rejected / pending hypotheses, persisted alongside the existing
  strategy registry.
- Generator extension: Claude emits `Hypothesis` objects first, then
  the existing strategy generator turns *accepted* hypotheses into
  candidate strategies.
- Backtest harness extension: a hypothesis-mode runner that reports
  `HypothesisResult` (pass / fail / inconclusive with confidence
  band) instead of just metrics.
- Reporting: each `ImprovementReport` (REQ_F_MTO_007) gains a
  `hypothesis_id` link so an accepted strategy can always be traced
  back to its driving hypothesis.

The quant layer is offline-only (matches the existing meta-loop
boundary — REQ_SDS_MOD_014 / REQ_SDS_FLO_004); the runtime never
imports `strategy_lab/quant/`.

### Affected artifacts

- **SRS** — new functional group `REQ_F_QNT` (hypothesis lifecycle
  states; falsification criterion mandatory; rationale persisted;
  acceptance gate before strategy generation; one `ImprovementReport`
  per hypothesis cycle); a constraint refining `REQ_C_CLA_001` —
  Claude may produce hypotheses *and* rationales, but never
  outcomes.
- **SDS** — `strategy_lab/quant/` module added in §3.17, slotted
  into the 8-step pipeline (REQ_F_MTO_002) as a step-zero **propose
  hypotheses** before the existing **generate strategy variants**.
- **SDD** — algorithm and data-structure detail for `Hypothesis`,
  `HypothesisResult`, `HypothesisLibrary`, the hypothesis-to-
  candidate mapping, and confidence-band computation.
- **Test Plan** — TC group covering hypothesis construction,
  acceptance/rejection persistence, link integrity to
  `ImprovementReport`, and a meta-test that every shipped strategy
  in the registry has a non-empty `hypothesis_id`.
- **Code modules**: `trading_system/strategy_lab/quant/{__init__,
  hypothesis, library, runner, generator_v2}.py`; backtest harness
  hook in `backtesting/`.

### Open questions

1. **Acceptance gate.** Should hypotheses run against a *paper*
   pre-screen (cheap, ~1 s) before being admitted to the full
   walk-forward, or is the existing risk-guard sufficient?
2. **Library size.** The hypothesis library grows monotonically;
   need a retention policy (e.g., compaction after N years or after
   a rejection cluster).
3. **Multi-hypothesis cycles.** A single ImprovementReport could
   reference multiple hypotheses if combined into one strategy;
   field shape: scalar id vs. tuple of ids?

### Notes / discussion

(2026-05-05, Laurent) Initial proposal. Closely related to CR-001
(notifications): an accepted hypothesis-derived strategy is exactly
the kind of event the operator would want pushed to a remote channel
for review.

**2026-05-14 — Scope amendment (pre-acceptance).** Two additions
surfaced from the FEATURE_PROPOSAL.md gap audit:

1. **Hypothesis Validator (pre-backtest gate).** Claude can
   hallucinate (e.g., `"4,000% dividend yield beats market"`). A
   thin `HypothesisValidator` runs *before* the backtester and
   rejects with `Err("hypothesis:bounds:<field>")` / `"hypothesis:
   not_falsifiable"` / `"hypothesis:metric_mismatch"` / `"hypothesis:
   bad_window"`. Five gates: structural (required fields present),
   bounds (parameters in plausible ranges), falsifiable (criterion
   is testable), metric alignment (claim matches test metric),
   dataset sanity (window vs strategy timescale). Validator
   rejection short-circuits the backtest entirely — the operator
   sees the refinement reason in `ImprovementReport.rejection_reasons`.

2. **Overfitting-aware scoring (FEATURE_PROPOSAL B7).** The
   strategy-lab evaluator already carries a
   `parameter_sensitivity` field on `StrategyMetrics` but it's
   hand-set to a neutral default. The hypothesis layer is the
   natural seam for an automated overfitting check: the
   validator's "metric_alignment" + "bad_window" gates absorb the
   most common abuses, and the evaluator adds:
   - **Parameter-to-data ratio** — reject if `n_params /
     n_train_periods > 1/10`.
   - **Degrees-of-freedom adjustment** to Sharpe —
     `adjusted_sharpe = sharpe / sqrt(1 + 0.5 * (n_params /
     n_train_periods))`.
   - **Information coefficient (IC)** between train and OOS
     metrics; low IC ⇒ high overfitting risk.

Both extensions stay within CR-002's scope; no separate CR needed.
The hypothesis library states become PENDING (validated, awaiting
backtest) → VALIDATED (passed) → REJECTED (failed). Adds light
plumbing in `strategy_lab/` but no new SRS / SDS / SDD top-level
amendments beyond the existing CR-002 surface — the validator and
overfitting gates are SDD-level additions to be specified during
the SDD slice.

**2026-05-14 — Accepted (design-only).** Operator decision: design
cascade (SRS → SDS → SDD → Test Plan) lands now; code is held
back to Phase 6. The hypothesis library shape, the validator's
five-gate set, and the overfitting-detection triplet all freeze
during the SDS / SDD slice so the Phase-6 implementation has zero
design surface to relitigate. Cascade ordering in the wider batch
puts CR-002 last (CR-008 → CR-006 → CR-001 → CR-004 → CR-002);
this CR is functionally independent of the others, so its design
slice is unblocked the moment the other four design slices land.

**2026-05-15 — Design cascade complete.** Four wiki commits closed
out the design-only batch:
- **SRS** @ wiki `88f9569` — §3.21 added; new `REQ_F_QNT_001..006`
  introduce the `Hypothesis` frozen dataclass with PENDING /
  VALIDATED / REJECTED lifecycle, the `HypothesisLibrary` append-
  only registry over CR-008's `HypothesisRepository`, the
  validator's five-gate set with the closed `Err` category set
  `{hypothesis:structural, hypothesis:bounds, hypothesis:
  not_falsifiable, hypothesis:metric_mismatch, hypothesis:
  bad_window}`, the `ImprovementReport.hypothesis_ids` traceability
  field, and the overfitting-aware `StrategyMetrics` extension
  (`n_params`, `n_train_periods`, `information_coefficient` +
  parameter-to-data ratio gate + adjusted Sharpe). `REQ_NF_QNT_001`
  pins offline-only; `REQ_NF_QNT_002` pins determinism. §6.2
  `REQ_C_CLA_001` amended to cite CR-002's hypothesis-emitting role.
- **SDS** @ wiki `222c83c` — §3.26 added; `strategy_lab/quant/` at
  L6 inside `strategy_lab/` so it inherits the existing offline-only
  boundary. Sub-components: `hypothesis`, `library`, `validator`,
  `runner`, `generator_v2` (legacy generator behind a config flag
  during migration), `overfitting`. 11th YAML `config/quant.yaml`
  (bounds table + parameter-to-data ratio + IC floor +
  metric_vocabulary). New `REQ_SDS_QNT_001..004`.
- **SDD** @ wiki `8b78c4a` — §11.10 added with Python pseudo-code:
  `Hypothesis` + `HypothesisState` StrEnum + `HypothesisResult`,
  `HypothesisValidator.validate(h)` (five gates strict order +
  first-fail short-circuit), `HypothesisLibrary` over CR-008
  `HypothesisRepository` (rejects revert-to-PENDING + duplicate
  ids; deterministic created_at ASC iteration), `HypothesisRunner`
  (validator → backtester → evaluator → state transition +
  CR-001 `AnomalyAlert` on rejection), `overfitting` helpers
  (Decimal('Infinity') for degenerate inputs; Decimal.sqrt for
  adjusted Sharpe; Pearson IC). New `REQ_SDD_QNT_001..008` in
  §13.20 including the optimizer gate ordering, the new
  `registry:no_hypothesis_link` Err category for promotions, and
  the offline-only import-graph audit.
- **Test Plan** @ wiki `de0470d` — §3.15f added with 10 new TCs
  (TC_QNT_001..010): construction validation, validator gate
  ordering + closed Err set, library state machine rejections,
  deterministic reads, runner orchestration, overfitting-helper
  edge cases, optimizer gate ordering with unchanged
  REQ_F_MTO_003 weights, registry-promotion rejection for
  hypothesis-less reports, offline-only AST audit.

20 new design REQs (`REQ_F_QNT_001..006`, `REQ_NF_QNT_001..002`,
`REQ_SDS_QNT_001..004`, `REQ_SDD_QNT_001..008`) land at status
`TP`. They advance to CODE / TEST when CR-002 Phase-6
implementation lands. CR-002 inherits CR-008's
`HypothesisRepository` slot, CR-001's `AnomalyAlert` fan-out
(rejected-hypothesis notifications), and CR-006's account-aware
audit pattern. No Phase-5 code change is required.

**The design-only batch is closed.** Phase-5 implementation queue
opens next: CR-013 (regime detector) → CR-014 (fundamentals
provider) → CR-015 (trade rationale audit trail) → CR-011
(currency hedging).

**2026-05-16 — Phase A implementation landed.** First-pass code
delivers the algorithmic core for CR-002:

- `trading_system/strategy_lab/quant/hypothesis.py` — `Hypothesis`
  frozen dataclass with `__post_init__` invariants; `HypothesisState`
  + `Direction` StrEnums; `DatasetWindow` with positive-duration +
  non-empty-frequency invariants; `HypothesisResult` enforces the
  outcome/rejection_reason pairing (REQ_F_QNT_001).
- `trading_system/strategy_lab/quant/validator.py` — five-gate
  `HypothesisValidator` in strict order: structural (placeholder
  rejection: `tbd` / `lorem` / `???`) → bounds (extracts numeric
  literals from the claim and checks against the operator-configured
  `bounds_table` — defaults cover sharpe / adjusted_sharpe /
  net_after_tax_return / max_drawdown / IC / stability / turnover) →
  falsifiable (heuristic check for inequality tokens or comparison
  prepositions) → metric_alignment (claim mentions the metric or
  one of the documented synonyms; metric is in `metric_vocabulary`)
  → dataset_sanity (window ends ≤ now; intraday vs daily minimum
  duration). First-fail short-circuit (REQ_F_QNT_004 / REQ_SDS_QNT_002).
  Closed `Err` category set per REQ_SDD_QNT_002.
- `trading_system/strategy_lab/quant/library.py` — `HypothesisLibrary`
  over a `HypothesisStore` Protocol; v1 ships `InMemoryHypothesisStore`
  (the CR-008 SQLite repository follows the same Protocol in Phase B).
  Append-only with a separate `TransitionRecord` audit log; the
  original Hypothesis row stays canonical. State transitions reject
  revert-to-PENDING + empty reason + unknown id with categorised
  Errs. Iteration sorted by `(created_at, id)` for replay
  determinism (REQ_NF_QNT_002).
- `trading_system/strategy_lab/quant/overfitting.py` — pure functions
  with documented degeneracy handling: `parameter_to_data_ratio`
  returns `Decimal("Infinity")` when `n_train_periods <= 0`;
  `adjusted_sharpe` short-circuits to `Decimal("0")` on infinite
  ratio so consumers don't see NaN; `information_coefficient`
  returns `Decimal("0")` on zero-variance vectors (the degenerate
  meta-loop "no signal" case); `overfitting_gate` with
  `DEFAULT_RATIO_MAX=0.10` / `DEFAULT_IC_FLOOR=0.30`.
- `trading_system/strategy_lab/quant/runner.py` — `HypothesisRunner`
  with `BacktesterAdapter` + `EvaluatorAdapter` Protocols (the
  existing `strategy_lab.backtester` wires in via a Phase-B
  wrapper). `DefaultEvaluator` ships the overfitting gate +
  Direction-check decision. Validator rejection short-circuits
  before invoking the backtester (REQ_SDS_QNT_002).
- `StrategyMetrics` extended with three new fields: `n_params`,
  `n_train_periods`, `information_coefficient`. Defaults preserve
  backwards-compat with every existing call site
  (REQ_F_QNT_006 surfaces a stricter "do not ship" verdict on
  callers that don't fill in the new fields, because the default
  `n_train_periods=0` makes the ratio infinite).

75 quant tests; full suite 1405 passed. 16 of 20 QNT REQs reach
TEST: `REQ_F_QNT_001..004`, `REQ_F_QNT_006`, `REQ_NF_QNT_001..002`,
`REQ_SDS_QNT_001..004`, `REQ_SDD_QNT_001..005`. Offline-only
invariant (REQ_NF_QNT_001) enforced by a structural test that AST-walks
every `.py` under `trading_system/` and asserts no module outside
`strategy_lab/` imports `strategy_lab.quant`.

**Phase B still pending** (4 REQs at TP/CODE):
- `ImprovementReport.hypothesis_ids: tuple[HypothesisId, ...]`
  field (REQ_F_QNT_005 / REQ_SDD_QNT_007) — touches
  `strategy_lab.optimizer` + the registry promotion path.
- Optimizer integration — `adjusted_sharpe` substituted into the
  REQ_F_MTO_003 score with unchanged 0.4/0.3/0.2/0.1 weights
  (REQ_SDD_QNT_006).
- `config/quant.yaml` 11th YAML loader (REQ_SDD_QNT_008).
- `loop_controller.cycle` step-0 hook draining PENDING hypotheses
  through the runner.
- CR-001 `AnomalyAlert` wiring on REJECTED transitions
  (waiting on CR-001 implementation).
- `persistence/migrations/0004_quant.sql` + SQLite
  `HypothesisRepository` (CR-008 follow-up; the Protocol surface
  in `library.py` is the drop-in target).

---

## CR-003 — News-feed secondary signal

*Status:* **Deferred**
*Proposed:* 2026-05-05 by Laurent Fazio
*Deferred:* 2026-05-16 by Laurent Fazio (held until after CR-007 / CR-012 design cascades land; news-feed adapter is a Phase-7 candidate and the secondary-signal coupling can settle once Monte Carlo + hedge overlay define the broader Phase-6/7 surface)
*Last update:* 2026-05-16
*Related approved REQs:* REQ_F_STR_002 (tactical strategy — trend /
breakout / pullback today), REQ_SDS_INT_002 (`MarketDataProvider`
interface), REQ_F_RSK_005 (risk-engine inputs feed the kill switch on
inconsistent outputs)
*Tentative new REQ ids (pending acceptance):* `REQ_F_NWS_001` through
`REQ_F_NWS_005` plus `REQ_SDS_NWS_*`, `REQ_SDD_NWS_*`, `REQ_TP_NWS_*`.

### Motivation

The tactical strategy (REQ_F_STR_002) currently uses price-only
signals: trend, breakout, pullback. A secondary low-frequency signal
from a news feed (earnings releases, regulatory events, sector
upgrades / downgrades) could:

- **Suppress** trades into known event windows (the ~10 minutes
  around an earnings release is a coin-flip for tactical entries).
- **Boost** signals corroborated by news sentiment (a breakout
  confirmed by a sector upgrade is a higher-conviction trade).
- **Trip** a temporary degraded mode on a major macro event
  (central-bank rate decision, geopolitical shock).

The signal is *secondary* by design — it never overrides price-based
gates, only refines them.

### Scope

A new `data/news/` sub-package:

- `NewsItem` frozen dataclass — at, instrument id (or sector / index),
  headline, sentiment score in `[-1, 1]`, source, weight.
- `NewsFeedProvider` Protocol — `items(instrument, start, end)`
  returning a deterministic list (caller-side seeded for tests).
- `MockNewsFeedProvider` for the lifecycle's reference baseline.
- Tactical strategy extension — a `news_filter` config block that
  declares (a) suppression windows around named event types, (b)
  sentiment thresholds for boost / suppress, (c) a hard "no trade
  during event" mode.

Live providers (Bloomberg, Reuters, RSS aggregators) are deferred
behind the Protocol same as live brokers.

### Affected artifacts

- **SRS** — new `REQ_F_NWS` group (provider Protocol; sentiment
  score range; deterministic for backtests; suppression overrides
  proposals; configurable per-strategy); a refinement to REQ_F_STR_002
  to acknowledge the optional secondary input.
- **SDS** — new `data/news/` module in §3 layout; flow extension
  in §5.1 trade-decision flow placing news between screener and
  strategy.
- **SDD** — `NewsItem` / `NewsFeedProvider` shapes; sentiment
  aggregation algorithm; suppression-window arithmetic; failure
  policy when news provider returns Err.
- **Test Plan** — TC group: provider Protocol conformance, mock
  determinism, suppression around event windows, sentiment
  boost / suppress, fall-through when news provider unavailable
  (must NOT block trading — news is secondary).
- **Code modules**: `trading_system/data/news/{__init__,
  provider, mock, types}.py`; tactical strategy hook;
  `config/news.yaml` (10th config file).

### Open questions

1. **Determinism in production.** Live news feeds are inherently
   non-deterministic; how do we reconcile that with REQ_NF_DET_001
   (deterministic backtests)? Likely answer: news only deterministic
   in backtest mode via canned series; live mode bypasses the
   determinism gate.
2. **Latency budget.** A blocking news call inside the trade
   pipeline is unacceptable; need a poll-based cache + last-known
   value, with a freshness threshold beyond which the signal is
   discarded.
3. **Sentiment sourcing.** Build a classifier in-house, or ingest a
   pre-scored feed? In-house adds a ML-model dependency the SDD
   currently doesn't have.
4. **Event taxonomy.** Standard list of event types operators can
   suppress (earnings, ECB rate decision, …) or free-form strings?

### Notes / discussion

(2026-05-05, Laurent) Marked secondary by design — fail-open: if
the news provider is unavailable, trading continues unchanged.
Loose coupling matches the broker / data-provider pattern.

**2026-05-16 — Deferred.** Operator decision: pause CR-003 until
CR-007 (Monte Carlo) and CR-012 (hedge overlay) design cascades land.
Rationale: news-feed coupling sits at the strategy boundary and is
genuinely orthogonal to portfolio-level mechanics; deferring keeps
the Phase-6 sequencing focused on the load-bearing overlay first.
The CR remains valid and re-enters triage after the CR-012 cascade.
No REQ ids reserved / withdrawn.

---

## CR-004 — Web interface (monitor, summary, backtest manager)

*Status:* **In-Progress (Phase A implementation landed; Phase B follow-up pending)**
*Proposed:* 2026-05-05 by Laurent Fazio
*Accepted:* 2026-05-14 by Laurent Fazio (design-only — implementation deferred to Phase 6)
*Lifecycle gates re-approved:* SRS @ `dd82381`, SDS @ `d944e73`, SDD @ `c669f55`, Test Plan @ `691c322` (all 2026-05-15)
*Last update:* 2026-05-17
*Related approved REQs:* REQ_F_DSH_001 (dashboard fields), REQ_SDS_MOD_015
(`dashboard/` is read-only; no trade-execution actions exposed),
REQ_F_PRT_001 / REQ_F_PRT_002 (portfolio reporting), REQ_F_MTO_005
(strategy registry — versioned, immutable for validated entries),
REQ_F_MTO_007 (`ImprovementReport`)
*Tentative new REQ ids (pending acceptance):* `REQ_F_WEB_001` through
`REQ_F_WEB_010` plus `REQ_SDS_WEB_*`, `REQ_SDD_WEB_*`, `REQ_TP_WEB_*`.

### Motivation

The current `dashboard/` plan (REQ_F_DSH_001 / REQ_SDS_MOD_015) is a
read-only view layer with no defined transport. A proper web
interface would let the operator:

- **Monitor** the live trading-bot (kill-switch state, current
  phase, open positions, mark-to-market equity, recent decisions).
- **Read the financial summary** (after-tax equity curve, drawdown,
  realized vs unrealized PnL, dividend stream).
- **Run backtests** against the registry's strategies on chosen
  windows and capital schedules.
- **Save validated strategies** — promote a backtested candidate
  from "experimental" to "validated" in the registry, with the
  immutable-once-validated rule (REQ_F_MTO_005) enforced server-side.

The web interface preserves the SDS principle: `dashboard/` (now
generalized to `webui/`) does **not** expose trade-execution actions
— only read views and *offline* backtest runs.

### Scope

A new `webui/` package and its companion frontend:

- **Backend** (`webui/`): a small HTTP API layer exposing JSON
  endpoints over the existing `analytics/`, `portfolio/`,
  `strategy_lab/registry/` and `backtesting/` modules. Read-only
  for portfolio / live state; **mutating** only for the registry's
  validated-promotion path (gated by an `OperatorTokenVerifier`
  reused from `safety/recovery.py`).
- **Frontend**: TBD — likely a thin SPA (HTMX or a small React
  bundle); transport is JSON over HTTP.
- **Authentication**: same operator token scheme as kill-switch
  recovery (REQ_S_KS_009) — short-lived HMAC tokens issued out of
  band.
- **No live-trade API**: the principle that `dashboard/` exposes no
  execution actions (REQ_SDS_MOD_015) extends to the web interface;
  promotion-to-validated is the *one* mutation, and it does not
  enter the runtime trade loop.

### Affected artifacts

- **SRS** — new `REQ_F_WEB` group: HTTP transport, JSON contract,
  auth, registry-promotion mutation, read-only live state, backtest
  invocation surface, audit log of every mutation, idempotency on
  promotion. Refinement to REQ_F_DSH_001 to either: (a) generalize
  `dashboard/` to `webui/`, or (b) keep `dashboard/` as the
  rendering pipeline and add `webui/` as the HTTP transport.
- **SDS** — new module `webui/` in §3; data flow §5.X for the
  backtest-invocation path; reuse of the operator-token verifier
  documented.
- **SDD** — endpoint catalog with input / output schemas; auth
  middleware; persistence of mutation events in the existing audit
  log; idempotency keys.
- **Test Plan** — TC group covering: each endpoint's read shape;
  auth-required mutation; replay-attack protection on tokens; the
  read-only-trading invariant (no endpoint reaches `BrokerAdapter`);
  promotion-to-validated idempotency.
- **Code modules**: `trading_system/webui/{__init__, api, auth,
  schemas, routes}.py`; frontend skeleton; `config/webui.yaml`
  (binding host / port / token-ttl).

### Open questions

1. **Stack.** Stdlib `http.server` keeps the dependency story
   minimal; FastAPI / Flask / Starlette gives modern ergonomics at
   the cost of a runtime dependency. Decision deferred to the SDS
   amendment.
2. **Static frontend or full SPA?** HTMX + Jinja is simpler to
   audit; React adds a build pipeline.
3. **Multi-user support.** Single-operator MVP is fine for now;
   role-based access lands later.
4. **Live-state polling vs websockets.** Polling is simpler;
   websockets give real-time KS state changes.
5. **Backtest queueing.** Long-running backtests can't be a
   synchronous HTTP call — need a job queue with status polling.

### Notes / discussion

(2026-05-05, Laurent) Initial proposal. Compose well with CR-001:
critical events arrive on operator's phone (notifications), routine
inspection happens in the web UI.

**2026-05-14 — Accepted (design-only).** Operator decision: design
cascade (SRS → SDS → SDD → Test Plan) lands now; code is held back
to Phase 6. Cascade ordering puts CR-004 after CR-001 so the web
UI's auth surface inherits the notification-channel token model.
CR-004 also reads from the CR-008 persistence layer (which goes
through full implementation in Phase 5), so by the time the
Phase-6 implementation slice opens the dashboards already have a
durable data source.

**2026-05-15 — Design cascade complete.** Four wiki commits on top
of CR-001's design-cascade closeout + the tooling-rename commit:
- **SRS** @ wiki `dd82381` — §3.20 added; new `REQ_F_WEB_001..010`
  introduce `webui/` as the HTTP transport for monitoring + read
  views + the single mutating endpoint (registry promotion).
  `REQ_NF_WEB_001..002` pin trade-execution decoupling and
  byte-identical replay for read endpoints.
- **SDS** @ wiki `d944e73` — §3.25 added; `webui/` placed at L7
  alongside `main.py` / `accounts/`; sub-components `api` /
  `auth` / `schemas` / `routes/{live,summary,registry,backtests,
  improvements,accounts}` / `job_queue` / `idempotency` / `spa/`.
  Wiring: import-graph audit forbids reaching `execution/`;
  mutations emit CR-001 `AnomalyAlert` payloads. 10th YAML
  `config/webui.yaml`. New `REQ_SDS_WEB_001..004` in §8.12.
- **SDD** @ wiki `c669f55` — §11.9 added with Python pseudo-code:
  `WebAuth` reuses `HmacOperatorTokenVerifier` with CR-006's
  account-id claim; canonical-JSON response dataclasses
  (`render_canonical()` produces byte-identical bodies); the
  `POST /registry/.../promote` route delegates to
  `RegistryRepository.request_promotion`; `JobQueue` (in-process
  v1, jobs persisted via CR-008 slot, worker archives via
  `BacktestResultRepository`); `IdempotencyStore` (CR-008-backed,
  24h TTL); HTTP server is stdlib + child-process-isolated.
  New `REQ_SDD_WEB_001..008` in §13.19.
- **Test Plan** @ wiki `691c322` — §3.15e added; 10 new TCs
  (TC_WEB_001..010) covering HTTP-child kill drill, read-endpoint
  conformance + AST audit + byte-identical replay, mutation auth
  with account-id claim, idempotency byte-identical replay, async
  backtest job lifecycle, AnomalyAlert on mutation,
  `webui/`-never-imports-`execution/` audit, canonical JSON
  envelope, fail-fast config, household-scoped read token
  rejected for mutation.

24 new design REQs (`REQ_F_WEB_001..010` + `REQ_NF_WEB_001..002`
+ `REQ_SDS_WEB_001..004` + `REQ_SDD_WEB_001..008`) land at status
`TP`. They advance to CODE / TEST when CR-004 Phase-6
implementation lands. CR-004 inherits CR-006's per-account
operator-token surface (REQ_SDD_ACC_007), CR-001's notification
fan-out (REQ_F_NOT_007 AnomalyAlert pattern), and CR-008's
persistence layer (RegistryRepository.request_promotion +
BacktestResultRepository). No Phase-5 code change is required.

CR-002 (quant hypothesis layer) closes out the design-only batch
next.

---

## CR-005 — Portfolio management (rebalancing, attribution)

*Status:* **Done (algorithmic core; runtime wiring Phase 6 follow-up)**
*Proposed:* 2026-05-05 by Laurent Fazio
*Accepted:* 2026-05-15 by Laurent Fazio (full Phase-5 cascade for the algorithmic core; the strategies→risk runtime wiring is deferred to a Phase-6 follow-up — same v1 / live-wiring split that CR-011 / CR-013 / CR-014 / CR-015 used.)
*Lifecycle gates re-approved:* SRS @ `3fa884b`, SDS @ `ae6dc93`, SDD @ `8795e3d`, Test Plan @ `878309b` (all 2026-05-15)
*Implemented:* 2026-05-15 in one main-repo commit. 14 PMG REQs at TEST; 37 tests across rebalancer + facades + attribution + structural audits.
*Last update:* 2026-05-15
*Related approved REQs:* REQ_F_PRT_001 (portfolio bookkeeping today —
cash / positions / realized / dividends / after-tax curve),
REQ_F_PRT_002 (Phase 6 NAV + attribution), REQ_F_PRT_003 (diversification
mandatory), REQ_F_RSK_002 (single-asset cap), REQ_F_CAP_010
(Phase 5 sector rotation), REQ_F_TAX_006 (tax-loss harvesting),
REQ_F_MIL_003 (gradual scaling at milestones)
*Tentative new REQ ids (pending acceptance):* `REQ_F_PMG_001` through
`REQ_F_PMG_008` plus `REQ_SDS_PMG_*`, `REQ_SDD_PMG_*`, `REQ_TP_PMG_*`.

### Motivation

Today's `portfolio/` is a bookkeeping module: it tracks cash, positions,
realized gains, dividends, and the after-tax equity curve. It does
**not** make rebalancing decisions, run sector-rotation logic, or
expose a structured P&L attribution beyond the Phase-6 NAV
requirement (REQ_F_PRT_002). Several SRS requirements imply portfolio-
level decisions:

- REQ_F_PRT_003 — diversification "mandatory" but enforcement is
  currently risk-engine-side, on a per-trade basis.
- REQ_F_CAP_010 — Phase 5 includes sector rotation as a capability.
- REQ_F_TAX_006 — tax-loss harvesting at the portfolio level.

This CR introduces an explicit **portfolio-management layer** that
sits between `strategies/` and `risk/` and produces:

1. **Rebalancing proposals** — bring exposure back to phase targets
   when drift exceeds a configurable band.
2. **Sector-rotation proposals** — re-weight across sectors based
   on regime + momentum signals.
3. **Tax-loss harvest proposals** — convert raw `HarvestSuggestion`
   output (already present in `tax/harvest.py`) into actual
   `TradeProposal` candidates.
4. **Attribution decomposition** — extend the Phase-6 NAV report to
   all phases: by strategy, by sector, by region, by class.

The risk engine continues to gate every proposal; this layer just
*generates* better proposals.

### Scope

A new `portfolio_manager/` package layered above `portfolio/`:

- `rebalancer.py` — drift-from-target calculation; proposal
  generation when drift > band.
- `sector_rotator.py` — Phase 5+ sector-rotation algorithm
  (configurable: equal-weight, momentum, risk-parity within sectors).
- `tax_harvester_facade.py` — wraps `tax/harvest.py` to produce
  full `TradeProposal` objects from `HarvestSuggestion`.
- `attribution.py` — extends `analytics/` attribution with
  per-bucket / per-sector / per-region / per-strategy decomposition.

The runtime calls `portfolio_manager/` between `strategies/` and
the tax-aware gate; the existing flow is unchanged otherwise.

### Affected artifacts

- **SRS** — new `REQ_F_PMG` group + refinements to REQ_F_PRT_002 /
  REQ_F_PRT_003 / REQ_F_CAP_010 / REQ_F_TAX_006 / REQ_F_MIL_003 to
  point at the new layer.
- **SDS** — module `portfolio_manager/` in §3 between L4 (decision)
  and L3 (engines); flow §5.1 picks up a new step.
- **SDD** — algorithms for drift calculation, sector-rotation
  weights, harvest-to-proposal conversion, attribution
  decomposition.
- **Test Plan** — TC group: drift detection, rebalancing within
  band → no proposal, sector-rotation deterministic, harvest facade
  end-to-end, attribution sums equal NAV.
- **Code modules**: `trading_system/portfolio_manager/{__init__,
  rebalancer, sector_rotator, tax_harvester_facade, attribution}.py`;
  `config/portfolio_manager.yaml`.

### Open questions

1. **Layering with strategies.** Should the portfolio manager run
   *after* strategies (refining their proposals) or *in parallel*
   (its own proposals merged with strategy output)? Parallel keeps
   independence; sequential lets strategies see the manager's
   intent.
2. **Trigger frequency.** Per-tick is wasteful; daily / weekly /
   monthly cadence likely fine for rebalancing.
3. **Attribution complexity.** Per-sector requires sector tagging
   on every instrument — already present (`Stock.sector`) but
   thinly populated for non-equity buckets.

**2026-05-15 — Done (algorithmic core).** Implementation landed
in one main-repo commit after the four design wiki commits:

- SRS @ `3fa884b` — `REQ_F_PMG_001..008`.
- SDS @ `ae6dc93` — §3.31 `portfolio_manager/` (L4) +
  `REQ_SDS_PMG_001..002`.
- SDD @ `8795e3d` — §11.15 pseudo-code + `REQ_SDD_PMG_001..004`.
- Test Plan @ `878309b` — `§3.15k TC_PMG_001..010`.
- Code: `trading_system/portfolio_manager/{__init__, proposal,
  rebalancer, sector_rotator_facade, tax_harvester_facade,
  attribution}.py`. `Rebalancer.propose` is pure — alphabetical
  `AllocationBucket.value` ordering; non-strict band on the edge.
  `SectorRotatorFacade.propose` is a no-op when input is empty
  (phase-1..4); otherwise emits one `TradeProposal` per instrument
  in each rebalancing sector. `TaxHarvesterFacade.propose`
  silently drops stale suggestions for non-held positions; surviving
  rows produce SELL proposals with negative `expected_net_profit`.
  `AttributionDecomposition` enforces sum-to-NAV `± 1e-9` at
  construction. The package is read-only with respect to Portfolio
  (enforced by an AST audit that asserts no portfolio_manager/
  module imports the Portfolio mutators or the execution layer).
- 37 tests: TC_PMG_001 invariants; TC_PMG_002 non-strict band on
  the edge; TC_PMG_003 deterministic AllocationBucket.value order;
  TC_PMG_004 sector facade empty no-op + per-instrument BUY/SELL;
  TC_PMG_005 tax harvester silently drops stale + SELL shape;
  TC_PMG_006 attribution sum-to-NAV invariant; TC_PMG_007 multi-
  scope row-shapes including `"other"` sector bucket; TC_PMG_008
  Cadence Literal + defaults; TC_PMG_009 read-only AST audit;
  TC_PMG_010 main.py keeps working without portfolio_manager in
  the pipeline (deferred-wiring smoke).

All 14 PMG REQs at TEST. Total tracked REQs: 445. Full suite:
1187 passed (up from 1149 + 1 integration drill).

The Phase-6 follow-up will rewire `Backtest.assemble` + `main.py`
to call the proposal generators between `strategies/` and
`risk/`; CR-006 (multi-account) is the natural place to land that
wiring since the account-aware portfolio view shapes are what the
manager will consume.

**2026-05-15 — Accepted (full Phase-5 cascade, algorithmic core).**
Operator decision: CR-005 takes the full Phase-5 cascade but ships
the **algorithmic core only** — `portfolio_manager/` as a
standalone proposal-generator module + attribution helpers.
Wiring into the trade-decision pipeline is deferred to a
Phase-6 follow-up so the strategies→risk plumbing is reworked
once with full visibility into CR-006 (multi-account) requirements.
Open question 1 (layering with strategies — sequential vs parallel)
defers to that Phase-6 follow-up. Open question 2 (cadence) is
pinned: every proposal carries a `cadence` field so the operator
schedules at runtime. Open question 3 (attribution complexity) is
resolved by consuming `Stock.sector` directly; non-equity buckets
land under an `"other"` sector bucket until the relevant CR (CR-012
hedge overlay etc.) lands.

### Notes / discussion

(2026-05-05, Laurent) Initial proposal. Scope-wise this is the
"portfolio brain" the SDD has implied but never centralized.

---

## CR-006 — Multi-account management

*Status:* **In-Progress (foundation + Phase-A runtime wiring landed; Phase-B follow-up pending)**
*Proposed:* 2026-05-05 by Laurent Fazio
*Accepted:* 2026-05-14 by Laurent Fazio (design-only — implementation deferred to Phase 6; foundational refactor scope frozen via SRS amendment now)
*Lifecycle gates re-approved:* SRS @ `fc4df1c`, SDS @ `65b87b0`, SDD @ `ccbe24d`, Test Plan @ `708ac25` (all 2026-05-15)
*Last update:* 2026-05-16
*Related approved REQs:* REQ_F_BRK_001 (broker adapter — single
account today), REQ_F_BRK_002 (`LocalBrokerAdapter` ships one
account), REQ_F_CFL_001 (capital flow tracking — initial + injections;
single bucket), REQ_F_PRT_001 (single portfolio), REQ_C_TAX_001
(France CTO is the only tax model — would need to extend for PEA /
foreign accounts), REQ_F_CAP_002 (phase resolution from
`equity + injected_capital` — assumes one capital pool)
*Tentative new REQ ids (pending acceptance):* `REQ_F_ACC_001` through
`REQ_F_ACC_010` plus `REQ_SDS_ACC_*`, `REQ_SDD_ACC_*`, `REQ_TP_ACC_*`.

### Motivation

The system is built around a single account: one `BrokerAdapter`
instance, one `Portfolio`, one `CapitalFlow`, one tax regime. Real
operators run multiple accounts in parallel:

- A taxable CTO (current scope).
- A PEA (French equity-only with a 5-year tax holiday — different
  tax model).
- A 401(k) / SIPP / similar retirement vehicle in another regime.
- One account per strategy "sleeve" for clean book-keeping.
- A test / paper account next to a live one.

Each account has its own:

- broker adapter instance (or even broker provider),
- starting capital + injection schedule,
- tax model,
- phase classification,
- risk limits (operator may want a more aggressive paper sleeve),
- portfolio + equity curve.

Cross-account constraints exist too: position concentration across
accounts on the same instrument, household-level drawdown caps.

### Scope

Refactor + extend:

- `Account` becomes a top-level container holding `BrokerAdapter`,
  `Portfolio`, `CapitalFlow`, `PhaseEngine`, `TaxConfig`, and a
  `RiskConfig` override.
- `AccountRegistry` — the runtime owns a collection of accounts,
  dispatches each tick to each account's pipeline.
- `PortfolioGroup` — aggregates portfolio views across accounts for
  household-level reporting and cross-account risk gates.
- Cross-account risk gate — single-asset concentration across all
  accounts (currently single-account by definition).
- Tax-model dispatch — `tax/` switches from a single `TaxConfig`
  reference to a per-account lookup.

### Affected artifacts

- **SRS** — new `REQ_F_ACC` group; refinements to almost every
  existing single-account REQ to clarify the per-account boundary;
  new household-level constraints.
- **SDS** — module decomposition gains `accounts/`; flow §5.1 fans
  out per account; cross-account risk gate added in §5.5.
- **SDD** — Account / AccountRegistry / PortfolioGroup data
  shapes; per-account tax dispatch; household-level aggregation
  algorithms.
- **Test Plan** — TC group: single-account legacy tests still pass
  (backwards-compatible default with one account); two-account
  fixture; cross-account concentration; per-account tax models;
  household drawdown.
- **Code modules**: `trading_system/accounts/{__init__, account,
  registry, group, cross_account_risk}.py`; broad refactor of
  callers from `single Portfolio` to `account.portfolio`.

### Open questions

1. **Refactor footprint.** Many modules currently take a single
   `Portfolio` / `BrokerAdapter`; multi-account introduces a
   pervasive parameter change. Need a migration plan that keeps
   the lifecycle moving — likely an `Account` adapter that wraps
   the existing references first, then a registry on top.
2. **Tax-model abstraction.** Today `tax/` hardcodes France CTO via
   `REQ_C_TAX_001`. Multi-account introduces PEA-style holidays,
   account-type-specific exclusions (PEA: EU only), and possibly
   foreign-source dividend rules. Big SRS amendment.
3. **Phase per account or household?** Currently phase resolves
   from `total_capital`; if accounts have different sleeves, do
   they each carry their own phase, or does the household sit at
   one phase that drives all of them?
4. **Cross-account broker constraints.** Some real-world brokers
   pool concentration limits across accounts; LocalBrokerAdapter
   is single-account by design.
5. **Operator-token scope.** One token per account or one per
   household? Likely per-account for KS recovery, household for
   reads.

### Notes / discussion

(2026-05-05, Laurent) The largest CR by surface area. Phasing the
refactor matters: introduce `Account` first (wraps existing
single-account state, no behavior change), then registry, then
multi-tax, then cross-account risk.

**2026-05-14 — Accepted (design-only).** Operator decision: design
cascade (SRS → SDS → SDD → Test Plan) lands now; code is held back
to Phase 6. CR-006 is the load-bearing refactor that shapes the
auth-token semantics consumed by CR-001 (notifications) and CR-004
(web UI), so it is sequenced **second** in the batch — immediately
after CR-008 — to lock the account-aware data shape before the
notification + web-UI design slices reference it. CR-008's
proposed schema is already designed account-aware (its
`*_account_id` columns join up with CR-006); accepting CR-006's
SRS now means CR-008's Phase-5 implementation can land the
account-id surface without a follow-up migration.

**2026-05-15 — Design cascade complete.** All four design-phase
gates landed in a single sitting on top of CR-008's closeout:
- **SRS** @ wiki `fc4df1c` — §3.18 added; new
  `REQ_F_ACC_001..010` + `REQ_NF_ACC_001` introduce the `Account`
  aggregate, the `AccountRegistry` fan-out, per-account tax /
  phase / risk overlays, the read-only household `PortfolioGroup`,
  cross-account concentration + household drawdown gates, and the
  operator-token account scoping. §6.1 `REQ_C_TAX_001` clarified
  to cite the `TaxModel` Protocol (France CTO remains the
  canonical default; additional models register without weakening
  the CTO contract).
- **SDS** @ wiki `65b87b0` — §3.23 added; `accounts/` placed at
  L7 alongside `main.py`; sub-components `account` / `registry` /
  `tax_model` / `group` / `cross_account_risk` /
  `household_drawdown_trigger`. New `REQ_SDS_ACC_001..004` in
  §8.10 pin: L7-only placement so lower modules stay
  account-unaware; deterministic lex-by-id tick fan-out;
  `TaxModel` Protocol with France CTO default; cross-account
  gate runs after per-account risk and is a no-op in
  single-account deployments.
- **SDD** @ wiki `ccbe24d` — §11.7 added with Python pseudo-code
  for the six sub-components; new `REQ_SDD_ACC_001..008` in
  §13.17 fix the implementation contract: `Account` is frozen
  with mutable cursors on referenced objects; post-tick household
  refresh; pure `TaxModel` with no runtime swaps; read-only
  `PortfolioGroup` (AST-audited); cross-account gate semantics;
  household drawdown DEGRADE @ 0.12 / KILL @ phase-floor;
  operator token embeds `account_id` claim (rejects mismatches
  via existing `registry:token_invalid`); `main.py` synthesises
  `Account("default")` when `accounts.yaml` is absent so legacy
  CLI invocations stay bit-identical.
- **Test Plan** @ wiki `708ac25` — §3.15c added; 10 new TCs
  (TC_ACC_001..010) covering the legacy backwards-compat
  regression, tick fan-out determinism, per-account phase
  resolution, `TaxModel` Protocol conformance, `RiskConfig`
  overlay floor-only semantics, `PortfolioGroup` read-only AST
  audit, cross-account concentration gate, household drawdown
  trigger thresholds, operator-token scoping, and
  persistence-layer interoperability (no schema migration
  required for Phase 6).

23 new design REQs land at status `TP` in
`docs/traceability.csv` once the matrix is regenerated. They
move to `CODE` / `TEST` when CR-006 Phase-6 implementation lands.
No Phase-5 code change is required — the persistence layer
(REQ_F_PER_009 / REQ_SDD_PER_008 / `DEFAULT_ACCOUNT_ID`) already
holds the account-aware surface CR-006 will write through.

**2026-05-16 — Phase-6 foundation slice landed (`trading_system/accounts/`).**
First implementation commit. Eight modules + their tests:

- `account.py` — frozen `Account` aggregate (id, broker, portfolio,
  capital_flow, phase_engine, tax_model, risk_overlay,
  operator_token_account_id) with the TaxModel-Protocol
  runtime check via `__post_init__`. References are held opaquely
  (`_AnyComponent = Any`) so the runtime-wiring follow-up can
  drop concrete types in without a foundation-slice churn.
- `registry.py` — `AccountRegistry.add`/`get`/`list_accounts`
  with lex-by-AccountId iteration for replay determinism;
  `accounts:duplicate_id:<id>` is the categorised `Err`;
  `is_default_single_account` recognises the
  `Account(DEFAULT_ACCOUNT_ID)` shape so legacy callers stay
  recognisable.
- `tax_model.py` — `TaxModel` Protocol + `FranceCTOTaxModel`
  default at `Decimal("0.30")` (REQ_C_TAX_001). `apply_realized`
  pass-through for losses (`gain.amount <= 0` → `Ok(gain)`);
  `apply_dividend` taxes the gross amount. `PositionMeta` carries
  holding-period + instrument-class so PEA-style holiday models
  can fork from the same Protocol.
- `group.py` — `PortfolioGroup` aggregator with `FxConverter`
  Protocol + `IdentityFxConverter` default; `household_equity`,
  `exposure_by_instrument`, `household_drawdown` (max across
  accounts so the trigger is conservative). FX miss returns
  `Err("accounts:fx_missing:<from>:<to>")`.
- `cross_account_risk.py` — `cross_account_concentration_gate`
  no-ops for single-account registries (REQ_NF_ACC_001), emits
  `Err("risk:cross_account_concentration:<symbol>")` on cap
  breach, and carries categorised Errs for zero-equity /
  bad-cap-pct / currency-mismatch edge cases.
- `household_drawdown_trigger.py` — Kill-switch trigger emitting
  `KillSwitchTrigger(STRATEGY, DEGRADE @ 0.12 / KILL @ 0.15)`.
  Thresholds invariant: `degrade_pct < kill_pct`.
- `token_verifier.py` — `AccountScopedTokenVerifier` wraps the
  existing HMAC-SHA256 verifier with an account-id claim
  (REQ_SDD_ACC_007). `HOUSEHOLD_CLAIM = "household"` is the
  read-only sentinel. Token format
  `<iso_timestamp>:<account_id>:<hex_signature>`; `rsplit(":", 2)`
  isolates the trailing two segments so the `:`-laden ISO
  timestamp survives the round-trip.
- `__init__.py` — public surface: `Account`, `AccountRegistry`,
  `AccountScopedTokenVerifier`, `FranceCTOTaxModel`,
  `HouseholdDrawdownTrigger`, `PortfolioGroup`, `TaxModel`,
  `cross_account_concentration_gate`.

Foundation slice is *additive*: `main.py` does NOT import
`trading_system.accounts` (asserted by a structural test);
`trading_system.accounts.*` does NOT import
`trading_system.execution.*` or `trading_system.portfolio.portfolio`
(also asserted). Runtime wiring (tick fan-out, per-account tax
dispatch, cross-account gate at the risk layer, household
drawdown subscriber, persistence call-site rewrites) lands in a
follow-up. CR-008 persistence interop verified via TC_ACC_010:
the bundled migrations are idempotent and existing `account_id`
columns isolate per-account rows without a schema bump.

61 accounts tests; full suite 1248 passed. 23 ACC REQs at
TEST: REQ_F_ACC_001..010, REQ_NF_ACC_001, REQ_SDS_ACC_001..004,
REQ_SDD_ACC_001..008.

**2026-05-16 — Phase A runtime wiring landed.** First runtime-entry
slice. Three new modules + a cross-account gate hook in
`RiskEngine.pre_trade`:

- `AccountRegistry.tick(now, pipeline)` — deterministic per-account
  fan-out in lex-by-id order (REQ_F_ACC_002 / REQ_SDS_ACC_002 /
  REQ_SDD_ACC_002). The pipeline is an injected callable so the
  registry stays generic over what the per-account flow does; the
  Phase-B sub-CR replaces the demo's direct single-account calls
  with a concrete pipeline that walks screener → strategy → risk →
  execution per account.
- `accounts.factory.build_default_registry(*, config_dir,
  components, tax_model=None, operator_token_account_id=None)` —
  synthesises the legacy single-account default (REQ_F_ACC_003 /
  REQ_NF_ACC_001). Returns `Ok(registry)` on the happy path;
  `Err("accounts:factory_invariant:<reason>")` when the Account
  constructor rejects the inputs.
- `accounts.yaml_loader.load_accounts_yaml(path)` — parses the new
  `config/accounts.yaml` (17th YAML, optional). Closed
  `_TAX_MODEL_SELECTORS = {"france_cto"}` set in v1; new models
  add a line here + the matching Protocol implementation in a
  future SRS amendment. Categorised `accounts:duplicate_id:<id>`
  Errs match the registry's `add()` shape so call sites
  pattern-match the same string.
- `RiskEngine.pre_trade` gained an optional
  `cross_account_gate: Callable[[TradeProposal], Result[None,
  str]] | None = None` parameter. When `None` (single-account
  default), gate 7 is a no-op (REQ_NF_ACC_001 bit-identical).
  When provided, gate 7 runs *after* gates 1-6 so the cheaper
  per-account rejections short-circuit before the cross-account
  closure fires (REQ_F_ACC_008 / REQ_SDS_ACC_004).
- `config.validator.validate_all` drives `load_accounts_yaml`
  alongside the existing loaders — absent file is a `skipped` slot,
  not an error; present file fails the startup gate on a bad shape.

31 new tests (`tests/accounts/test_tick.py`,
`tests/accounts/test_factory.py`,
`tests/accounts/test_yaml_loader.py`,
`tests/risk/test_cross_account_gate.py`); full suite 1330 passed.

**Phase B still pending:** per-account `TaxModel` dispatch (the
tax engine's signature change to accept a `TaxModel`); household
drawdown trigger as a safety-layer subscriber; persistence
call-site account_id threading at every repository invocation
(rather than relying on `DEFAULT_ACCOUNT_ID`); `main.py` consuming
the registry for tick fan-out instead of the current direct
calls (the demo still uses the legacy single-account path —
covered by REQ_NF_ACC_001 / TC_ACC_001 / TC_MAIN_*).

---

## CR-007 — Monte Carlo simulation in backtest

*Status:* **Accepted (design cascade complete; implementation Phase 6/7)**
*Proposed:* 2026-05-05 by Laurent Fazio
*Accepted:* 2026-05-16 by Laurent Fazio (acceptance only — full SRS → SDS → SDD → Test Plan cascade lands in a subsequent sitting; REQ_F_MCS_* / REQ_NF_MCS_* / REQ_SDS_MCS_* / REQ_SDD_MCS_* ids now reserved per REQ_NF_LIF_001 — immutable)
*Lifecycle gates re-approved:* SRS @ `e3564d1`, SDS @ `2b84446`, SDD @ `958e63c`, Test Plan @ `71a821d` (all 2026-05-16)
*Last update:* 2026-05-16
*Related approved REQs:* REQ_F_BCT_001 (deterministic backtest engine),
REQ_F_BCT_008 (walk-forward required), REQ_F_BCT_009 (Phase 5+
extended walk-forward), REQ_F_MTO_004 (walk-forward gate),
REQ_NF_DET_001 (determinism), REQ_SDD_PER_004 (>= 10k ticks/s on
mock provider)
*Tentative new REQ ids (pending acceptance):* `REQ_F_MCS_001` through
`REQ_F_MCS_006` plus `REQ_SDS_MCS_*`, `REQ_SDD_MCS_*`, `REQ_TP_MCS_*`.

### Motivation

The backtest engine today runs a single deterministic simulation per
(strategy, seed, data) tuple. Walk-forward provides the time-axis
robustness check, but the system cannot answer:

- "What's the 5th-percentile equity curve over 10 000 alternate price
  paths?"
- "What's the kill-switch trip rate under stress-resampled returns?"
- "How sensitive is the meta-loop's score to small parameter
  perturbations across the candidate's confidence band?"

A Monte Carlo layer would generate N simulated histories (block
bootstrap, GBM with realized parameters, regime-stitched
permutations, etc.) and run the deterministic backtest against each,
yielding distributions instead of point estimates.

### Scope

A new `backtesting/montecarlo/` sub-package:

- `paths.py` — path generators: block bootstrap (default, model-
  free), Geometric Brownian Motion, regime-stitched, Hawkes-process
  for jumps. All seeded for reproducibility.
- `runner.py` — fans out N paths to the existing deterministic
  backtest, gathers `BacktestResult` objects.
- `aggregation.py` — distribution metrics: VaR, CVaR / expected
  shortfall, percentile equity curves, KS-trip rate, max-drawdown
  distribution.
- Extension point in the meta-loop's score (REQ_F_MTO_003): an
  optional Monte Carlo penalty term so a strategy that performs
  well in expectation but is fragile in the tail is downgraded.

**Performance**: 10 000 paths × 5-year daily backtest is heavy. The
proposal is to keep the existing pure-Python engine for ≤ 1000 paths
and introduce a **Rust-implemented** backend (called via PyO3 or a
subprocess) for ≥ 1000 paths. Determinism is preserved end-to-end:
the Rust engine takes the same seed and produces identical numerical
output to the Python engine within a documented tolerance.

### Affected artifacts

- **SRS** — new `REQ_F_MCS` group: path-generator Protocol,
  determinism per path, aggregation metrics, optional score
  penalty, performance budget.
- **SDS** — module `backtesting/montecarlo/`; performance contract
  for the Rust backend (binary equivalence + measurable speed-up
  threshold); fallback policy when the Rust binary is unavailable.
- **SDD** — algorithms for each path generator; aggregation
  formulas (VaR / CVaR / percentiles); Rust-Python boundary
  contract (input schema, output schema, seed protocol).
- **Test Plan** — TC group: each generator deterministic at fixed
  seed; aggregation metrics correct on toy distributions; Rust
  backend matches Python output within tolerance; performance
  benchmark hits the SDS budget.
- **Code modules**: `trading_system/backtesting/montecarlo/{__init__,
  paths, runner, aggregation, rust_backend}.py`; optional
  `rust/montecarlo/` workspace at repo root.

### Open questions

1. **Rust necessity.** Pure Python + numpy may be fast enough for
   the typical 1000-path use case; Rust pays off for the 10k+ path
   tail. Decision should be gated on a benchmark before committing
   the Rust workspace.
2. **Determinism across language.** Rust and Python RNGs produce
   different bytes for the same seed; either standardize on one
   RNG (e.g., PCG64 implemented identically on both sides) or
   document the cross-language tolerance.
3. **Build / packaging.** A Rust dependency complicates the
   single-`pip install` story; consider `maturin` to ship wheels
   per platform, with the pure-Python fallback always available.
4. **Score-penalty integration.** Adding a CVaR term to
   REQ_F_MTO_003 changes the meta-loop's behavior; the SRS
   amendment must clarify whether it's additive (new term) or a
   gate (separate hurdle).
5. **Path-generator selection.** Block bootstrap is the most
   conservative default; GBM is the most parametric. Operator may
   want a per-cycle choice.

### Notes / discussion

(2026-05-05, Laurent) Performance gating decision is the load-
bearing one — Rust commits the project to a non-Python toolchain.
A staged proposal: ship the Python-only Monte Carlo first, measure,
introduce Rust only when the benchmark proves it's the bottleneck.

**2026-05-16 — Accepted (design cascade pending).** Operator
decision: CR-007 enters the lifecycle. The design cascade landed
same-day in a follow-up sitting (SRS amendment → SDS → SDD → Test Plan). Scope
locked: Python-only v1; block-bootstrap + GBM + regime-stitched
generators behind a `MCGenerator` Protocol; performance budget
gating Rust is a follow-up CR, not part of CR-007 v1. Sequencing:
CR-007 design cascade lands *before* CR-012 (hedge overlay sizing
benefits from MC shock distributions per the CR-012 cross-reference
discussion). Determinism is mandatory — `(strategy, seed,
generator_config, n_paths)` SHALL replay bit-identically per
REQ_NF_DET_001 family. Persistence: MC artefacts are NOT archived
in v1 (size); `BacktestResult` exposes summary percentiles only.
The MC layer composes the existing deterministic engine — no
refactor to `backtesting/engine.py`. New REQ id range
`REQ_F_MCS_001..006` + `REQ_NF_MCS_001` (determinism) +
`REQ_SDS_MCS_*` + `REQ_SDD_MCS_*` + `REQ_TP_MCS_*` reserved
immutably from this acceptance per REQ_NF_LIF_001 even before the
SRS amendment lands.

**2026-05-16 — Design cascade complete.** All four design-phase
gates landed in a single sitting same-day as acceptance:

- **SRS** @ wiki `e3564d1` — §3.27 added. `REQ_F_MCS_001..006`
  introduce a `backtesting/monte_carlo/` module composing the
  existing deterministic engine (REQ_F_MCS_001); a closed v1
  `MCGenerator` Protocol set — `BlockBootstrapGenerator` /
  `GBMGenerator` / `RegimeStitchedGenerator` (REQ_F_MCS_002);
  `MCConfig` with `n_paths ∈ [100, 100_000]` + `RNGSeed` NewType
  + categorised `mc:config_mismatch:<field>` Err (REQ_F_MCS_003);
  `MonteCarloResult` carries closed quintile-keyset percentile
  maps with monotonicity invariant + KS trip rate + `config_hash`
  (REQ_F_MCS_004); meta-loop integration via
  `strategy_lab/loop_controller.py` rejects candidates whose
  5th-percentile drawdown exceeds the phase floor (REQ_F_MCS_005);
  CR-008 archive slot `MonteCarloResultRepository` keyed on
  `(strategy_sha, config_hash, seed, n_paths)` (REQ_F_MCS_006).
  `REQ_NF_MCS_001` pins bit-identical path-set replay — each
  path's RNG seeded from `(MCConfig.seed, path_index)`, never
  process-global state.
- **SDS** @ wiki `2b84446` — §3.32 added; `backtesting/monte_carlo/`
  placed at L5 alongside `backtesting/engine.py`. Sub-components
  `runner` / `generator` / `config` / `result` / `errors`. New
  `REQ_SDS_MCS_001..004` in §8.19: L5 placement + no
  `engine.py` modification (REQ_SDS_MCS_001); per-path RNG
  seeding via SHA-256 derivation `seed_for_path(seed, index) =
  sha256(seed||index)[:8]` (REQ_SDS_MCS_002); MonteCarloResult
  percentile maps with closed quintile keyset + monotonicity
  invariant (REQ_SDS_MCS_003); `MCGenerator` Protocol
  single-method surface (REQ_SDS_MCS_004).
- **SDD** @ wiki `958e63c` — §11.16 added with Python
  pseudo-code: `MCConfig` frozen dataclass + `MCGenerator`
  Protocol + three concrete generators + `MonteCarloRunner` +
  `MonteCarloResult` + `MonteCarloError` set; meta-loop hook
  pseudo-code; CR-008 archive slot. New
  `REQ_SDD_MCS_001..006` in §13.26: import-graph audit; no
  `engine.py` redeclaration (backtest_factory injection); per-path
  SHA-256 seed formula; closed-quintile + monotonicity
  invariants; `MCConfig` validator; `MonteCarloResultRepository`
  archive key + canonical-JSON `config_hash` matching
  `BacktestResultRepository` pattern.
- **Test Plan** @ wiki `71a821d` — §3.15l added; 10 new TCs
  (TC_MCS_001..010) covering MCConfig invariants, per-path RNG
  determinism, seed-derivation formula, BlockBootstrap output
  shape + i.i.d. block-start distribution, GBM degenerate
  sigma=0, RegimeStitched + CR-013 detector composition,
  MonteCarloResult invariants, meta-loop gating + bypass,
  composition without engine modification (AST audit), and
  CR-008 persistence round-trip.

23 new design REQs land at status `TP` in
`docs/traceability.csv` once the matrix is regenerated. They move
to `CODE` / `TEST` when CR-007 Phase-6/7 implementation lands.
CR-012 (hedge overlay) is sequenced **after** this cascade so its
overlay sizing can consume Monte-Carlo shock distributions.

---

## CR-008 — Persistence layer (SQLite + ORM)

*Status:* **Done**
*Proposed:* 2026-05-05 by Laurent Fazio
*Accepted:* 2026-05-14 by Laurent Fazio (full cascade — design AND implementation in Phase 5; load-bearing for CR-013/014/015 + B3/B4)
*Lifecycle gates re-approved:* SRS @ `fcbaf9d`, SDS @ `24b1907`, SDD @ `dbbb125`, Test Plan @ `e9f4a27` (all 2026-05-14)
*Implemented:* 2026-05-14 across main-repo commits `a401caa` (foundation: Connection + MigrationRunner + 0001_init + mappers + PortfolioRepository) and the closeout commit (RegistryRepository + BacktestResultRepository + KillSwitchSnapshotRepository + 18 more tests). 23 PER REQs at TEST.
*Last update:* 2026-05-14
*Related approved REQs:* REQ_F_PRT_001 (portfolio bookkeeping —
cash, positions, realized gains, dividends, after-tax equity curve),
REQ_F_CFL_001 (capital flow tracking — every injection),
REQ_NF_AUD_001 (full state snapshot on every KS event),
REQ_F_MTO_005 (strategy registry — versioned, immutable for
validated entries), REQ_NF_REP_001 (reproducibility — replay-the-
same-strategy-twice contract), REQ_SDS_CRS_002 (KS snapshot
artifact persisted to a tamper-evident audit log),
REQ_SDS_CRS_003 (registry stores SHA + config hash + seed +
metrics), REQ_NF_LOG_001 (timestamped logs for trades / KS events
/ ImprovementReports)
*Tentative new REQ ids (pending acceptance):* `REQ_F_PER_001`
through `REQ_F_PER_010` plus `REQ_SDS_PER_*`, `REQ_SDD_PER_*`
(distinct from the existing performance group — naming TBD during
acceptance), `REQ_TP_PER_*`.

### Motivation

Today the system writes to disk through three independent code
paths, each with its own format:

- ``portfolio/`` keeps the equity curve in memory; restart loses it.
- ``capital_flow/`` keeps injections in memory; restart loses them.
- ``safety/snapshot.FileSnapshotSink`` is the only persisted artifact
  (JSON-lines, append-only — fine for audit but unindexed).
- ``strategy_lab/registry/`` (per the SDS) is supposed to be
  versioned and immutable for validated entries, but the current
  spec hand-waves the storage backend.

Concrete pain points the current shape cannot address:

1. **Restart amnesia.** A live deployment that's been running for
   six months has no clean way to recover its equity curve, open
   positions, injection ledger, or strategy-registry state from
   disk on restart. The audit log contains *change events* but the
   reconstruction logic doesn't exist.
2. **Backtest result archive.** Each `BacktestResult` is currently
   a transient object; comparing today's run against last week's
   means re-running both. CR-007's Monte Carlo amplifies this:
   10 000 paths × per-strategy archive becomes essential.
3. **Web UI queries (CR-004).** The proposed web interface needs
   indexed reads: "show me realized gains by sector, year-to-date";
   a JSON-lines tail-and-grep is the wrong tool.
4. **Multi-account (CR-006).** Per-account state explosion is
   manageable in memory; recovering it on restart is not.
5. **Reproducibility (REQ_NF_REP_001).** "Same strategy twice with
   the same (seed, config_hash, data) tuple produces identical
   metrics" presupposes a registry that survives restarts and is
   queryable by tuple.

A persistence layer addresses all five. The proposal is **SQLite +
a thin ORM** — chosen because:

- SQLite is in stdlib (zero ops burden, embedded, single-file).
- Atomic writes via `BEGIN ... COMMIT` give the audit log the
  tamper-evidence the SDS already wants (REQ_SDS_CRS_002).
- The schema is small enough to evolve manually with Alembic-style
  migrations.
- A thin ORM (SQLModel or hand-written `dataclass <-> row` mappers)
  keeps engine modules pure — only the persistence layer touches
  SQLite.

### Scope

A new layer-3 module ``persistence/`` (alongside the other
adapter-edge modules) with:

- ``schema.py`` — table definitions for: ``equity_points``,
  ``injections``, ``positions`` (open + closed), ``trades``,
  ``dividends`` (gross + net), ``ks_events``, ``ks_snapshots``,
  ``strategy_registry`` (validated + experimental rows),
  ``backtest_results``, ``improvement_reports``,
  ``hypotheses`` (CR-002), ``account_metadata`` (CR-006).
- ``mappers.py`` — pure functions: domain dataclass <-> row dict
  in both directions. Decimals stored as TEXT, datetimes as ISO
  strings (no precision loss).
- ``repositories.py`` — one repository per aggregate root
  (``PortfolioRepository``, ``RegistryRepository``, …) exposing
  Result-typed queries and writes.
- ``migrations/`` — versioned schema migrations as plain SQL files
  (no third-party migration tool to keep the dependency surface
  thin).
- ``snapshot_sink.py`` — `SnapshotSink` (REQ_SDS_CRS_002)
  implementation backed by ``ks_snapshots``; replaces
  ``FileSnapshotSink`` as the default in production while keeping
  the file sink for archival.
- A startup hook (``persistence.bootstrap``) that runs migrations
  before any decisioning module initializes (REQ_SDS_CFG_002 fail-
  fast pattern).
- A reconstruction helper that hydrates ``Portfolio`` /
  ``CapitalFlow`` from the persistence layer at startup, gated
  behind a config flag so unit tests / fresh deployments still get
  empty state.

The persistence layer sits **at the edge** alongside ``data/``,
``execution/``, and ``safety/snapshot``: engine code never imports
SQLite directly. Repositories return ``Result[T, str]`` with the
``persistence:`` error prefix per REQ_SDD_ERR_002.

### Affected artifacts

- **SRS** — new functional group ``REQ_F_PER`` covering: schema
  versioning + migrations; durable persistence of equity curve,
  injections, positions, trades, dividends, KS events, snapshots,
  registry; restart recovery; backtest archive; reproducibility
  guarantee tied to the durable registry. Refinements to
  REQ_F_PRT_001 / REQ_F_CFL_001 / REQ_NF_AUD_001 / REQ_F_MTO_005
  to cite the persistence layer as the canonical store.
- **SDS** — new module ``persistence/`` in §3 layout (L2 / L3
  adapter edge); flow updates in §5 covering startup recovery and
  the snapshot-sink wiring; ``REQ_SDS_PER`` for the design
  decisions (SQLite, single-file, migrations approach,
  repositories per aggregate).
- **SDD** — concrete schema with column types; mapper rules
  (Decimal -> TEXT, datetime -> ISO, enum -> TEXT); migration
  versioning protocol; transaction boundaries; query patterns
  (e.g., last-N equity points, registry lookup by `(strategy_id,
  validated)`); idempotency rules for replays.
- **Test Plan** — TC group: each repository CRUD round-trip; mapper
  invariants (round-trip preserves Decimal precision and datetime
  micro-seconds); migration upgrade / downgrade safety; snapshot
  sink Protocol conformance; restart recovery brings state back
  identical to pre-shutdown; reproducibility (registry survives
  restart, replay produces identical metrics).
- **Code modules**: ``trading_system/persistence/{__init__, schema,
  mappers, repositories, snapshot_sink, bootstrap, migrations/}``;
  ``config/persistence.yaml`` (database path, migration directory,
  recovery toggle).

### Open questions

1. **ORM choice.** Three options:
   1. **Stdlib only** — `sqlite3` + hand-written mappers in
      ``mappers.py``. Zero new deps; most code; cleanest fit with
      the project's "stdlib first" preference (see ``result.py``).
   2. **SQLAlchemy Core** — query builder without the full ORM
      session model. Mature, well-typed, but a heavyweight
      dependency.
   3. **SQLModel** — Pydantic + SQLAlchemy; nice ergonomics but
      adds Pydantic to the dependency tree.
   Recommendation: start with option 1; reassess when CR-006 (multi-
   account) lands and the schema grows.
2. **Migration tooling.** Hand-rolled `migrations/NNNN_*.sql` is
   minimal; Alembic is industry-standard but a SQLAlchemy
   dependency. Hand-rolled wins for the current scope.
3. **Decimal storage.** TEXT preserves precision losslessly via
   ``str(Decimal(...))``. SQLite NUMERIC type would be lossy
   (stored as REAL/INTEGER). TEXT is non-negotiable here.
4. **Schema evolution and the lifecycle.** Each schema change is a
   data migration. How does it interact with REQ_NF_LIF_002
   (changes restart the lifecycle from the affected phase)? A
   schema change *is* a Phase-3 SDD change, so the existing
   re-approval mechanism covers it; we just need to cite the
   schema-version in the SDD's approval row.
5. **Backup / WAL mode.** SQLite WAL gives concurrent readers,
   single writer — fits this system perfectly. Backup story: a
   periodic file copy is enough for a single-operator deployment;
   formal point-in-time-recovery is out of scope.
6. **Reconstruction policy.** On restart: hydrate everything
   automatically, or require operator confirmation (similar to KS
   manual recovery, REQ_S_KS_009)? Likely automatic for portfolio
   state, manual confirmation for kill-switch state (a KILL
   shouldn't auto-clear just because the process restarted).
7. **Snapshot retention.** ``ks_snapshots`` grows monotonically;
   need a retention policy (e.g., keep all KILL events forever,
   trim DEGRADE events after one year).
8. **Multi-account interaction (CR-006).** A persistence layer
   designed for one account today must extend cleanly to N
   accounts later. Schema includes ``account_id`` columns from day
   one even if there's only one account (1:1 row in
   ``account_metadata`` until CR-006 lands).
9. **Concurrent processes.** SQLite supports a single writer at a
   time; if CR-004's web UI process runs alongside the trading
   process, both will hit the same DB. WAL mode + a clear
   "trading process is the only writer; web UI is read-only" rule
   handles this.

### Notes / discussion

(2026-05-05, Laurent) Initial proposal. Closely related to:
- **CR-001** (notifications) — KS events written to the DB *and*
  pushed to channels; the DB is the durable record, the channel
  is the alert.
- **CR-004** (web UI) — web UI reads from the persistence layer;
  trading process writes to it. WAL mode gives the concurrent-
  read pattern this needs.
- **CR-006** (multi-account) — schema designed account-aware from
  day one to avoid a second migration when CR-006 lands.
- **CR-007** (Monte Carlo) — backtest results table absorbs the
  10k+ path archive cleanly.

The dependency-cost calculus tilts toward stdlib-only sqlite3 + a
hand-written mapper layer; if that proves clunky during
implementation, a follow-up CR can introduce SQLAlchemy with the
full lifecycle cascade.

**2026-05-14 — Scope additions (pre-acceptance).** Two items from
the FEATURE_PROPOSAL.md gap audit naturally fold into CR-008
rather than spawning new CRs:

1. **Backtest result archive (FEATURE_PROPOSAL B3).** The
   `backtest_results` table already in the proposed schema is the
   permanent home. Until CR-008 ships, a temporary JSON-lines sink
   under `backtesting/result_store.py` is acceptable — same row
   shape as the eventual SQLite table so migration is a no-op
   replay. The temp sink is an SDD-level enhancement, not a new
   CR.

2. **Registry-promotion operator-token auth (FEATURE_PROPOSAL B4).**
   `Registry.mark_validated(strategy_id)` already exists (shipped
   2026-05-08 in `strategy_lab/registry.py:95`); what's missing is
   the operator-token wrapper analogous to the kill-switch
   recovery's `HmacOperatorTokenVerifier`. CR-008's
   `strategy_registry` schema gains:
   - `promoted_by` TEXT — operator id from the verified token.
   - `promoted_at` TIMESTAMPTZ — server time of promotion.
   - `promoter_token_hash` TEXT — SHA-256 of the presented token
     for audit (the token itself is never stored).
   - `promotion_rationale` TEXT — free-form, captured at
     promotion time.

   The promotion flow becomes:
   `Registry.request_promotion(strategy_id, op_token,
   rationale)` → token verifier → `mark_validated` →
   audit-log row in `strategy_registry`. Same pattern as
   `safety.state_manager.StateManager.request_recovery`. SRS
   amendment slot: extend REQ_F_MTO_005 with the auth requirement
   in the SDS cascade rather than carving out a new REQ group.

Both additions stay inside CR-008's lifecycle; neither requires
a new CR.

**2026-05-14 — Accepted (full cascade).** Operator decision: CR-008
takes the full lifecycle path in Phase 5 — SRS amendment, then SDS,
SDD, Test Plan, then code. The other four CRs accepted on
2026-05-14 (CR-006 / CR-001 / CR-004 / CR-002) get design-only
cascades with implementation deferred to Phase 6; CR-008 ships
code now because the persistence layer is load-bearing for
CR-013/014/015 (regime detector / fundamentals / trade rationale)
and for the FEATURE_PROPOSAL B3 + B4 gaps (backtest archive and
operator-token-authenticated promotion). CR-008 sits first in the
batch (CR-008 → CR-006 → CR-001 → CR-004 → CR-002) so CR-006's
multi-account SRS can reference the persistence schema rather than
the inverse, and so the schema's `*_account_id` columns land
account-aware on day one — no second migration when CR-006's code
lands in Phase 6. New REQ ids reserved for the SRS amendment:
`REQ_F_PER_001..010`, `REQ_NF_PER_001`. SDS / SDD continuations
will introduce `REQ_SDS_PER_001..` and `REQ_SDD_PER_001..` slots.

**2026-05-14 — In-Progress.** All four design gates landed in a
single sitting: SRS at `fcbaf9d` (REQ_F_PER_001..010,
REQ_NF_PER_001), SDS at `24b1907` (REQ_SDS_PER_001..004), SDD at
`dbbb125` (REQ_SDD_PER_001..008, §11.6 pseudo-code), Test Plan at
`e9f4a27` (TC_PER_001..012). All 23 new REQs sit at status `TP` in
`docs/traceability.csv`. Phase 5 implementation slice opens:
`trading_system/persistence/{connection, schema, mappers,
repositories, migrations/0001_init.sql}` plus the
`FileSnapshotSink` migration toggle behind the existing
`SnapshotSink` Protocol.

**2026-05-14 — Done.** Implementation landed in two main-repo
commits. `a401caa` shipped the foundation: `Connection` (PRAGMA-
pinned WAL, single-file SQLite), `MigrationRunner` (idempotent +
SHA-256-locked, dry-run supported), `0001_init.sql` (7 tables;
every row carries `account_id TEXT NOT NULL DEFAULT 'default'` so
CR-006's Phase-6 implementation is a code-only change),
Decimal/datetime mappers, `PortfolioRepository`, 18 tests
(TC_PER_001..006 / 010..012). The closeout commit shipped the
remaining three repositories: `RegistryRepository` with HMAC-gated
`request_promotion` (raw token never persisted — only its SHA-256
hash plus the audit row), `BacktestResultRepository` (archive →
lookup round-trips bit-identically on the replay tuple per
REQ_NF_PER_001), and `KillSwitchSnapshotRepository` (drop-in
`SnapshotSink` Protocol replacement for `FileSnapshotSink` — the
`safety.snapshot_backend: filesystem | persistence` toggle keeps
the legacy JSON-lines path available as an export option). 36
persistence tests; full suite 1001 passed. **All 23 PER REQs sit
at status `TEST` in `docs/traceability.csv`**: REQ_F_PER_001..010,
REQ_NF_PER_001, REQ_SDS_PER_001..004, REQ_SDD_PER_001..008.
CR-008 closes; the layer is ready for CR-013 / CR-014 / CR-015
implementation slices and for CR-006 Phase-6 (the multi-account
schema is already in place — Phase 6 is purely a code change at
the repository call sites).

---

## CR-009 — Yahoo Finance backtest data feed (yfinance, cached)

*Status:* **Done**
*Proposed:* 2026-05-08 by Laurent Fazio
*Accepted:* 2026-05-08 by Laurent Fazio
*Lifecycle gates re-approved:* SRS @ `9f10915`, SDS @ `422ce10`, SDD @ `9b4dd18`, Test Plan @ `e101949` (all 2026-05-08)
*Implemented:* 2026-05-08 across main-repo commits `90db016`, `1f4f4d1`, `db7612d`, plus the closeout commit
*Last update:* 2026-05-08
*Related approved REQs:* REQ_F_BCT_001 (deterministic feed),
REQ_NF_DET_001 (full determinism), REQ_NF_REP_001 (reproducibility),
REQ_F_BCT_005 (dividend events consumed by simulator),
REQ_F_SCR_001 (fundamentals for screener — *not* in scope of this CR;
see Open questions), REQ_SDS_INT_002 (`MarketDataProvider` interface),
REQ_SDD_API_007 (`bars` strictly ascending order),
REQ_SDD_ERR_002 (categorized `Err` strings at adapter boundaries),
REQ_NF_LOG_001 (timestamped logs), REQ_C_CLA_002 (Claude / live
modules SHALL NOT depend on unofficial scrapers — drives the
backtest-only restriction below).
*Tentative new REQ ids (pending acceptance):* `REQ_F_DAT_001`
through `REQ_F_DAT_010` (functional surface of the new adapter and
its cache discipline), `REQ_NF_DAT_001` (cache-pin determinism
contract), `REQ_SDS_DAT_001..003` (architecture: adapter sits at
L2 / `data/`; cache is the system of record; live path explicitly
forbidden), `REQ_SDD_DAT_010..014` (continuation of the existing
`REQ_SDD_DAT_*` group: Bar / Dividend mapping, Yahoo-suffix symbol
resolution, error categories, retry/backoff), `REQ_TP_DAT_*` (test
plan additions: cache hit/miss, snapshot determinism across runs,
Yahoo-revision-tolerance via cache pin).

### Motivation

Today the only `MarketDataProvider` is `MockMarketDataProvider`, a
seeded synthetic-bar generator. It exists for unit tests and the
deterministic engine path, but every realistic backtest the operator
wants to run — "how would my dividend-aristocrat strategy have done
in EU equities through the 2026 mid-year drawdown?" — needs **real
historical OHLCV and dividends**. The mock cannot answer it.

Filling that gap with a Yahoo-Finance-backed adapter (via the
`yfinance` library) is the cheapest path to a "real-data backtest"
on day one. yfinance is open-source, requires no API key, and ships
the OHLCV + dividend coverage the screener / strategies / backtest
engine already consume. It is **unsuitable for live trading**: it
scrapes Yahoo's web pages via undocumented endpoints, breaks
unannounced, has rate limits, and (separately) Yahoo's ToS does not
authorize scraping. This CR therefore introduces a strictly
**backtest-only** data path; the live `MarketDataProvider` will use
a different concrete adapter chosen alongside the live broker.

### Scope

A new layer-2 module ``data/yfinance/`` (the existing ``data/``
package gains a sub-package; the public Protocol — ``data/provider.py``
— is unchanged) with:

- ``provider.py`` — ``YFinanceMarketDataProvider`` implementing
  `MarketDataProvider`. Reads from a local cache by default; on
  cache miss it calls `yfinance.download(...)` once, persists the
  rows to the cache, and returns from cache on every subsequent
  call. Live network access is gated behind an explicit
  `allow_network: bool = False` constructor flag so a CI / replay
  run can be configured to never hit the network.
- ``cache.py`` — ``YFinanceCache`` (filesystem-backed for the v1
  slice; the Open questions section discusses whether to migrate to
  CR-008's SQLite once that lands). Cache key:
  ``(symbol, timeframe, start, end)``. Files store the canonical
  list of `Bar` and `Dividend` rows in a stable on-disk format
  (JSON Lines for v1 — Decimal as TEXT, datetimes as ISO-8601 — so
  the cache is human-readable and `git diff`-able).
- ``mappers.py`` — pure functions:
  ``yfinance.DataFrame -> list[Bar]`` and
  ``yfinance.Series -> list[Dividend]``. Decimal-typed throughout
  (no float leaks past the boundary). Yahoo's `Adj Close` is
  recorded but not used as `Bar.close`; we keep the **unadjusted
  close** in `Bar.close` and surface adjustments via dividends, so
  the dividend simulator behaves consistently across data sources.
- ``symbols.py`` — Yahoo-suffix lookup for our ``Instrument.id``
  shape. The screener already produces tickers like ``ASML.AS`` and
  ``BNP.PA`` which match Yahoo's convention; the helper handles the
  exceptions (US tickers carry no suffix; some London listings use
  ``.L``).
- A no-network CI mode: tests that depend on yfinance pin a
  pre-recorded cache as a fixture (committed to the repo or
  generated by a one-time recorder script) so the test suite stays
  deterministic and offline.

The change does **not** touch ``BrokerAdapter`` or the live trading
path. It does not introduce a fundamentals source — yfinance's
`Ticker.info` is unreliable for the `Fundamentals` shape and is
explicitly out of scope (see Open questions).

### Affected artifacts

- **SRS:** new functional requirements REQ_F_DAT_001..010 covering
  the adapter's contract (cache-first read, network gating,
  Decimal-only on the boundary), the backtest-only restriction
  (REQ_C_CLA_002 amplified), and a new non-functional REQ
  REQ_NF_DAT_001 ("cache is the system of record — once a
  `(symbol, range)` pair is cached, subsequent backtests SHALL be
  bit-identical regardless of Yahoo-side revisions").
- **SDS:** new section under §3 (`data/`) documenting
  ``YFinanceMarketDataProvider`` and ``YFinanceCache`` as
  L2 components; one new flow diagram showing
  cache-miss -> network -> persist -> read; explicit ban on the
  adapter being constructed in live mode.
- **SDD:** continuation of the `REQ_SDD_DAT_*` group with rows for
  the Yahoo-suffix mapping, the error categories
  (`data:network`, `data:rate_limited`, `data:not_found`,
  `data:cache_corrupt`), retry/backoff (max 3 attempts on transient
  errors per the existing REQ_SDD_ERR_005 pattern), and the
  pseudo-code for `bars` / `dividends` cache-first semantics.
- **Test Plan:** new TC group `TC_DAT_*` covering: cache hit
  short-circuits the network path; cache miss persists then reads;
  cache pin survives a Yahoo-side revision (simulated by mutating
  the upstream mock); offline-only mode never opens a socket;
  Decimal precision is preserved across cache round-trip;
  Yahoo-suffix lookup hits the right symbol for EU listings.
- **Code modules:** new `data/yfinance/` (provider, cache, mappers,
  symbols); new fixtures under `tests/data/yfinance/`. No changes
  to `backtesting/`, `risk/`, `strategies/`, or other existing
  modules — the new adapter is plug-compatible with the existing
  Protocol.

### Open questions

1. **Cache backend.** Filesystem (JSON Lines) for v1 ships in
   isolation; if CR-008 (SQLite + ORM) lands first, the cache could
   instead live in a `yfinance_bars` / `yfinance_dividends` table.
   Recommendation: **filesystem v1 now; migrate to SQLite when
   CR-008 is `In-Progress`** to avoid blocking either CR on the
   other.
2. **Fundamentals.** `yfinance.Ticker.info` returns a free-form
   dict that does not cleanly map onto `Fundamentals` (yield,
   payout_ratio, free_cash_flow, debt_equity,
   dividend_history_years). Recommendation: **out of scope here**;
   open a follow-up CR that picks a fundamentals source (FMP, EOD
   Historical Data, manual seed registry) and ships it
   independently. Until then `MockMarketDataProvider`'s
   `register_fundamentals` remains the source for screener tests
   under the new adapter.
3. **Yahoo's ToS.** Yahoo Finance's terms of service prohibit
   automated scraping. yfinance is widely used for academic /
   personal backtesting with no enforcement record, but operators
   running this in a commercial setting should be aware. The CR's
   acceptance gate should record an explicit operator decision on
   tolerance for this risk; the adapter docstring will carry the
   caveat.
4. **Symbol coverage.** EU exchanges Yahoo doesn't cover well
   (Euronext Brussels segments, smaller German ones) need a
   fallback or registry map. Recommendation: ship with EU-AS / EU-PA
   / DE-DAX coverage in v1; document gaps; expand on demand.
5. **Adjustment handling.** Yahoo provides `Close` (raw) and
   `Adj Close` (adjusted for splits + dividends). We pin
   `Bar.close = raw close` and deliver dividends as separate
   events so the dividend simulator does not double-count. This
   matches the Phase 5 step 10 SDD §6.3 contract; document the
   choice in `mappers.py`.
6. **Determinism vs. data freshness.** A cached `(symbol, range)`
   never re-fetches even if the operator wants the latest revision.
   Recommendation: a `--refresh-cache` CLI flag on the recorder
   script invalidates entries; routine backtests stay
   bit-identical.
7. **Test offline-only mode.** CI must not hit Yahoo (flake +
   ToS). Pre-recorded fixtures committed under `tests/data/yfinance/
   fixtures/` keep the suite hermetic; the recorder script lives
   under `tools/` and is operator-run, not CI-run.

### Notes / discussion

- **Why now.** Phase 5 step 10 (`backtesting/`, completed
  2026-05-08) ships a deterministic engine consuming the
  `MarketDataProvider` Protocol, but the only concrete provider
  today is the mock. This CR is the smallest credible step to a
  "real-data backtest on EU dividend stocks" demo — directly aligned
  with the `trading-bot.md` spec's primary use case.
- **Relationship to other CRs.**
  - **CR-008 (persistence)** — once accepted and `In-Progress`,
    the yfinance cache migrates from filesystem to SQLite so the
    audit trail / replay story is unified. Until then, JSON Lines
    on disk is fine.
  - **CR-007 (Monte Carlo)** — orthogonal: Monte Carlo synthesizes
    paths from a base history; this CR provides the base history.
  - **CR-002 (quant hypothesis layer)** — orthogonal but
    complementary: real historical data lets hypotheses be tested
    against actual regimes, not synthetic ones.
- **Live trading.** The accepted SRS amendment must add a
  hard-rule REQ that forbids the yfinance adapter from being
  selected in live mode (mirrors the existing REQ_C_CLA_002 spirit
  for live execution). The adapter's constructor should also panic
  if the system config has `run_mode: live`.
- **Operator triage.** Recommended next step on acceptance: SRS
  amendment cycle (~½ day), SDS section (~½ day), SDD
  pseudo-code + new REQ_SDD_DAT_* rows (~½ day), Test Plan
  TC_DAT_* (~½ day), then the implementation slice (~1-2 days for
  the v1 filesystem cache, +1 day for fixtures, +1 day for
  integration with the existing engine).
- **2026-05-08 — Accepted.** Operator decision recorded; CR moves
  from `Proposed` to `Accepted`. Per `REQ_NF_LIF_002` the lifecycle
  cascade now opens: SRS amendment first (new functional REQs
  `REQ_F_DAT_001..010` + non-functional `REQ_NF_DAT_001`), then
  SDS section, then SDD pseudo-code, then Test Plan TC_DAT_*, then
  code. Each phase is gated and re-approved before the next begins.
  Status will move to `In-Progress` once the SRS amendment lands
  and is re-approved on the wiki, and to `Done` once the code path
  reaches `TEST` in `docs/traceability.csv` for every new REQ.
- **2026-05-08 — In-Progress.** All four lifecycle gates landed
  in a single sitting: SRS at `9f10915` (REQ_F_DAT_001..010,
  REQ_NF_DAT_001), SDS at `422ce10` (REQ_SDS_DAT_001..004), SDD at
  `9b4dd18` (REQ_SDD_DAT_010..013, §3.5 pseudo-code), Test Plan at
  `e101949` (TC_DAT_004..016). All 19 new REQs sit at status `TP`
  in `docs/traceability.csv`. Phase 5 implementation slice opens:
  `data/yfinance/{provider,cache,mappers,symbols}.py`, fixture
  recorder under `tools/`, integration with the existing engine
  via the unchanged `MarketDataProvider` Protocol surface.
- **2026-05-08 — Done.** Implementation landed across four
  commits: `90db016` (cache + mappers + symbols), `1f4f4d1`
  (provider + retry + live-mode panic), `db7612d` (engine
  integration + committed JSON Lines fixtures), and the closeout
  commit (`tools/yfinance_recorder.py` + `pyproject.toml`
  `[yfinance]` extra + this status update). All 19 new REQs reach
  `TEST` in `docs/traceability.csv`. Two design discipline
  receipts to highlight: (1) yfinance and pandas are absent from
  `sys.modules` for the entire test suite — the cache + a small
  duck-typed mapper API keep the runtime hermetic; (2) the
  provider's constructor panics on `run_mode == "live"`, so the
  unofficial-scraper risk cannot leak into production decisions.

---

## CR-010 — Sector rotation (Phase 5)

*Status:* **Done**
*Proposed:* 2026-05-08 by Laurent Fazio
*Accepted:* 2026-05-08 by Laurent Fazio
*Lifecycle gates re-approved:* SRS @ `190d040`, SDS @ `721c216`, SDD @ `879c108`, Test Plan @ `0ee0c16` (all 2026-05-08)
*Implemented:* 2026-05-14 across main-repo commits `20da57d` + the closeout commit
*Last update:* 2026-05-14
*Related approved REQs:* REQ_F_CAP_010 (Phase 5 allocation tilt to
≈55% lower-vol core / 15% tactical / 15% structured / 10% turbos /
5% cash), REQ_F_STR_001 (core dividend strategy), REQ_F_RSK_002
(class caps), REQ_F_SCR_001 (sector field on `Fundamentals`).
*Tentative new REQ ids (pending acceptance):* `REQ_F_SCT_001` through
`REQ_F_SCT_007`, `REQ_NF_SCT_001` (rotation determinism),
`REQ_SDS_SCT_001..003`, `REQ_SDD_SCT_001..006` (continuation of the
existing `REQ_SDD_*` groups), `REQ_TP_SCT_*`.

### Motivation

Phase 5 (Wealth Preservation) must tilt allocation across sectors as
regimes evolve — staying overweight in late-cycle defensives during
bear regimes, rotating to cyclicals in early-bull, etc. The screener
already attaches a `sector` field to every `Fundamentals` snapshot,
and the strategies layer already runs allocation via
`AllocationBucket`, but no module today computes sector-level tilts
or enforces holding-period constraints. CLAUDE.md describes sector
rotation as a Phase-5 capability; the SRS/SDS/SDD have no
corresponding requirements.

Concrete pain point: the operator's Phase-5 mandate ("≈55% lower-vol
core") cannot be honoured stop-on-stop without a sector-aware
rotation engine. Today the engine spreads the 55% across whatever
the screener emits; that's accidentally sector-balanced at best.

### Scope

A new layer-3 module `wealth_ops/sector_rotator/` with:

- `regime_sector_bias.py` — table mapping `MarketRegime` to a
  sector-tilt vector (e.g., BEAR -> overweight `consumer_staples`,
  `utilities`; underweight `discretionary`, `tech`).
- `rotator.py` — `SectorRotator.evaluate(state) -> list[RotationProposal]`
  emitting proposed reweightings; the existing strategy layer
  consumes proposals as it does any other.
- `policy.py` — `RotationPolicy(min_holding_days, max_rotations_per_quarter,
  whipsaw_dampener)`; rejects proposals that would whipsaw inside
  the holding window.
- Integration with `AllocationBucket` (sectors are *sub-buckets*
  within `STOCK`; rotator produces relative-weights, the existing
  buckets enforce absolute caps).

The change does NOT touch the live broker path, the kill switch, or
the tax engine. It DOES add a new SRS group (`REQ_F_SCT_*`) and a
new SDS section under §3 documenting the L3 sub-package.

### Affected artifacts

- **SRS:** new `REQ_F_SCT_001..007` (rotator existence, regime->bias
  table, holding-period constraint, whipsaw guard, sector data
  source, rotation cap, decision provenance) + `REQ_NF_SCT_001`
  (deterministic given fundamentals + regime + clock).
- **SDS:** new section §3.x for `wealth_ops/sector_rotator/` as L3;
  one flow diagram showing
  `screener -> sector_rotator -> strategies -> risk`.
- **SDD:** continuation of `REQ_SDD_ALG_*` group with rows for the
  bias table, the holding-period state machine, and the
  whipsaw-dampener algorithm.
- **Test Plan:** new `TC_SCT_*` group covering bias-table
  determinism, holding-period blocking, regime-transition rotation,
  whipsaw rejection, and integration with the screener output.
- **Code modules:** new `trading_system/wealth_ops/sector_rotator/`
  package; tests under `tests/wealth_ops/sector_rotator/`.

### Open questions

1. **Sector taxonomy.** The screener uses free-form strings
   (`tech`, `industrials`, ...). For rotation, do we need a fixed
   enum (GICS-level-1, ICB) so the bias table is exhaustive?
   Recommendation: **operator-supplied taxonomy** registered at
   startup; the bias table is keyed on the same vocabulary.
2. **Holding-period default.** 30 / 60 / 90 days? Recommendation:
   60 days as the v1 default; configurable in `meta_loop.yaml`.
3. **Regime detector dependency.** The SDD references
   `MarketRegime` everywhere but no canonical regime detector ships
   in the repo today (it's hand-set in tests). Should this CR
   include the detector, or assume one lands first? Recommendation:
   **assume regime is supplied externally** (operator or
   strategy_lab); a detector is a separate CR.
4. **Interaction with EnsembleStrategy (Phase 6).** Risk-parity in
   `strategies/ensemble.py` already produces weights at the
   strategy level. Do those get composed with sector tilts, or does
   the ensemble override? Recommendation: tilts are produced as
   *advisory weights*; the ensemble's risk-parity is the
   authoritative weight layer in Phase 6 (Phase-5 ensembles can
   weight by sector tilt).

### Notes / discussion

- **Why now.** With `data/yfinance/` (CR-009) shipping, real
  multi-year EU equity history is available; sector rotation is
  the first Phase-5 capability that the historical data unlocks
  meaningfully (synthetic mock data has no sector signal).
- **Relationship to other CRs.**
  - **CR-007 (Monte Carlo)** — orthogonal; rotation paths can be
    Monte-Carlo'd once both ship.
  - **CR-008 (persistence)** — the rotator's holding-period state
    needs to survive restarts; persistence integration is a small
    follow-up once both are In-Progress.
  - **CR-011 (currency hedging)** — orthogonal but related: a
    sector tilt that adds non-EUR exposure should compose with the
    hedge ratio.
- **2026-05-08 — Accepted.** Operator decision recorded; CR moves
  from `Proposed` to `Accepted`. Per `REQ_NF_LIF_002` the lifecycle
  cascade now opens: SRS amendment first (new functional REQs
  `REQ_F_SCT_001..007` + non-functional `REQ_NF_SCT_001`), then
  SDS section, then SDD pseudo-code, then Test Plan TC_SCT_*, then
  code under `wealth_ops/sector_rotator/`. Each phase is gated and
  re-approved before the next begins. Status will move to
  `In-Progress` once the SRS amendment lands and is re-approved on
  the wiki, and to `Done` once the code path reaches `TEST` in
  `docs/traceability.csv` for every new REQ.
- **2026-05-08 — In-Progress.** All four lifecycle gates landed in
  a single sitting: SRS at `190d040` (REQ_F_SCT_001..007,
  REQ_NF_SCT_001), SDS at `721c216` (REQ_SDS_SCT_001..003), SDD at
  `879c108` (REQ_SDD_SCT_001..007, §11.5 pseudo-code), Test Plan
  at `0ee0c16` (TC_SCT_001..009). All 18 new REQs sit at status
  `TP` in `docs/traceability.csv`. Phase 5 implementation slice
  opens: `wealth_ops/sector_rotator/{taxonomy, regime_sector_bias,
  policy, rotator}.py`, integration via the existing strategy
  layer (proposals consumed alongside `TradeProposal` rows), no
  Protocol changes.
- **2026-05-14 — Done.** Implementation landed across two
  main-repo commits: `20da57d` (RotationProposal in models/meta.py
  + taxonomy + regime_sector_bias + policy + 22 tests) and the
  closeout commit (SectorRotator + 15 rotator tests + TASKS.md
  tick + status update). All 18 CR-010 REQs reach `TEST` in
  `docs/traceability.csv`. Two discipline receipts: (1) the phase
  guard short-circuits before any input is consulted
  (`test_rotator::test_below_phase_5_returns_empty` parametrised
  over phases 1-4), and (2) the rotator's runtime surface is
  exactly the four public types — no Strategy Protocol changes,
  no broker-adapter touches.

---

## CR-011 — Currency hedging (Phase 5)

*Status:* **Done**
*Proposed:* 2026-05-08 by Laurent Fazio
*Accepted:* 2026-05-15 by Laurent Fazio (full Phase-5 cascade — closes the last open Phase-5 hedging gap from CLAUDE.md's wealth-preservation list; design **and** Phase-5 code)
*Lifecycle gates re-approved:* SRS @ `9ea3637`, SDS @ `1936020`, SDD @ `45d94f0`, Test Plan @ `2be25a8` (all 2026-05-15)
*Implemented:* 2026-05-15 in one main-repo commit. 14 FXH REQs at TEST; 50 tests across policy + forward + exposure + hedger + ledger + structural audits.
*Last update:* 2026-05-15
*Related approved REQs:* REQ_F_CAP_010 (Phase 5 mandates hedging),
REQ_F_RSK_004 (Phase 5+ portfolio-level vol cap),
REQ_F_BRK_001 (BrokerAdapter must support FX instruments — the
adapter contract today doesn't carry currency-overlay semantics
explicitly), REQ_C_TAX_001 (tax discipline applies; FX P&L is
realized in EUR).
*Tentative new REQ ids (pending acceptance):* `REQ_F_FXH_001`
through `REQ_F_FXH_006`, `REQ_NF_FXH_001` (deterministic hedge
sizing), `REQ_SDS_FXH_001..002`, `REQ_SDD_FXH_001..005`,
`REQ_TP_FXH_*`.

### Motivation

Phase 5+ explicitly requires hedging on non-EUR exposure
(CLAUDE.md: "currency hedging on non-EUR exposure"). A Phase-5
portfolio with 30+ positions across EU + UK + Swiss + US tickers
will carry meaningful FX risk that the existing `risk/` engine
doesn't model: the portfolio-level vol cap (REQ_F_RSK_004) treats
all exposure as if it shared a single base currency.

Concrete pain point: a 5% USD-denominated position has both equity
risk AND FX risk; today the system treats it as pure equity risk.
For a Phase-5 mandate this under-models risk by a meaningful margin.

### Scope

A new layer-3 module `wealth_ops/fx_hedger/` with:

- `exposure.py` — `compute_fx_exposure(portfolio) -> dict[Currency,
  Decimal]` returning the share of equity in each non-base
  currency.
- `hedger.py` — `FXHedger.propose_hedges(exposures, policy) ->
  list[HedgeProposal]` emitting forward-currency hedges for each
  non-EUR currency above the threshold.
- `policy.py` — `HedgePolicy(threshold_pct, target_hedge_ratio,
  rebalance_frequency)`. Default: hedge 80% of any non-EUR exposure
  above 5% of equity, rebalance monthly.
- A new `Instrument.cls = FX` (or a sub-class `FXForward(Instrument)`)
  so the existing broker adapter / portfolio plumbing can carry
  FX positions; the local broker adapter mocks fills.
- Integration with the risk engine: the FX hedge contributes
  *negative* FX-vol to the portfolio-vol calculation, NOT zero
  exposure (that would be wrong: the hedge has its own basis
  risk).

### Affected artifacts

- **SRS:** new `REQ_F_FXH_001..006` (hedger existence, threshold
  trigger, rebalance frequency, instrument shape, policy
  configuration, P&L tax-treatment in EUR) + `REQ_NF_FXH_001`
  (deterministic hedge sizing).
- **SDS:** new section §3.x for `wealth_ops/fx_hedger/` as L3;
  may require a new `Instrument.cls = FX` enum value
  (touches REQ_SDD_TYP_*).
- **SDD:** continuation of `REQ_SDD_*`; algorithms for
  exposure aggregation, threshold logic, and hedge-sizing math
  (forward-rate-driven notional).
- **Test Plan:** new `TC_FXH_*` group covering exposure
  computation, threshold gating, rebalance scheduling, hedge
  basis-risk modelling, EUR-tax of FX P&L.
- **Code modules:** new `trading_system/wealth_ops/fx_hedger/`
  package + a possible extension of `models/instrument.py`.

### Open questions

1. **Instrument.cls extension.** Adding `FX` to `InstrumentClass`
   touches every consumer of that enum (risk mapping, allocation
   buckets, screener type filters). Is the scope-creep acceptable,
   or do we keep FX hedges as a separate ledger that doesn't enter
   `Position` at all? Recommendation: **separate ledger** for v1
   (`FXHedgeLedger`); promote to `InstrumentClass.FX` in a
   follow-up CR if multi-asset modelling needs it.
2. **Hedge instrument.** FX forwards (most accurate, T+30 typical)
   vs FX swaps vs ETF proxies (e.g., `EUUSDT.AS`) — which is
   tradable through the `LocalBrokerAdapter`'s contract today?
   Recommendation: **forward**, modelled as a deterministic mark
   each day in the simulator; live brokers will implement.
3. **Tax treatment.** FX hedge P&L is realized in EUR — does the
   30% CTO rate apply, or is it counted as a reduction of the
   underlying equity position's gain? Recommendation: **separate
   line item under REQ_F_TAX_001**; discuss with ops before
   freezing.
4. **Cost of hedging.** Forward points (carry) reduce hedge
   effectiveness; the v1 implementation can ignore carry, but a
   follow-up CR should add a carry model.
5. **Interaction with CR-010 (sector rotation).** A rotation that
   tilts toward EU sectors reduces FX exposure organically; the
   hedger should re-evaluate after each rotation rather than on a
   fixed cadence.

### Notes / discussion

- **Why now.** Phase-5 mandates this hedging explicitly; without
  it, the portfolio-vol cap (REQ_F_RSK_004) is a fiction for
  any deployment with non-EUR exposure.
- **Relationship to other CRs.**
  - **CR-009 (yfinance)** — yfinance returns prices in the
    listing currency; the hedger consumes those prices unmodified
    and applies FX rates separately. No coupling.
  - **CR-010 (sector rotation)** — orthogonal but compositional.
  - **CR-008 (persistence)** — hedge ledger persists alongside
    positions; unifies on SQLite when CR-008 is In-Progress.

**2026-05-15 — Accepted (full Phase-5 cascade).** Operator
decision: CR-011 joins the Phase-5 implementation backlog
alongside CR-013/014/015. The Phase-5 wealth-preservation list
already cited currency hedging (CLAUDE.md §"Phase 5 — Wealth
Preservation"); without a CR the requirement was a phantom.
CR-008 (persistence) shipped on 2026-05-14 — the hedge ledger
will use the same SQLite + Decimal + Result discipline; CR-006
(multi-account) design landed on 2026-05-15 — the hedger is
account-scoped from day one (per-account FX exposure, per-account
hedge policy). Open questions 1 (separate ledger over
`InstrumentClass.FX`) and 2 (FX forwards as the v1 instrument with
deterministic daily mark) are pinned for the SRS amendment; open
questions 3-5 (tax treatment, carry, CR-010 interaction) move
into the SRS / SDS discussion. Sequencing: CR-001 / CR-004 /
CR-002 finish their design-only cascades first; then CR-013 /
CR-014 / CR-015 / **CR-011** start their Phase-5 implementation
slices in the order they were accepted.

**2026-05-15 — Done.** Implementation landed in one main-repo
commit after the four design wiki commits:

- SRS @ `9ea3637` — `REQ_F_FXH_001..006` + `REQ_NF_FXH_001`.
- SDS @ `1936020` — §3.30 `wealth_ops/fx_hedger/` (L3) +
  `REQ_SDS_FXH_001..002`.
- SDD @ `45d94f0` — §11.14 pseudo-code + `REQ_SDD_FXH_001..005`.
- Test Plan @ `2be25a8` — `§3.15j TC_FXH_001..010`.
- Code: `trading_system/wealth_ops/fx_hedger/{__init__, policy,
  forward, exposure, hedger, ledger}.py`:
  - `HedgePolicy` frozen dataclass — defaults `threshold_pct=5%` /
    `target_hedge_ratio=80%` / `monthly`.
  - `FXForward` + `FXForwardState` + `HedgeProposal` frozen rows
    with the SRS-pinned invariants (currency != base, positive
    rates, CLOSED requires exit fields, OPEN forbids exit fields).
  - `compute_fx_exposure` pure aggregator — caller marks positions
    to base before invocation; zero-share + base currency filtered.
  - `FXHedger.propose_hedges` strict-above-threshold + alphabetical
    `Currency.value` ordering for replay determinism.
  - `FXHedgeLedger` append-only with `open` / `close` / `mark` /
    `realized_pnl_gross` / `realized_pnl_after_tax` (the latter
    taxes gains at 30%; losses pass through pre-tax per
    REQ_F_FXH_006).
- Tests (50 total across 6 files):
  - TC_FXH_001 policy invariants + defaults; TC_FXH_002 forward
    invariants; TC_FXH_003 pure exposure semantics; TC_FXH_004
    strict-above-threshold gating; TC_FXH_005 notional formula;
    TC_FXH_006 deterministic Currency.value ordering; TC_FXH_007
    ledger open/close happy path; TC_FXH_008 categorised Err on
    not_found / already_closed; TC_FXH_009 pure mark formula;
    TC_FXH_010 tax treatment (gain × 0.70 / loss pass-through).
  - Plus structural audits for REQ_F_FXH_001 (public surface
    exports) + REQ_SDS_FXH_001 (no `InstrumentClass.FX` extension;
    no imports of `risk` / `screener` / `structured_products`) +
    REQ_SDS_FXH_002 (every public dataclass is frozen).

All 14 FXH REQs at TEST. Total tracked REQs: 431. Full suite:
1149 passed.

**Phase-5 implementation queue closed.** CR-011 is the last
Phase-5 implementation; the queue now consists only of Phase-6
work (CR-001 / CR-002 / CR-004 / CR-006 design cascades — their
implementation slices open in Phase 6).

---

## CR-012 — Hedge overlay manager (Phase 6)

*Status:* **Accepted (design cascade complete; implementation Phase 6)**
*Proposed:* 2026-05-08 by Laurent Fazio
*Accepted:* 2026-05-16 by Laurent Fazio (acceptance only — design cascade lands after CR-007 so overlay sizing can reference Monte-Carlo shock distributions; REQ_F_HOV_* / REQ_NF_HOV_001 / REQ_SDS_HOV_* / REQ_SDD_HOV_* / REQ_TP_HOV_* ids now reserved per REQ_NF_LIF_001 — immutable)
*Lifecycle gates re-approved:* SRS @ `4db591e`, SDS @ `7b4f2d9`, SDD @ `3e901db`, Test Plan @ `cd6cda6` (all 2026-05-16)
*Last update:* 2026-05-16
*Related approved REQs:* REQ_F_CAP_011 (Phase 6 hedge overlay
required), REQ_F_RSK_004 (portfolio-level vol cap),
REQ_F_STR_004 (Phase-6 ensemble strategy — already shipped),
REQ_F_PRT_002 (Phase-6 NAV / attribution — already shipped),
REQ_F_BRK_001 (broker adapter contract).
*Tentative new REQ ids (pending acceptance):* `REQ_F_HOV_001`
through `REQ_F_HOV_005`, `REQ_NF_HOV_001` (deterministic overlay
sizing), `REQ_SDS_HOV_001..002`, `REQ_SDD_HOV_001..004`,
`REQ_TP_HOV_*`.

### Motivation

Phase 6 (Scale / Institutional, > 1M €) requires a portfolio-level
hedge overlay (CLAUDE.md: "Mandatory hedging overlay") — index
puts, equity-index futures, vol-overlay positions sized to the
portfolio's beta and target vol. The existing `risk/` engine
enforces a vol cap *retrospectively* (post-trade kill-switch
trigger); the overlay is *prospective* — it sizes hedges so the cap
binds gracefully rather than triggering DEGRADE.

Concrete pain points:
- Without an overlay, a 1M+ EUR portfolio has only the kill switch
  between it and a regime-shock drawdown.
- The existing `EnsembleStrategy` vol-targets *strategy weights*
  (REQ_SDD_ALG_010) but not portfolio-level beta exposure; an
  overlay closes that gap.

### Scope

A new layer-4 module `institutional/hedge_overlay/` with:

- `exposure.py` — `compute_portfolio_beta(portfolio, benchmark) ->
  Decimal` rolling beta against an index benchmark.
- `overlay.py` — `HedgeOverlay.size(portfolio, target_beta,
  target_vol) -> list[OverlayProposal]` emitting index futures or
  ETF-put proposals to bring beta + vol into target.
- `policy.py` — `OverlayPolicy(target_beta, target_vol,
  rebalance_frequency, max_overlay_pct)`. Default: target_beta
  0.5, target_vol 12% (Phase-6 vol cap), rebalance weekly,
  max_overlay_pct 25% of equity.
- `instruments.py` — concrete `IndexFuture` and `IndexPut`
  instrument types (or, again, a separate ledger); the hedger
  emits hedge proposals consumed by the existing strategy layer.

### Affected artifacts

- **SRS:** new `REQ_F_HOV_001..005` (overlay manager existence,
  beta-targeting, vol-targeting, rebalance frequency, max overlay
  share).
- **SDS:** new section §3.x for `institutional/hedge_overlay/`;
  flow diagram showing
  `analytics -> hedge_overlay -> strategies -> risk`.
- **SDD:** continuation of `REQ_SDD_*`; algorithms for
  rolling-beta (window length, decay), put-option Black-Scholes
  pricing approximation, and overlay-sizing math.
- **Test Plan:** new `TC_HOV_*` group covering deterministic beta
  given history, target-beta achievement under known shocks,
  rebalance scheduling, max-overlay enforcement.
- **Code modules:** new `trading_system/institutional/hedge_overlay/`
  package + likely a new instrument hierarchy
  (`IndexFuture`, `IndexPut`).

### Open questions

1. **Hedge instruments.** Index futures vs index puts vs vol ETFs
   — different cost / convexity profiles. Recommendation: ship
   **index futures only** in v1 (linear delta hedge); a follow-up
   CR adds option-based overlays once a pricer is in place.
2. **Benchmark choice.** EuroSTOXX 50, MSCI Europe, or a custom
   blended benchmark? Operator-configurable; v1 default
   EuroSTOXX 50.
3. **Beta computation window.** 60-day rolling vs exponentially
   weighted? Recommendation: **60-day rolling** by default to
   match REQ_F_RSK_003 (correlation guard window).
4. **Cost model.** Overlay carries roll cost (futures) and time
   decay (options). Recommendation: **carry-cost model in
   v1** for futures; defer option theta to a follow-up.
5. **Interaction with CR-011 (currency hedging).** A non-EUR
   index future contributes both equity and FX exposure; the
   overlay manager and FX hedger must coordinate. Recommendation:
   **EUR-denominated overlays only** in v1 to side-step the
   coordination.

### Notes / discussion

- **Why now.** Phase 6 deployments are >1M € — meaningful capital
  for a single-shock event. The overlay is the only Phase-6
  feature with no existing implementation; everything else
  (vol-targeting, risk-parity, NAV / attribution, ensemble
  strategy) already ships under REQ_F_STR_004 / REQ_F_PRT_002.
- **Relationship to other CRs.**
  - **CR-007 (Monte Carlo)** — overlay sizing is meaningfully
    informed by Monte-Carlo'd shock distributions; tighter
    coupling once both ship.
  - **CR-011 (currency hedging)** — orthogonal v1; coordinate
    in a follow-up.
  - **CR-002 (quant hypothesis layer)** — hypotheses about
    benchmark choice / beta windows can run through the
    hypothesis layer once both ship.

**2026-05-16 — Accepted (design cascade complete).** Operator
decision: CR-012 enters the lifecycle. Sequenced **after** CR-007 so
overlay sizing can consume Monte-Carlo shock distributions instead
of relying on historical-vol only — the tightening that the
cross-reference above flagged. Scope locked at v1: portfolio-level
overlay only (no instrument-level hedges — those stay with CR-011),
sized against household-NAV under `REQ_F_PRT_002` and the Phase-6
hedge cap from `REQ_F_CAP_011` (≤ 10% notional exposure per
CLAUDE.md); the determinism gate (`REQ_NF_HOV_001`) is mandatory
— identical inputs ⇒ identical proposals. Phase-gating: overlay
proposals SHALL be a no-op below Phase 6 (REQ_F_CAP_011 mandates
the overlay only at Phase 6+). The hedge ledger reuses CR-011's
`FXHedgeLedger` shape (append-only OPEN→CLOSED rows; deterministic
mark formula) so the persistence repository slot can land via the
same pattern. New REQ id range `REQ_F_HOV_001..005` +
`REQ_NF_HOV_001` (deterministic overlay sizing) + `REQ_SDS_HOV_*`
+ `REQ_SDD_HOV_*` + `REQ_TP_HOV_*` reserved immutably per
REQ_NF_LIF_001 even before the SRS amendment lands.

**2026-05-16 — Design cascade complete.** All four design-phase
gates landed in a single sitting same-day as acceptance, sequenced
after CR-007 so the overlay sizing has a path to consume MC shock
distributions in a follow-up sub-CR:

- **SRS** @ wiki `4db591e` — §3.28 added. `REQ_F_HOV_001..005`
  introduce an `institutional/hedge_overlay/` module shipping a
  portfolio-level hedge overlay: **index futures only in v1**
  (linear delta hedge — option overlays defer to a follow-up CR;
  REQ_F_HOV_001); pure `compute_portfolio_beta` with `window=60`
  matching REQ_F_RSK_003 + categorised `hov:insufficient_history` /
  `hov:degenerate_benchmark` Errs (REQ_F_HOV_002);
  `HedgeOverlay.size` emits at most one `OverlayProposal` per call
  with `notional = (current_beta - target_beta) × equity ×
  hedge_ratio` clamped at `≤ max_overlay_pct × equity` and a no-op
  below Phase 6 (REQ_F_HOV_003); `OverlayPolicy` defaults pinned —
  `target_beta=0.5`, `target_vol=0.12`, `beta_band=0.05`,
  `hedge_ratio=1.0`, `rebalance_frequency=weekly`,
  `max_overlay_pct=0.10` (REQ_F_CAP_011 hard ceiling — operators
  may tighten but not loosen), `benchmark=EUROSTOXX50`
  (REQ_F_HOV_004); separate `OverlayLedger` — **NO
  `InstrumentClass.OVERLAY` extension** — with append-only
  OPEN→CLOSED `IndexFuturePosition` rows, deterministic mark
  formula `notional × (current_index / entry_index - 1)`, tax
  treatment per REQ_C_TAX_001, and carry cost
  `notional × carry_pct × days/365` (REQ_F_HOV_005).
  `REQ_NF_HOV_001` pins deterministic overlay sizing.
- **SDS** @ wiki `7b4f2d9` — §3.33 added; `institutional/hedge_overlay/`
  placed at L4 alongside `wealth_ops/sector_rotator/` /
  `wealth_ops/fx_hedger/`. Sub-components: `exposure` /
  `overlay` / `policy` / `instruments` / `ledger` / `errors`.
  New `REQ_SDS_HOV_001..002` in §8.20: L4 placement + no
  `InstrumentClass.OVERLAY` extension + import-graph audit
  (REQ_SDS_HOV_001); `HedgeOverlay.size` pure with phase-gating-first
  + determinism (REQ_SDS_HOV_002).
- **SDD** @ wiki `3e901db` — §11.17 added with Python pseudo-code:
  `OverlayPolicy` frozen with bounded invariants; `IndexFuturePosition`
  with OPEN-vs-CLOSED field exclusivity; pure
  `compute_portfolio_beta` with categorised Errs; pure
  `HedgeOverlay.size` with **phase gate first** (sub-Phase-6 returns
  `Ok(())` before reading other inputs); `OverlayLedger` append-only
  with deterministic mark + carry formulas + tax accessors.
  New `REQ_SDD_HOV_001..004` in §13.27: import-graph audit;
  phase-gate-first + cap-clamp invariant; `compute_portfolio_beta`
  purity + `window >= 2` invariant; mark/carry/tax formulas
  Decimal-exact.
- **Test Plan** @ wiki `cd6cda6` — §3.15m added; 10 new TCs
  (TC_HOV_001..010) covering OverlayPolicy invariants,
  IndexFuturePosition invariants, beta computation,
  insufficient-history / degenerate-benchmark Errs, phase-gating
  property test, sizing math byte-exact example, determinism,
  ledger open/close/mark/carry happy path, tax treatment, and
  structural audits.

12 new design REQs land at status `TP` in `docs/traceability.csv`
once the matrix is regenerated. They move to `CODE` / `TEST` when
CR-012 Phase-6 implementation lands. The CR-007 → CR-012
follow-up sub-CR (overlay sizing consumes MC shock distributions)
opens once both implementation slices exist.

---

## CR-013 — Regime Detector + Transition Trigger

*Status:* **Done**
*Proposed:* 2026-05-14 by Laurent Fazio
*Accepted:* 2026-05-14 by Laurent Fazio (full Phase-5 cascade)
*Lifecycle gates re-approved:* SRS @ `92f909f`, SDS @ `752f691`, SDD @ `c3a80c6`, Test Plan @ `bcba672` (all 2026-05-15)
*Implemented:* 2026-05-15 across main-repo commits `bb25b71` (foundation: detector + tracker + RegimeConfig + BarSource Protocol + 30 tests) and the closeout commit (RegimeOrchestrator + TransitionRepository + 0002_regime.sql migration + 15 more tests). 14 RGM REQs at TEST.
*Last update:* 2026-05-15
*Related approved REQs:* REQ_F_CAP_002 (phase / regime feed
phase-engine constraints), REQ_F_STP_003 / REQ_F_STP_004
(structured products regime-gated), REQ_F_SCT_002 (sector rotator
consumes regime), REQ_S_KS_003 / REQ_S_KS_004 (kill-switch
financial + strategy-instability triggers; transitions are a
strategy-instability signal).
*Tentative new REQ ids (pending acceptance):* `REQ_F_RGM_001` through
`REQ_F_RGM_006`, `REQ_NF_RGM_001` (replay determinism),
`REQ_SDS_RGM_001..002`, `REQ_SDD_RGM_001..005`, `REQ_TP_RGM_*`.

### Motivation

The system already references `MarketRegime` (BULL / BEAR / SIDEWAYS
/ HIGH_VOL) throughout — sector rotator, structured-products
admission, risk regime gate, KS triggers — but no canonical
detector ships. Every test hand-sets the regime; production wiring
is undefined. Consequences observed today:

- CR-010 sector rotator (Done 2026-05-14) consumes a regime input
  that the runtime cannot actually compute.
- `structured_products.admit` gates on BULL / SIDEWAYS but the
  caller has nowhere to ask for the live regime.
- The kill switch's strategy-instability triggers
  (REQ_S_KS_004 — backtest degradation, walk-forward collapse) miss
  a complementary signal: a regime *shift* mid-day can invalidate
  the strategy's assumptions even without an OOS collapse on stored
  history.

This CR adds a deterministic regime detector plus a transition
trigger that escalates the kill switch to DEGRADED on a confirmed
regime shift.

### Scope

A new layer-3 module `regime/` with:

- `detector.py` — `RegimeDetector.evaluate(bars: list[Bar]) ->
  MarketRegime` using a config-loaded MA-crossover + vol-band rule
  (deterministic, seeded by clock only):
  - BULL: MA50 > MA200 and vol < 75th percentile.
  - BEAR: MA50 < MA200.
  - SIDEWAYS: `|MA50 - MA200| < 2%` of price.
  - HIGH_VOL: vol > 90th percentile.
  - Tie-break order: HIGH_VOL > BEAR > BULL > SIDEWAYS (BEAR
    pre-empts BULL on conflicting signals).
- `transition.py` — `TransitionTracker.observe(regime, at) ->
  TransitionEvent | None` emitting a `TransitionEvent` when the
  new regime persists for `confirmation_periods` (default 2)
  consecutive evaluations.
- `config.py` — `RegimeConfig` (ma_short, ma_long, vol_window,
  vol_high_pct, vol_low_pct, sideways_threshold,
  confirmation_periods).
- Integration with the kill switch:
  - REQ_F_RGM_005 — a confirmed regime transition raises a
    `KillSwitchTrigger(STRATEGY, "regime_transition", ...)` at
    severity DEGRADED (not KILL). Existing KS-recovery flow
    (REQ_S_KS_009) clears it.
  - The trigger is wired through the existing
    `safety.SafetyLayer.raise_trigger` Protocol; no Protocol
    changes.

### Affected artifacts

- **SRS:** new §3.17 — Regime Detection. `REQ_F_RGM_001`
  (detector exists), `REQ_F_RGM_002` (MA-crossover + vol-band
  rule), `REQ_F_RGM_003` (tie-break order pinned), `REQ_F_RGM_004`
  (transition tracker with confirmation window), `REQ_F_RGM_005`
  (DEGRADED on confirmed transition), `REQ_F_RGM_006` (config-loaded
  parameters; runtime-immutable). `REQ_NF_RGM_001` (replay
  determinism — same bar history + same config = same regime).
- **SDS:** new §3.x for `regime/` as L3 (between phase_engine and
  capital_flow); new `REQ_SDS_RGM_001` (single canonical source of
  regime — consumers SHALL NOT compute their own), `REQ_SDS_RGM_002`
  (detector is a pure function of `bars` + config; no portfolio /
  broker dependencies).
- **SDD:** continuation of `REQ_SDD_ALG_*`; pseudo-code for MA
  rule, vol-percentile rule, tie-break, transition window.
- **Test Plan:** new `TC_RGM_*` group covering each rule, tie-break,
  confirmation window, KS-trigger emission.
- **Code modules:** new `trading_system/regime/{detector, transition,
  config}.py`; tests under `tests/regime/`. Integration: phase
  engine + main loop call `detector.evaluate(...)` once per tick;
  the resulting `MarketRegime` flows to existing consumers
  (sector_rotator, structured_products.admit, risk-engine regime
  gate) unchanged.

### Open questions

1. **Bar source.** The detector reads OHLCV bars from a benchmark
   index (EuroSTOXX 50? MSCI Europe?). Recommendation: operator
   selects in `config/regime.yaml`; defaults to a synthetic
   "EU equity composite" derived from the screener's universe
   for v1 (no extra data dep).
2. **Vol-percentile window.** 60 vs 252 trading days? Longer
   window = smoother regime, slower to detect shifts. Default 60
   to align with REQ_F_RSK_003 correlation window.
3. **Transition severity.** DEGRADED (recoverable, position size
   reduction) vs KILL (full halt)? Recommendation: DEGRADED only;
   KILL is reserved for irrecoverable conditions per REQ_S_KS_002.
4. **Phase coupling.** Should phases 5-6 (which already require
   portfolio-vol caps per REQ_F_RSK_004) get a tighter
   confirmation window (e.g., 1 period)? Defer to operator config.

### Notes / discussion

- **Why now.** B1 in FEATURE_PROPOSAL.md flags this as the highest
  load-bearing gap. CR-010's sector rotator is Done but the runtime
  cannot supply it a regime today; the rotator is effectively
  dead-on-arrival until this lands.
- **Relationship to other CRs.**
  - **CR-009 (yfinance)** — once a real index series is cached, the
    detector consumes that history; for now the synthetic
    composite suffices.
  - **CR-008 (persistence)** — transition history persists for
    audit replay; minor addition to the proposed schema.
  - **CR-010 (sector rotator)** — direct consumer; unblocked by
    this CR.

**2026-05-14 — Accepted (full Phase-5 cascade).** Operator
decision: CR-013 takes the full lifecycle path in Phase 5
(SRS → SDS → SDD → Test Plan → code), like CR-008 / CR-009 /
CR-010. Sequenced after CR-008 closes out because CR-013 stores
its transition history in the persistence layer
(`HoldingState`-style cursor for the regime detector). The
detector unblocks CR-010's runtime regime input — without it the
already-implemented sector rotator is dead-on-arrival in
production.

**2026-05-15 — Done.** Implementation landed in two main-repo
commits:

- `bb25b71` (foundation) — `regime/` package with the pure core:
  `RegimeDetector.evaluate(bars)` over the MA-crossover + vol-band
  rule with the documented public `RULE_ORDER` constant
  `("HIGH_VOL", "BEAR", "BULL", "SIDEWAYS")`; `TransitionTracker`
  with the single mutable cursor + confirmation window +
  flip-back reset + `from_seed` restart hook; `RegimeConfig`
  with all invariants enforced at construction; `BarSource`
  Protocol skeleton. 30 tests cover TC_RGM_001..007 + TC_RGM_010.
- closeout — `RegimeOrchestrator` wires the pure core into the
  rest of the runtime: on a confirmed transition it builds a
  `KillSwitchTrigger(category=STRATEGY, code="regime_transition",
  severity="DEGRADE", ...)` and calls
  `safety.SafetyLayer.raise_trigger` — never `KillSwitch.set_state`
  directly (REQ_S_KS_002, enforced by an AST audit). The event is
  also persisted through the new `TransitionRepository` for
  restart rehydration. CR-008 follow-up: new
  `persistence/repositories/transition.py` over the
  `transitions(account_id, at, from_regime, to_regime,
  confirmation_periods, snapshot_id)` table; migration
  `0002_regime.sql`; `transition_event_to_row` /
  `row_to_transition_event` mappers in `persistence/mappers.py`.
  15 more tests (orchestrator + TransitionRepository) plus the
  bundled migration sanity-check.

All 14 RGM REQs now sit at status `TEST`: `REQ_F_RGM_001..006`,
`REQ_NF_RGM_001`, `REQ_SDS_RGM_001..002`, `REQ_SDD_RGM_001..005`.
The detector is the runtime's sole `MarketRegime` source —
consumers (sector rotator, structured-products admission gate,
risk-engine regime gate) receive the regime as input through the
orchestrator's tick boundary, not by computing or hand-setting
their own.

CR-013 closes. CR-014 (fundamentals provider) is next in the
Phase-5 implementation queue.

---

## CR-014 — Fundamentals Provider (CSV-seeded v1)

*Status:* **Done**
*Proposed:* 2026-05-14 by Laurent Fazio
*Accepted:* 2026-05-14 by Laurent Fazio (full Phase-5 cascade)
*Lifecycle gates re-approved:* SRS @ `6cd233b`, SDS @ `c13bfab`, SDD @ `f87821f`, Test Plan @ `7e19ab6` (all 2026-05-15)
*Implemented:* 2026-05-15 in one main-repo commit. 10 FND REQs at TEST; 26 tests including the bundled-seed smoke test.
*Last update:* 2026-05-15
*Related approved REQs:* REQ_F_SCR_001 (screener consumes
`Fundamentals`), REQ_F_DAT_010 (CR-009 explicitly deferred a
fundamentals source), REQ_SDS_INT_002 (`MarketDataProvider`
contract).
*Tentative new REQ ids (pending acceptance):* `REQ_F_FND_001`
through `REQ_F_FND_005`, `REQ_NF_FND_001` (cache-pin determinism
for the CSV path), `REQ_SDS_FND_001`, `REQ_SDD_FND_001..003`,
`REQ_TP_FND_*`.

### Motivation

The screener (REQ_F_SCR_001 — yield, payout, FCF, D/E, dividend
history) needs `Fundamentals` per stock. Today's options:

- `MockMarketDataProvider.register_fundamentals(...)` — works for
  tests + the `main.py` demo, but operator-driven backtests against
  a real EU universe have no data source.
- CR-009 explicitly out-of-scoped fundamentals: yfinance's
  `Ticker.info` is unreliable, free-form, and changes shape per
  release.

Result: a 2026 dividend-aristocrat backtest cannot run end-to-end
today. CR-009's recorder populates OHLCV + dividends; the screener
silently drops every stock because `fundamentals()` returns
`Err("data:not_found")`.

### Scope

A CSV-seeded fundamentals adapter that the operator hand-curates
(or imports from a one-time CSV dump) for v1. Live API integration
(financialmodelingprep, EOD Historical Data, ...) is a future CR.

New code:

- `trading_system/data/fundamentals/csv_provider.py` —
  `CSVFundamentalsProvider`:
  - Loads `data/seed_fundamentals.csv` at construction.
  - CSV columns: `instrument_id, yield_, payout_ratio,
    free_cash_flow_amount, free_cash_flow_currency, debt_equity,
    dividend_history_years, as_of_date`.
  - Implements only `fundamentals(instr)` from the
    `MarketDataProvider` Protocol; other methods return
    `Err("data:not_supported:csv_only")`.
- `trading_system/data/fundamentals/composite.py` —
  `CompositeFundamentalsProvider`: chains 2+ providers (e.g.,
  yfinance OHLCV + CSV fundamentals + mock dividends) — the
  primary integration point for the demo / Phase-5 backtests.
- `tools/fundamentals_csv_template.py` — generates a CSV stub for
  a given universe with the right columns; the operator fills in
  the data.

The bundled seed CSV (`data/seed_fundamentals.csv`, ~50 EU
dividend stocks) is committed alongside the code; the recorder
script lets the operator refresh / extend it.

### Affected artifacts

- **SRS:** new §3.18 — Fundamentals Provider. `REQ_F_FND_001`
  (CSV-backed provider exists), `REQ_F_FND_002` (Decimal-only at
  the boundary), `REQ_F_FND_003` (`as_of_date` field on every row;
  rows older than `cfg.max_age_days` rejected), `REQ_F_FND_004`
  (composite provider chains 2+ Protocol implementations),
  `REQ_F_FND_005` (CSV is the system of record for replay; same
  CSV = same screener output). `REQ_NF_FND_001` — CSV cache-pin.
- **SDS:** new sub-section under §3.3 (`data/`) describing
  `data/fundamentals/` as L2 alongside `data/yfinance/`. New
  `REQ_SDS_FND_001` (Protocol-only dependency from runtime).
- **SDD:** continuation of `REQ_SDD_DAT_*`; rows for the CSV
  schema, Decimal parsing, as-of-date enforcement.
- **Test Plan:** new `TC_FND_*` group covering CSV parsing,
  Decimal boundary, as-of-date rejection, composite chaining.
- **Code modules:** new `trading_system/data/fundamentals/` +
  `data/seed_fundamentals.csv` + `tools/fundamentals_csv_template.py`.

### Open questions

1. **Universe size.** 50 stocks is a v1 baseline; do we need 100+
   for credible Phase-5 backtest realism? Recommendation: ship
   50; extend on demand.
2. **As-of-date policy.** Reject rows older than 18 months by
   default; the operator's refresh cadence dictates accuracy.
3. **Schema evolution.** When CR-013.5 (live API) lands, the CSV
   schema needs `forward_dividend_yield_estimate` (per B11). For
   v1 the field is absent; future migration is straightforward.

### Notes / discussion

- **Why now.** Phase-5 demo runs end-to-end on the mock provider
  but cannot exercise the dividend-aristocrat thesis with real
  data. CR-009 + CR-014 together unblock the first credible
  Phase-5 backtest.
- **Relationship to other CRs.**
  - **CR-009 (yfinance)** — composite-provider companion;
    yfinance for OHLCV + dividends, CSV for fundamentals.
  - **CR-008 (persistence)** — once SQLite lands, the CSV
    migrates to a `fundamentals_snapshots` table; the public
    Protocol stays unchanged.

**2026-05-14 — Accepted (full Phase-5 cascade).** Operator
decision: CR-014 takes the full lifecycle path in Phase 5. Once
CR-008's `FundamentalsRepository` is in place (its schema slot is
already in CR-008's SDD §11.6), CR-014's CSV-backed provider
writes into it on bootstrap; the screener consumes via the
existing `MarketDataProvider.fundamentals(...)` Protocol — no
Protocol changes.

**2026-05-15 — Done.** Implementation landed in a single main-repo
commit after the four design wiki commits:

- SRS @ `6cd233b` — `REQ_F_FND_001..005` + `REQ_NF_FND_001`.
- SDS @ `c13bfab` — `§3.28 data/fundamentals/` (L2) +
  `REQ_SDS_FND_001`.
- SDD @ `f87821f` — `§11.12` pseudo-code + `REQ_SDD_FND_001..003`.
- Test Plan @ `7e19ab6` — `§3.15h TC_FND_001..010`.
- Code — `trading_system/data/fundamentals/{__init__, config,
  csv_provider, composite}.py`; `data/seed_fundamentals.csv` ships
  14 EU dividend stocks; `tools/fundamentals_csv_template.py` emits
  a header-only stub for the operator's universe. 26 tests:
  config invariants, happy-path round-trip, Protocol satisfaction,
  Decimal-at-the-boundary, unsupported-methods fail-fast, schema
  drift abort, malformed numeric + currency + duplicate-id +
  invariant rejection, stale-row aggregation (one operator cycle
  per fix), `refresh()` reloads + categorised Err on broken
  refresh, composite first-Ok + last-Err + empty-composite
  category, replay determinism, bundled-seed smoke test.

All 10 FND REQs at status TEST. The Phase-5 dividend-aristocrat
backtest can now run end-to-end: CR-009's yfinance OHLCV +
CR-014's CSV fundamentals + the existing dividend simulator. The
`CompositeFundamentalsProvider` is the public composition point.

CR-015 (trade rationale audit trail) is next in the Phase-5
implementation queue.

---

## CR-015 — Trade Rationale Audit Trail

*Status:* **Done**
*Proposed:* 2026-05-14 by Laurent Fazio
*Accepted:* 2026-05-14 by Laurent Fazio (full Phase-5 cascade)
*Lifecycle gates re-approved:* SRS @ `0575943`, SDS @ `2772a3b`, SDD @ `73aa62f`, Test Plan @ `92873b4` (all 2026-05-15)
*Implemented:* 2026-05-15 in one main-repo commit. 9 RAT REQs at TEST; 27 tests including the CR-008 round-trip verification.
*Last update:* 2026-05-15
*Related approved REQs:* REQ_NF_LOG_001 (timestamped logs),
REQ_NF_AUD_001 (full state snapshot on KS events),
REQ_NF_REP_001 (reproducibility), REQ_SDD_DAT_005 (`Trade.fees`
is the executed amount).
*Tentative new REQ ids (pending acceptance):* `REQ_F_RAT_001`
through `REQ_F_RAT_005`, `REQ_SDS_RAT_001`, `REQ_SDD_RAT_001..003`,
`REQ_TP_RAT_*`.

### Motivation

Today every trade is logged but the *reasoning* behind it isn't.
Operator debugging a loss — "why did the system buy ASML on
2024-03-12?" — has no audit trail beyond "CoreStrategy emitted a
proposal". Specifically:

- Which strategy version produced the signal.
- The signal's textual rationale (e.g., "yield 5.2% > 4.5%
  threshold; payout 55% < 70%; dividend history 18y").
- The risk-engine verdict (which gates fired / passed).
- The tax-gate decision (`expected_net_profit > 5x fees` math).
- The originating ImprovementReport / RegistryEntry / git SHA.

REQ_NF_LOG_001 covers the timestamping but the *content* is
fragmented across strategy, risk, tax, and execution layers.

### Scope

A new `TradeRationale` frozen dataclass + plumbing through the
trade-decision pipeline:

- `trading_system/models/rationale.py`:
  ```python
  @dataclass(frozen=True, slots=True)
  class TradeRationale:
      trade_id: TradeId
      strategy_id: StrategyId
      strategy_version: str           # git sha or registry entry id
      signal_reason: str              # strategy's free-form rationale
      risk_approval: dict[str, str]   # gate name -> verdict reason
      tax_gate_decision: str          # net_profit vs fees * mult
      improvement_report_id: str      # link back to meta-loop output
      decided_at: datetime
  ```
- `trading_system/strategies/protocol.py` extension — optional
  `rationale_for(proposal) -> str` method; default returns empty
  string. Existing strategies opt in incrementally.
- `trading_system/risk/engine.py` — `RiskEngine.pre_trade` returns
  `ValidationResult` already; we extend it with a structured
  `gates: dict[str, str]` field so the rationale can record each
  gate's verdict.
- `trading_system/backtesting/engine.py` — assembles the
  `TradeRationale` row at the same point it emits `Trade` rows;
  appends to a new `rationales: list[TradeRationale]` field on
  `BacktestResult`.
- `trading_system/analytics/engine.py` —
  `Analytics.rationale_for(trade_id) -> Option[TradeRationale]`.

### Affected artifacts

- **SRS:** new §3.19 — Trade Rationale. `REQ_F_RAT_001`
  (every trade carries a rationale), `REQ_F_RAT_002` (rationale
  shape — fields above), `REQ_F_RAT_003` (rationale frozen +
  audit-immutable), `REQ_F_RAT_004` (rationale persists alongside
  the trade for the audit log), `REQ_F_RAT_005` (link to
  ImprovementReport / RegistryEntry).
- **SDS:** new `REQ_SDS_RAT_001` — rationale flows through the
  trade-decision pipeline (REQ_SDS_FLO_001 extension); each layer
  writes its slice.
- **SDD:** continuation `REQ_SDD_RAT_001..003` — frozen-dataclass
  invariants, gate-name vocabulary, persistence wiring.
- **Test Plan:** new `TC_RAT_*` group covering rationale assembly
  on every trade, gate-verdict capture, analytics lookup, frozen
  invariants.
- **Code modules:** new `models/rationale.py`; extensions to
  strategies / risk / backtesting / analytics.

### Open questions

1. **Per-gate verdict text.** Free-form vs enum? Recommendation:
   structured `dict[gate_name, reason_string]` where gate names
   are pinned (e.g., `tax_gate`, `risk_size`, `risk_class_cap`,
   `risk_correlation`); reason strings free-form but conventionally
   `"<metric>=<value>; threshold=<value>; verdict=<pass|reject>"`.
2. **Storage.** v1 — in-memory list on `BacktestResult`; live —
   persisted via CR-008 in a `trade_rationales` table keyed on
   `trade_id`.
3. **Strategy opt-in.** A strategy without a `rationale_for`
   override still produces a `TradeRationale` with an empty
   `signal_reason`. Should we panic on an empty rationale, or
   accept the empty default? Recommendation: accept; flag in the
   ImprovementReport so operators see which strategies skipped
   rationale text.

### Notes / discussion

- **Why now.** Phase-5 demo runs end-to-end but a loss is opaque
  past the trade table. Phase 6 cannot ship without this — a
  Phase-6 deployment with 30+ open positions and a drawdown
  surprise needs the audit trail to triage.
- **Relationship to other CRs.**
  - **CR-008 (persistence)** — natural backing store; this CR
    ships an in-memory version compatible with the SQLite
    migration.
  - **CR-002 (hypothesis layer)** — each rationale links back to
    the hypothesis_id that motivated the strategy if one exists;
    no new dependency for v1.
  - **CR-004 (web UI)** — natural consumer; the rationale row is
    the per-trade drill-down.

**2026-05-15 — Done.** Implementation landed in one main-repo
commit after the four design wiki commits:

- SRS @ `0575943` — `REQ_F_RAT_001..005`.
- SDS @ `2772a3b` — §3.29 cross-layer rationale flow + `REQ_SDS_RAT_001`.
- SDD @ `73aa62f` — §11.13 pseudo-code + `REQ_SDD_RAT_001..003`
  including the closed gate-name vocabulary.
- Test Plan @ `92873b4` — `§3.15i TC_RAT_001..010`.
- Code:
  - `trading_system/models/rationale.py` — `TradeRationale` frozen
    dataclass with non-empty trade_id/strategy_id invariants;
    hashable + structurally equal across Mapping types
    (`dict` ↔ `MappingProxyType`); `GATE_VOCABULARY` constant +
    `validate_gate_vocabulary` audit helper.
  - `trading_system/backtesting/result.py` — new
    `rationales: tuple[TradeRationale, ...] = ()` field; existing
    constructors keep working; when non-empty,
    `len(rationales) == len(trades)` enforced.
  - `trading_system/persistence/mappers.py` — extends
    `backtest_result_to_json` / `_from_json` with rationale
    round-trip; older archives without the field round-trip as
    `rationales=()` for backwards compat.
  - `trading_system/analytics/rationale.py` — public
    `rationale_for(result, trade_id) -> Option[TradeRationale]`
    read surface (REQ_SDS_RAT_001).
- Tests: 27 covering invariants (TC_RAT_001), hashable +
  cross-mapping equality (TC_RAT_002), default empty tuple
  (TC_RAT_003), aligned-length invariant (TC_RAT_004), Some/Nothing
  lookup semantics (TC_RAT_005), improvement_report_id semantics
  (TC_RAT_006), closed gate-name vocabulary +
  `validate_gate_vocabulary` audit helper (TC_RAT_007),
  determinism (TC_RAT_008), JSON round-trip readiness (TC_RAT_009),
  full BacktestResultRepository archive → lookup with rationales
  preserved (TC_RAT_010).

All 9 RAT REQs at TEST. Total tracked REQs: 417. Full suite:
1099 passed.

**2026-05-14 — Accepted (full Phase-5 cascade).** Operator
decision: CR-015 takes the full lifecycle path in Phase 5. The
in-memory `TradeRationale` list on `BacktestResult` ships first;
CR-008's `TradeRationaleRepository` (already scoped in
CR-008's SDD §11.6) becomes the live-mode persistence target
once CR-008 closes out. Plumbing changes: optional
`Strategy.rationale_for(proposal) -> str` Protocol method
(default returns empty string — existing strategies opt in
incrementally); `ValidationResult` extended with structured
`gates: dict[str, str]`; `Analytics.rationale_for(trade_id)`
exposes the lookup.

---

## CR-016 — MVP Hardening (operator-usable v1)

*Status:* **Accepted (design cascade complete; implementation MVP-v1 queue)**
*Proposed:* 2026-05-17 by Laurent Fazio
*Accepted:* 2026-05-17 by Laurent Fazio (design cascade landed same-day; REQ_F_RPT_001..003 + REQ_NF_RPT_001 + REQ_O_004 ids reserved per REQ_NF_LIF_001 — immutable; implementation follows the 6-item MVP-v1 critical path documented above)
*Lifecycle gates re-approved:* SRS @ `ba7b70e`, SDS @ `8c1f96f`, SDD @ `5015ef0`, Test Plan @ `5411e59` (all 2026-05-17)
*Last update:* 2026-05-17
*Related approved REQs:* REQ_O_001 (runnable Python project; no
missing modules), REQ_O_002 (`main.py` end-to-end demo), REQ_O_003
(starting capital / broker / phase thresholds from config),
REQ_F_DAT_001..010 (CR-009 yfinance cache contract), REQ_NF_DAT_001
(cache is system-of-record for replays).
*Tentative new REQ ids (pending acceptance):* `REQ_F_RPT_001..003`
(report artifacts — trades.csv / equity-curve.html / summary.json
+ manifest), `REQ_O_004` (operator CLI entry point `trading-bot`).
*Source:* see [MVP-Roadmap](MVP-Roadmap) for the full proposal.

### Motivation

After running every command in
[User-Manual](User-Manual) v0.1 against a real venv, the gap
between "1609 tests pass" and "an operator can use this" became
visible:

- The yfinance recorder requires network. Air-gapped hosts +
  first-time evaluators can't even produce a real-data cache. The
  failure mode is opaque (`curl: (7) Failed to connect to
  fc.yahoo.com`).
- `main.py` always uses `MockMarketDataProvider`. Even if you
  record a yfinance cache, the bundled demo ignores it.
- No CLI subcommands. Every operator action requires
  `python -m trading_system.<long.path> ...` invocations.
- No actionable output. The demo prints a stdout summary; no CSV
  trade log, no chart, no JSON for tooling integration.
- No curated universe presets. The operator has to know EU
  dividend tickers off the top of their head.
- Persistence layer shipped (CR-008, 23 REQs at TEST) but not
  wired into `main.py` — runs leave no durable state.
- Strategy promotion requires a hand-written Python snippet
  constructing a `Connection` + `RegistryRepository` + token.
- A real bug surfaced — the documented `AccountScopedTokenVerifier`
  snippet in §9.1 crashed because the default `_clock` returned a
  naive `datetime`. Fixed in commit `8bde148`. The class of bug —
  "documented operator-facing snippet has never actually been
  run by anyone" — motivates this CR.

What's shipped is excellent **library** infrastructure (474 REQs,
1609 tests, full DO-178C cascade, four CRs at "Phase A
implementation", every safety / audit / determinism invariant
covered). But it's not yet a usable **application**.

### Scope — MVP-v1 critical path

Six contained items, ordered by dependency. Total effort estimate:
**5–8 working days**. None of the items advance Phase 6 gate
readiness; they are **perpendicular** plumbing closing the
operator UX gap.

| # | Item | Effort | Unblocks |
|---|---|---|---|
| MVP-1 | **Bundled offline yfinance fixtures.** 10–15 EU dividend tickers' worth of `1d` bars + dividend history checked into `data/yfinance-fixtures/<symbol>/<timeframe>.jsonl`. Wire the runtime to fall back when the operator's cache root is empty. `tools/yfinance_recorder.py --use-bundled-fixtures` skips the network entirely. | 1d | 2, 4 |
| MVP-2 | **`main.py` consumes a config-driven data provider.** New `data:` section in `config/system.yaml` (`provider: mock \| yfinance`; `cache_root`; `bundled_fixtures`); `SystemConfig.data` field; factory in `main.py`. | 1d | 4 |
| MVP-3 | **Bundled universe presets.** Three curated YAMLs (`eu-dividend-starter` ~10 stocks; `cac40` ~40 stocks; `eu-aristocrats` ~30+ stocks). `Universe` frozen dataclass + loader; `tools/yfinance_recorder.py --universe <name>` reads the preset + loops internally. | 0.5d | 4, 5 |
| MVP-4 | **Actionable output artifacts.** `analytics/report.py` emits `var/reports/<timestamp>/{trades.csv, equity-curve.html, equity-curve.png, summary.json, manifest.json}`. Static HTML with embedded base64 PNG (no JS dependencies). Stable `manifest.config_hash` for replay verification. New `REQ_F_RPT_001..003`. | 2d | 6 |
| MVP-5 | **`trading-bot` CLI entry point.** `[project.scripts]` in `pyproject.toml`; `trading_system/cli.py` with `argparse` subcommands (`backtest` / `record-data` / `validate-config` / `status` stretch). New `REQ_O_004`. | 1d | 6 |
| MVP-6 | **Quickstart.md** (≤50 lines: three commands → equity-curve.html). Pre-recorded `var/reports/2024-baseline/` shipped so operators see expected output before running. Home.md link. | 0.5d | — |

**Dependency map:**

```
MVP-1 ┐
MVP-2 ┤
MVP-3 ┴─► MVP-4 ┐
                ├─► MVP-6
MVP-3 ─► MVP-5 ─┘
```

Items 1, 2, 3 can run in parallel. Items 4 + 5 can run in parallel
after 1+2+3 land. Item 6 closes the loop.

### Target MVP-v1 operator path (≤5 minutes)

```
git clone --recurse-submodules <repo>
cd trading-bot && make install
trading-bot backtest --universe eu-dividend-starter \
                     --start 2023-01-01 --end 2025-12-31
open var/reports/<latest>/equity-curve.html
cat var/reports/<latest>/trades.csv
```

No Python required. No manual data fetching. No editing `main.py`.

### MVP-v2..v5 (out of scope for CR-016)

Tracked in [MVP-Roadmap](MVP-Roadmap) §5 for sequencing post-CR-016:

- **MVP-v2 — operator workflows (~5–7 days):** CR-006 runtime
  wiring; CR-008 persistence wired into `main.py`; CR-004 webui
  brought up by default; CR-001 `EmailNotificationChannel`.
- **MVP-v3 — research workflow (~3–5 days):** CR-002
  `loop_controller` step-0 hook; `trading-bot strategy {list,
  promote, reject}` CLI; ImprovementReport.hypothesis_ids field
  (REQ_F_QNT_005).
- **MVP-v4 — live deployment readiness (~10–15 days):** live
  broker adapter (XTB candidate per CR-021); CR-012 hedge overlay
  implementation; CR-007 MC runner implementation;
  REQ_F_ACC_004 / REQ_F_ACC_006 last two ACC REQs at CODE.
- **MVP-v5 — production hardening (~5–10 days):** web-UI
  child-process isolation (REQ_NF_WEB_001 kill-the-webui drill);
  concrete email + WhatsApp adapters; persistence audit-row
  schema; AnomalyAlert emitters; `config/webui.yaml` typed loader
  (REQ_SDD_WEB_008); REQ_NF_NOT_003 privacy invariant
  cross-cutting verification.

### Affected artifacts

- **SRS:** new `REQ_F_RPT_001..003` (report artifact contract —
  CSV / HTML / JSON shape + manifest config_hash determinism);
  `REQ_O_004` (operator CLI entry). Small amendment, no cascade
  to other groups.
- **SDS:** new section §3.x for `analytics/report.py`; new
  section §3.y for `trading_system/cli.py`. Existing
  `MarketDataProvider` Protocol used unchanged.
- **SDD:** algorithms for the chart rendering (matplotlib PNG +
  base64 embed); JSON manifest shape; CLI subcommand dispatch
  table.
- **Test Plan:** new TC group `TC_RPT_*` (report artifacts
  bit-identical replay; CSV row-order determinism; manifest
  config_hash stability); new `TC_CLI_*` group (each subcommand's
  happy path + bad-args path).
- **Code modules:** new `trading_system/analytics/report.py`,
  `trading_system/cli.py`, `trading_system/data/universes.py`,
  `data/universes/{eu-dividend-starter, cac40, eu-aristocrats}.yaml`,
  `data/yfinance-fixtures/<symbol>/{1d, dividends}.jsonl`,
  `Documentations/Quickstart.md`, `var/reports/2024-baseline/`
  (pre-recorded shipped report).
- **Bug fix already landed:**
  `trading_system/accounts/token_verifier.py` default `_clock` now
  returns a tz-aware UTC datetime (commit `8bde148`). Surfaced
  during the User-Manual v0.2 verification pass.

### Open questions

1. **Fixture licensing.** Bundling ~15 MB of yfinance-derived
   historical bars in the repo is the simplest path; the Yahoo
   ToS allow this for non-commercial public-data use but worth a
   5-minute review. Alternative: a CI-published artifact + a fetch
   step that doesn't go through Yahoo's frontend. *Recommendation:
   bundle the fixtures.*
2. **Universe scope.** Three universes feels right for v1
   (starter / CAC40 / EU aristocrats). The 10-ticker `starter`
   set needs operator sign-off — recommended: ASML / Nestlé /
   Roche / Novartis / Unilever / LVMH / TotalEnergies / Sanofi /
   Schneider / Air Liquide.
3. **Chart library.** Plain matplotlib is the minimum. Operators
   may prefer plotly for an interactive chart. *Recommendation:
   ship matplotlib in MVP-v1; revisit in MVP-v2 if operators
   request interactivity.*
4. **CLI vs Make.** Both? *Recommendation:* the new `trading-bot`
   CLI is the primary operator interface; `Makefile` stays for
   engineers and CI; user-facing `Makefile` targets delegate to
   the CLI.
5. **Live broker timeline.** MVP-v4 names XTB (per CR-021
   candidate); no firm decision in the wiki yet. *Recommendation:*
   hold this decision until MVP-v1 ships and the operator has
   confidence the simulator is correct against real data.

### Notes / discussion

(2026-05-17, Laurent / Claude Code) This CR was surfaced by
running every command in the User-Manual v0.1 draft against a
real venv. The verification pass found:

- The yfinance recorder failed with a `curl: (7)` network error.
- The bundled demo runs 0 trades regardless of `--with-slippage`
  because the synthetic mock-provider universe doesn't drive
  signals through `CoreStrategy`'s entry filter in the demo's
  date range.
- A real production bug in `AccountScopedTokenVerifier` (default
  `_clock` returned naive datetime — fixed in `8bde148`).

The proposal **does not** advance Phase 6 gate readiness. The
gate is about "is the architecture good enough to ship to
production"; CR-016 is about "is the UX good enough to use it at
all". Both matter, but the gate criteria from
[Feature-Gap-Analysis-2026-05-16](Feature-Gap-Analysis-2026-05-16)
are perpendicular to this CR.

The proposal **does not** weaken any safety guarantee. Every
gate, every invariant, every audit hook stays exactly as
designed. MVP-v1 is thin connective tissue — wiring + presets +
artifacts — over the existing implementation.

The proposal **does not** require a full SRS / SDS / SDD / Test
Plan cascade. Two small REQ groups (`REQ_F_RPT_*`, `REQ_O_004`)
need landing via short amendments (~2 days total cascade work);
that work folds into CR-016's design phase, scheduled before
MVP-1 starts.

---

## CR-017 — FastAPI webapp + container deployment (backend + frontend + Dockerfile, post-MVP-6)

*Status:* **Accepted** (2026-05-17)
*Proposed:* 2026-05-17 by Laurent Fazio
*Accepted:* 2026-05-17 by Laurent Fazio (with Dockerfile scope addition)
*Last update:* 2026-05-17
*Related approved REQs:* REQ_F_WEB_001..010 (CR-004 web UI — stdlib
HTTP API + Phase-A Router/Server), REQ_NF_WEB_001 (HTTP crash SHALL
NOT propagate to trading), REQ_NF_WEB_002 (read-response
determinism), REQ_F_PER_006 (HMAC-gated registry promotion),
REQ_SDD_WEB_001 (stdlib `wsgiref.simple_server` / `http.server`;
FastAPI / Flask deferred to a separate CR).
*New REQ ids (cascade pending):* `REQ_F_FAS_001..007`
(FastAPI app surface + endpoints + WebSocket live-state push +
OpenAPI docs + auth integration + JobQueue async coupling +
**containerised deployment via Dockerfile**),
`REQ_NF_FAS_001` (FastAPI deployment SHALL preserve every
REQ_NF_WEB_* invariant — child-process isolation, read-response
determinism, no execution-layer reach), `REQ_NF_FAS_002` (container
image SHALL be reproducible — pinned base image digest, pinned
Python + pip, deterministic apt/apk install, no network at runtime
beyond the configured broker / data adapters), `REQ_SDS_FAS_001..004`
(adds Dockerfile design surface), `REQ_SDD_FAS_001..007`,
`REQ_TP_FAS_*`.

### Motivation

The CR-004 Phase A web UI ships a stdlib-only HTTP server
(`http.server.ThreadingHTTPServer`) with two reference routes
(live-state read + registry-promotion mutation). That is the right
choice for the **first** version — zero new dependencies, full
control over the request shape, byte-identical canonical JSON
responses. But once the MVP-v1 critical path (CR-016) ships and the
operator has a working CLI + report artefacts, the web UI needs to
graduate to a **professional webapp**:

- **Backend ergonomics.** FastAPI auto-generates OpenAPI docs,
  Pydantic-validated request/response schemas, dependency
  injection for the auth + persistence wiring. The Phase-A
  hand-written `Router` + `JsonResponse` are excellent
  scaffolding but won't scale to a dozen endpoints + complex
  validation.
- **Async I/O coupling.** The Phase-B `JobQueue` for async
  backtests + the CR-001 notification fan-out + the CR-006
  per-account tick fan-out all want async dispatch. FastAPI's
  async-first design is a natural fit; the stdlib server's
  thread-per-request model adds gratuitous serialisation.
- **Frontend.** Operators want a browser dashboard — live state,
  equity-curve charts, KS event timeline, strategy promotion
  workflow, backtest archive query. A SPA frontend is the
  expected shape; the Phase-A "embed PNG in HTML" approach
  scales only to one page.
- **WebSocket live-state push.** A polling-based dashboard wastes
  bandwidth + lags by the poll interval; FastAPI's WebSocket
  support lets the trading process push KS state changes +
  trade fills + tick updates the moment they happen.
- **Phase 7 deployability.** Once the live broker adapter lands
  (CR-021 candidate), operators need a hardened HTTP surface —
  TLS termination, rate limiting, structured error responses,
  request-id correlation, OpenAPI client codegen. The stdlib
  path is fine for `localhost` dev; production needs more.

### Scope

A **new** opt-in webapp under `trading_system/webapp/` (distinct
from the existing `trading_system/webui/` stdlib path, which stays
as the no-dependencies fallback). Operators choose at deploy time
via `config/webapp.yaml`'s `enabled: true` flag; default is the
Phase-A stdlib path so backwards-compat is automatic.

The backend uses **FastAPI + uvicorn + pydantic**. The frontend
uses **React + Vite + TanStack Query** (recommendation; see open
question 2 for alternatives). The auth layer reuses
`AccountScopedTokenVerifier` unchanged. Every Phase-A route gets
a FastAPI sibling that satisfies the same REQ_NF_WEB_002 byte-
identical-response invariant via Pydantic's `model_dump_json`
configured with `sort_keys=True` + `Decimal`-as-string.

### Affected artifacts

- **SRS:** new `REQ_F_FAS_001..006` introduce the FastAPI app +
  endpoint contract + WebSocket live-state push + OpenAPI auto-doc
  + auth integration + async JobQueue coupling. `REQ_NF_FAS_001`
  pins that every REQ_NF_WEB_* invariant SHALL hold under FastAPI
  too (child-process isolation, read-response determinism, no
  execution-layer reach). `REQ_F_WEB_001` SHALL be amended to
  cite both surfaces (stdlib + FastAPI) as accepted
  implementations.
- **SDS:** new section §3.x for `trading_system/webapp/` (L7
  alongside `webui/`); flow diagram showing the
  `cli` → `webapp.uvicorn` → `webapp.routers.*` →
  `(existing repositories + services)` path.
- **SDD:** continuation of `REQ_SDD_FAS_001..006`; FastAPI
  dependency-injection pattern; Pydantic schemas; WebSocket
  protocol; integration with the JobQueue (Phase-B CR-004
  follow-up — both CRs intersect at the queue's submit surface).
- **Test Plan:** new `TC_FAS_*` group covering parity with the
  Phase-A endpoints (byte-identical JSON shapes), WebSocket
  protocol, idempotency, OpenAPI schema stability across releases.
- **Code modules:** new `trading_system/webapp/` package
  (`app.py`, `routers/`, `schemas.py`, `auth_deps.py`, `ws.py`,
  `lifespan.py`); new `frontend/` directory (React app, Vite
  config, package.json); new `config/webapp.yaml`; new
  `pyproject.toml` `[project.optional-dependencies.webapp]` extra
  for `fastapi`, `uvicorn[standard]`, `pydantic`,
  `python-multipart`.
- **Container image:** new top-level `Dockerfile` (multi-stage —
  builder stage compiles wheels, runtime stage ships the slim
  image) + `.dockerignore` + optional `compose.yaml` for the
  `webapp + persistence-volume` topology. **Base image SHALL be
  `python:3.12-slim-bookworm` (Debian-slim) or `python:3.12-alpine`
  — never an ubuntu-based image. Target image size ≤ 200 MB** for
  the slim variant. Operator decision between debian-slim vs.
  alpine is captured in open question 6 below; the cascade picks
  one as the default and ships the other as an opt-in build arg
  if both prove maintainable. **Image SHALL run as non-root,
  expose only the webapp port (default 8000), include a HEALTHCHECK
  hitting `/health`, and pin Python + base-image digest** for
  reproducibility (REQ_NF_FAS_002). The runtime layer SHALL NOT
  include build toolchains (gcc / musl-dev / make stripped from
  the final stage via multi-stage build).

### Sequencing

CR-017 lands **after MVP-v1 (CR-016) ships** and **after CR-004
Phase B** brings up the stdlib webui's concrete read endpoints +
JobQueue + persistence integration. Rationale:

1. MVP-v1 establishes the CLI + report artefacts that an operator
   needs *before* a dashboard is useful.
2. CR-004 Phase B fills the route catalogue against the stdlib
   path — the FastAPI rewrite then has a target to match
   route-for-route.
3. Once CR-017 reaches parity with the stdlib path, the SRS
   amendment can deprecate the stdlib path (CR-017 follow-up;
   stdlib server stays for offline / sandbox use).

Implementation slice (per the gap-analysis convention — Phase A
+ Phase B):

- **Phase A (~7 days):** FastAPI app skeleton + `/health` +
  port the live-state read endpoint + port the registry-promotion
  mutation endpoint; OpenAPI auto-doc enabled; integration test
  using `httpx.AsyncClient` driving the app in-process. Frontend
  is a minimal placeholder — single `index.html` showing the
  OpenAPI docs link.
- **Phase B (~10 days):** Port the remaining Phase-B
  CR-004 read endpoints (financial summary, registry, backtest
  archive, ImprovementReport history); add the WebSocket
  live-state push channel; ship the React frontend with 4
  pages (dashboard, equity-curve viewer, registry, backtests).
- **Phase C — container (~2 days, parallel with Phase B):** Ship
  the `Dockerfile` + `.dockerignore` + `compose.yaml`. Multi-stage
  build (builder ⇒ runtime) lands first, then the operator-facing
  `docker run trading-bot backtest` smoke test, then the
  `docker compose up webapp` topology. CI step builds the image
  on every push to validate REQ_NF_FAS_002's reproducibility
  contract (same Dockerfile + same lock file ⇒ same image digest).

### Open questions

1. **Frontend framework.** React + Vite + TanStack Query is the
   recommendation (mature ecosystem, type-safe queries, small
   bundle). Alternatives: Vue 3 + Pinia, Svelte 5 + SvelteKit,
   HTMX + server-rendered (no SPA build step). The trade-off is
   roughly: React ⇒ familiar to most operators / largest community
   / heaviest build chain. HTMX ⇒ zero build step / smallest
   surface / less interactive. **Operator decision needed before
   Phase A starts.**
2. **WebSocket vs. SSE.** WebSocket is bidirectional + binary-
   friendly but heavier; Server-Sent Events are simpler +
   one-directional (which is all the dashboard needs). The
   trade-off is small. *Recommendation: SSE for the dashboard
   push channel; WebSocket only if the operator wants
   interactive features later.*
3. **Auth: bearer in header vs. cookie session.** Phase A uses
   `Authorization: Bearer <token>` (CR-004); a SPA may prefer
   HTTP-only cookies for browser-native session management.
   *Recommendation:* both — Bearer for tooling / curl;
   short-TTL cookies for the browser session. The CR-006
   AccountScopedTokenVerifier still gates every mutation.
4. **Dependency vs. installation surface.** `fastapi` +
   `uvicorn[standard]` + `pydantic` pull in ~30 MB of
   transitive dependencies. Acceptable in a dev or server
   deployment; problematic for an air-gapped offline setup.
   *Recommendation:* keep the stdlib path as the fallback;
   CR-017 is an opt-in extra (`pip install
   trading-bot[webapp]`).
5. **Phase 7 production hardening.** TLS, rate limiting,
   structured error responses, request-id correlation — does
   this CR ship them or defer to a follow-up CR-018?
   *Recommendation:* CR-017 ships TLS via uvicorn's built-in
   support + request-id correlation; rate limiting + structured
   errors defer to the live-broker readiness CR (after CR-021).
6. **Base image — debian-slim vs. alpine.** Both meet the
   ≤ 200 MB ceiling. Trade-off: debian-slim ships glibc +
   `apt`-installable build deps, has the broadest wheel
   compatibility (matplotlib, numpy, pandas wheels Just Work),
   final size ~150 MB. Alpine ships musl + `apk`-installable
   build deps, smaller (~80 MB) but several scientific-Python
   wheels are absent on musl and need source builds (slower CI,
   larger build stage). **Recommendation: ship `python:3.12-slim-bookworm`
   as the default** (matplotlib + pandas wheel compatibility is
   non-negotiable for the `[reports]` extra); add a `build-arg
   BASE=alpine` opt-in only after the slim path is proven. The
   Dockerfile SHALL pin the base by digest (`@sha256:...`) so
   reproducibility holds across Docker Hub mirror churn.

### Notes / discussion

(2026-05-17, Laurent) The CR-004 Phase A web UI deliberately
ships stdlib-only as the "v1 baseline that's always available". A
FastAPI path is the natural next step **after** the stdlib path
has a complete route catalogue (CR-004 Phase B) and **after** the
operator has a working CLI (CR-016 MVP-v1). Filing CR-017 now
documents the intent + the open questions; acceptance opens the
SRS amendment cascade.

The "two webapp surfaces" picture (stdlib + FastAPI) is
deliberately backward-compatible. Operators who don't want the
heavy dependencies keep the stdlib path; operators who want a
modern SPA opt in. Long-term (Phase 7+) the stdlib path may be
retired once FastAPI reaches parity, but that retirement is a
**separate** decision in a follow-up CR — not bundled here.

(2026-05-17, Laurent) **Accepted with Dockerfile scope addition.**
The webapp's deploy story needs a one-command-install path or the
"5-minute Quickstart" promise CR-016 just landed regresses the
moment the operator wants a remote dashboard. Container deployment
is therefore part of the same cascade — not deferred to a follow-up
CR — so the FastAPI app + the deploy mechanism ship together. New
`REQ_F_FAS_007` covers the container surface; `REQ_NF_FAS_002` pins
the reproducibility invariant. Cascade order: SRS amendment opens
with §3.31 (FastAPI app) + §3.32 (Container deployment) as sibling
groups; SDS, SDD, Test Plan re-approval follow per
`REQ_NF_LIF_002`.

---

## CR-018 — Replace WhatsApp with Slack as the second notification channel

*Status:* **Accepted** (2026-05-18)
*Proposed:* 2026-05-18 by Laurent Fazio
*Accepted:* 2026-05-18 by Laurent Fazio
*Last update:* 2026-05-18
*Related approved REQs:* REQ_F_NOT_001..008 (CR-001 — notification
channel Protocol + bundled adapter set), REQ_F_NOT_002 (channel
selection + bundled `LocalLogChannel` / `EmailNotificationChannel` /
`WhatsAppNotificationChannel`), REQ_SDD_NOT_007 (env-var credential
discipline), REQ_NF_NOT_003 (privacy / no-credential logging).
*Tentative amended REQ ids (pending acceptance):* the same set
above, with the `WhatsAppNotificationChannel` reference swapped to
`SlackNotificationChannel` throughout the SRS / SDS / SDD / Test
Plan. No new REQ ids are introduced; the cascade is an in-place
substitution per `REQ_NF_LIF_002`.

### Motivation

CR-001 (2026-05-15) chose WhatsApp Cloud API as the second bundled
notification channel alongside email. With CR-001 Phase A landed
(`LocalLogChannel` + the fan-out + the approval gate) and the
Phase B follow-up still pending, the channel choice can be revised
before any production deployment writes against the WhatsApp
contract. Operational reality favours Slack:

- **Ops teams already use Slack.** PagerDuty / Datadog / GitHub /
  the existing on-call rotation all integrate with Slack. Routing
  trading-bot alerts to the same workspace consolidates the
  incident-response surface — one tool, one set of channel
  conventions, one notification-fatigue knob.
- **No conversation-window discipline.** WhatsApp Cloud API has a
  24-hour "customer-initiated conversation" window after which
  free-form sends require a pre-approved template message. That
  discipline is a poor fit for a system that emits operator
  alerts on its own schedule; Slack has no equivalent restriction.
- **Cost.** WhatsApp Cloud API charges per-conversation (≈$0.005
  per session in EU; varies). Slack incoming webhooks are free.
  For a multi-account household running 24/7 the cost delta is
  modest in absolute terms but the predictability favours Slack.
- **Formatting.** Slack's Block Kit / `mrkdwn` give rich structured
  messages — KS triggers can render as a coloured attachment with
  the trigger code as a header, the snapshot id as a button link
  to the audit row, fields for the recent equity / drawdown. The
  WhatsApp Cloud API is plain text + an optional media URL.
- **Threading.** Slack threads group related events (every
  `AnomalyAlert` for the same `code` threads under a parent
  message). The WhatsApp Business API has no native threading;
  rich conversation context lives in the client's UI only.
- **Implementation surface.** Slack incoming webhooks need ONE env
  var (the webhook URL); WhatsApp Cloud needs three (API key,
  phone-id, recipient list). Operator on-ramp is faster.

The Protocol surface (`NotificationChannel`) is unchanged. Every
existing CR-001 deliverable that goes through `NotificationFanOut`
+ the canonical-JSON serialiser stays bit-identical; only the
concrete bundled adapter list flips.

### Scope

In-place substitution. The new `SlackNotificationChannel`:

- Constructs from a single env-var name (default
  `TRADING_BOT_SLACK_WEBHOOK_URL`) — credentials are NOT
  hard-coded (REQ_SDD_NOT_007 invariant preserved).
- Implements the `NotificationChannel` Protocol —
  `deliver(payload) -> Result[None, str]` for every member of the
  closed payload union (`KillSwitchEvent` / `TradeApprovalRequest` /
  `ApprovalResponse` / `Summary` / `AnomalyAlert` / `Error`).
- Serialises each payload to Slack Block Kit via `urllib.request`
  POSTs (no `requests` / `aiohttp` dependency; stdlib only —
  matches the `EmailNotificationChannel` pattern).
- Maps every payload kind to a deterministic block layout (closed
  set so the canonical-JSON byte-identical-replay invariant holds
  for the *body*; the Slack response is operator-side and not part
  of the determinism contract).
- Respects rate limits (Slack's 1 RPS per-channel) via the
  existing exponential-backoff retry in `NotificationFanOut`
  (REQ_F_NOT_008 mirror of REQ_SDD_ERR_005).
- Logs delivery failures as the existing `notifications:channel_failed`
  structured-log line; the privacy invariant
  (REQ_NF_NOT_003 — no credentials in logs) holds because the
  webhook URL is held by reference, never substituted into log
  fields.

The approval-inbound path (operators reply to a trade-approval
request) is **out of scope for this CR**. Slack's interactive-button
flow needs an HTTP receiver, which intersects with CR-017's webapp
surface. Phase 7 sub-CR threads Slack's button callbacks through
`POST /api/notifications/slack-action` and updates the
`MemoryResponseInbox` accordingly. For CR-018 the new channel is
outbound-only — same scope as the original WhatsApp choice (the
WhatsApp Cloud API also relied on an out-of-band approval inbound
path per CR-001's open question 2).

### Affected artifacts

- **SRS:** REQ_F_NOT_002 text amendment — swap
  `WhatsAppNotificationChannel (WhatsApp Cloud API)` for
  `SlackNotificationChannel (Slack incoming webhook)`. No new
  REQ ids; the channel-set is documented in this REQ inline so
  the swap is a one-line edit. The CR-001 approval row stays in
  place; a new approval row records the CR-018 substitution per
  `REQ_NF_LIF_002`.
- **SDS:** §3.24 (notifications) — `channels/whatsapp.py` →
  `channels/slack.py` in the module listing. §11.8 pseudo-code
  text retains the `EmailNotificationChannel` example unchanged;
  the WhatsApp example is replaced with a Slack-webhook
  walkthrough (`urllib.request.urlopen` against the configured
  webhook URL; payload = Block Kit JSON). REQ_SDS_NOT_001..004
  unchanged.
- **SDD:** §11.8 pseudo-code — replace `WhatsAppNotificationChannel`
  block with `SlackNotificationChannel`. REQ_SDD_NOT_007 text
  amendment — drop the WhatsApp-specific `phone_id` / `recipients`
  fields; the Slack channel takes a single env-var name.
  REQ_SDD_NOT_001..006 + REQ_SDD_NOT_008 unchanged.
- **Test Plan:** TC_NOT_001 + TC_NOT_010 references swap
  WhatsApp → Slack (`SlackNotificationChannel` against a stub
  HTTP endpoint). The Protocol-conformance contract is unchanged.
- **Code modules:** Phase B implementation (when CR-001 Phase B
  lands) ships `notifications/channels/slack.py` instead of
  `notifications/channels/whatsapp.py`. `notifications/loader.py`'s
  closed `_CHANNEL_SELECTORS` set gains `"slack"`; the previously-
  reserved `"whatsapp"` slot is removed (it never shipped, so no
  config-migration burden). The bundled `config/notifications.yaml`
  sample gains a `slack` channel block; the `whatsapp` block is
  deleted.

### Sequencing

CR-018 is **additive amendment** — no new code surface is
introduced until CR-001 Phase B ships. The cascade is:

1. **CR-018 acceptance** (this CR).
2. **SRS amendment** — REQ_F_NOT_002 text + new approval row.
3. **SDS amendment** — §3.24 module list + new approval row.
4. **SDD amendment** — §11.8 pseudo-code + REQ_SDD_NOT_007 text +
   new approval row.
5. **Test Plan amendment** — TC_NOT_001 + TC_NOT_010 + new
   approval row.
6. **Pin-fixup commit** — resolve `<this commit>` placeholders
   in the four approval rows to their actual SHAs.
7. **Phase 5 implementation** — when CR-001 Phase B is taken up,
   the bundled adapter set ships `slack` instead of `whatsapp`.

No code currently references WhatsApp (only design docs), so the
cascade is pure documentation churn until implementation.

### Open questions

1. **Webhook URL vs. OAuth.** Slack offers two paths:
   - **Incoming webhooks** (one URL per channel; signed at
     workspace creation). Simple, stable, no token refresh.
   - **OAuth bot tokens** (per-workspace tokens that can post to
     any channel + receive interactive-button callbacks). Needed
     for the Phase 7 approval-inbound flow.
   *Recommendation:* incoming webhooks for v1 (matches the
   one-env-var simplicity); OAuth lands with the inbound-approval
   sub-CR.

2. **Per-payload Block Kit layouts.** Each payload kind gets a
   deterministic block layout. The closed mapping:
   - `KillSwitchEvent` → red attachment, trigger code as header,
     severity badge, snapshot id as a `🔗 audit` link, fields
     for `account_id` + `at` + `message`.
   - `TradeApprovalRequest` → yellow attachment, instrument +
     side + quantity + expected_loss as fields,
     `rationale_digest` as the message body, `expires_at` as a
     footer.
   - `Summary` → green attachment, equity / drawdown / today's
     P&L as fields, top realisations as a numbered list.
   - `AnomalyAlert` → severity-coloured attachment, code as
     header, message + at + account_id as fields.
   - `Error` → grey attachment, category + detail.
   *Recommendation:* lock the mapping in SDD §11.8 so two
   deployments produce identical Slack messages for identical
   payloads (parallel to REQ_NF_NOT_002's canonical-body
   determinism).

3. **Migration path for operators on the WhatsApp design.** None
   exist — CR-001 Phase B hasn't shipped, so no production
   deployments depend on the WhatsApp adapter. The CR is pure
   amendment-before-implementation; no operator action needed.

### Notes / discussion

(2026-05-18, Laurent) Suggested replacing WhatsApp with Slack
inline — "replace WhatsApp by Slack might be a good idea". The
WhatsApp choice in CR-001 anticipated personal-mobile-first
operator workflows (open question 2 of CR-001 named the
24-hour-window discipline as a known constraint). With CR-017's
webapp landing the operator-facing surface is now a browser
dashboard, not a phone notification; Slack's ops-team workflow
fits the new reality.

---

## CR-019 — Operator-grade webapp (paper trading + backtest + future live trading)

*Status:* **Step 1 Done (2026-05-23); Step 2 Accepted (broker-agnostic cascade 2026-05-26; implementation pending broker selection per REQ_F_BRK_003)**
*Proposed:* 2026-05-22 by Laurent
*Last update:* 2026-05-26 (step 2 broker-agnostic cascade landed in SRS §3.33 / SDS §3.40–§3.42 + §3.22 amendment / SDD §13.31 / TP §3.15p CR-019 step 2 sub-section)
*Related approved REQs:* REQ_F_FAS_001..007 (CR-017 FastAPI
webapp, Done), REQ_F_WEB_001..010 (CR-004 stdlib webui, Done),
REQ_F_BRK_001..005 (broker adapter), REQ_F_DAT_001..010 (CR-009
yfinance), REQ_O_001..004 (operator UX), REQ_F_BCT_001..009
(backtest engine), REQ_F_TAX_001..006 (tax engine).
*Tentative new REQ ids (pending acceptance):* `REQ_F_WEB2_001..NNN`
(operator-grade webapp surface), `REQ_NF_WEB2_001..NNN`
(usability + accessibility), `REQ_F_PAP_001..NNN` (paper-trading
runtime against yfinance), `REQ_SDS_WEB2_001..NNN`,
`REQ_SDD_WEB2_001..NNN`. Final numbering set in the SRS amendment.

### Motivation

CR-017 shipped a polished but minimal HTMX dashboard: a single
account, a live-state widget, a backtest submission form, a
job-status page. It's enough to demonstrate the architecture
but well short of the operator's actual workflow needs.

The trading-bot's lifecycle is now through Phase 7 — the engine,
the persistence layer, the strategies, the kill switch, the tax
math, the FX hedger, the risk-parity ensemble, the regime
detector, and the multi-account aggregate ALL ship and pass
their drills. None of that capability is reachable from the
browser. An operator running the trading-bot today either has
to write a wiring script (per the Quickstart Step 5 pattern) or
shell into the container.

CR-019 closes that gap by designing a real operator webapp that
makes every shipped feature accessible from the browser, with
usability and accessibility as first-class design constraints
(not afterthoughts).

The CR is staged so the operator can use the webapp WITHOUT a
broker contract — **the first step is paper trading + backtests
against yfinance**. Live trading is a later step gated on
broker-adapter selection (REQ_F_BRK_003 family) + a separate
amendment.

### Scope

**Step 1 (this CR's load-bearing slice) — paper trading +
backtests + yfinance.** Everything below SHALL be reachable
from the operator dashboard without writing a wiring script:

- **Onboarding wizard.** First-boot flow: pick starting capital;
  pick a universe (CR-016 ships two presets — `eu-dividend-starter`
  + `cac40` subset); pick a date range; pick a strategy (`CoreStrategy`
  vs `TacticalStrategy` vs `EnsembleStrategy`). Defaults shipped
  end-to-end so the operator can land a paper-trading session
  inside 60 seconds.
- **Paper-trading mode.** A dedicated runtime mode (NOT a new
  `BrokerAdapter`; the existing `LocalBrokerAdapter` already
  simulates fills + fees + slippage — the paper mode wraps it
  with the live `MarketDataProvider`). Operator picks `paper |
  backtest | live` from a single mode-switch on the dashboard;
  `live` stays disabled / "broker not configured" until the
  separate live-trading CR lands. Paper mode reads bars from the
  CR-009 yfinance adapter (cached); the operator sees the same
  charts they'd see in live mode without putting real money at
  risk. Persistence keeps the paper-session ledger separate
  from any future live-session ledger via the existing
  account_id discipline (CR-006).
- **Live-state dashboard expansion.** Beyond the current
  `LiveStateResponse` (KS state / phase / open positions /
  equity), the dashboard SHALL surface: per-strategy P&L
  attribution (`portfolio.attribution()`), the regime detector's
  current label + last transition (REQ_F_RGM_005 family), the
  drawdown gauge against the per-phase cap (REQ_F_CAP_011), the
  open hedge positions from the FX ledger (CR-011), the open
  structured-product positions, the safety-snapshot timeline
  (last 10 audit rows), the operator-token expiration.
- **Backtest workflow.** The current `POST /api/backtests` +
  job-detail SSE page already exists. CR-019 extends it with:
  inline universe + strategy selectors (no JSON pasting), a
  "rerun with these settings" button, a "compare two runs"
  side-by-side report view, a saved-archive list with the
  CR-008 `BacktestResultRepository` as the source of truth.
- **Reports surface.** The operator pulls the 5-file MVP-4 report
  bundle (`trades.csv` + `equity-curve.html` + `equity-curve.png`
  + `summary.json` + `manifest.json`) from any completed
  backtest with one click; the dashboard renders the equity
  curve inline + offers a download.
- **Strategy registry.** Browse + filter the strategies in the
  CR-002 hypothesis library; mark validated / promoted with the
  operator-token gate (REQ_F_NOT_005 family); see the
  improvement-report history per strategy.
- **Operator controls.** A first-class kill-switch panel with
  the documented recovery flow (Operations.md §4): see the
  current KS state, the last trigger, the audit timeline; for
  a KILL state, walk the operator through the recovery
  conditions (REQ_S_KS_009) + paste the recovery token.
- **Multi-account view (CR-006).** When `config/accounts.yaml`
  declares ≥ 2 accounts the dashboard surfaces a per-account
  switcher + the household drawdown indicator (CR-006 Phase B).
- **Notifications panel.** A small inbox in the dashboard for
  AnomalyAlert / Summary events (CR-001) so the operator
  doesn't need Slack open to see what the bot just emitted.

**Step 2 (separate amendment, not part of CR-019) — live
trading.** Gated on broker-adapter selection (REQ_F_BRK_003).
The webapp's `mode = live` panel currently shows "broker not
configured"; the live-trading amendment wires a chosen broker
through the same screens the paper-trading flow uses.

**Non-goals (this CR).**

- No SPA bundle; no Node toolchain (preserves REQ_SDS_FAS_003 /
  REQ_SDD_FAS_003). HTMX + Jinja2 + the existing
  hand-rolled `static/app.css` design system stay as the
  rendering layer.
- No new persistence schema (CR-008's migrations cover every
  feature the operator surfaces); read-only views layered on
  top of existing repositories.
- No new market-data source; CR-009 yfinance is the v1 paper-
  trading bar feed.
- No live-broker adapter. That's the next amendment.

### Affected artifacts

- **SRS** — new functional REQs:
  - **Web2 / operator-grade UX surface** (REQ_F_WEB2_001..):
    onboarding wizard; mode-switch (paper / backtest / live);
    per-strategy attribution panel; regime + drawdown gauges;
    hedge-position panel; SP-position panel; safety-timeline
    panel; backtest comparison view; strategy-registry browse +
    promote; kill-switch recovery wizard; multi-account
    switcher; notifications inbox.
  - **Paper-trading runtime** (REQ_F_PAP_001..): mode wrapper
    around `LocalBrokerAdapter` + live `MarketDataProvider`;
    separate `account_id` namespace via CR-006 discipline;
    session-resume across webapp restarts (uses CR-008's
    portfolio repository).
- **SDS** — module-level surface:
  - Extended `webapp/routers/views/` with one router per panel
    (dashboard / onboarding / backtests / reports / strategies /
    operator / accounts / notifications).
  - New `webapp/state/PaperTradingRuntime` (Protocol + concrete
    impl) wrapping the existing `BrokerAdapter` + `MarketDataProvider`
    pair into a tick-driven runtime the dashboard subscribes to.
  - Existing CR-017 building blocks (auth, sessions, SSE, job
    queue, RuntimeStateBag) consumed; no new auth mechanism.
  - Operator-token-gated mutation routes mirror the existing
    promotion-gate shape (REQ_F_WEB_004 family).
- **SDD** — algorithm + interface specs:
  - HTMX-fragment Protocol per panel: every view exposes
    `?fragment=1` for in-page swapping; full page render is
    `?fragment=0` (default).
  - Universe + strategy + range selectors are typed `<select>`
    drop-downs sourced from the existing config + registry
    (CR-016 universes, CR-002 registry); no JSON pasting.
  - Saved backtest archive uses `BacktestResultRepository`'s
    `(config_hash, seed, start, end)` lookup tuple; the
    side-by-side report view diffs two `BacktestResult`s.
  - Paper-trading tick stream: SSE channel that mirrors the
    Phase B `live-state` channel; the runtime pushes one
    snapshot per bar.
  - Keyboard accessibility — every interactive control SHALL
    be reachable via Tab; modal dialogs trap focus; status
    badges have `aria-label`s; `prefers-reduced-motion` media
    query disables the auto-refresh polling.
  - Color contrast — design-system palette SHALL meet WCAG AA
    (4.5:1 on body text, 3:1 on large text + non-text status
    badges). Audit via a small contrast-ratio test in
    `tests/webapp/test_accessibility.py`.
- **Test Plan** — new TC families:
  - `TC_WEB2_*` — every new panel renders without JS errors;
    every form submits via HTMX fragment swap; every
    operator-token-gated mutation returns the categorised Err
    on a bad token.
  - `TC_PAP_*` — paper-trading session starts, ingests N bars,
    persists the equity curve, resumes cleanly after webapp
    restart.
  - `TC_ACC_WEB2_*` — multi-account switcher honours the
    REQ_F_ACC_004 per-account scoping.
  - `TC_KS_WEB2_*` — kill-switch recovery wizard refuses to
    submit when any RecoveryConditions box is unchecked.
  - Accessibility audit — `aria-label` presence on every status
    badge; contrast ratio on every color combination in
    `static/app.css`.
- **Code modules:**
  - `trading_system/webapp/routers/views/` — new files per
    panel (onboarding.py, paper_trading.py, reports.py,
    strategies.py, operator.py, accounts.py, notifications.py;
    expanded dashboard.py + jobs.py).
  - `trading_system/webapp/runtimes/paper_trading.py` — the
    runtime wrapper.
  - `trading_system/webapp/templates/` — one Jinja2 partial per
    panel + a refreshed `dashboard.html`.
  - `trading_system/webapp/static/app.css` — accessibility
    pass (contrast audit, focus rings, reduced-motion).

### Open questions

1. **Should the operator manage multiple paper-trading sessions
   in parallel?** v1 says no: one paper session per account_id
   at a time. The dashboard can switch between SAVED paper
   sessions (each persisted under a distinct CR-008 portfolio
   row) but only one is "live ticking" at any moment. Allowing
   parallel paper sessions is a Phase-2 follow-up.
2. **Backtest comparison: byte-exact diff or chart overlay?**
   v1 ships chart overlay (two equity curves on the same PNG)
   + a small KPI table (final equity, # trades, Sharpe, max
   drawdown). Per-trade diff against the CR-016 `trades.csv` is
   a Phase-2 follow-up.
3. **Operator-token TTL strategy in the recovery wizard.**
   Mint a short-TTL token per recovery attempt (low blast
   radius if leaked) or reuse the dashboard's household token?
   v1 mints a per-attempt token; the wizard's "next" button
   triggers a fresh `tools/issue_operator_token.py --account
   recovery --ttl 600` invocation.
4. **Where does the universe-editor live?** v1 ships the two
   built-in universes (REQ_F_UNI_001 family in CR-016). Custom
   universes (operator picks instruments from a list) are a
   Phase-2 follow-up; CR-019 SHALL NOT block on this.
5. **Yahoo Finance terms-of-service for paper-trading.** CR-009
   already documents the cache-as-system-of-record discipline
   (REQ_NF_DAT_001). For paper-trading we're polling live; the
   webapp SHALL respect Yahoo's documented rate limits + cache
   every fetched bar. If Yahoo blocks the IP, paper mode
   gracefully degrades to cached-only with an operator banner.
6. **Live mode in the UI.** Currently disabled; the live-trading
   amendment wires the broker. Should the disabled-live-mode
   button surface "coming soon" or hide entirely? v1 shows it
   disabled + tooltipped — the operator knows it's an
   intentional staging.

### Notes / discussion

(2026-05-22, Laurent) Requested a real operator-grade webapp
with paper trading + backtest as the first step. The
yfinance feed is the obvious paper-trading data source given
CR-009 is already shipped and the lifecycle for it is closed.
The webapp staging (paper first, live later) matches the broker
selection discipline in REQ_F_BRK_003 — the lifecycle SHALL NOT
commit to a live broker until one is chosen + cascaded through
its own SRS amendment.

The "usability and easiness in mind" framing means the CR is
fundamentally about REDUCING the steps between intent and
result:

- the operator SHOULD NOT need to mint a token from a CLI tool
  in a separate terminal,
- SHOULD NOT need to write a wiring script,
- SHOULD NOT need to know what an `account_id` is on first use,
- SHOULD NOT need to read the Quickstart to start a backtest.

The wizard + defaults absorb all of that for the first-boot
case; advanced operators still have the existing CLI surface
(`trading-bot backtest ...`) and the JSON API for tooling.

Once accepted, CR-019 opens a multi-cascade slice that's
larger than any single prior CR. Suggest staging the
implementation as: (a) onboarding + paper-trading runtime,
(b) dashboard panels + backtest workflow, (c) strategy
registry + operator controls + multi-account, (d) accessibility
audit + final polish. Each (a)-(d) goes through its own
SRS-amendment row per `REQ_NF_LIF_002`.

---

## CR-020 — Plotly + Kaleido as the report-rendering stack (drop matplotlib)

*Status:* **Accepted (design cascade open 2026-05-22)**
*Proposed:* 2026-05-22 by Laurent
*Last update:* 2026-05-22

### Motivation

CR-016 ships report rendering around matplotlib (static PNG +
HTML wrapper that base64-embeds the PNG). The CR-019 expanded
operator-grade webapp introduces a backtest-comparison panel +
inline equity-curve render where matplotlib's static-image
surface materially hurts UX:

- No interactivity — operator can't zoom / hover / range-select.
- The CR-019 "compare two runs" panel renders two static PNGs;
  Plotly natively overlays + toggles legend traces.
- matplotlib produces lab-grade charts; Plotly produces
  operator-grade interactive charts with a built-in toolbar.

The CR-016 5-file bundle shape STAYS the same — `manifest.json`
keeps `png_sha256` for offline-review integrity, and the static
PNG is still produced (via Plotly's Kaleido static exporter,
the canonical headless-chromium-free option).

### Scope

In scope:

- Rewrite `trading_system/analytics/equity_chart.py` with a
  Plotly-based renderer: `render_equity_html` returns a
  self-contained interactive page (`include_plotlyjs="inline"`,
  no CDN); `render_equity_png` calls Kaleido for the static
  export at fixed dims for replay determinism.
- Add `render_equity_comparison_html(curves)` helper for the
  CR-019 compare-two-runs panel — overlay traces on one figure
  with the legend toggle.
- Swap `[reports]` extra: `matplotlib>=3.7` → `plotly>=5.20` +
  `kaleido>=1.0.0` (the v0.2 line was deprecated in Sept 2025 and
  emits a noisy `DeprecationWarning` on `to_image()`; v1.0+ keeps
  the same `Figure.to_image(format="png", width=, height=,
  scale=)` API and now ships an in-process Chromium via the
  `choreographer` runtime — Kaleido remains the canonical
  headless static-export backend, just at v1.x).
- Update `importorskip` patterns in
  `tests/analytics/test_report.py` + `tests/test_cli.py`.
- Regenerate `var/reports/2024-baseline/` + the manifest's
  `png_sha256` once.

Out of scope:

- No new chart types in this CR (drawdown, attribution
  multi-series). Those land with CR-019 step 1 (b) / (c).
- No client-side JS framework swap. The no-Node invariant
  (REQ_SDS_FAS_003 / REQ_NF_WEB2_001) is preserved by inlining
  Plotly's JS into the HTML at render time.
- No Plotly Dash.

### Affected artifacts

- **SRS** — `REQ_F_RPT_001` text amendment (HTML is now
  interactive Plotly; PNG produced via Kaleido). No new SRS
  REQs.
- **SDS** — §3.34 (`analytics/report.py` module description)
  in-place amendment: Plotly + Kaleido replace matplotlib.
- **SDD** — §11.18 (renderer pseudo-code) in-place
  amendment + new `REQ_SDD_RPT_004` codifying the Plotly
  inlined-JS + Kaleido static-export pipeline.
- **Test Plan** — TC_RPT_005 / 006 / 007 / 008 amended in
  place (asserted HTML markers + baseline png_sha256 change).
  No TC renumbering.
- **Code modules:**
  - `trading_system/analytics/equity_chart.py` (full rewrite).
  - `pyproject.toml` `[reports]` extra (matplotlib → plotly +
    kaleido).
  - `tests/analytics/test_report.py` + `tests/test_cli.py`
    (importorskip swap; asserted markers update).
  - `var/reports/2024-baseline/manifest.json` (regenerated).

### Open questions

1. **Kaleido vs the future Plotly Chromium-headless backend.**
   v1 stays on Kaleido 0.2.x (~15 MB self-contained). The
   Plotly team is moving to a Chromium-headless backend in
   2026 (~150 MB). Revisit if Kaleido is deprecated.
2. **PNG dimensions.** v1 holds the current matplotlib
   defaults (1000 × 400 px @ 100 DPI) so dashboards that
   embed the PNG don't shift layout.
3. **Comparison panel layout.** v1 helper supports overlay
   (legend toggle). Subplot grid is a small follow-up.
4. **Existing archived reports.** Pre-CR-020 directories
   (matplotlib PNGs + static HTML) render as-is in the
   dashboard's reports panel — both formats are static files.

### Notes / discussion

(2026-05-22, Laurent) Asked whether we should drop matplotlib
for a more modern / user-friendly library. Plotly server-side
+ Kaleido static export is the cleanest match: keeps the
no-Node invariant (REQ_SDS_FAS_003), inlines all JS so the HTML
stays self-contained for copy-off-host review, ships a proper
interactive chart that the CR-019 expanded reports panel
benefits from directly, and the container weight is comparable.
Pure JS (Chart.js / ApexCharts) would be lighter but splits
chart rendering between server (no-op) and client (heavy JS) —
structurally inverts CR-017's "server-rendered HTMX" choice.
Plotly Dash is overkill.

---

## CR-021 — Range-aware YFinanceCache lookup

*Status:* Accepted (SRS + SDS + SDD + Test Plan re-approved 2026-05-23; implementation landed; tests green)
*Proposed:* 2026-05-23 by Laurent
*Last update:* 2026-05-23
*Related approved REQs:* REQ_F_DAT_004, REQ_F_DAT_005, REQ_NF_DAT_001,
REQ_SDD_DAT_010
*New REQ ids (accepted 2026-05-23):* REQ_SDD_DAT_014 (range-aware
lookup), REQ_NF_DAT_004 (sliced reads byte-equal exact reads on overlap)

### Motivation

`YFinanceCache.get_bars` keys on the exact `(symbol, timeframe, start,
end)` tuple. The recorder writes one file per recorder run (e.g.
`AC.PA/1d/2025-01-01T...__2026-05-23T..._bars.jsonl`); any backtest
whose window doesn't match the file's `(start, end)` byte-for-byte
misses the cache. With `allow_network=False` the miss propagates as
`data:cache_miss_offline:<symbol>`, the fundamentals composite falls
through to the CSV delegate (no bars), and the operator sees
`market_replay:fetch_failed:<symbol>:data:not_supported:csv_only`.

This is the entire point of having a disk cache — to back replay
across arbitrary windows. The exact-key constraint silently kills
that property and means every operator backtest needs a matching
recorder run.

### Scope

In scope:

- Extend `YFinanceCache.get_bars(key)` with a second lookup pass:
  on exact-key miss, scan
  `<root>/<symbol>/<timeframe>/*_bars.jsonl`, parse each
  filename's `(file_start, file_end)` window, and return the
  bars from any file whose window envelopes the requested
  `[start, end]`, sliced to `start <= bar.at <= end`. First
  match (widest envelope) wins.
- A range-aware hit SHALL produce a list bit-identical to what
  an exact-key recorder run for `[start, end]` would have
  written.
- Filename parsing isolated to a small helper so the format
  stays a single source of truth with `CacheKey.filename()`.
- Tests covering: exact-key hit (unchanged), range-aware hit
  (sliced from envelope), range-aware miss (no enveloping file),
  multiple candidate files (sorted lookup is deterministic).

Out of scope:

- No SQLite migration here — CR-008 will replace the
  filesystem store wholesale; the range-aware semantics defined
  here transfer 1:1 to the SQLite query.
- No write-side normalisation — the recorder still writes
  one-file-per-run. Compaction is a follow-up.
- No partial-coverage merging (gluing two adjacent files
  together). v1 requires a single file to envelope the request.

### Affected artifacts

- **SRS** — `REQ_F_DAT_005` text amendment (cache hit reads
  pure-disk include sliced reads from a covering file).
- **SDS** — §3.6 (`data/yfinance/cache.py` description) amend
  the lookup pseudo-code to two passes.
- **SDD** — new `REQ_SDD_DAT_014` formalising the range-aware
  lookup; `REQ_NF_DAT_004` formalising the slice-equals-exact
  invariant.
- **Test Plan** — new TC_DAT_C1_001..004 covering the four
  cases above. No renumbering.
- **Code modules:**
  - `trading_system/data/yfinance/cache.py` (lookup extension).
  - `tests/data/yfinance/test_cache.py` (new tests).

### Open questions

1. **Mixed naive/aware datetimes across older recorder runs.**
   The cache mapper now normalises every `Bar.at` to UTC on
   read (hotfix landed 2026-05-23), so the slice predicate
   compares UTC-aware values uniformly. No further work needed.
2. **Envelope tiebreaker.** v1 picks the widest covering
   envelope (largest `file_end - file_start`). The CR-008
   SQLite migration imposes an indexed query that returns the
   same shape.

### Notes / discussion

(2026-05-23, Laurent) Reported `market_replay:fetch_failed:
AC.PA:data:not_supported:csv_only` when running the webapp
backtest against the populated cac40 cache. Root cause: the
jobs form prefills `2024-01-02..2024-12-31` (matching the
bundled fixtures), but the operator's recorded cache covers
`2025-01-01..2026-05-23`. A range-aware lookup makes the
cache useful across windows; the form prefill change is a
separate quick fix that lives outside this CR.

---

## CR-022 — Live-bypass fetch for paper-trading polls

*Status:* Accepted (SRS + SDS + SDD + Test Plan re-approved 2026-05-23; implementation landed; tests green)
*Proposed:* 2026-05-23 by Laurent
*Last update:* 2026-05-23
*Related approved REQs:* REQ_F_PAP_002, REQ_F_DAT_005, REQ_F_DAT_006,
REQ_SDD_DAT_013
*New REQ ids (accepted 2026-05-23):* REQ_SDD_DAT_015 (live-bypass
fetch), REQ_F_PAP_010 (paper bar source polls network, falls back to cache)

### Motivation

CR-021 made `YFinanceCache.get_bars` range-aware. That fixed the
backtest path, but had an unintended side-effect on paper trading:
the bar source's post-backfill poll calls
`provider.bars(start=now-N, end=now)`; the range-aware cache now
hits on every poll (the operator's recorded envelope covers the
window), so `latest.at` never advances past `self._last_emitted_at`
and the panel sits frozen reporting "no new data" indefinitely.

Reported by Laurent (2026-05-23): "paper trading just uses the
cache, no live data feed".

The fix decouples the two poll modes:
- **Replay determinism** (backtest, walk-forward) still wants
  `bars()` returning cached bars verbatim (REQ_NF_DAT_001).
- **Live polling** (paper) wants the network refreshed on each
  call so the disk cache + the in-memory series both advance.

### Scope

In scope:

- Add `YFinanceMarketDataProvider.fetch_live_bars(instrument,
  timeframe, start, end)` that bypasses the cache lookup, calls
  the network when `allow_network=True`, persists the result, and
  falls back to the CR-021 range-aware cache only when the network
  is unavailable or the fetch fails (REQ_F_PAP_002 graceful
  degradation).
- Add `force_network: bool = True` to `YFinanceBarSource`. The
  post-backfill poll prefers `fetch_live_bars` when the wrapped
  provider exposes it (duck-typed `getattr`); falls back to the
  existing `bars()` path otherwise so test fakes + non-yfinance
  adapters work unchanged.
- Tests: live-bypass returns fresh bars on network success;
  falls back to cache on `data:network:*` Err; obeys
  `allow_network=False` (cache only).

Out of scope:

- No change to backtest semantics. `Backtest.run()` keeps using
  `provider.bars()` so REQ_NF_DAT_001 replay determinism stays
  bit-identical. CR-022 only touches the paper-trading path.
- No SQLite migration follow-up (CR-008 deferred).
- No change to dividend polling. Dividends remain on the cache-
  first path (they rarely change inside a session).

### Affected artifacts

- **SRS** — new `REQ_F_PAP_010` (live bar source SHALL force-
  refresh the network per poll, falling back to cache on
  unavailability).
- **SDS** — §3.6 (yfinance provider) + §3.27 (paper runtime)
  in-place amendment.
- **SDD** — new `REQ_SDD_DAT_015` formalising the live-bypass
  contract; cross-ref from `REQ_SDD_PAP_004`.
- **Test Plan** — new TC_DAT_C2_001..003 (live hit, fall back to
  cache, offline mode); TC_PAP_C2_004 (bar source picks up new
  bars after backfill drains).
- **Code modules:**
  - `trading_system/data/yfinance/provider.py` (`fetch_live_bars`).
  - `trading_system/webapp/runtimes/yfinance_bar_source.py`
    (`force_network` knob + poll routing).
  - `tests/data/yfinance/test_provider.py` + `tests/webapp/
    test_yfinance_bar_source.py` (extended).

### Open questions

1. **Per-poll cadence.** v1 fires `fetch_live_bars` on every
   bar-source poll (the tick driver runs at 2s cadence). For
   daily bars that's wasteful — one poll per hour during market
   hours is enough. CR follow-up: add a per-timeframe poll-rate
   cap.
2. **Provider Protocol vs duck typing.** The bar source uses
   `getattr(provider, "fetch_live_bars", None)` to stay compatible
   with test fakes. A formal Protocol extension is the next step
   if more callers want the live-bypass path.

### Notes / discussion

(2026-05-23, Laurent) The CR-021 envelope cache was supposed to
unblock backtests on the operator's recorded corpus, not freeze
the paper panel. CR-022 keeps both invariants: backtest replay
stays exact-key deterministic; paper polling sees fresh data.

---

## CR-023 — Overlap-tolerant cache fallback in `fetch_live_bars`

*Status:* Accepted
*Proposed:* 2026-05-23 by Laurent
*Accepted:* 2026-05-30 — cascade Phase 1..4 landed in this wiki commit (SRS REQ_F_PAP_002 amendment; SDS §3.3 amendment; SDD REQ_SDD_DAT_016; Test Plan §3.15.3 TC_DAT_C3_001..003).
*Last update:* 2026-05-30
*Related approved REQs:* REQ_F_PAP_002 (graceful degradation),
REQ_SDD_DAT_014 (envelope lookup), REQ_SDD_DAT_015 (live-bypass
fetch)
*Tentative new REQ ids (pending acceptance):* REQ_SDD_DAT_016
(overlap-tolerant cache fallback for live-poll degradation)

### Motivation

CR-022 wires `fetch_live_bars` to bypass the cache on the live-poll
path and fall back to `cache.get_bars(key)` on network failure. In
unit tests the fallback works because tests prime the cache with
bars whose window exactly matches the query. In real-world usage
the operator's recorded cache has `file_end = midnight on the
recording date`, while the paper bar source queries
`[now - bar_window_days, now()]` where `now()` is past midnight on
that same date. The CR-021 envelope predicate requires
`file_end >= key.end`, so the strict envelope check misses, the
fallback returns `Nothing`, and `fetch_live_bars` surfaces
`data:upstream_blocked` instead of serving the slightly-stale
cached prefix.

The dashboard's degraded banner kicks in correctly, but no data
flows — defeating the spirit of REQ_F_PAP_002 ("the runtime SHALL
gracefully degrade to cached-only with an operator-visible
banner; SHALL NOT silently halt"). When the network is offline
and the cache holds bars covering most of the requested window
(everything except the last few hours), the bar source SHOULD
surface those bars and the banner SHOULD say "cached through
<file_end>" instead of "upstream blocked, no data".

Reported during CR-022 end-to-end validation (2026-05-23): forcing
the bar_downloader to raise `TransientDownloadError` against a
populated cache returned `Err("data:upstream_blocked")` instead of
the cached bars.

### Scope

In scope:

- Add `YFinanceCache.get_bars_overlap(key)` (or extend `get_bars`
  with a second-pass overlap mode the caller opts into) that
  matches any cached file whose `[file_start, file_end]`
  *intersects* `[key.start, key.end]` (not strictly envelopes),
  returns the bars sliced to the intersection. Used only by the
  CR-022 fallback path; the backtest replay contract
  (REQ_NF_DAT_001) keeps using strict envelope.
- Make `fetch_live_bars` call the overlap-tolerant path on
  network failure. On success it surfaces the cached prefix so
  the bar source's `latest.at` advances through the cached
  bars and the operator sees the dashboard chart populated
  (banner: "cached through <file_end>; awaiting reconnection").
- Tests: prime a cache with bars covering Jan 1..Jan 10, query
  for Jan 5..Jan 12 with a failing network, assert the bar source
  emits Jan 5..Jan 10 (the intersection) + a degradation banner;
  primary path (network healthy) unchanged.

Out of scope:

- No change to backtest replay determinism. `Backtest.run()`
  calls `bars()` which keeps using the strict envelope
  (REQ_SDD_DAT_014) — overlap-tolerance is fallback-only.
- No multi-file stitching (if a query straddles two cached
  files, return whichever intersects more). v1 picks the first
  intersecting file (lexicographically sorted); operators with
  a fragmented cache run the recorder.
- No write-side normalisation (recorder still writes one-file-
  per-run).

### Affected artifacts

- **SRS** — REQ_F_PAP_002 text amendment to clarify "cached-only
  with banner" includes the prefix case where `file_end < now()`.
- **SDS** — §3.6 yfinance description amendment (overlap fallback
  added as a documented second-pass).
- **SDD** — new `REQ_SDD_DAT_016` formalising the overlap
  semantics + the fallback-only constraint; cross-ref
  REQ_SDD_DAT_014 + REQ_SDD_DAT_015.
- **Test Plan** — new TC_DAT_C3_001..003 (intersection serve;
  no-intersection still returns the network Err; backtest
  `bars()` unchanged on the same window).
- **Code modules:**
  - `trading_system/data/yfinance/cache.py` (`get_bars_overlap`
    helper).
  - `trading_system/data/yfinance/provider.py` (`fetch_live_bars`
    fallback wired through the overlap path).
  - `tests/data/yfinance/test_cache.py` +
    `tests/data/yfinance/test_provider.py` (new tests).

### Open questions

1. **Banner copy.** "Cached through 2026-05-23T00:00:00Z;
   awaiting reconnection" or similar. Lives in the paper-state
   reader, not the data layer.
2. **Prefix length.** When the cached intersection has fewer
   bars than the bar source's `bar_window_days`, the bar source's
   "next_bar advances by 1" guarantee still holds (it consumes
   the queue in order). No special-casing needed.

### Notes / discussion

(2026-05-23, Laurent) Surfaced during CR-022 validation. CR-023
extends the degradation contract from "envelope match or
upstream_blocked" to "any cache overlap or upstream_blocked";
the operator sees the cached prefix rendered with a clear
"awaiting reconnection" banner instead of an empty dashboard.

---

## CR-024 — Operator-token rotation + lifecycle

*Status:* Accepted (SRS + SDS + SDD + Test Plan re-approved 2026-05-26; implementation in progress)
*Proposed:* 2026-05-23 by Laurent
*Last update:* 2026-05-26
*Related approved REQs:* REQ_S_KS_009 (operator-signed recovery),
REQ_F_ACC_010 + REQ_SDD_ACC_007 (account-id claim), REQ_F_PER_006
(operator-token-authenticated registry promotion), REQ_NF_LOG_001
(audit log)
*New REQ ids (accepted 2026-05-26):* REQ_F_TOK_001..005
(token-id field, revocation list, multi-secret roll, expiry
warnings, issuance CLI), REQ_NF_TOK_001 (audit + replay
determinism on the lifecycle events), REQ_SDD_TOK_001..005
(token format, revocation precedence, multi-secret order,
expiry accessor, CLI invariants)

### Motivation

The v1 `AccountScopedTokenVerifier` surface ships HMAC-SHA256
tokens with `(iso_timestamp, account_id, signature)` shape +
TTL-based expiry (default 300 s). For an operator-grade
deployment this leaves three gaps:

1. **No revocation.** A leaked or accidentally-shared token is
   valid until its TTL elapses — typically 5 minutes, which is
   long enough for a follow-on attack. Operators need a way to
   mark a specific token as compromised so the verifier rejects
   it immediately.
2. **No multi-secret roll.** Secret rotation requires a process
   restart (documented in Operations.md §6.3 today). Every
   in-flight token issued against the previous secret breaks
   instantly — the operator has to coordinate token re-issuance
   across every tooling path before flipping the secret. Standard
   industry practice is a grace window where two secrets are
   accepted (verify against current OR previous; issue with
   current only).
3. **No expiry warning.** A token within 30 s of its TTL is
   essentially expired by the time the operator reads "rejected:
   token expired" and re-issues. Proactive "your token expires
   in 30 s; here's a fresh one" notifications fix the foot-gun.
4. **No audit log.** `issue` / `verify` / `revoke` events
   currently land in the structured logger at INFO (via
   structured_log if the call site bothers to emit one). The CR
   formalises the contract: every lifecycle event emits a
   `LogCategory.SECURITY` JSON line with `account_id`, `jti`,
   and outcome.
5. **No CLI.** Operators issue tokens via inline Python today
   (Operations.md §6.2). A `trading-bot issue-token` console
   subcommand makes the path discoverable.

### Scope

In scope:

- Add a `jti` (JSON-Web-Token-style id) field to the token
  payload: `<iso_timestamp>:<account_id>:<jti>:<signature>`.
  `jti = uuid4().hex` at issue time. The signature covers all
  three preceding fields.
- Add `TokenRevocationList` — an in-memory + CR-008-persisted
  set of revoked `jti` values keyed on `(account_id, jti)`. The
  verifier rejects a token whose `jti` is in the list, before
  TTL is checked. v1 stores revocations in a new
  `operator_token_revocations` table (migration `0007_token_
  revocations.sql`); the verifier loads the list once at
  startup + re-loads on each persistence write event.
- Extend `AccountScopedTokenVerifier` with `previous_secret:
  bytes | None = None`. `verify(...)` SHALL accept tokens
  signed by either `secret` or `previous_secret` (when set).
  `issue(...)` SHALL only ever sign with `secret`. A separate
  `rotate_secret(new_secret)` method moves `secret` →
  `previous_secret` + installs `new_secret` so the operator can
  flip atomically. The grace window is operator-policy (default
  documented as 24h in Operations.md §6.3).
- Add `seconds_until_expiry(token)` returning `Option[int]` so
  the webapp's dashboard can render a warning banner when <
  `warn_below_seconds` (default 60 s).
- Add structured-log entries for `issue` / `verify_ok` /
  `verify_failed` / `revoke` / `rotate_secret` events under
  `LogCategory.SECURITY` (a new category — extend the
  `LogCategory` StrEnum).
- Add `trading-bot issue-token --account-id <id> [--ttl <s>]
  [--secret-env <var>]` CLI subcommand delegating to
  `AccountScopedTokenVerifier.issue` + emitting the new token
  to stdout. Stays in `trading_system/cli.py` so the audit
  log + the existing plumbing are reused.
- Tests across all five contracts: revocation rejects an
  otherwise-valid token; multi-secret accepts both during the
  grace window; rotate_secret atomically moves the pair;
  expiry-warning math is correct including edge cases (token
  within warn window, token already expired); audit-log
  entries land with the right category + payload; CLI emits a
  byte-identical token on identical inputs (deterministic +
  audit-trail-friendly).

Out of scope:

- No move to JWT proper (would require a JWS library; the v1
  homegrown HMAC is fine and avoids the dependency).
- No automatic rotation. Operator-driven only (config-flag-
  enabled auto-rotate is a follow-up).
- No certificate-based auth. HMAC is sufficient for the
  household-tier deployments this is built for.

### Affected artifacts

- **SRS** — new `REQ_F_TOK_001..005` in §4 (Safety Requirements
  — kill-switch family already cites the verifier) covering
  the five contract additions; `REQ_NF_TOK_001` pinning audit
  +	replay determinism.
- **SDS** — §3.18 (`accounts/token_verifier` description)
  amendment documenting the multi-secret + revocation surface;
  §3.22 (persistence) gains the `operator_token_revocations`
  table.
- **SDD** — §11.7 pseudo-code amendment for
  `AccountScopedTokenVerifier`; new design rules
  `REQ_SDD_TOK_001..005` covering jti format, revocation
  precedence (revocation check before TTL check), multi-secret
  evaluation order (current first, previous second), audit-log
  schema, CLI plumbing-only invariant.
- **Test Plan** — new `TC_TOK_001..010` covering each
  contract; `TC_OPS_001` for the CLI subcommand smoke.
- **Code modules:**
  - `trading_system/accounts/token_verifier.py` (jti,
    multi-secret, revocation, expiry warning).
  - `trading_system/accounts/token_revocation_list.py` (new).
  - `trading_system/persistence/repositories/token_
    revocations.py` (new repository).
  - `trading_system/persistence/migrations/0007_token_
    revocations.sql` (new migration; CR-021/CR-022's WAL
    drill catches forward-only invariant breaches).
  - `trading_system/observability/logger.py` —
    `LogCategory.SECURITY` enum addition.
  - `trading_system/cli.py` — `issue-token` subcommand.
  - `Documentations/Operations.md` §6 — re-write the rotation
    procedure to use `rotate_secret` instead of "restart the
    process". §14 (structured logging) gains the SECURITY
    category in the env-var table.

### Open questions

1. **Multi-secret grace window default.** 24h is the proposed
   default; 7 days is operator-friendlier but extends the
   compromised-secret blast radius. Operators set
   `OPERATOR_TOKEN_PREVIOUS_SECRET_EXPIRES_AT` env var to bind
   the grace window per deployment.
2. **Revocation propagation across processes.** v1 is a
   single-process webapp (REQ_NF_WEB_001 child-process
   isolation); the revocation list is process-local +
   re-loaded on every persistence write. Multi-process
   deployments need a notify channel (CR follow-up).
3. **CLI auth.** `trading-bot issue-token` reads the secret
   from `OPERATOR_TOKEN_SECRET` env var. Operators with a
   secret-manager-backed deployment override via `--secret-env`.
   The CLI SHALL NOT read raw secrets from argv (visible in
   `ps`) — already the contract for every other secret in the
   project.
4. **Audit-log volume.** Every verify call emits a log line.
   At default 2 s tick cadence + per-tick verify, that's ~43k
   lines/day. Acceptable; operators with stricter retention
   tighten via `TRADING_BOT_LOG_LEVEL=WARNING` (verify_ok
   becomes DEBUG; verify_failed stays at WARNING).

### Notes / discussion

(2026-05-23, Laurent) Phase-8 operator-hardening sprint C4 —
the last large gap before C1 coverage cleanup. Sequenced after
C2 (structured logging) because the audit-log entries depend on
the JSON-line schema + correlation id middleware shipped there.

---

## CR-025 — Paper trading as a `PaperBrokerAdapter`

*Status:* Accepted (SRS + SDS + SDD + Test Plan re-approved 2026-05-30; implementation in progress)
*Proposed:* 2026-05-30 by Laurent
*Last update:* 2026-05-30
*Related approved REQs:* REQ_F_BRK_001..005 (broker adapter
Protocol), REQ_F_PAP_001..010 (paper-trading runtime),
REQ_F_LIV_001..008 + REQ_NF_LIV_001 (live-trading runtime),
REQ_F_DAT_001..010 (yfinance adapter)
*Tentative new REQ ids (pending acceptance):* REQ_F_PAP_011..014
(paper-broker selector + paper-broker conformance + paper-broker
fee/slippage model + paper-mode preflight gate); REQ_SDD_PAP_001
(paper-broker SHALL NOT branch on operator identity vs
LocalBrokerAdapter — both implement the same Protocol)

### Motivation

The current architecture has two parallel runtimes for what is
structurally the same thing:

- **Paper trading** (`webapp/runtimes/paper_trading.py`) — wraps
  `LocalBrokerAdapter` (deterministic in-process simulator) +
  `YFinanceMarketDataProvider` directly. The runtime has its own
  `tick_once` / `stop` / `is_alive` surface, its own `account_id`
  prefix (`paper-`), its own SSE channel.
- **Live trading** (`webapp/runtimes/live_trading.py`, CR-019
  step 2) — wraps the operator-configured concrete `BrokerAdapter`
  + `MarketDataProvider`. The runtime has the **same** surface as
  paper trading.

The duplication is structural noise. The CR-019 step 2 cascade
landed `LiveTradingRuntime` with the exact contract
`PaperTradingRuntime` already has — the only difference is which
broker concrete class sits behind the Protocol. The natural
refactor: ship paper trading as a `PaperBrokerAdapter` (no
credentials; uses yfinance for prices; simulates fills locally)
and run paper sessions through the same `LiveTradingRuntime` as
real-broker sessions.

Bonus side-effects:
- Operator runs `trading-bot live-preflight` against the paper
  broker and the dashboard's `live` chip flips on — closes the
  CR-019 step 2 chip loop **without** picking a real broker.
- One runtime + one route surface + one dashboard panel instead
  of two parallel sets.
- Reported by Laurent (2026-05-30): "paper trading does not
  work on a live yfinance" — collapsing the runtimes
  eliminates the divergence + makes the live-yfinance polling
  path the only paper-trading path.

### Scope

In scope:

- New `PaperBrokerAdapter` at `trading_system/execution/paper.py`
  implementing the full `BrokerAdapter` Protocol:
  - `submit(order)` — simulate a fill at the last yfinance tick
    + the operator-configured spread/fee model. Returns
    `Ok(OrderId)` on success.
  - `cancel(order_id)` — idempotent like `LocalBrokerAdapter`'s.
  - `positions()` — in-process position tracker (mirrors the
    LocalBrokerAdapter implementation).
  - `account_state()` — cash + realized + unrealized + equity
    from the in-process tracker.
  - `instrument(symbol)` — pass-through to the configured
    `MarketDataProvider`.
  - `subscribe(symbols)` — duck-typed no-op (the paper runtime
    drives ticks itself).
- Constructor: `PaperBrokerAdapter(starting_cash, market_data,
  fee_model, slippage_model, seed)`. The `market_data` slot is
  the new piece — pulls the latest tick from `YFinanceMarketDataProvider`
  before simulating the fill.
- Config selector: `config/system.yaml`'s `broker.adapter`
  accepts `"paper"` alongside `"local"` + the future concrete
  selectors. Default stays `"local"` for backwards-compat per
  REQ_NF_ACC_001.
- Paper-broker passes `tests/integration/test_broker_conformance_drill.py`
  (the existing suite; no test plan change).
- The CR-019 step 2 `LiveTradingRuntime` is re-used; the existing
  `PaperTradingRuntime` is deprecated + scheduled for removal in
  a follow-up cleanup CR (we keep it around for one release so
  any external integrations don't break).
- The `trading-bot live-preflight` CLI accepts `paper` as a
  legitimate broker selector (gate `broker_selector` passes when
  selector is `paper` OR a concrete live adapter); the
  `broker_authenticate` gate calls
  `PaperBrokerAdapter.account_state()` which is trivially Ok.

Out of scope:

- The deprecation + removal of `PaperTradingRuntime` ships as
  CR-028 once operators have migrated.
- Multi-instrument tick fan-out — CR-026 owns that.
- Per-account paper-broker isolation (one paper broker per
  account already works since the runtime keys on `account_id`).

### Affected artifacts

- **SRS** — new REQ_F_PAP_011..014 in §3.33 paper-trading group.
- **SDS** — §3.4 (execution) gains the `PaperBrokerAdapter` row.
- **SDD** — §13.31 (live-trading runtime) amendment + new
  REQ_SDD_PAP_001 formalising the no-branch-on-adapter-identity
  invariant.
- **Test Plan** — new TC_PAP_BRK_001..006 (Protocol conformance
  against PaperBrokerAdapter; live yfinance fill simulation;
  preflight selector acceptance; runtime swap test).
- **Code modules:** `trading_system/execution/paper.py`;
  `trading_system/webapp/live_preflight.py` (selector gate);
  `trading_system/cli.py` (preflight subcommand); `config/system.yaml`
  selector documentation.

### Open questions

1. **Live-yfinance call cadence for fills.** Each `submit()` calls
   `market_data.latest(instrument)` — that's one yfinance hit per
   order. At 2s tick cadence with N stocks generating proposals
   that's N hits/2s. The CR-022 `fetch_live_bars` bypass-cache
   path is the right shape; the fill simulator uses the same
   provider so the cache is shared. Documented in the SDD.
2. **Slippage on live prices.** The CR-008 `GaussianSlippageModel`
   was designed for deterministic backtests; should the paper
   broker use a different (operator-configurable) model?
   Defer to operator: same model both modes, configurable via
   `config/system.yaml`.

### Notes / discussion

(2026-05-30, Laurent) Surfaced after CR-019 step 2 landed — the
two-runtime architecture was always going to converge once the
live runtime existed. The paper-broker refactor is the natural
collapse.

---

## CR-026 — Multi-instrument paper-trading runtime + dashboard grid

*Status:* Accepted
*Proposed:* 2026-05-30 by Laurent
*Accepted:* 2026-05-30 — cascade Phase 1..4 landed in this wiki commit (SRS §3.33 REQ_F_PAP_015..018; SDS §3.39 + §3.39c; SDD §13.33 REQ_SDD_PAP_006..010; Test Plan TC_PAP_MULTI_001..006).
*Last update:* 2026-05-30
*Related approved REQs:* REQ_F_PAP_001..010 (paper-trading
runtime), REQ_F_WEB2_001..010 (operator-grade webapp UX),
REQ_F_BCT_001 (deterministic backtest engine — the runtime
re-uses its tick loop)
*Tentative new REQ ids (pending acceptance):* REQ_F_PAP_015..018
(multi-instrument tick fan-out + universe-wide MarketState
construction + dashboard grid + pinned-instrument detail)

### Motivation

The CR-019 step 1 paper-trading slice shipped with a documented
v1 limitation: the runtime takes a single `instrument` parameter
+ the wizard's `_DEFAULT_INSTRUMENTS` per universe maps each
universe to one symbol. The dashboard renders that single
instrument's price + sparkline.

This was deliberate scope reduction for the first slice. The
strategy actually evaluates a `MarketState` that carries the
full universe via `screener_ranking`, so the strategy CAN see
every stock — it just only TRADES the one the runtime ticks on.
Operators reading the dashboard see one ticker and reasonably
ask "why isn't this monitoring the universe I picked?".

Reported repeatedly: "only the first stock in the universe is
displayed" (2026-05-22), "in main dashboard view I would expect
to see a decent index chart and not the first stock listed in
universe" (2026-05-22 — partly addressed by the index-chart
slice), "only first stock in the universe is displayed? it is
disturbing" (2026-05-23), "And only the first stock is monitored
in the dashboard view" (2026-05-30).

### Scope

In scope:

- Paper-trading runtime fans out across every stock in the
  universe. Each stock gets its own `BarSource` (a shared
  `YFinanceMarketDataProvider` underneath); the tick driver
  iterates all symbols per cycle.
- Strategy evaluation runs against the full
  `MarketState(universe=universe.stocks, ...)` per tick — same
  shape the backtest engine uses today (`tests/integration/
  test_walk_forward_drill.py` exercises this pattern).
- Per-stock equity contribution + position tracking aggregated
  into the existing portfolio surface; the existing
  `Portfolio.equity_curve` accumulator already handles this.
- Dashboard renders a universe-wide grid:
  - Index chart at the top (existing).
  - Per-stock rows below — symbol + last close + day change +
    open-position indicator + tiny sparkline. Sort: alphabetical
    by symbol (matches the universe's deterministic order).
  - Click a row → pin that stock as the detail chart below the
    index (the existing instrument chart's data source becomes
    "pinned instrument").
- SSE payload extension: the `PaperStateResponse` carries a
  `per_instrument: tuple[InstrumentRow, ...]` field (new
  dataclass) so the dashboard can render without polling N
  per-instrument endpoints.
- New TC_PAP_MULTI_001..006 covering: runtime ticks every
  instrument per cycle (count); strategy proposals can target
  any instrument in the universe; portfolio aggregates correctly;
  dashboard grid renders one row per instrument; pinned-detail
  chart swaps; SSE payload carries the per-instrument array.

Out of scope:

- Per-instrument backtests (the backtest engine already does
  this; the CR is about the live paper runtime).
- Operator-configurable universe (the wizard already lets the
  operator pick `cac40` vs `eu-dividend-starter`; this CR works
  against any universe the wizard surfaces).
- Strategy-level cross-instrument signals (e.g., pairs trading) —
  out of scope here; strategies see the full MarketState today
  and can already author cross-instrument logic.

### Affected artifacts

- **SRS** — new REQ_F_PAP_015..018 in §3.33.
- **SDS** — §3.39 (paper-trading runtime) amendment:
  per-instrument BarSource map + tick fan-out semantics + grid
  surface.
- **SDD** — §13.30 amendment + new REQ_SDD_PAP_002 codifying the
  fan-out order (sorted by symbol) for replay determinism.
- **Test Plan** — new TC_PAP_MULTI_001..006.
- **Code modules:** `trading_system/webapp/runtimes/paper_trading.py`
  (fan-out); `trading_system/webapp/runtimes/yfinance_bar_source.py`
  (per-instrument factory); `trading_system/webui/schemas.py`
  (`InstrumentRow` + `PaperStateResponse.per_instrument`);
  `trading_system/webapp/templates/dashboard.html` (grid);
  `trading_system/webapp/routers/views/dashboard.py` (state
  threading).

### Open questions

1. **Yfinance rate limits.** A cac40 universe = 40 symbols × 2s
   tick = 20 hits/s. Yahoo rate-limits ~5 req/s. Mitigation: the
   tick driver SHALL batch the universe poll into one
   `yfinance.download(symbols=[...])` call per tick cycle rather
   than 40 separate `latest(instrument)` hits. Documented in the
   SDD.
2. **Dashboard density.** A 40-row grid is dense; the operator
   needs sort/filter. v1 ships alphabetical-by-symbol; v2 adds
   click-to-sort columns + a `?filter=<text>` query param.
3. **Strategy proposals across multiple instruments.** Already
   works — `Strategy.evaluate(state)` returns a tuple of
   `TradeProposal`s and the engine fans out submission.

### Notes / discussion

(2026-05-30, Laurent) Recurring complaint from CR-019 step 1
landed; promised to defer at the time. Closing the gap is
small relative to the value (operators see what the strategy
is actually evaluating).

---

## CR-027 — Operator hypothesis-filing webapp panel (CR-002 Phase B)

*Status:* Accepted
*Proposed:* 2026-05-30 by Laurent
*Accepted:* 2026-05-30 — cascade Phase 1..4 landed in this wiki commit (SRS §3.21 REQ_F_QNT_007..010; SDS §3.26 amendment; SDD §13.20 REQ_SDD_QNT_009..012; Test Plan TC_QNT_OPS_001..005). Implementation slice deferred to a follow-up.
*Last update:* 2026-05-30
*Related approved REQs:* REQ_F_QNT_001..006 + REQ_NF_QNT_001..002
(quant hypothesis layer — Library + Repository + 5-gate
Validator + ImprovementReport.hypothesis_ids all shipped under
CR-002 Phase A + the CR-008 follow-up)
*Tentative new REQ ids (pending acceptance):* REQ_F_QNT_007..010
(webapp panel for filing hypotheses + browsing VALIDATED ones
+ per-strategy hypothesis lineage view + promote-via-hypothesis
flow)

### Motivation

CR-002 shipped the hypothesis layer: an operator authors a
falsifiable claim ("dividend yield > 4.5 + payout < 70
outperforms"), the 5-gate Validator (structural / bounds /
falsifiable / metric-alignment / dataset-sanity) checks it, the
HypothesisLibrary persists it, the meta-optimization loop turns
VALIDATED hypotheses into StrategyCandidates, the registry
promote flow gates VALIDATED ones for live trading.

Everything except the operator-facing UI is shipped. Today an
operator who wants to file a hypothesis has to either edit a
Python module or run an ad-hoc script — neither matches the
"operator-grade webapp" goal.

Reported by Laurent (2026-05-30): "How can the strategies be
developed and proposed by the operator?" The answer today is
"via Python code"; CR-027 closes the gap.

### Scope

In scope:

- `GET /strategies/hypotheses` view route — three sections:
  - **File new hypothesis** — form with the documented
    `Hypothesis` fields (claim, falsification_criterion,
    dataset_window start/end/frequency, metric, expected_direction,
    operator_rationale). Submit goes through `POST /api/hypotheses`
    + runs the 5-gate Validator inline.
  - **PENDING / REJECTED hypotheses** — paginated table with the
    rejection reason for failed ones so the operator can iterate.
  - **VALIDATED hypotheses** — table sorted by validation date;
    each row links to the `ImprovementReport`s + StrategyCandidates
    that derived from it.
- `POST /api/hypotheses` — operator-token-gated submission;
  returns 201 + hypothesis_id on Ok, 400 with the categorised
  Err on validator failure.
- `GET /api/hypotheses` — paginated read; per-account scoped.
- `GET /api/strategies/{id}/hypotheses` — per-strategy lineage
  view (the `ImprovementReport.hypothesis_ids` tuple shipped
  under CR-002).
- Updated `tests/webapp/test_strategies_view.py` covering the
  new routes + form rendering + happy-path validator pass +
  rejection-path categorised Err display.

Out of scope:

- "Write a strategy class in the browser" — this is a security
  disaster (arbitrary code execution). The CR-002 design choice
  was that operators FILE HYPOTHESES + the meta-loop GENERATES
  strategies from them. Strategy code stays in the repo + ships
  through PRs.
- Auto-promotion of VALIDATED hypotheses to active trading —
  the existing registry-promote flow (operator-token-gated)
  stays the explicit gate.
- Hypothesis sharing across accounts (each account's
  hypotheses are private per REQ_F_PER_009).

### Affected artifacts

- **SRS** — new REQ_F_QNT_007..010 in §3.21 (quant hypothesis
  layer).
- **SDS** — §3.26 (`strategy_lab/quant/`) amendment documenting
  the operator-facing surface.
- **SDD** — §13.x new REQ_SDD_QNT_009..012 covering the route
  shapes + form validation + pagination.
- **Test Plan** — new TC_QNT_OPS_001..005.
- **Code modules:** new `trading_system/webapp/routers/views/
  hypotheses.py`; new `trading_system/webapp/routers/api/
  hypotheses.py`; `trading_system/webapp/templates/hypotheses.html`;
  `trading_system/webapp/templates/dashboard.html` (nav link);
  `tests/webapp/test_hypotheses_*.py`.

### Open questions

1. **Form validation server-side.** The 5-gate Validator runs on
   submit; do we ALSO want client-side hints (HTMX validation as
   the operator types)? v1 ships server-side only; client-side
   hints are a follow-up.
2. **Pagination boundary.** Operator might file 100+ hypotheses
   over a year. v1 ships 25-per-page; operators set
   `?per_page=N` up to a 100 cap.

### Notes / discussion

(2026-05-30, Laurent) The CR-002 design deliberately separated
"hypothesis filing" (operator-driven) from "strategy authoring"
(developer + PR + tests). The webapp surface ships the operator
side without weakening the developer gate. The Validator's
falsifiability + dataset-sanity gates are the key defenses
against operators filing "AAA-rated leveraged options always
go up" — those get rejected at the form boundary.

---

## CR-028 — Technical-indicator library for the quant layer

*Status:* Accepted
*Proposed:* 2026-05-30 by Laurent
*Accepted:* 2026-05-30 — cascade Phase 1..4 landed in this wiki commit (SRS §3.34 REQ_F_IND_001..006 + REQ_NF_IND_001; SDS §3.43; SDD §13.34 REQ_SDD_IND_001..005; Test Plan TC_IND_001..010).
*Last update:* 2026-05-30
*Related approved REQs:* REQ_F_QNT_001..006 (Hypothesis layer +
overfitting metrics — CR-002), REQ_F_BCT_001 (deterministic
backtest engine), REQ_F_DAT_001 (MarketDataProvider Protocol),
REQ_NF_QNT_002 (validator-result determinism)
*Tentative new REQ ids (pending acceptance):* REQ_F_IND_001..006
(closed indicator set + Decimal-precision contract + pure-function
discipline + caching key + offline-only)

### Motivation

The CR-002 quant layer ships the **hypothesis / validator /
runner** triad but the *evaluation* surface — what the hypothesis
predicts — has nothing to compute against beyond OHLCV close
prices and the `StrategyMetrics` overfitting fields. Strategies
written today rely on hand-rolled inline `Decimal` arithmetic for
SMA / vol / drawdown. As we expand the strategy library we need
the canonical technical-indicator primitives.

Reported by Laurent (2026-05-30): "in quant layer, I will need
sma-200, rsi, atr, OBV, ADX, VIX to establish strategies".

The closed set:

- **SMA-N** — `n`-period simple moving average; `n=200` is the
  canonical long-trend filter (the existing `regime/` detector
  uses MA50/MA200 for the BULL/BEAR rule — CR-028 surfaces the
  generic SMA-N helper so strategies can consume it without
  importing the regime module).
- **RSI(N)** — Wilder's relative strength index, `n=14` default.
  Bounded `[0, 100]`; >70 / <30 are the classical overbought /
  oversold thresholds.
- **ATR(N)** — Wilder's average true range, `n=14` default.
  Per-bar volatility measure; used for position-sizing
  ("$risk_per_trade ÷ ATR" sizing) and stop-loss placement.
- **OBV** — on-balance volume (cumulative); momentum confirmation
  signal. Sign of `OBV(t) - OBV(t-N)` predicts trend continuation
  vs reversal.
- **ADX(N)** — Wilder's average directional index, `n=14` default.
  Trend-strength measure; >25 confirms a trending market, <20
  flags ranging behaviour (complements regime DETECTOR with a
  finer-grained intraday signal).
- **VIX** — implied-volatility benchmark (^VIX for US, ^VSTOXX
  for EU). v1 SHALL consume it as an **external bar source**
  through the existing MarketDataProvider Protocol (no
  computation — the index is the market's own implied-vol surface;
  we don't synthesise it from option chains in v1).

### Scope

In scope:

- `trading_system/quant/indicators/` — new pure-function package
  (NOT under `strategy_lab/quant/` because indicators are runtime
  primitives; strategies in the live runtime SHALL be allowed to
  import them).
- Functions: `sma(closes, n) -> tuple[Decimal | None, ...]`,
  `rsi(closes, n=14) -> tuple[Decimal | None, ...]`,
  `atr(bars, n=14) -> tuple[Decimal | None, ...]`,
  `obv(bars) -> tuple[Decimal, ...]`, `adx(bars, n=14) ->
  tuple[Decimal | None, ...]`. Each returns a parallel series the
  same length as `closes` / `bars`, with `None` at indices that
  don't have enough history to compute (`i < n - 1` for SMA;
  same shape for the Wilder-smoothed indicators after their warmup).
- `Decimal`-only inputs + outputs (REQ_SDD_TYP_001 discipline).
  No `numpy` / `pandas` — pure-Python stdlib + `Decimal` so the
  REQ_NF_DET_001 byte-equality contract holds.
- VIX integration: `VolatilityIndexProvider` Protocol carrying a
  single `.latest()` accessor; concrete adapter wraps the
  existing `YFinanceMarketDataProvider` against the `^VIX` /
  `^VSTOXX` symbols. No new dependencies.
- `tests/quant/test_indicators.py` — golden-value tests against
  hand-computed series for a small fixture (5-bar windows for
  each indicator); plus replay-determinism tests (running the
  indicator twice over the same series produces identical output).
- `StrategyMetrics` extension: add optional `*_signal` fields so
  strategies emitting indicator-based signals carry the indicator
  reading at the decision moment (audit-trail support — the
  CR-015 `TradeRationale.signal_reason` consumes these).

Out of scope:

- Synthesising VIX from option chains (v1 reads the published
  index; option-chain ingestion is its own CR).
- Per-strategy parameter sweeps over indicator `n` values (this
  is what the meta-loop's existing parameter search does —
  CR-028 surfaces the indicator primitives; the meta-loop consumes
  them).
- Performance optimisation (numpy / numba). v1 ships pure-Python
  Decimal so determinism + replay byte-equality hold; performance
  tuning is a follow-up CR if measured load justifies it.

### Affected artifacts

- **SRS** — new §3.34 (or §3.21 amendment) Technical Indicators
  with REQ_F_IND_001..006.
- **SDS** — new §3.43 `trading_system/quant/indicators/` module
  description; REQ_F_QNT_006 amendment to cite the new
  `*_signal` fields on StrategyMetrics.
- **SDD** — new §13.34 REQ_SDD_IND_001..005 covering pure-function
  contracts, Wilder-smoothing recurrence, warmup-period None
  semantics, VolatilityIndexProvider Protocol surface.
- **Test Plan** — new TC_IND_001..010 covering each indicator's
  golden values + determinism + warmup semantics +
  VolatilityIndexProvider integration.
- **Code modules:** new `trading_system/quant/indicators/`
  package; new `trading_system/data/volatility_index.py`
  Protocol + yfinance-backed concrete; `StrategyMetrics`
  extension.

### Open questions

1. **EWMA vs Wilder smoothing for RSI / ATR / ADX.** Wilder's
   smoothing is the canonical definition + the most widely used
   in TA literature. v1 SHALL ship Wilder; EWMA variants can land
   as separate functions later if a strategy needs them.
2. **OBV warm-up convention.** OBV is conventionally cumulative
   from the first bar (no warmup). v1 ships it that way; the
   strategy's lookback discipline is the operator's responsibility.
3. **VIX bar caching.** ^VIX has its own daily bars; we reuse the
   existing CR-009 yfinance cache + CR-021 envelope-lookup so the
   index series replays bit-identically with stock series
   (REQ_NF_DAT_001).

### Notes / discussion

(2026-05-30, Laurent) Direct ask. Without these primitives the
hypothesis layer can't express signals beyond "yield > N" / "MA
crossover" — the strategy-development surface is materially
constrained. Sequencing: CR-028 cascade Phase 1-4 first, then
implementation as one tight slice.

---

## CR-029 — Multi-instrument bar persistence

*Status:* Accepted
*Proposed:* 2026-05-30 by Laurent
*Accepted:* 2026-05-30 — cascade Phase 1..4 landed in this wiki commit (SRS §3.17 REQ_F_PER_011..014; SDS §3.22 + §3.22b amendments; SDD §13.35 REQ_SDD_PER_010..014; Test Plan TC_PER_BAR_001..007).
*Last update:* 2026-05-30
*Related approved REQs:* REQ_F_PER_001..010 (CR-008 persistence
layer), REQ_F_PAP_003 (paper-trading equity-curve persistence),
REQ_F_PAP_015..017 (CR-026 multi-instrument runtime), REQ_NF_DAT_001
(replay determinism — cache is the system of record for replays)
*Tentative new REQ ids (pending acceptance):* REQ_F_PER_011..014
(per-instrument bar repository + persistence path + replay
contract + audit shape)

### Motivation

Operator report (2026-05-30): "the webapp should record all the
values per symbol into the database". Today the CR-026
multi-instrument runtime polls every universe symbol per tick (the
`MultiInstrumentBarSource.poll()` returns a `{InstrumentId: Bar}`
mapping) but the **only** persistent state is the aggregate
equity-curve point + the executed trades. The per-symbol bar
stream is consumed live + discarded.

Consequences today:
- Operator can't review what every stock was doing at a specific
  past timestamp — only the symbol that was pinned at chart time
  has its `recent_close_series` surfaced.
- Replay determinism (REQ_NF_DAT_001) holds for the CR-021
  yfinance cache but a paper-trading session's actual decision
  context (the snapshot the strategy evaluated against) isn't
  reconstructible without re-running the polling layer.
- Backtest comparison against a past paper session can't anchor
  on the actual bars the session consumed — the operator has to
  trust that the cache hasn't drifted.

CR-029 closes the gap by adding a per-symbol bar repository the
runtime writes through on every poll, so a future query like "what
was BNP.PA doing on 2026-05-28 12:00 UTC when the strategy filed
a BUY of MC.PA?" has a deterministic answer.

### Scope

In scope:

- New `persistence/repositories/instrument_bars.py` shipping
  `InstrumentBarRepository` keyed on `(account_id, instrument_id,
  bar_at)` with a forward-only migration `0009_instrument_bars.sql`
  (REQ_F_PER_004 / REQ_SDD_PER_004 forward-only discipline). The
  schema:
  ```sql
  CREATE TABLE instrument_bars (
      account_id     TEXT NOT NULL,
      instrument_id  TEXT NOT NULL,
      bar_at         TEXT NOT NULL,    -- ISO-8601 UTC
      open           TEXT NOT NULL,    -- Decimal-as-TEXT
      high           TEXT NOT NULL,
      low            TEXT NOT NULL,
      close          TEXT NOT NULL,
      volume         TEXT NOT NULL,
      PRIMARY KEY (account_id, instrument_id, bar_at)
  );
  CREATE INDEX idx_instrument_bars_by_account_at
      ON instrument_bars (account_id, bar_at);
  ```
- Repository methods: `append_bar`, `append_bars` (batched),
  `bars_for(account_id, instrument_id, start, end)`,
  `bars_at(account_id, at)` (cross-symbol slice for a single
  timestamp). Categorised `Err` strings from the closed
  `persistence:{integrity,locked,corrupt}:instrument_bars:*` set.
- `PaperTradingRuntime._apply_bar` extended to fan out to a new
  `instrument_bar_repo: InstrumentBarRepositoryView | None = None`
  slot when the MultiInstrumentBarSource returned a fan-out
  mapping. v1 writes one row per (account_id, instrument_id,
  bar_at); the unique-PK collision on a same-timestamp retry is
  treated as idempotent (no error surfaced — the row already
  reflects the same Decimal values).
- Webapp wires the repository in `default_app()` at boot. Tests
  inject in-memory fakes.
- Read surface: new `GET /api/accounts/{account_id}/bars` route
  accepting `?instrument=<id>&start=<iso>&end=<iso>` query params
  returning canonical-JSON `{"bars": [...]}`. Operator-token-gated;
  household claim REJECTED (per-account scoping per REQ_F_PER_009).
- Replay determinism (REQ_NF_DAT_001 extension): two paper
  sessions against the same cached yfinance series + same seed
  SHALL persist byte-identical rows in `instrument_bars`.

Out of scope:

- Backtest historical bars (CR-009's yfinance cache is already
  the system of record for those — CR-029 is exclusively the
  paper / live runtime's decision-time bar series).
- Cross-account aggregation (each `account_id` has its own rows;
  the household-level read aggregator can layer on later).
- Per-symbol tick-level (sub-bar) data; v1 is bar-granularity
  matching the runtime's tick cadence.

### Affected artifacts

- **SRS** — new REQ_F_PER_011..014 in §3.17 (persistence layer).
- **SDS** — §3.22 amendment documenting the new repository +
  migration + the runtime fan-out wiring.
- **SDD** — new REQ_SDD_PER_010..013 covering the schema, the
  `append_bars` batched-transaction shape, the idempotent
  duplicate-PK handling, and the cross-symbol `bars_at` query.
- **Test Plan** — new TC_PER_BAR_001..006 covering migration
  audit, repository round-trip, batched writes, idempotent retry,
  per-symbol query, cross-symbol slice.
- **Code modules:** `trading_system/persistence/migrations/
  0009_instrument_bars.sql`; `trading_system/persistence/
  repositories/instrument_bars.py`; `trading_system/webapp/
  runtimes/paper_trading.py` (fan-out wiring);
  `trading_system/webapp/routers/api/bars.py` (read endpoint).

### Open questions

1. **Storage budget.** A 40-symbol universe × 2s tick × 24h ≈ 1.7M
   rows/day per account. SQLite handles this but `vacuum` cadence
   needs an operator policy. v1 ships the rows untrimmed; an
   archival/rollup CR can land later.
2. **Compaction.** Live polling produces a row per cycle (every
   2s); the operator may want minute-bar / hour-bar rollups for
   long-horizon review. v1 stores raw; compaction is a follow-up.
3. **Backtest visibility.** The same `instrument_bars` table
   could optionally back the backtest engine's bar reader so
   replays start identical to live recordings. v1 keeps the
   backtest engine on the CR-021 yfinance cache to preserve
   REQ_NF_DAT_001's cache-as-system-of-record contract.

### Notes / discussion

(2026-05-30, Laurent) Direct operator ask. Sequencing: a tight
slice — schema migration + repository + runtime fan-out + read
endpoint — fits in one cascade.

---

## CR-030 — SRD (Service de Règlement Différé) margin trading

*Status:* Accepted
*Proposed:* 2026-05-30 by Laurent
*Accepted:* 2026-05-31 — cascade Phase 1..4 landed in this wiki commit (SRS §3.35 REQ_F_SRD_001..008 + REQ_NF_SRD_001; SDS §3.44 + §3.45 + §3.4 + §3.5 amendments; SDD §13.36 REQ_SDD_SRD_001..010; Test Plan §3.15.4 TC_SRD_001..012). Phase 5 implementation lands in 4 staged slices.
*Last update:* 2026-05-31
*Related approved REQs:* REQ_F_BRK_001..005 (BrokerAdapter
Protocol), REQ_F_PRT_001..005 (portfolio accounting), REQ_F_TRB_001
..006 (Turbo leveraged-certificate model), REQ_F_CAP_011 (per-phase
exposure cap), REQ_C_TAX_001 (France CTO tax model), REQ_F_RSK_*
(risk engine)
*Tentative new REQ ids (pending acceptance):* REQ_F_SRD_001..008
(SRD eligibility + order type + margin accounting + monthly
settlement cycle + carry fees + risk gate)

### Motivation

Operator question (2026-05-30): "is SRD trading possible?". SRD —
the *Service de Règlement Différé* on Euronext Paris — lets
operators trade eligible stocks (a subset of SBF 120 + selected
CAC All-Tradable names) on **margin with deferred monthly
settlement**:

- Buy / sell **without** immediate cash settlement — the actual
  cash settlement happens at the end of the calendar month
  ("liquidation").
- Leverage up to 5:1 on eligible cash positions ("couverture":
  cash + bonds + a fraction of held equities cover the open SRD
  positions).
- Carry fee per month ("commission de règlement différé" or
  "CRD"): typically ~0.20–0.50% of position notional, charged at
  settlement. The exact rate is broker-specific.
- Operator can roll the position to the next month
  ("prorogation") by paying a smaller rollover fee, OR liquidate
  before month-end (delivery + cash exchange happens
  immediately).
- SHORT SRD (selling without owning) is permitted on eligible
  stocks — provides hedging + outright shorting without a Turbo.

The current architecture models **cash equity** (immediate
settlement, no margin) plus **turbo certificates** (leveraged
knockout instruments with their own knockout barrier). SRD sits
in between: real stock ownership, but with the leverage + monthly
settlement of a margin product. Today operators can't model SRD
flows; the closest substitute (Turbo) doesn't reflect the
ownership semantics (dividend rights, voting rights, no knockout
risk).

CR-030 adds the dedicated SRD surface.

### Scope

In scope:

- **Eligibility list.** New `data/universes/srd-eligible.yaml`
  carrying the Euronext-published SRD-eligible Paris stocks. The
  YAML is operator-maintained (Euronext refreshes the list
  monthly); the screener consults it before admitting an
  instrument to an SRD strategy.
- **Order type extension.** `Order.type` gains
  `OrderType.SRD_LONG` / `OrderType.SRD_SHORT`. The
  `Order.__post_init__` rejects SRD orders on non-eligible
  instruments; the `BrokerAdapter.submit` Protocol unchanged
  (the adapter's concrete implementation routes SRD orders to
  the SRD venue).
- **Margin accounting.** `Portfolio` gains
  `srd_positions: Mapping[InstrumentId, SRDPosition]` parallel
  to the existing `positions`. Each `SRDPosition` carries:
  ```python
  @dataclass(frozen=True, slots=True)
  class SRDPosition:
      instrument: Instrument
      direction: Literal["LONG", "SHORT"]
      quantity: Decimal
      entry_price: Decimal
      entry_at: datetime
      settlement_cycle: datetime    # last business day of entry month
      carry_fee_rate_monthly: Decimal  # default 0.0025 (0.25%)
  ```
- **Coverage / margin check.** The risk engine gains an
  `srd_coverage_gate(portfolio, proposal, market_prices)` that
  computes Euronext's "couverture" — cash + 80% of bonds + 50%
  of held equities ≥ 20% of total SRD exposure. Marginally below
  ⇒ rejection. Approaching the floor ⇒ DEGRADED KS trigger
  (REQ_F_RSK_*).
- **Monthly settlement.** A new `SRDSettlementScheduler`
  (cross-cutting service under `safety/` or its own module)
  fires on the last business day of each month, iterates open
  SRD positions, books the settlement (cash debit/credit) + the
  CRD fee, and optionally rolls per a per-position
  `auto_rollover: bool` flag.
- **Tax treatment.** SRD gains realised at settlement fall under
  REQ_C_TAX_001 (France CTO 30% PFU) like any other equity gain.
  CRD fees + rollover fees are deductible from the gross gain
  (per French tax rules: frais de gestion of a CTO is implicit
  in the 30% PFU — the position's net P&L after fees is what's
  taxed). The tax engine extends to recognise SRD-settlement
  rows distinctly from cash-equity rows in the audit trail.
- **Backtest support.** The deterministic backtest engine gets a
  new `SRDSimulator` that models monthly settlement cycles
  against the cached bar series — operators backtest SRD
  strategies end-to-end without a live broker.
- **Strategy library entry.** A reference `SRDPairsStrategy`
  demonstrates the SRD long/short hedge use case (long the
  outperforming stock, short the underperformer of a sector
  pair). v1 is reference-only; not promoted to validated.
- **Webapp surface.** Dashboard panel renders open SRD positions
  separately from cash positions with the next settlement date +
  estimated CRD fee at month-end. SRD-specific section in the
  "Quick actions" panel for manual rollover / early liquidation.

Out of scope:

- Broker selection. SRD requires a French broker with the SRD
  service (Bourse Direct, Saxo France, Fortuneo, etc.). The
  `BrokerAdapter` Protocol stays broker-agnostic (REQ_F_BRK_003);
  a concrete SRD-capable adapter lands via its own CR.
- Intraday settlement (Euronext does not offer this for SRD).
- Lending fee model for SHORT SRD beyond CRD (typical brokers
  bundle into CRD; v1 follows that convention).
- Cross-currency margin (SRD is EUR-only).

### Affected artifacts

- **SRS** — new §3.35 SRD-margin-trading group with
  REQ_F_SRD_001..008.
- **SDS** — §3.4 amendment (BrokerAdapter SRD surface), §3.5
  amendment (Portfolio SRD accounting), new §3.44 SRDSettlement
  Scheduler.
- **SDD** — new §13.35 covering SRDPosition shape, settlement
  algorithm, coverage gate formula, tax treatment.
- **Test Plan** — new TC_SRD_001..012 covering: eligibility
  rejection, order construction, margin / coverage gate, monthly
  settlement (golden cycle), rollover, early liquidation, CRD fee
  application, replay determinism for the settlement scheduler.
- **Code modules:** `data/universes/srd-eligible.yaml`;
  `trading_system/models/trading.py` (Order.type extension);
  `trading_system/portfolio/portfolio.py` (SRDPosition + coverage);
  new `trading_system/srd/settlement_scheduler.py`;
  `trading_system/risk/srd_gate.py`;
  `trading_system/backtesting/srd_simulator.py`;
  `trading_system/strategies/srd_pairs.py`;
  `trading_system/webapp/templates/dashboard.html` (SRD section).

### Open questions

1. **Whose CRD rate.** Bourse Direct charges 0.43%/month, Saxo
   ~0.50%/month. v1 ships a default config; operators tune per
   broker via `config/srd.yaml`.
2. **Coverage ratio.** Euronext's official minimum is 20% but
   brokers maintain higher buffers (25-30%). v1 ships 25% as the
   default conservative floor; operators tighten per broker.
3. **SRD-LONG dividend treatment.** SRD long positions earn the
   dividend; SHORT positions owe it. v1 models this via the
   existing `DividendSimulator` extended for the SRD ledger.
4. **Settlement-day price.** The closing price of the last
   business day of the month is the settlement price. Eurnext
   sometimes adjusts for early-closing days (e.g., Christmas Eve)
   — v1 uses the YAML-declared "settlement calendar"; operators
   override per market.
5. **Risk-engine integration.** SRD positions count toward
   per-phase exposure caps (REQ_F_CAP_011) — but the leverage
   means a 100€ SRD position represents ~500€ of equity exposure.
   The coverage gate models this; the phase-cap accounting also
   needs to count SRD notional, not just cash deployed. Open
   design question for the cascade.

### Notes / discussion

(2026-05-30, Laurent) Operator question. SRD is a substantial
amendment touching 6+ modules (broker, portfolio, risk, tax,
backtest, scheduler) — but it's the canonical French-equity
leveraged-trading vehicle and the natural pairing with the SBF
120 universe (most SRD-eligible stocks are SBF 120 members).
Sequencing: cascade Phase 1-4 first (design contract locked),
then the implementation slices land in this order to minimise
churn:
  1. Order.type extension + SRDPosition dataclass + eligibility YAML.
  2. Portfolio SRD accounting + coverage gate.
  3. Settlement scheduler + tax engine integration.
  4. Backtest simulator + dashboard panel.
  5. Reference strategy (SRDPairsStrategy).

---

## CR-031 — Hard-floor MC gate per phase × regime

*Status:* Accepted
*Proposed:* 2026-05-31 by Laurent
*Accepted:* 2026-05-31 — cascade Phase 1..4 landed in this wiki commit (SRS §3.27 REQ_F_MCS_005 amendment + REQ_F_MCS_007 + REQ_NF_MCS_002; SDS §3.32 amendment + §3.32b CR-031 sub-bullets; SDD §13.37 REQ_SDD_MCS_007..009; Test Plan §3.15l.1 TC_MCS_011..014). Phase 5 implementation lands in this same wiki+main-repo commit pair.
*Last update:* 2026-05-31
*Related approved REQs:* REQ_F_MCS_005 (post-walk-forward MC
gate), REQ_F_MCS_004 (`MonteCarloResult` percentile shape),
REQ_NF_MCS_001 (path-set replay determinism), REQ_F_RGM_001..004
(RegimeDetector classification), REQ_F_CAP_004..007 (per-phase
risk caps).
*New REQ ids:* REQ_F_MCS_007 (phase × regime floor matrix),
REQ_NF_MCS_002 (matrix lookup determinism), REQ_SDD_MCS_007
(`MCDrawdownFloor` value object), REQ_SDD_MCS_008
(LoopController phase + regime context), REQ_SDD_MCS_009
(rejection-category telemetry), TC_MCS_011..014.

### Motivation

The CR-007 cascade landed REQ_F_MCS_005 with the SRS phrasing
*"...the phase-floor drawdown cap (`risk.yaml`'s
`max_drawdown_per_phase[phase].pct`)..."*. The text already
anticipates a per-phase floor — but the shipped implementation
at `trading_system/strategy_lab/loop_controller.py:73` carries a
**single** `mc_drawdown_floor: Decimal | None`. The phase
dimension is not consulted; the regime dimension is not even
mentioned. Validation.md §5 explicitly tracks this drift as a
known limitation:

> Hard-floor MC-gate — the meta-loop's MC integration uses a
> fixed P5 drawdown floor. Future tuning (per-phase drawdown
> caps, regime-conditional floors) is a follow-up sub-CR.

CR-031 is that sub-CR. The motivation is twofold:

1. **Per-phase scaling.** A 15% P5 drawdown is fine for Phase 3
   (Systematic, 20% max DD) but disqualifying for Phase 5
   (Wealth Preservation, 15% max DD). Today the gate applies
   the same floor uniformly — a Phase-3 strategy candidate that
   would pass cleanly in Phase 3 is rejected when the gate
   floor is set to Phase 5's tighter ceiling; the operator has
   to manually retune the loop-controller config between
   phase-targeted research cycles.

2. **Regime conditioning.** A 12% P5 drawdown in BULL is
   different signal from 12% in BEAR — the latter is a routine
   regime-conditional realisation; the former is a tail event.
   Treating both with the same hard floor lets BEAR-conditional
   noise reject otherwise-good strategies. Conditioning the
   floor on the CR-013 regime detector's most-recent
   classification keeps the gate tight in BULL/SIDEWAYS while
   allowing wider tail tolerance in BEAR/HIGH_VOL.

Both gaps surface in the same operator workflow (research-cycle
phase + regime). Bundling them into one CR keeps the wiki
amendment surface contained and lets the implementation ship
the matrix lookup in a single slice.

### Scope

In scope:

- **`MCDrawdownFloor` value object** — frozen dataclass at
  `trading_system/strategy_lab/mc_drawdown_floor.py` carrying a
  `Mapping[tuple[Phase, MarketRegime], Decimal]` matrix + a
  documented `default: Decimal` fallback for unspecified
  combinations. Class-level constructors:
  - `MCDrawdownFloor.fixed(value)` — single-value floor for
    every (phase, regime) tuple. Backwards-compat constructor;
    the legacy callers paying no attention to (phase, regime)
    keep working.
  - `MCDrawdownFloor.from_yaml(path)` — loader against a new
    `config/mc_drawdown_floor.yaml` sample (11th YAML;
    REQ_SDS_CFG_001 amended via the existing `config/` loader
    discipline).
  - `MCDrawdownFloor.from_matrix(matrix, *, default)` — direct
    matrix injection for tests.
  Lookup: `floor.floor_for(phase, regime) -> Decimal`. Missing
  matrix entry ⇒ returns `default`. Missing default ⇒
  construction-time `ValueError`.

- **LoopController context binding** — two new optional fields
  `phase: Phase | None` + `regime: MarketRegime | None` on
  `LoopController`. The MC-gate path reads them; when both
  unset the legacy fixed-floor behaviour holds (the gate stays
  bypassed if `mc_drawdown_floor` is None, or uses the value
  directly when it's a `Decimal`; this is the back-compat
  path). When both are set AND `mc_drawdown_floor` is a
  `MCDrawdownFloor`, the gate calls
  `mc_drawdown_floor.floor_for(phase, regime)` and applies
  that value.

- **Rejection category preserved** — the rejection key stays
  `"mc:p5_drawdown_exceeds_phase_floor"` so existing downstream
  consumers (notification fan-out, `ImprovementReport`
  rationale) don't change shape. The (phase, regime) context
  joins the structured-log payload via
  `LogCategory.IMPROVEMENT_REPORT` so the operator can see
  which floor was applied (telemetry, not control plane).

- **Backwards-compat preserved** — `mc_drawdown_floor: Decimal
  | MCDrawdownFloor | None` becomes the type. The
  `Decimal`-shaped callers continue to work — they're treated
  as the legacy single-value path. The cascade introduces no
  forced migration.

- **Tests** — TC_MCS_009 (matrix lookup hit), TC_MCS_010
  (gate rejects when p5 > per-(phase, regime) floor), TC_MCS_011
  (fallback to `default` when an entry is missing), TC_MCS_012
  (backwards-compat: legacy `Decimal` floor still works
  identically; LoopController with no phase/regime context
  uses the single value).

Out of scope (deferred to follow-up CRs):

- **MC sub-percentile gating** (P25, P50). v1 stays at P5;
  conditioning on P5 only is intentional — the deepest-tail
  invariant is what survival depends on.
- **Per-strategy floor overrides.** v1's matrix is (phase ×
  regime); a per-strategy override would need a third
  dimension. Operators with strategy-specific tuning needs
  file a CR-031 follow-up.
- **Dynamic regime resolution inside the loop.** The
  LoopController's `regime` field is operator-supplied at
  cycle construction; the loop SHALL NOT consult the
  RegimeDetector live during a cycle (that would couple the
  meta-loop to the runtime's regime-tracking state, breaking
  REQ_SDS_MOD_014). Live regime conditioning is a separate
  CR if/when needed.
- **Walk-forward-window regime stratification.** The MC gate's
  regime input is the *cycle's* regime classification, not a
  per-window WF re-classification. Stratified WF + per-window
  MC is a much bigger cascade.

### Affected artifacts

- **SRS** — §3.27 amendment:
  - Existing `REQ_F_MCS_005` text amended to reference
    `MCDrawdownFloor` matrix lookup (phase × regime) instead of
    a fixed value; legacy single-floor path documented as the
    backwards-compat default.
  - New `REQ_F_MCS_007` — matrix-shape contract: lookup
    SHALL be deterministic; missing entry SHALL fall back to
    the documented `default`; matrix SHALL be loadable from
    YAML (11th config file).
  - New `REQ_NF_MCS_002` — lookup determinism: identical
    `(phase, regime, matrix)` tuples SHALL return identical
    `Decimal` floor values across processes.

- **SDS** — new sub-section §3.27c "MC floor matrix" covering:
  - `MCDrawdownFloor` value object shape + constructors.
  - YAML loader contract (categorised `config:*` Errs; defaults
    when file absent — uses Phase × Regime grid from
    CLAUDE.md's phase scaling table).
  - LoopController context-binding semantics.
  - Telemetry payload shape on rejection.

- **SDD** — §13.7 amendment (LoopController surface) + new
  `REQ_SDD_MCS_007..009`:
  - `REQ_SDD_MCS_007` — `MCDrawdownFloor` is `@dataclass(
    frozen=True, slots=True)`; matrix stored as
    `frozenset[tuple[Phase, MarketRegime, Decimal]]` so
    equality is deterministic; `floor_for()` is pure modulo
    inputs; `default` field carries the unmatched-tuple
    fallback.
  - `REQ_SDD_MCS_008` — LoopController gains `phase`,
    `regime` fields (both `Optional`); MC-gate path matches on
    `type(self.mc_drawdown_floor)` to route through the legacy
    `Decimal` path or the new matrix path.
  - `REQ_SDD_MCS_009` — structured-log envelope on rejection
    carries `{"phase": str(phase), "regime": regime.value,
    "applied_floor": str(floor), "p5_drawdown": str(p5)}` so
    operators can audit which floor the gate consulted.

- **Test Plan** — new TC_MCS_009..012 (four cases above).

- **Code modules:**
  - `trading_system/strategy_lab/mc_drawdown_floor.py` (new).
  - `trading_system/strategy_lab/loop_controller.py` (extended).
  - `config/mc_drawdown_floor.yaml` (sample; 11th YAML).
  - `tests/strategy_lab/test_mc_drawdown_floor.py` (new).
  - `tests/strategy_lab/test_loop_controller.py` (extended).

### Open questions

1. **YAML defaults.** Initial proposal: phase × regime grid
   pinned to the CLAUDE.md table — Phase 1 BULL = 0.15, Phase 1
   BEAR = 0.20 (wider in BEAR per the motivation), Phase 5+
   ratchet tighter. Concrete grid lands in the SDS draft;
   operators may override via the YAML.
2. **Phase enum location.** `Phase` lives at
   `trading_system/models/phase.py`. `MarketRegime` is in the
   same module. No cross-package import churn.
3. **Legacy `mc_drawdown_floor: Decimal` cleanup.** Keep as-is
   for back-compat; no migration window required because the
   field is internal to the meta-loop's research surface (not
   a public config). If we ever ship a strict-typing
   enforcement pass, the legacy shape lands on the deprecation
   list.
4. **LogCategory choice.** The CR proposes
   `IMPROVEMENT_REPORT` for the rejection-payload telemetry
   (existing category, no schema churn). Alternative:
   `DECISION` — more specific. SDS will pin one.

### Notes / discussion

(2026-05-31, Claude) Validation.md §5 third bullet is the
target; the second bullet (multi-account live-runtime drill)
just closed in commit `<this commit>` and the first (Phase-5+
multi-year mock-data drill) in commit `a5e4ab0`. Closing this
third entry brings §5 down from three open known-limitation
drills to zero on the meta-loop side; remaining §5 surface is
coverage-gap accounting + Phase-6 placeholder sub-CRs, neither
of which is a hard-floor question.

The CR is filed as Proposed pending operator acceptance. The
cascade (SRS amendment → SDS § 3.27c → SDD §13.7 → Test Plan
→ implementation + tests) is one slice — no staged sub-slices
needed because the surface is small (one new module, one
extended module, one new YAML, one new test file + one
extension). Estimated wiki commit: ~6 amendment rows across
the four design docs; estimated main-repo commit: ~250 lines
of new code + ~12 new tests.

---

## CR-032 — Operator settings surface in the webapp

*Status:* Accepted
*Proposed:* 2026-06-01 by Laurent
*Accepted:* 2026-06-01 — open questions resolved by the
operator (see *Open questions (resolved)* below); cascade
(SRS amendment → SDS → SDD → Test Plan → implementation)
deferred to a follow-up session. A new follow-up CR — config
file editing from the webapp — is captured in the
out-of-scope bullet ("Edit configuration files") and lands
as its own CR after the notifications surface is field-tested.
*Last update:* 2026-06-01
*Related approved REQs:* REQ_F_NOT_002 (notification channels),
REQ_NF_NOT_003 (env-var-only secret discipline),
REQ_SDD_NOT_008 (`config/notifications.yaml` loader),
REQ_F_WEB2_002 (FastAPI view-route discipline),
REQ_F_TOK_001..005 (operator-token gating), REQ_NF_WEB2_001
(HTMX-only, no SPA).
*New REQ ids (pending cascade):* REQ_F_SET_001
(settings view + dashboard menu link), REQ_F_SET_002
(notifications sub-form: channels + env-var names + SMTP
shape + retry knobs), REQ_F_SET_003 (per-section save +
preview-on-edit), REQ_F_SET_004 (writes go back to
`config/notifications.yaml` on disk + the operator
explicitly requests reload), REQ_NF_SET_001 (UI accepts
env-var NAMES only — never raw secrets), REQ_SDD_SET_001..004
(view + form sub-routes + YAML-write contract +
boot-banner-on-reload-pending), TC_SET_001..006.

### Motivation

The operator-grade webapp (CR-019) ships every read panel an
operator needs to monitor a running deployment, but config
edits still happen by SSHing onto the box and editing
`config/*.yaml` files by hand. The notifications surface
(CR-001 / CR-018 / today's notification-loader work) is the
first concrete pain point: enabling Slack on a fresh
deployment means editing the YAML's `channels:` list,
setting the right env-var, restarting — three steps the
operator can't do from the dashboard. Tomorrow's broker /
strategy / risk knobs will compound the friction.

The proposed surface puts a single **Settings** entry on the
dashboard's user menu opening a left-nav layout: one
sub-page per `config/*.yaml`, each rendering the loaded
config as an HTMX form. Edits stage on the server's
`WebappState`; saving writes the YAML back to disk + raises a
"reload pending" banner. The operator triggers reload via a
documented procedure (initially: container restart; later: a
`POST /api/operator/reload` endpoint if the runtime can
support hot reload).

### Scope

In scope (v1):

- **Notifications** sub-page — full editor for
  `config/notifications.yaml`:
  - Channels checkbox list (`local_log` / `slack` / `email`).
  - Slack sub-form: `webhook_url_env` (text), `timeout_seconds`.
  - Email sub-form: `smtp_host`, `smtp_port`, `user`,
    `from_addr`, `recipients` (multiline), `password_env`,
    `use_starttls`, `timeout_seconds`.
  - Retry knobs: `max_attempts`, `base_delay_seconds`,
    `growth_factor`.
  - Approval gate: `timeout_seconds`, `threshold_amount`,
    `threshold_currency`.
  - LocalLog path: `local_log_path`.
- **User menu** entry in the dashboard chrome
  (`templates/base.html`): collapsed dropdown with "Settings",
  "Logout" (placeholder), "About" links. Existing dashboard
  navigation stays unchanged.
- **Per-section save** — each sub-form (channels / retry /
  approval / per-channel detail) saves independently with an
  HTMX POST + categorised Err display on validation failure.
- **Live preview** — every save round-trips through the
  existing loader; if the resulting YAML doesn't parse
  cleanly, the form re-renders with the loader's
  `config:*` Err under the offending field.
- **YAML write strategy** — atomic write: serialise the new
  `NotificationsConfig` to a temp file in the same directory,
  fsync, then rename over the original. Operators reading
  the file mid-edit always see a consistent state.
- **Reload-pending banner** — the dashboard chrome shows
  "Notifications config changed; restart container or call
  `/api/operator/reload` to apply" until the operator
  acknowledges.

Out of scope (deferred):

- **Risk / phases / persistence / webui YAMLs** — each
  becomes its own sub-page in a follow-up CR. v1 ships the
  notifications surface only so the boundary contract +
  YAML-write discipline are field-tested before extending.
- **Hot reload** — v1 doesn't ship a runtime reload
  endpoint. Restarting the container is the documented
  apply step. A future CR (CR-N) adds
  `POST /api/operator/reload` that re-loads
  `NotificationsConfig`, rebuilds `NotificationFanOut`, +
  swaps the slot on `WebappState` without recreating the
  whole FastAPI app.
- **Secret value editing** — UI accepts env-var NAMES only
  (REQ_NF_NOT_003). Operators set the underlying secrets at
  the container/host level. The settings page can mark a
  configured env-var as "set" / "unset" by checking
  `os.environ.get(name)` server-side without revealing the
  value.
- **Multi-operator audit trail** — every save lands a
  `LogCategory.CONFIG` envelope, but a settings-edit audit
  table (operator_id + diff + applied_at) is a follow-up
  CR if needed once multi-operator deployments matter.
- **Edit configuration files** - an operator should be able to edit configuration file from the web UI instead of SSHing into the server and editing the file directly. This is a follow-up CR after the notifications surface is field-tested.

### Affected artifacts

- **SRS** — §3.20 Web Interface gains a new "Settings surface"
  sub-section adding `REQ_F_SET_001..005` + `REQ_NF_SET_001`.
- **SDS** — new `webapp/routers/views/settings.py` Protocol +
  sub-form contract; YAML write strategy documented.
- **SDD** — new §13.X with `REQ_SDD_SET_001..004` (view
  shape + auth gate + write-path atomicity + Err
  re-render contract).
- **Test Plan** — new TC_SET_001..006: view rendering with
  current config / per-section save round-trip / invalid
  field re-renders categorised Err / atomic write durability /
  household-claim required on saves / reload-pending banner.
- **Code modules:**
  - `trading_system/webapp/routers/views/settings.py`
    (new — GET view + per-section POSTs).
  - `trading_system/webapp/templates/settings.html` +
    partials (new).
  - `trading_system/webapp/settings_writer.py` (new —
    atomic YAML write helper; wraps `yaml.safe_dump`).
  - `trading_system/webapp/templates/base.html` (extended
    user-menu chrome).
  - `tests/webapp/test_settings_view.py` +
    `test_settings_writer.py` (new).

### Open questions (resolved)

1. **Reload semantics.** Container restart is the v1 apply
   path. Should the reload-pending banner also list the
   environment-variable expectations (e.g., "remember to set
   `TRADING_BOT_SLACK_WEBHOOK_URL` before restarting")?
   **Resolved (2026-06-01, Laurent): YES** — the banner SHALL
   list the env-var names the operator's edits depend on so
   the restart-and-reload procedure surfaces every required
   secret in one place. The SRS amendment pins the banner
   text contract.

2. **YAML formatting.** Round-tripping operator-written YAML
   loses comments. v1 SHOULD preserve comments via
   `ruamel.yaml` (round-trip-safe parser) OR document that
   the dashboard owns the file shape and operators stop
   hand-editing it. Pin a choice in the SDS draft.
   **Resolved (2026-06-01, Laurent): `ruamel.yaml`** — comments
   are operator-authored context (REQ refs, deployment
   rationale) and the round-trip-safe parser preserves them.
   The SDD draft pins `ruamel.yaml` as a runtime dependency
   for the settings module + extends `requirements.lock`
   with the hash-pinned wheel.

3. **Logout link.** The user menu's "Logout" entry needs an
   actual session-clear endpoint. v1 SHALL ship the entry
   as a no-op + a "logout requires browser cookie clear"
   tooltip, OR include the session-clear path. Pin a
   choice.
   **Resolved (2026-06-01, Laurent): No-op + tooltip** — v1
   leaves the cookie-clear to the operator's browser. The
   menu entry renders the tooltip text "logout requires
   clearing the browser cookie for this site". A proper
   session-clear endpoint lands in a follow-up CR if
   operator demand surfaces.

4. **Reload-pending persistence.** Should the banner survive
   a webapp restart (persist the "pending" flag in SQLite)?
   v1 in-memory is fine since restart is the documented
   apply path.
   **Resolved (2026-06-01, Laurent): NO** — restart IS the
   reload, so the banner becoming stale after restart is the
   expected state (no pending edits anymore — the new config
   is the actual config). In-memory `app.state.reload_pending`
   is the v1 contract.

### Notes / discussion

(2026-06-01, Laurent) Filed in tandem with CR-033 (Claude-in-
webapp strategy authoring) as the operator-friction follow-up
to CR-019's read-side polish. The notifications surface is
the wedge case — once the YAML-edit + reload-pending pattern
is field-tested, follow-up CRs extend to the broader config
fleet. Env-var-only secret discipline (REQ_NF_NOT_003) stays
the hard rule; the UI manages NAMES + non-secret config
fields only.

(2026-06-01, Laurent) Accepted with the open questions
resolved. Cascade (SRS → SDS → SDD → Test Plan →
implementation) lands in a follow-up session — the design
surface is sizeable (new view module + atomic YAML writer +
user menu chrome + reload-pending banner + 6 TCs) and
deserves its own focused slice rather than a tail-call from
the C10/C13 hardening work.

---

## CR-033 — Claude-in-webapp strategy authoring

*Status:* Accepted
*Proposed:* 2026-06-01 by Laurent
*Accepted:* 2026-06-01 — all six open questions resolved by the
operator (see *Open questions (resolved)* below). Cascade
(SRS amendment → SDS → SDD → Test Plan → implementation)
lands across multiple focused sessions — the surface is
sizeable (new `quant/claude_proposer.py` module + persistence
migration for the conversation table + 3 webapp routes +
sandboxed subprocess + ~10 TCs) and benefits from landing
in slices rather than one mega-commit.
*Last update:* 2026-06-01
*Related approved REQs:* REQ_C_CLA_001 (Claude allowed
actions), REQ_C_CLA_002 (Claude forbidden actions),
REQ_F_MTO_001..008 (meta-optimization pipeline),
REQ_F_QNT_001..010 (quant hypothesis layer + operator
filing surface), REQ_NF_QNT_001 (`strategy_lab/quant/` is
offline-only), REQ_F_MTO_006 (safe self-improvement gate),
REQ_F_PAP_005 (one live session per account_id),
REQ_F_TOK_001..005 (operator-token gating),
REQ_NF_NOT_003 (env-var-only secret discipline).
*New REQ ids (pending cascade):* REQ_F_CLD_001
(Anthropic API call originates server-side; key from
`ANTHROPIC_API_KEY`), REQ_F_CLD_002 (hypothesis-driven path —
Claude generates candidate code behind the CR-027 hypothesis
surface; standard backtest + walk-forward + risk-guard +
MC + meta-loop optimizer gates still apply), REQ_F_CLD_003
(direct-chat surface for free-form collaboration; outputs
land as proposed StrategyCandidates that flow through the
same gates; Claude SHALL NOT submit orders / mutate the
registry directly), REQ_F_CLD_004 (operator-token gate on
every Claude-touching endpoint; per-account scoping
mirrors REQ_F_TOK_002), REQ_F_CLD_005 (every Claude call
emits a `LogCategory.DECISION` envelope carrying
`{prompt_hash, response_hash, tokens_in, tokens_out, model,
hypothesis_id?, account_id}` — raw prompt + response are
NOT logged, only their SHA-256 hashes), REQ_NF_CLD_001
(Claude code generation SHALL NOT bypass the deterministic
backtest engine — REQ_C_CLA_002 / Hard Rule #6 mirror),
REQ_NF_CLD_002 (Claude SHALL NOT touch the registry's
`validated` flag — operator promotion stays manual per
REQ_F_PER_006), REQ_SDD_CLD_001..006, TC_CLD_001..010.

### Motivation

Today's strategy-authoring flow:

1. Operator writes the SRS amendment + SDS + SDD + Test Plan
   for a new strategy.
2. Operator (or Claude in a separate Claude-Code session)
   implements the strategy as a subclass of `Strategy`.
3. Backtest engine validates determinism, fees, taxes, risk.
4. Meta-loop scores + the operator promotes.

The cycle's bottleneck is step 1+2: writing the design docs
+ strategy code is a context-switch out of the webapp where
every other operator workflow lives. CR-002 / CR-027 already
ship a hypothesis-filing surface where operators describe
*what they want* in declarative form, but the
candidate-generation step still happens out-of-band.

CR-033 proposes wiring Claude as the candidate-generation
backend behind the hypothesis surface AND a parallel chat
surface so the operator can iterate with Claude directly:

- **Hypothesis-driven path**: operator fills the existing
  `POST /api/hypotheses` form; the meta-loop's
  candidate-generation step calls the Anthropic API with the
  hypothesis text + a documented system prompt; Claude
  returns a `StrategyCandidate` (Python source + config
  metadata); the standard backtest → walk-forward → risk-guard
  → MC → meta-loop optimizer pipeline runs unchanged; the
  resulting candidate lands in the registry with
  `validated=False` per REQ_F_PER_006.
- **Direct-chat surface**: a `/strategies/claude` view ships
  a multi-turn HTMX chat panel where the operator and
  Claude iterate on strategy code freely. Claude's outputs
  pass through the same hypothesis-validator gates +
  optionally trigger the backtest pipeline via a "test this
  candidate" button. Conversation state persists per
  operator session.

Both paths respect CLAUDE.md hard rules #6 ("Claude generates
candidates; Python does the simulation") and #7 ("safe
self-improvement"): Claude **cannot** execute trades,
**cannot** flip `validated=False → True` on registry rows,
**cannot** bypass the deterministic backtest engine. Every
Claude-touched output is just text that becomes a candidate
in the existing pipeline. The lifecycle gate stays in
operator hands.

### Scope

In scope (v1):

- **Server-side Anthropic API call**. A new module
  `trading_system/quant/claude_proposer.py` wraps the
  `anthropic` SDK. API key read from `ANTHROPIC_API_KEY`
  env var per REQ_F_CLD_001. Single `propose_candidate(
  hypothesis: Hypothesis, *, context: ...)` entry that
  takes a hypothesis row + recent backtest metrics + the
  registry's current baseline and returns a
  `Result[ClaudeProposal, str]`. ClaudeProposal carries the
  generated source + the model's rationale + the
  `(prompt_hash, response_hash, tokens_in, tokens_out)`
  audit envelope.
- **Hypothesis-pipeline integration**. The meta-loop's
  generator step (`strategy_lab/generator.py`) gains a new
  `ClaudeProposer` implementation alongside the existing
  `StaticGenerator`. When wired, the cycle calls
  `proposer.propose(N)` which translates each hypothesis
  into a candidate via the Anthropic API. The Static path
  remains as the deterministic-test path.
- **Direct chat view**. `webapp/routers/views/claude_chat.py`
  + `templates/claude_chat.html` — HTMX chat panel. Each
  message is a `POST /api/strategies/claude/messages` that
  persists the conversation to a new `claude_conversations`
  table, calls the Anthropic API with the full conversation
  context, and renders the response. A "test this code"
  button on every assistant-side code block triggers a
  one-shot backtest of the embedded snippet (sandboxed —
  runs in a subprocess against a fixed historical fixture).
- **Per-call audit**. Every Anthropic invocation emits a
  `LogCategory.DECISION` envelope with the documented
  payload shape (REQ_F_CLD_005). Raw prompt + response are
  NOT logged (length + privacy); only their SHA-256 hashes
  cross-reference the persisted conversation row. The
  conversation row IS the durable record of the prompt +
  response text, scoped per operator + per account_id.
- **Operator-token gating**. Every endpoint touching Claude
  (proposer + chat + per-conversation reads) is gated by
  `require_account_token(account_id)`. Household-claim
  tokens REJECTED on chat (per-account scoping per
  REQ_F_ACC_010 / REQ_F_CLD_004).
- **Bound enforcement**. The Anthropic SDK call is wrapped
  in a categorised-Err contract: network failures surface
  as `claude:network:<reason>`; quota exhaustion as
  `claude:quota`; malformed responses (no `<strategy>`
  block parsable) as `claude:malformed_response`. The
  meta-loop's existing rejection paths handle these without
  promoting bad candidates.

Out of scope (deferred):

- **Multi-account chat sharing**. v1 scopes the chat
  conversation to (operator, account_id); a future CR adds
  household-level sharing if needed.
- **Streaming responses**. v1 uses the Anthropic SDK's
  non-streaming call. Streaming via SSE is a follow-up CR.
- **Function-calling / tool use**. v1 treats Claude as a
  text-in / text-out model. Tool-use (e.g., letting Claude
  call the backtest engine directly) is a deliberate
  next-phase boundary expansion that needs its own SRS
  amendment per REQ_C_CLA_002.
- **Auto-promotion**. Claude-generated candidates SHALL NOT
  auto-promote — REQ_F_PER_006 stays operator-gated. The
  hypothesis-driven path lands candidates as
  `validated=False`; the operator promotes via
  `/registry/{strategy_id}/promote` (existing CR-004 path).
- **Rate-limit / cost controls in the UI**. v1 ships a
  configured-budget Err if `ANTHROPIC_API_KEY` runs out;
  per-operator cost dashboards are a follow-up.

### Affected artifacts

- **SRS** — §3.21 Quant Hypothesis Layer amended with a new
  "Claude integration" sub-section adding REQ_F_CLD_001..005,
  REQ_NF_CLD_001..002. §3.20 Web Interface gains a
  read-only mention of the new `/strategies/claude` view
  route.
- **SDS** — new `strategy_lab/quant/claude_proposer.py`
  Protocol + concrete `ClaudeProposer` documentation;
  conversation-table schema; webapp view-route contract.
- **SDD** — new §13.X with REQ_SDD_CLD_001..006 covering:
  Anthropic SDK wrapper (env-var key, structured-log
  audit), conversation-table persistence migration shape,
  view + API route gating, hypothesis-pipeline integration,
  per-call rate limit + retry, sandboxed test-this-code
  execution (subprocess + fixture).
- **Test Plan** — new TC_CLD_001..010: env-var-key
  resolution + missing-key Err / hypothesis pipeline
  integration smoke (fake Anthropic) / chat conversation
  round-trip / household-claim REJECTED / structured-log
  envelope shape / malformed-response Err / network-failure
  Err / quota Err / candidate lands in registry as
  validated=False / test-this-code sandbox subprocess
  isolation.
- **Code modules:**
  - `trading_system/quant/claude_proposer.py` (new).
  - `trading_system/persistence/migrations/0011_claude_conversations.sql`
    (new).
  - `trading_system/persistence/repositories/claude_conversations.py`
    (new).
  - `trading_system/webapp/routers/views/claude_chat.py` +
    `templates/claude_chat.html` (new).
  - `trading_system/webapp/routers/api/claude.py` (new —
    POST messages + GET conversation + test-this-code).
  - `requirements.txt` / `requirements.lock` — add
    `anthropic` SDK.
  - `tests/quant/test_claude_proposer.py`,
    `tests/persistence/test_claude_conversations_repository.py`,
    `tests/webapp/test_claude_chat_routes.py` (new).

### Open questions (resolved)

1. **System prompt + safety guardrails.** What does
   Claude's system prompt say to keep generations within
   CLAUDE.md hard rule #6 / REQ_C_CLA_002? Draft: pin the
   system prompt as a frozen string + assert it via a
   conformance test so future edits go through the
   lifecycle gate.
   **Resolved (2026-06-01, Laurent):** Pin the system prompt
   in the SDD draft as a frozen string. A conformance test
   asserts the exact bytes — future edits go through the
   lifecycle gate (SRS amendment → re-approval row) rather
   than landing as a quiet code change.

2. **Sandbox for "test this code".** Subprocess + fixture
   is the v1 sketch. Should the sandbox isolate via
   filesystem (chroot? read-only mount?) or just process
   boundaries? Operators with strict deployments will want
   the FS isolation; v1 single-host single-container can
   start with process boundaries.
   **Resolved (2026-06-01, Laurent):** v1 ships **subprocess
   isolation only**. Filesystem isolation (chroot /
   read-only mount / sandboxie) is a follow-up CR for
   operators who need stricter deployments — out of scope
   for the v1 webapp surface.

3. **Conversation retention policy.** Per-operator
   conversation history grows unbounded. v1 SHOULD ship a
   "purge older than N days" CLI + a retention default; pin
   the default in the SDS draft.
   **Resolved (2026-06-01, Laurent):** v1 ships
   `trading-bot purge-conversations --older-than-days <N>`
   CLI subcommand. **Default retention: 90 days.** The SDS
   draft pins the contract.

4. **Cost reporting.** Each call emits `tokens_in / tokens_out`
   to the structured log. Should the dashboard surface a
   per-operator running cost? v1 leaves this in the
   structured-log envelope; the dashboard surface is a
   follow-up.
   **Resolved (2026-06-01, Laurent):** v1 emits tokens_in /
   tokens_out to the `LogCategory.DECISION` structured-log
   envelope only. A dashboard surface (per-operator running
   cost, weekly burn, etc.) is a follow-up CR if operator
   demand surfaces.

5. **Anthropic SDK pin.** Pin a specific minor version in
   `requirements.lock`; bumping happens via the existing
   CI hash-pinned lock-file discipline (CR-017).
   **Resolved (2026-06-01, Laurent):** Pin **`anthropic`
   SDK version 0.57.0** in pyproject.toml's new
   `[claude]` extra; the wheel hash from PyPI lands in
   `requirements.lock` via the standard CI hash-pinned
   lock-file regeneration. Future SDK bumps follow the
   same CR-017 discipline.

6. **Failure modes for production trading.** Anthropic API
   outage is a real risk. The meta-loop falls back to the
   StaticGenerator path; the chat surface degrades to a
   "Claude unavailable; retry" banner. Pin the boundaries
   in the SDD draft.
   **Resolved (2026-06-01, Laurent):** SDD pins the contract.
   On Anthropic API failure (network / timeout / quota
   exhaustion), the meta-loop emits a
   `claude:network:<reason>` (or `:quota`, `:malformed_response`)
   structured-log entry + falls back to the existing
   `StaticGenerator` path. The chat view renders a
   "Claude unavailable; please try again later" banner +
   greys out the input box until the next poll succeeds.

### Notes / discussion

(2026-06-01, Laurent) Both hypothesis-driven AND chat
surfaces, per the operator's directional choice.
Hypothesis-driven respects the CR-002 / CR-027 design
discipline (operator declares what they want; meta-loop
generates candidates); chat extends the surface for
free-form iteration but enforces the same boundary contract.
Server-side Anthropic call with env-var key keeps the
existing REQ_NF_NOT_003 secret discipline intact. The
deliberate expansion of CR-002's "Claude allowed actions"
surface (REQ_C_CLA_001) is the SRS amendment work; the
operator's review on this CR gates whether the surface
opens.

(2026-06-01, Laurent) Accepted with all six open questions
resolved. The cascade lands across multiple focused
sessions — the surface is sizeable + benefits from
slice-by-slice review:

- Slice 1: SRS amendment (§3.20 + §3.21 add the new
  REQ_F_CLD_* group + REQ_NF_CLD_*) + SDS sub-section
  documenting the proposer + chat-view + sandbox shape +
  SDD §13.X with the SDD-level REQs (frozen system prompt +
  conversation table migration + per-call audit envelope) +
  Test Plan §3.15.X with TC_CLD_001..010.
- Slice 2: persistence migration `0011_claude_conversations.sql`
  + repository module + tests.
- Slice 3: `claude_proposer.py` + Anthropic SDK wrapper +
  meta-loop hypothesis-pipeline integration + tests.
- Slice 4: webapp routes (`/strategies/claude` view + chat
  API) + sandbox subprocess + tests.
- Slice 5: `trading-bot purge-conversations` CLI + tests.

Each slice carries its own wiki re-approval row per
REQ_NF_LIF_002. The slice boundaries keep PRs reviewable
+ let CI run per-slice without bundling unrelated change
surface.

*Status:* Proposed
*Proposed:* 2026-06-01 by Laurent
*Last update:* 2026-06-01
*Related approved REQs:* CLAUDE.md Hard Rule #9 (Option /
Result, not exceptions), REQ_SDS_INT_002 (Result-based error
handling at the adapter boundary), REQ_SDD_API_004 (frozen
config — `__post_init__` panic vs. `try_new` Result),
REQ_SDD_ERR_002 (categorised Err string format).
*Tentative new REQ ids (pending acceptance):*
REQ_NF_RES_001 (engine modules SHALL NOT use `try/except` for
control flow — adapter boundary is the only sanctioned
catch site), REQ_SDD_RES_001 (`catch(fn, *exceptions)`
helper is the single sanctioned wrapper at third-party
boundaries), REQ_SDD_RES_002..004 (per-module sweep
patterns; closed list of allowed `raise` sites — `assert` /
`RuntimeError` for invariants only).

### Motivation

CLAUDE.md Hard Rule #9 already documents the discipline:

> **Option / Result, not exceptions.** Following Rust's
> discipline:
> - Fallible operations return `Result[T, E]` (`Ok(value)` |
>   `Err(error)`).
> - Possibly-absent values return `Option[T]` (`Some(value)`
>   | `Nothing()`).
> - `try`/`except` is forbidden for control flow at module
>   boundaries; `raise` is reserved for **panics** —
>   programmer-error invariants ("this can never happen")
>   via `assert` or `RuntimeError` only.
> - At third-party boundaries that *do* raise (file I/O, JSON
>   parsing, network), wrap the call once at the adapter and
>   return a `Result`.
> - Pattern-match on the union (`match res: case Ok(v): ...
>   case Err(e): ...`), never `try: x.unwrap()`. `unwrap()`
>   is permitted only when the call site has already proved
>   the variant.

The discipline is documented but not fully applied. A grep
across `trading_system/` finds **340 `try:` statements + 265
`except` handlers** — many at correct adapter boundaries
(persistence, yfinance, smtp), but also engine-level
control-flow uses that should be converted to `Result`
returns. Some library-exception wrappers also leak
exception types past the boundary instead of returning a
categorised `Err`.

This CR proposes a system-wide sweep:

1. **Inventory + classify** every `try:` site as
   (a) adapter-boundary library wrap → keep + ensure it
   returns `Result` via `catch(...)`; (b) engine control
   flow → refactor to `Result`-returning helper; (c) panic
   invariant (`assert` / `raise RuntimeError`) → keep.
2. **Engine-level refactor.** Engine modules
   (`tax/`, `risk/`, `phase_engine/`, `strategy_lab/`,
   `safety/`, etc.) SHALL not contain `try/except` for
   control flow. Refactor sites surfaced by the inventory
   land as Result-returning helpers.
3. **Adapter-boundary tightening.** Every adapter
   (`execution/`, `data/`, `persistence/`, `notifications/`,
   `webapp/`) wraps third-party calls in `catch(fn,
   *exceptions)` exactly once + returns a categorised `Err`.
   The closed `Err`-category vocabulary lives per-module in
   the existing SDD sections; the sweep documents new
   categories where the current code surfaces ad-hoc
   exception messages.
4. **Conformance audit.** A new structural test at
   `tests/conformance/test_result_discipline.py` walks every
   `trading_system/` file + flags engine-tier modules that
   contain `try:` outside the documented allow-list.
   `webapp/` + `cli/` are operator-facing surfaces and stay
   on the allow-list (FastAPI itself raises
   `HTTPException`; argparse raises `SystemExit`); engine
   modules MUST be Result-returning.

### Scope

In scope (v1):

- **Inventory script** `tools/result_discipline_audit.py`
  walks `trading_system/`, classifies every `try:` site +
  emits a Markdown report (operator-readable; the cascade's
  baseline). Identifies the closed list of files needing
  refactor.
- **Refactor sweep** across the engine-tier modules
  (estimate ~30 sites based on the 340 `try:` count net of
  legitimate adapter boundaries):
  - Wrap third-party calls in `catch(fn, *exceptions)` per
    the existing pattern in `trading_system/result.py`.
  - Convert "if x is None / except" control flow to
    `Result` pipelines via `map` / `and_then` /
    `unwrap_or`.
  - Pin programmer-error invariants behind `assert` /
    `RuntimeError`; document each remaining `raise` site in
    the SDD's "panic vocabulary" section.
- **Closed Err-category vocabulary** per module. The CR's
  SDD slice documents the categories per `Err` family
  (e.g., persistence layer uses
  `persistence:{integrity,locked,corrupt}:<table>:<op>`;
  data layer uses `data:{not_supported,network:timeout,
  upstream_blocked,no_bars}`; webapp uses `webapp:<panel>:
  <code>`). New `Err` strings surface through the audit +
  land in the doc.
- **Conformance test**
  `tests/conformance/test_result_discipline.py` enforces
  the discipline on the engine tier. AST audit:
  - Engine modules (closed list at the top of the test)
    SHALL contain zero `try:` blocks outside the
    `try_new`-style classmethod pattern.
  - Adapter modules SHALL wrap third-party calls in
    `catch(...)` rather than ad-hoc `try/except` blocks.

Out of scope (deferred):

- **`raise` removal in third-party wrappers.** Pydantic /
  argparse / FastAPI internals raise their own exceptions;
  v1 wraps these at the boundary but doesn't try to swap
  them out.
- **Existing 553 try/except sites are NOT all touched.**
  Many are correct as-is (adapter boundaries that already
  return `Result`). The sweep targets engine-tier and
  bare-exception bubble-up cases the audit identifies.
- **Type-checking enforcement via mypy/pyright.** Result /
  Option type variance is hard to express cleanly without
  HKT support. v1 ships the runtime discipline +
  conformance test; type-level enforcement is a future-CR.
- **Library API surface changes.** This CR doesn't add new
  features — only sweeps existing code into the documented
  discipline.

### Affected artifacts

- **SRS** — no new functional REQs; the discipline is
  already in CLAUDE.md hard rule #9. May add a single
  `REQ_NF_RES_001` codifying the engine-tier discipline
  as a non-functional invariant (mirrors
  `REQ_NF_DET_001`'s shape).
- **SDS** — new sub-section under "Engine-wide
  conventions" (§ TBD) documenting the closed `Err`-
  category vocabulary per module + the
  adapter-boundary-only `catch(...)` rule.
- **SDD** — new section "Result/Option discipline"
  carrying `REQ_SDD_RES_001..004` (helper contract,
  engine-tier no-try, allowed-`raise` panic vocabulary,
  conformance audit shape).
- **Test Plan** — new `TC_RES_001..005`: the conformance
  audit + per-module sweep verification (refactored sites
  still surface the same categorised Errs; behaviour
  doesn't drift).
- **Code modules:** every engine-tier module the inventory
  flags. Specific list lands with the inventory output.
- **`tools/result_discipline_audit.py`** (new) — Markdown
  report generator.
- **`tests/conformance/test_result_discipline.py`** (new).

### Open questions

1. **Webapp tier classification.** FastAPI's
   `HTTPException` is the framework's normal control flow;
   the webapp's view tier raises it deliberately. Should
   `webapp/` be in the engine-tier "no try/except" allow-
   list, or carry its own per-tier rule? Draft: webapp's
   _routers/_ tier IS allowed to raise HTTPException; the
   _runtimes/_ + _state_readers/_ tier is engine-shaped +
   stays on the no-try rule. Pin the boundary in the SDS
   draft.
  - ok, `webapp/routers/` is on the allow-list (raises
    `HTTPException`); `webapp/runtimes/` + `webapp/state_readers/`
    are on the engine-tier no-try rule.
2. **CLI tier.** `argparse` raises `SystemExit` on bad
   flags; the CLI dispatcher wraps + returns int exit
   codes. Draft: CLI dispatcher (`cli.py`) is the
   adapter; the subcommand handlers (`_run_*`) stay on
   the engine-tier no-try rule + return `int` exit codes
   directly. Open: how do we type-tag the dispatcher
   tier vs. handler tier in a way the conformance test
   can audit?
  - ok, `cli.py` is the adapter-tier (wraps `SystemExit` to
    return int exit codes); the subcommand handlers in
    `cli.py` are on the engine-tier no-try rule + return int exit codes directly.
3. **Backwards compatibility of refactored signatures.**
   Some engine functions currently raise `ValueError`
   from a `__post_init__`. Converting these to
   `try_new(...) -> Result[T, str]` is the documented
   pattern but breaks every existing caller. Two-phase
   plan: ship `try_new` alongside the existing raising
   constructor (deprecation period); then a follow-up CR
   removes the raising path. Pin the deprecation
   timeline in the SDD draft.
  -
4. **Inventory threshold.** What count of `try:` blocks
   should trigger "refactor this module" vs. "leave it"?
   Draft: any engine-tier file with > 0 control-flow
   `try:` (excluding adapter-boundary `catch`-wrappers)
   makes the refactor list.

5. **Risk of behavioural regression.** Refactoring
   `try/except → Result` can change error propagation
   shape (e.g., a `try: x = compute(); except: x = default`
   becomes `compute().unwrap_or(default)` — almost always
   equivalent, but the corner cases matter). Each
   per-module sweep SHALL ship paired tests that pin the
   PRE-refactor + POST-refactor behaviour as identical.

### Notes / discussion

(2026-06-01, Laurent) Filed as a hygiene sweep — the
discipline is documented; the code has drifted in places.
A clean sweep + conformance test pins the rule going
forward. Bigger ROI than any single feature CR because it
touches every module + future code lands on the right
pattern by default.

The inventory script + conformance audit are the load-
bearing first slice. The actual refactor can ship as
multiple sub-slices (one per engine-tier subdirectory) so
review stays manageable.

---

## CR template (copy below for new CRs)

<!--
### CR-NNN — Short title
*Status:* Proposed
*Proposed:* YYYY-MM-DD by <name>
*Last update:* YYYY-MM-DD
*Related approved REQs:*
*Tentative new REQ ids (pending acceptance):*

#### Motivation

#### Scope

#### Affected artifacts
- SRS:
- SDS:
- SDD:
- Test Plan:
- Code modules:

#### Open questions

#### Notes / discussion
-->
