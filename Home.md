# trading-bot — Documentation Wiki

This wiki holds the design lifecycle documents for the
[trading-bot](https://github.com/lfazio/trading-bot) project: a
production-grade Python trading system optimizing **after-tax** returns
under France CTO taxation, scaling capital through gated phases, with a
broker-agnostic execution layer (an in-process `LocalBrokerAdapter` ships
as the lifecycle's reference baseline; live-broker adapters are deferred
until a broker is selected).

## Lifecycle documents

The project follows a DO-178C-inspired lifecycle. Each document below is
a gated artifact — phases run strictly in order, and each is reviewed
and approved before the next begins.

| # | Phase | Document | Status |
|---|---|---|---|
| 1 | Software Requirements Specification | [SRS](SRS) | ✅ Approved (`7424909`) |
| 2 | System Design Specification | [SDS](SDS) | ✅ Approved (`26ce913`) |
| 3 | Software Design Description | [SDD](SDD) | ✅ Approved (`9ee11d5`) |
| 4 | Test Plan | [Test-Plan](Test-Plan) | ✅ Approved (wiki `2127a35`) |
| 5 | Implementation | (code in main repo) | ✅ All 547 REQs at TEST |
| 6 | Test Execution | (results in main repo) | ✅ 2 684 tests pass; Phase-8 hardening sprint complete |
| 7 | Validation & Traceability | [Validation](Validation) | ✅ Sign-off ready |

### Outside the lifecycle

- **[Change Requests](Change-Requests)** — proposed evolutions that have
  not yet been admitted into the SRS. Items here are tracked but
  un-numbered until accepted, at which point they cascade through the
  full SRS → SDS → SDD → Test-Plan re-approval sequence per
  `REQ_NF_LIF_002`. See the status table below for the current picture.
- **[MVP-Roadmap](MVP-Roadmap)** — proposal for closing the gap
  between "1609 tests pass" and "an operator can use this".
  Surfaced after running every command in the User-Manual against
  a real venv; the system is engineering-complete but
  operationally unusable (yfinance recorder needs network, demo
  doesn't consume real data, no CLI subcommands, no actionable
  output artifacts, no curated universes). Defines a 6-item
  MVP-v1 critical path (~5–8 days) + MVP-v2..v5 follow-ups.
  Pending operator approval as CR-016.
- **[Quickstart](Quickstart)** — five-minute path from a fresh
  clone to a working `trading-bot backtest` run + the 5-file report
  directory under `var/reports/`. Includes the pre-recorded
  `var/reports/2024-baseline/` so operators can see the output
  shape **before** installing the `[reports]` extra. Closes
  CR-016 MVP-6.
- **[User-Manual](User-Manual)** — getting-started guide for new
  operators / developers. Walks through prerequisites,
  installation, the bundled demo, configuration map, real-data
  backtests, output interpretation, strategy lifecycle,
  multi-account intro, operator-token + web-UI intro,
  troubleshooting, and pointers to the deeper lifecycle docs.
  **v0.2 (verified pass — every command run against a real venv;
  outputs quoted verbatim; two real bugs found + fixed during the
  pass).**
- **[Operations](Operations)** — operator runbook for live deployment (**v1.0, 2026-05-23**). 15 sections covering kill-switch state machine, trigger taxonomy, recovery procedure, manual override, operator-token management, multi-account recovery, persistence recovery, snapshot recovery, common issues, emergency stop, post-incident checklist, structured logging + correlation IDs (§14), and paper-trading lifecycle (§15). Phase-8 hardening sprint finalised the runbook from v0.1 draft.
- **[Validation](Validation)** — Phase-7 validation summary: traceability,
  coverage, drill results, known limitations, pre-deployment checklist.
  Covers kill-switch state machine, trigger taxonomy (financial /
  strategy / execution / integrity / household drawdown), the
  HMAC-signed recovery procedure, manual override (DEGRADED state
  only), operator-token generation + rotation, multi-account
  recovery (CR-006), SQLite WAL recovery (CR-008), snapshot
  reconstruction, common issues, emergency stop, and post-incident
  checklist. v0.1 draft — finalised after CR-001 / CR-004 Phase B
  ship the email / WhatsApp adapters + the safety-layer fan-out
  bridge.
- **[Operator-Research-Questions](Operator-Research-Questions)** — technical
  note cataloging realistic research questions operators pose to the
  meta-optimization loop (CR-002). Includes well-formed vs.
  hallucination-prone examples, validator gate rationale, and
  implementation context.
- **[Feature-Gap-Analysis-2026-05-13](Feature-Gap-Analysis-2026-05-13)** —
  audit of missing features across SRS / SDS / SDD / TASKS. Findings
  drove the 2026-05-14 amendments to CR-002 (validator + overfitting
  detection) and CR-008 (backtest archive + promotion-auth), plus the
  new CR-013 / CR-014 / CR-015 (regime detector, fundamentals
  provider, trade rationale).
- **[Feature-Gap-Analysis-2026-05-16](Feature-Gap-Analysis-2026-05-16)** —
  three-day update: 8 Phase-5 implementation CRs closed; 7 design
  gaps from the 2026-05-13 audit folded into shipped CRs; CR-006
  foundation slice + CR-007 + CR-012 design cascades landed. Maps
  the Phase-6 critical path (CR-001 / CR-002 / CR-004 implementation
  + CR-006 runtime wiring + operator runbook) and surfaces two new
  sub-CR candidates (MC → overlay sizing; per-account overlay).
- **[Feature-Gap-Analysis-2026-05-22](Feature-Gap-Analysis-2026-05-22)** —
  CR-019 step 1 (b) completion audit. 543/543 REQs at TEST; the
  operator-grade webapp slice landed; CR-020 (Plotly + Kaleido)
  amendment shipped. Pivot point for Phase-8 operator hardening.
- **[Feature-Gap-Analysis-2026-05-23](Feature-Gap-Analysis-2026-05-23)** —
  Phase-8 operator hardening sprint board. 14 open hardening items
  in Part C; three forward paths (production hardening / operator
  experience / CR-019 step 2 design). The sprint chose Part C, of
  which 6 items shipped this session (see the Phase-8 table above).

### Change-request status

Snapshot of every CR in `Change-Requests.md`. Click a CR to jump
to its section.

| CR | Title | Status | Notes |
|---|---|---|---|
| [CR-001](Change-Requests#cr-001--remote-notification-channels-email-whatsapp-) | Remote notifications (email / Slack / ...) | ✅ Done (2026-05-18) | **All 23 NOT REQs at TEST.** Phase A shipped Protocols + payloads + LocalLogChannel + fan-out + approval gate + summary publisher (2026-05-16). Phase B step 1 added SlackNotificationChannel (CR-018) + EmailNotificationChannel with env-var credential discipline (REQ_SDD_NOT_007). Phase B step 2 added AnomalyAlert emitters: AnomalyEmitter helper + NotifyingBrokerWrapper (decorator over any BrokerAdapter) + LoopController.anomaly_emitter hook + ApprovalGate ordering wired into RiskEngine.pre_trade between per-account and cross-account gates (REQ_SDS_NOT_002). CR-008 audit-repo persistence (TradeApprovalAuditRepository + 0002_approvals.sql) is a Phase-6 follow-up. |
| [CR-002](Change-Requests#cr-002--quant-hypothesis-layer) | Quant hypothesis layer | ✅ Done (2026-05-18) | **All 20 QNT REQs at TEST.** Phase A: 5-gate validator + in-memory library + overfitting helpers + runner. Phase B: `StrategyCandidate.hypothesis_ids` + `ImprovementReport.hypothesis_ids` tuples (REQ_F_QNT_005, sorted/unique-enforced for byte-identical replay); `score_metrics` substitutes `adjusted_sharpe` when `n_params>0 ∧ n_train_periods>0` (REQ_SDD_QNT_006); CR-008 follow-up landed `HypothesisRepository` + `0004_quant.sql` migration (REQ_SDD_QNT_007). |
| [CR-003](Change-Requests#cr-003--news-feed-secondary-signal) | News-feed secondary signal | ⏸️ Deferred (2026-05-16) | Re-triage after CR-007 + CR-012 cascades; orthogonal to portfolio mechanics |
| [CR-004](Change-Requests#cr-004--web-interface-monitor-summary-backtest-manager) | Web UI (monitor, backtest manager) | 🟢 In-Progress (Phase A implementation landed 2026-05-16) | 14 of 24 WEB REQs at TEST; WebAuth + canonical JsonResponse + InMemoryIdempotencyStore + Router + ThreadingHTTPServer + live-state read + registry-promotion mutation route; Phase B (JobQueue / async backtests / concrete read endpoints / config/webui.yaml / persistence integration) deferred |
| [CR-005](Change-Requests#cr-005--portfolio-management-rebalancing-attribution) | Portfolio management refactor | ✅ Done (algorithmic core) | Shipped 2026-05-15; 14 PMG REQs at TEST; runtime wiring deferred to Phase 6 |
| [CR-006](Change-Requests#cr-006--multi-account-management) | Multi-account management | ✅ Done (2026-05-18) | All 23 ACC REQs at TEST. Phase B runtime wiring lands: `main.py` builds the `AccountRegistry` via `build_default_registry` after `Backtest.assemble`, threading the active portfolio + capital_flow cursors into the default `Account`. New `RunOutcome.registry` + `RunOutcome.household_drawdown_trip` expose the wiring downstream. `HouseholdDrawdownTrigger` evaluates post-backtest via `PortfolioGroup` and surfaces breach severity. New `tax/engine_account.py` shim routes per-account `TaxModel` dispatch. Legacy single-account default backwards-compat per REQ_NF_ACC_001. |
| [CR-007](Change-Requests#cr-007--monte-carlo-simulation-in-backtest) | Monte Carlo in backtest | ✅ Done (2026-05-17) | All 17 REQs at TEST. Phase 5 — `backtesting/monte_carlo/` shipped: runner (no engine fork; `sha256(seed||index)[:8]` per-path RNG) + 3 generators (BlockBootstrap / GBM / RegimeStitched) + frozen MCConfig + MonteCarloResult with closed quintile keyset + monotonicity invariant. Meta-loop hook on `LoopController` gates candidates by 5th-percentile drawdown vs phase floor. 1732 tests pass. CR-008 archive slot (REQ_SDD_MCS_006 wire-up) deferred to Phase-6. |
| [CR-008](Change-Requests#cr-008--persistence-layer-sqlite--orm) | Persistence layer (SQLite) | ✅ Done | Shipped 2026-05-14 across 2 commits; 23 PER REQs at TEST |
| [CR-009](Change-Requests#cr-009--yahoo-finance-backtest-data-feed-yfinance-cached) | Yahoo Finance backtest data feed | ✅ Done | Shipped 2026-05-08 |
| [CR-010](Change-Requests#cr-010--sector-rotation-phase-5) | Sector rotation (Phase 5) | ✅ Done | Shipped 2026-05-14 |
| [CR-011](Change-Requests#cr-011--currency-hedging-phase-5) | Currency hedging (Phase 5) | ✅ Done | Shipped 2026-05-15; 14 FXH REQs at TEST; closes the Phase-5 implementation queue |
| [CR-012](Change-Requests#cr-012--hedge-overlay-manager-phase-6) | Hedge overlay manager (Phase 6) | ✅ Done (2026-05-17) | All 12 REQs at TEST. Phase 5 — `institutional/hedge_overlay/` shipped: pure `compute_portfolio_beta` (60-period rolling) + pure `HedgeOverlay.size` with phase-gate-first invariant + `OverlayPolicy` with hard ≤ 10 % `max_overlay_pct` ceiling (REQ_F_CAP_011) + append-only `OverlayLedger` with deterministic mark + carry formulas + tax accessors (gains × 0.70; losses pass through per REQ_C_TAX_001). Index futures only in v1; no `InstrumentClass.OVERLAY` extension. 1779 tests pass. |
| [CR-013](Change-Requests#cr-013--regime-detector--transition-trigger) | Regime detector + transition trigger | ✅ Done | Shipped 2026-05-15 across 2 commits; 14 RGM REQs at TEST |
| [CR-014](Change-Requests#cr-014--fundamentals-provider-csv-seeded-v1) | Fundamentals provider (CSV-seeded v1) | ✅ Done | Shipped 2026-05-15; 10 FND REQs at TEST |
| [CR-015](Change-Requests#cr-015--trade-rationale-audit-trail) | Trade rationale audit trail | ✅ Done | Shipped 2026-05-15; 9 RAT REQs at TEST |
| [CR-016](Change-Requests#cr-016--mvp-hardening-operator-usable-v1) | MVP Hardening — operator-usable v1 | ✅ Done (2026-05-17) | All 14 RPT/CLI REQs at TEST; 6-item MVP-v1 critical path complete (MVP-1 fixtures @ `23a1660`, MVP-2+3 config + universes @ `c5fe390`, MVP-4 report artefacts + MVP-5 CLI @ `73bd0cb`, MVP-6 Quickstart + baseline report). 1685 tests pass. |
| [CR-017](Change-Requests#cr-017--fastapi-webapp-backend--frontend--dockerfile-post-mvp-6) | FastAPI webapp + container deployment | ✅ Done (2026-05-17) | **All 20 CR-017 REQs at TEST after Phase B.** Phase A shipped the FastAPI skeleton + Bearer auth + HTMX dashboard polling + multi-stage Dockerfile (191.7 MB compressed). Phase B added: SSE live-state push at `/events/live-state` via sse-starlette (REQ_F_FAS_003); async JobQueue with ProcessPoolExecutor — `POST /api/backtests` returns 202+job_id, child-process isolation per REQ_NF_WEB_001 (REQ_F_FAS_006 + REQ_SDD_FAS_005); container reproducibility — base image digest-pinned at sha256:d193c6f5… + `requirements.lock` with `pip install --require-hashes` (REQ_NF_FAS_002); cookie sessions — `POST /api/session` sets `HttpOnly` + `SameSite=Strict` cookie, browser path graceful (GET / → 303 → /login). Operator entry: `tools/issue_operator_token.py` mints HMAC tokens; `/login` form pastes them into a cookie. 1851 tests pass. |
| [CR-018](Change-Requests#cr-018--replace-whatsapp-with-slack-as-the-second-notification-channel) | WhatsApp → Slack amendment (CR-001) | 🟡 Accepted (cascade done 2026-05-18) | In-place amendment of CR-001's REQ_F_NOT_002 + REQ_SDD_NOT_007 + TC_NOT_001 + TC_NOT_010. The bundled second-channel adapter changes from `WhatsAppNotificationChannel` to `SlackNotificationChannel`. No new REQ ids; no code change yet (CR-001 Phase B still pending; the swap lands with that implementation slice). Cascade: SRS @ `9001b89`, SDS @ `b6ab608`, SDD @ `32bf641`, TP @ `3d9e2eb`. |
| [CR-019](Change-Requests#cr-019--operator-grade-webapp-paper-trading--backtest--future-live-trading) | Operator-grade webapp (paper trading + backtest workflow) | ✅ Done (step 1, 2026-05-23) | All 34 new REQs at TEST. Step 1 (operator-grade UX + paper-trading runtime) shipped end-to-end across thirteen slices: onboarding wizard + paper panel + dashboard panels + backtest workflow + reports panel + strategy registry + recovery wizard + multi-account switcher + accessibility audits + fragment query-param pattern. Step 2 (live trading) is a separate amendment gated on REQ_F_BRK_003. |
| [CR-020](Change-Requests#cr-020--plotly--kaleido-as-the-report-rendering-stack-drop-matplotlib) | Plotly + Kaleido replace matplotlib | ✅ Done (2026-05-22) | In-place amendment of REQ_F_RPT_001 + REQ_NF_RPT_001 + new REQ_SDD_RPT_004. `equity-curve.html` is now self-contained interactive Plotly with the JS bundle INLINED (no CDN; preserves the no-Node invariant); PNG via Kaleido. New `render_equity_comparison_html` helper consumed by CR-019's compare-two-runs panel. |
| [CR-021](Change-Requests#cr-021--range-aware-yfinancecache-lookup) | Range-aware YFinanceCache lookup | ✅ Done (2026-05-23) | REQ_F_DAT_005 amended in-place + new REQ_SDD_DAT_014 + REQ_NF_DAT_004. Cache hit is now satisfied by either exact-key match OR envelope match (sliced read SHALL be byte-equal to an exact-key recorder run). Backtest perf side-effect: `_scan_latest_cached_bar` now picks the newest-end file by filename metadata instead of full-corpus scanning → 20× speedup on the CAC 40 / 17-month default run (~15 s vs 300 s timeout). |
| [CR-022](Change-Requests#cr-022--live-bypass-fetch-for-paper-trading-polls) | Live-bypass fetch for paper-trading polls | ✅ Done (2026-05-23) | New REQ_F_PAP_010 + REQ_SDD_DAT_015. After backfill drains, the paper-trading bar source SHALL force-refresh upstream per poll (bypassing the CR-021 envelope cache); falls back to cache on network failure or `allow_network=False` per REQ_F_PAP_002. Backtest engine keeps using cache-first `bars()` so REQ_NF_DAT_001 replay determinism is untouched. |
| [CR-023](Change-Requests#cr-023--overlap-tolerant-cache-fallback-in-fetch_live_bars) | Overlap-tolerant cache fallback in `fetch_live_bars` | ⚪ Proposed (2026-05-23) | Surfaced during CR-022 validation. When the network fails AND the cache's `file_end` is older than the requested `now()`, the strict envelope check misses → `data:upstream_blocked` instead of a graceful degrade. Proposes a `get_bars_overlap` helper for the fallback-only path so cached prefixes still flow. |
| [CR-024](Change-Requests#cr-024--operator-token-rotation--lifecycle) | Operator-token rotation + lifecycle | ✅ Done (2026-05-26) | All 11 REQs at TEST. Full cascade landed: SRS / SDS / SDD / TP stamped 2026-05-26 + implementation. Four-segment token format (`<iso>:<aid>:<jti>:<sig>`) with legacy three-segment back-compat; `OperatorTokenRevocationRepository` + migration `0007_token_revocations.sql`; `previous_secret` slot + `rotate_secret()` atomic flip (in-process rotation, no restart); `seconds_until_expiry` for dashboard banner; `LogCategory.SECURITY` audit; `trading-bot issue-token` CLI. Operations.md §6 rewritten. |

Legend: ⚪ Proposed · 🟡 Accepted (design-only, code Phase 6) · 🟢 Accepted (full cascade, code Phase 5) · 🔵 In-Progress · ✅ Done · 🔴 Rejected / Deferred.

### Phase-8 — Operator Hardening Sprint (2026-05-23 → 2026-05-26) ✅ Closed

Post-Phase-7 hardening sprint. Tracked separately in
`Documentations/Feature-Gap-Analysis-2026-05-23.md` Part C.
**All concrete items closed; one item (CVE scan) opt-in pending a
scanner provisioning step.**

| Item | Status |
|---|---|
| C1 — Coverage cleanup (4 strikes; 15 financial-logic files lifted from below-90% to ≥96–100%; 165 new tests) | ✅ Done |
| C2 — Structured logging + correlation IDs (`X-Request-ID` middleware; JSON-line schema; account_id binding) | ✅ Done |
| C4 — Operator-token rotation + lifecycle ([CR-024](Change-Requests#cr-024--operator-token-rotation--lifecycle); 11 REQs at TEST; 42 new tests) | ✅ Done |
| C5 — Persistence migration drill (WAL recovery from simulated crash; SHA-locked migration audit; forward-only invariant) | ✅ Done |
| C6 — Operations.md v1.0 finalisation + §6 CR-024 rewrite + §14 structured logging + §15 paper-trading lifecycle | ✅ Done |
| C7 — Docker container hardening (static + dynamic; 10 runtime-smoke tests against the live image; 1 CVE-scan scaffold) | ✅ Done (scanner opt-in) |
| C8 — Multi-account drill (3-account household integration test for cross-account concentration gate + household drawdown trigger) | ✅ Done |

### Toward the full webapp — open work

The operator-grade webapp (CR-019 step 1) is feature-complete.
Reaching the **full webapp version** (operator can run live
trading + every feature has a clean operator workflow) requires
the open CRs + a small set of follow-up implementation slices.
Tracked in `TASKS.md` under "Roadmap to full webapp version".

| Slice | Status | Track |
|---|---|---|
| **CR-019 step 2 — Live trading mode** | Gated on REQ_F_BRK_003 broker-adapter selection | Largest single chunk; full SRS / SDS / SDD / TP cascade + concrete broker adapter + live-runtime composition layer + dashboard live-mode toggle from "disabled with tooltip" → enabled |
| **CR-001 Phase B — Notification adapters (Slack + email)** | 🟡 Accepted; design complete; code Phase 6 | Concrete `SlackNotificationChannel` + `EmailNotificationChannel` + `notifications/loader.py` selector + `config/notifications.yaml` sample; ApprovalGate wired into RiskEngine.pre_trade between per-account + cross-account gates already landed in Phase A |
| **CR-002 Phase B — Operator-facing hypothesis surface** | 🟡 Accepted; library + repo landed; code Phase 6 | Webapp panel to browse VALIDATED hypotheses, file new ones, view `ImprovementReport.hypothesis_ids` per shipped strategy; CR-008 `HypothesisRepository` already wired |
| **CR-004 Phase B — Remaining stdlib webui routes** | 🟡 Accepted; Phase A done | Concrete summary / registry-list / backtests-archive / improvement-reports-history endpoints (the FastAPI surface in CR-017 covers most of these; the stdlib fallback still has placeholders) |
| **CR-023 — Overlap-tolerant cache fallback** | ⚪ Proposed (2026-05-23) | `get_bars_overlap` for fallback-only path so cached prefixes flow when network fails AND `file_end < now()`. Small slice; ~half a session |
| **Paper-trading session metadata persistence** | Open (CR-019 follow-up) | `RuntimeRegistry.resume_from_persistence` is discovery-only today — operator picks a session from the recovery wizard + re-supplies inputs. Full resume needs (universe / strategy_id / instrument) persisted alongside `paper-*` equity rows |
| **Webapp rotate-secret endpoint** | Open (CR-024 follow-up) | The verifier's `rotate_secret()` is in-process; the long-term plan is `POST /api/operator/rotate-secret` gated on a household-claim token so operators rotate without touching the deployment supervisor |
| **Multi-process revocation propagation** | Open (CR-024 follow-up) | v1 revocation cache is process-local + re-loaded on every persistence write. Multi-process deployments need an SSE / database-notify channel; not blocking single-container deployments |
| **Webapp CVE scanner provisioning in CI** | Open | Tests are written + opt-in; CI environment needs `trivy` or `grype` installed |
| **Phase-5+ multi-year mock-data drill** | Open (`Validation.md` §5 known limitation) | Backtest replay across the full 7-year regime-crossing window; bundled fixture is one year |
| **Multi-account live-runtime drill** | Open (`Validation.md` §5 known limitation) | Phase-8 C8 covers the gate semantics; the runtime fan-out under a 3-account live tick is still desk-pinned |
| **Hard-floor MC gate per phase / regime** | Open (`Validation.md` §5 known limitation) | Single global drawdown floor today; per-phase / per-regime tuning is a future CR |
| **CR-003 — News-feed secondary signal** | 🔴 Deferred (2026-05-16) | Re-triage after the live-trading slice lands; orthogonal to portfolio mechanics |

## Traceability

The complete traceability matrix is published in the **[Traceability Report](Traceability)**, which is auto-generated by
[`tools/traceability-report.py`](https://github.com/lfazio/trading-bot/blob/main/tools/traceability-report.py)
and includes:

- Coverage summary (cumulative %) across all 7 lifecycle phases
- Requirements organized by status (SRS, SDS, SDD, TP, CODE, TEST)
- Reference links to downstream artifacts for each requirement

Run `python tools/traceability-report.py --report` for a quick coverage summary.
The Phase 5 gate condition is `reached CODE: 100%` (test execution is Phase 6).

## How this wiki works

- This wiki is a **separate git repo** (`<repo>.wiki.git`) embedded as a
  submodule under `Documentations/` in the main repo.
- Edit pages locally in `Documentations/`, commit, and push the wiki repo.
- Update the submodule pointer in the main repo when you advance the wiki.
- The pages here are the **source of truth** for design documentation;
  the main repo's `tools/` and `TASKS.md` reference these pages.

## Main repo

- [trading-bot on GitHub](https://github.com/lfazio/trading-bot)
- [`CLAUDE.md`](https://github.com/lfazio/trading-bot/blob/main/CLAUDE.md) — agent guidance
- [`TASKS.md`](https://github.com/lfazio/trading-bot/blob/main/TASKS.md) — engineering work breakdown
- [`trading-bot.md`](https://github.com/lfazio/trading-bot/blob/main/trading-bot.md) — original imported spec
