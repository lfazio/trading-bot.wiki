# Feature-Gap Analysis — 2026-05-23

**Date generated:** 2026-05-23
**Supersedes:** [Feature-Gap-Analysis-2026-05-22.md](Feature-Gap-Analysis-2026-05-22.md) (stale at 508 REQs / 89 % coverage baseline)
**Status:** Snapshot after CR-019 step 1 (b) closeout + Phase-6 attribution reporter
**Scope:** Operator surface complete; production-hardening backlog
**Audience:** Operator triage + Phase-8 planning

---

## Executive summary

**Engineering surface is feature-complete.** **543 / 543 REQs at TEST (100 %)**, zero TP, zero CODE. ~2 466 tests collected; full webapp + conformance + analytics suite green on every push. Operator-grade webapp shipped end-to-end:

- Paper-trading runtime with deterministic simulated bars, live SSE dashboard, integer-share order discipline.
- Onboarding wizard, mode switch, recovery wizard, strategy registry, reports panel, notifications inbox, multi-account household roll-up.
- WCAG 2.1 AA accessibility audits (contrast, focus trap, aria-labels, reduced-motion).
- Phase-6 per-strategy NAV/attribution reporter wired into every backtest.
- Plotly + Kaleido (CR-020) replaced matplotlib for interactive equity charts.

**What is NOT done:**

1. **Live trading.** Still gated on REQ_F_BRK_003 broker selection.
2. **Hardening backlog.** Coverage cleanup, structured logging, token rotation, container security, persistence migration testing.
3. **Operator runbook v1.0.** Operations.md still at v0.1.

Recommendation: **CR-019 step 2 (live broker)** is the next strategic decision (operator-level). **Phase-8 hardening** (operationally important but lower urgency) can run in parallel.

---

## Part A: MVP-v1 status — all green

The six MVP gaps from the 2026-05-22 analysis are all still ✅ COMPLETE. No regressions.

| Gap | Status |
|---|---|
| A1 Bundled offline historical-data fixtures | ✅ `23a1660` |
| A2 Config-driven data provider | ✅ `c5fe390` |
| A3 Curated universe presets | ✅ `c5fe390` |
| A4 Actionable output artifacts | ✅ `73bd0cb` |
| A5 `trading-bot` CLI entry point | ✅ `73bd0cb` |
| A6 Quickstart guide + baseline | ✅ `73bd0cb` |

---

## Part B: What landed since 2026-05-22

### CR-019 step 1 (b) — operator-grade webapp

Thirteen incremental slices, all at TEST:

| Surface | Module |
|---|---|
| Paper-trading runtime + tick driver | `webapp/runtimes/paper_trading.py`, `webapp/runtimes/tick_driver.py` |
| Simulated bar source (Gaussian random walk) | `webapp/runtimes/simulated_bar_source.py` |
| Strategy factory (Core / Tactical) | `webapp/runtimes/strategy_factory.py` |
| Onboarding wizard (3-step + HMAC-signed cookie) | `webapp/routers/views/onboarding.py`, `webapp/wizard_state.py` |
| Mode switch (paper/backtest/live disabled-with-tooltip) | dashboard view + template |
| Backtest workflow polish (universe selector, range presets, Rerun) | `routers/views/jobs.py`, `templates/jobs.html` |
| Paper-trading dashboard panel + SSE channel | `webapp/paper_state_reader.py`, `webapp/sse.py` |
| Session stop control | `routers/views/paper_session.py` |
| Reports panel (iframe + CR-016 5-file bundle) | `routers/views/reports.py` |
| Notifications inbox (REQ_SDD_WEB2_010 ring buffer) | `webapp/inbox.py`, `routers/api/inbox.py`, `routers/views/notifications.py` |
| Kill-switch recovery wizard | `routers/views/recovery.py`, `templates/recovery.html` |
| Strategy registry panel + operator-token promote | `routers/views/strategies.py`, `templates/strategies.html` |
| Multi-account switcher + household drawdown roll-up | `webapp/household.py`, dashboard view |
| Fragment query-param pattern (every view) | `webapp/fragments.py`, `templates/fragment_base.html` |
| Accessibility audits (WCAG, focus trap, aria-label, motion) | `tests/webapp/test_accessibility.py`, `test_aria_label_audit.py`, `test_a11y_motion_and_focus.py` |

### CR-020 — Plotly + Kaleido replace matplotlib

Interactive equity charts with the Plotly bundle inlined (no CDN reach). Kaleido renders the static PNG. New `render_equity_comparison_html` helper unlocks the side-by-side compare slot (REQ_F_WEB2_005).

### Phase-6 attribution reporter

New `analytics/attribution.py` ships `attribution_from_result(BacktestResult) -> AttributionReport`. Notional-weighted per-strategy turnover + fees + P&L proxy. Wired into the webapp's `_default_worker` so every run emits `attribution.json` alongside the 5-file bundle; the `/reports/{job_id}` view renders a "Per-strategy attribution" card.

### UI polish driven by operator dogfooding

- Money fields format to 2 decimals (`€ 10,020.35` instead of `€ 10020.34586089396…`).
- Long config hashes / report paths show as ellipsis chips with a Copy button.
- Live-state Phase tile renders the documented label (`1 · Capital Builder` vs. bare `Phase 1`).
- Stock-order quantities floor to integers (no fractional shares).
- HTMX bundled stub replaced by native `EventSource` for SSE channels.
- "← Back" navigates correctly through the onboarding wizard.

---

## Part C: Open Phase-8 hardening backlog

These are the genuinely open items from the 2026-05-22 analysis, plus four new ones surfaced by the CR-019 work.

### C1. Test coverage cleanup (89 % → ≥ 95 %)

**Status:** 🟡 Partial — 89 % overall; 95 %+ on financial core.
**Modules below 90 %:** ~25 files (mostly YAML loaders + Protocol stubs + edge-case branches in `backtesting/config`, `structured_products/decomposition`, `safety/protocol`, `strategy_lab/quant`).
**Why now:** Coverage gaps on financial logic are risk factors.
**Effort:** 3–4 days.
**Priority:** HIGH.

### C2. Structured logging + correlation IDs

**Status:** ⚠️ Scattered (`print` + `logging` calls; no request IDs).
**Why now:** Live debugging is hard; alerting is opaque; multi-account correlation needs request IDs.
**Solution:** JSON-lines structured logs via `logging.Formatter`; correlation IDs threaded through the FastAPI request lifespan via a contextvar.
**Effort:** 2–3 days.
**Priority:** HIGH (prereq for live trading).

### C3. Config schema validation at startup

**Status:** ⚠️ Ad-hoc (validators exist per-loader; error messages cryptic).
**Solution:** Pydantic v2 schema for every `config/*.yaml`; CLI `trading-bot validate-config` already runs the loaders — extend to print the Pydantic error tree.
**Effort:** 2 days.
**Priority:** MEDIUM.

### C4. Operator-token rotation + lifecycle

**Status:** ⚠️ Partial — tokens issued via `tools/issue_operator_token.py`; no expiry, no revocation, no rotation policy.
**Solution:** Add a `token_revocations` table in the persistence layer + a `trading-bot revoke-token <id>` CLI + a webapp boot warning when a token approaches expiry.
**Effort:** 2 days.
**Priority:** MEDIUM (security debt; rises sharply for long-running deployments).

### C5. Persistence migration testing (downgrade path)

**Status:** ⚠️ Migrations exist; no downgrade path; no corruption detection.
**Decision pending:** Stay with the custom `MigrationRunner` OR migrate to SQLAlchemy Core + Alembic per the 2026-05-22 analysis's B11 proposal. The Alembic switch buys a battle-tested downgrade path + audit trail but adds a meaningful dependency.
**Effort:** 2 days (testing only) / 5–7 days (Alembic migration).
**Priority:** MEDIUM (rolling back code versions is currently risky).

### C6. Operations.md v1.0 finalization

**Status:** ⚠️ Draft v0.1 (2026-05-17).
**Sections to add (from the new CR-019 surface):** operator-onboarding 60-second flow, recovery wizard procedure, household roll-up reading, paper-session persistence behavior, notifications inbox triage, reports bundle navigation, attribution interpretation.
**Effort:** 1 day.
**Priority:** HIGH (gating real operator onboarding).

### C7. Docker container hardening + image scanning

**Status:** ⚠️ Phase-A Dockerfile shipped (~191.7 MB); no CVE scan; reproducibility audit was a one-shot.
**Solution:** Wire trivy into CI; add a reproducibility test that does two consecutive builds + compares the RootFS layer digests.
**Effort:** 1 day.
**Priority:** MEDIUM.

### C8. Multi-account end-to-end drill

**Status:** 🟡 Partial — `test_household_switcher.py` covers the household roll-up. Missing: a 3-account drill exercising the cross-account risk gate + household-level kill-switch trip + approval-gate fanout.
**Effort:** 1–2 days.
**Priority:** MEDIUM (prereq for first multi-account live deployment).

### C9. Kill-switch post-mortem CLI

**Status:** ⚠️ Manual — snapshots live in SQLite; no query DSL.
**Solution:** `trading-bot ks-incident --since <iso> --until <iso>` that exports the timeline as canonical JSON.
**Effort:** 1–2 days.
**Priority:** LOW (the `/operator/recovery` view covers the operator-facing path; this is for postmortem audit).

### C10. Backtest-result archive search DSL

**Status:** ⚠️ Manual SQLite.
**Why now:** The `/reports/{job_id}` view + Rerun pre-fill cover the recent-runs workflow, but comparing strategies across many runs needs filter / sort.
**Solution:** `trading-bot list-backtests --strategy <id> --since <iso> --metric "sharpe>1.0"` + a corresponding `/api/backtests?filter=…` query path the webapp can hit.
**Effort:** 1 day.
**Priority:** LOW.

### C11. (NEW) Real yfinance BarSource for live paper mode

**Status:** ⚠️ Simulated only.
**Why now:** The simulated bars validate the runtime end-to-end; an operator who wants to paper-trade against the actual market needs the CR-009 yfinance adapter wired as a `BarSource`. The graceful-degradation path (`paper:upstream_blocked` → cached) was designed for this.
**Effort:** 1 day (the yfinance adapter exists; only the `BarSource` Protocol wrapper is missing).
**Priority:** MEDIUM (value-add; not blocking).

### C12. (NEW) Performance / observability metrics endpoint

**Status:** ❌ Missing.
**Why now:** Paper-tick timings, broker-submit latencies, persistence flush times are all unmeasured. Useful before live trading.
**Solution:** `prometheus_client` instrumentation + `/metrics` endpoint emitting the standard exposition format. Grafana board scrapes it later.
**Effort:** 2 days.
**Priority:** LOW (matters more once live trading is on the table).

### C13. (NEW) Comparison-overlay view for two backtest runs

**Status:** 🟡 Partial — `render_equity_comparison_html(curves)` helper exists from CR-020; no view route consumes it yet.
**Solution:** `/reports/compare?a=<job_a>&b=<job_b>` renders both curves side-by-side via the Plotly helper, plus a KPI table (final equity, trades, Sharpe, max drawdown).
**Effort:** 1 day.
**Priority:** LOW (a polished operator surface once the data is there).

### C14. (NEW) Persistence wiring for `paper-session metadata`

**Status:** ⚠️ Partial — `RuntimeRegistry.resume_from_persistence(repo)` discovers persisted account_ids but doesn't reattach the runtime metadata (universe / strategy / instrument). The operator has to re-supply via the recovery wizard.
**Solution:** Persist the `PaperTradingSession` identity card alongside the equity points in a new `paper_sessions` table; `resume_from_persistence` reconstructs a full `PaperTradingRuntime`.
**Effort:** 2 days.
**Priority:** MEDIUM (rounds out REQ_F_PAP_003).

---

## Part D: Deferred features (Phase 9+)

Largely unchanged from 2026-05-22; CR numbering corrections noted.

| ID | Feature | Status | Notes |
|---|---|---|---|
| D1 | News-feed secondary signal (CR-003) | 🔴 Deferred | Revisit after live trading results. |
| D2 | Parameter grid search automation | ⏸️ Proposed | The 2026-05-22 doc said CR-020; CR-020 was Plotly. New CR id needed. |
| D3 | Live data feeds beyond yfinance | ⏸️ Proposed | Polygon.io, Quandl, Bloomberg. ~3 days per source. |
| D4 | Consortium / family-office mode | ⏸️ Proposed | Multi-family deployments. Builds on the CR-006 + CR-012 + CR-019 household roll-up. |
| D5 | Advanced hedge-overlay strategies | ⏸️ Proposed | CR-012 ships index futures only; individual-stock collars + OTC options deferred. |
| D6 | ML strategy generation (AutoML) | ⏸️ Proposed | Requires CR-002 hypothesis validator hardening first. |
| D7 | Multi-strategy ensemble optimisation | ⚠️ Partial | Phase-6 risk-parity ships; Markowitz deferred. |
| D8 | Per-strategy cost-basis-matched P&L | ⏸️ Proposed | The Phase-6 attribution reporter is notional-weighted; full FIFO/LIFO matching needs a position-history time series. |

---

## Part E: Risk register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Live-broker adapter fails conformance | Medium | Live trading blocked | LocalBrokerAdapter is the reference; same conformance suite for any adapter. |
| Performance degrades under live load | Low | Operator SLA miss | Phase-8 perf profiling + load tests (C12). |
| Multi-account cross-contamination | Low | Data leakage | Phase-8 comprehensive drill (C8). |
| SQLite corruption mid-trade | Low | Recovery burden | Phase-8 migration testing (C5) + WAL recovery drill. |
| Operator token compromised | Medium | Unauthorized registry changes | Phase-8 token rotation (C4). |
| Coverage gaps hide financial bugs | Medium | Regulatory risk | Phase-8 coverage cleanup (C1) on financial modules. |
| Paper sessions lost on webapp restart | Medium | Operator confusion | Paper-session metadata persistence (C14). |
| Live yfinance feed outage | Low | Paper-trading stale | Cached-fallback path already in place; needs real-feed wiring (C11). |

---

## Part F: Recommended next directions

The 2026-05-22 doc proposed three Phase-8 sprints; the closeout of CR-019 step 1 (b) reshapes the priority list.

### Path 1 — Production hardening sprint (~10 days)

Optimised for "live-trading ready in 2–3 weeks":

1. C2 structured logging (HIGH, 2–3 days) — prereq for the rest
2. C4 operator-token rotation (MEDIUM, 2 days)
3. C5 persistence migration testing (MEDIUM, 2 days)
4. C7 Docker hardening (MEDIUM, 1 day)
5. C8 multi-account drill (MEDIUM, 1–2 days)
6. C1 coverage cleanup (HIGH, 3–4 days — partial; finish in next sprint)

### Path 2 — Operator-experience sprint (~8 days)

Optimised for "every operator surface feels polished":

1. C6 Operations.md v1.0 (HIGH, 1 day)
2. C11 real yfinance BarSource (MEDIUM, 1 day)
3. C13 comparison-overlay view (LOW, 1 day)
4. C14 paper-session metadata persistence (MEDIUM, 2 days)
5. C3 config schema validation + nicer error messages (MEDIUM, 2 days)
6. C10 backtest-result archive search (LOW, 1 day)

### Path 3 — CR-019 step 2 design (~10 days, operator-blocking)

1. Operator chooses a broker (XTB / Interactive Brokers / Saxo / Trading 212 — recommend a short comparison doc).
2. Write the SRS amendment for `LiveBrokerAdapter` (REQ_F_BRK_003 lift).
3. Cascade SDS / SDD / Test Plan.
4. **No code yet** — full lifecycle gate first.
5. Implementation phase opens after broker selection + design approval (separate 15–20-day slice).

Recommendation: **Run Path 1 and Path 3 in parallel**. Hardening doesn't block design; design doesn't block hardening. Path 2 fits into idle slots.

---

## Part G: Success criteria — "production hardening ready"

Same shape as the 2026-05-22 doc, updated to the current baseline:

- [ ] All 25 coverage-gap modules ≥ 90 % (C1)
- [ ] Structured logging integrated into every alert path (C2)
- [ ] Multi-account drill passing (3 accounts, full cross-account risk gate) (C8)
- [ ] Operations.md v1.0 signed off, all sections verified (C6)
- [ ] Operator-token rotation + revocation tested (C4)
- [ ] Persistence up/down migrations tested + WAL recovery drill green (C5)
- [ ] Docker image scanned (trivy / equivalent) + reproducible build confirmed (C7)
- [ ] Traceability matrix shows 0 regressions from 543/543 baseline

For "live-trading ready" (additional):

- [ ] CR-019 step 2 SDS + SDD approved
- [ ] Broker selected + adapter implementation green on the conformance suite
- [ ] Real yfinance BarSource available for the paper-trading shadow mode

---

## Appendix: File inventory

**Documentation (snapshot at 2026-05-23):**

```
Documentations/
├── Home.md                             ✅ Updated (CR status table)
├── SRS.md                              ✅ Approved; 18× re-approved through CR-019 + CR-020
├── SDS.md                              ✅ Approved; re-approved with every cascade
├── SDD.md                              ✅ Approved; re-approved with every cascade
├── Test-Plan.md                        ✅ Approved; re-approved with every cascade
├── Change-Requests.md                  ✅ 20 CRs (17 DONE, 1 In-Progress, 2 proposed)
├── MVP-Roadmap.md                      ✅ All 6 items DONE
├── Quickstart.md                       ✅ Live (CR-016 MVP-6)
├── User-Manual.md                      ✅ v0.2 (predates CR-019 webapp surface)
├── Operations.md                       ⚠️  v0.1 draft (needs CR-019 + CR-001 Phase-B update)
├── Validation.md                       ✅ Phase-7 summary (543/543 baseline)
├── Traceability.md                     ✅ Auto-generated (543 REQs at TEST, 0 TP, 0 CODE)
├── Feature-Gap-Analysis-2026-05-13.md  📦 Archival
├── Feature-Gap-Analysis-2026-05-16.md  📦 Archival
├── Feature-Gap-Analysis-2026-05-22.md  📦 Superseded — stale at 508 REQs / 89 % coverage
└── Feature-Gap-Analysis-2026-05-23.md  ✅ This document
```

**Code surface (additions since 2026-05-22):**

```
trading_system/
├── webapp/
│   ├── fragments.py                    ✅ NEW — REQ_SDD_WEB2_001 fragment query-param helper
│   ├── household.py                    ✅ NEW — REQ_F_WEB2_008 household drawdown roll-up
│   ├── inbox.py                        ✅ NEW — REQ_SDD_WEB2_010 ring-buffered inbox
│   ├── paper_state_reader.py           ✅ NEW — REQ_F_WEB2_003 dashboard panel reader
│   ├── runtimes/
│   │   ├── paper_trading.py            ✅ NEW — REQ_F_PAP_001..005 runtime + registry
│   │   ├── simulated_bar_source.py     ✅ NEW — deterministic Gaussian-walk BarSource
│   │   ├── strategy_factory.py         ✅ NEW — CoreStrategy / TacticalStrategy dispatcher
│   │   ├── tick_driver.py              ✅ NEW — asyncio tick loop for registered runtimes
│   │   └── quant_indicators.py         ✅ NEW — SMA / vol / Sharpe / drawdown for the panel
│   ├── routers/
│   │   ├── api/
│   │   │   ├── inbox.py                ✅ NEW — GET /api/inbox canonical-JSON snapshot
│   │   │   └── paper_state.py          ✅ NEW — GET /api/accounts/{aid}/paper-state
│   │   └── views/
│   │       ├── notifications.py        ✅ NEW — /notifications inbox view
│   │       ├── onboarding.py           ✅ NEW — 3-step wizard
│   │       ├── paper_session.py        ✅ NEW — POST /paper-sessions/{aid}/stop
│   │       ├── recovery.py             ✅ NEW — REQ_F_WEB2_007 KS recovery wizard
│   │       ├── reports.py              ✅ NEW — REQ_F_WEB2_005 reports panel
│   │       └── strategies.py           ✅ NEW — REQ_F_WEB2_006 strategy registry
│   ├── templates/
│   │   ├── fragment_base.html          ✅ NEW — REQ_SDS_WEB2_002 chrome-less base
│   │   ├── notifications.html          ✅ NEW
│   │   ├── onboarding.html             ✅ NEW
│   │   ├── recovery.html               ✅ NEW
│   │   ├── report_view.html            ✅ NEW
│   │   └── strategies.html             ✅ NEW
│   └── wizard_state.py                 ✅ NEW — HMAC-signed onboarding cookie
├── analytics/
│   ├── attribution.py                  ✅ NEW — REQ_F_RPT_001 follow-up (Phase-6)
│   └── equity_chart.py                 ✅ REWRITTEN — Plotly + Kaleido (CR-020)
└── webui/schemas.py                    ✅ Extended — PaperStateResponse + RecentTradeView
                                            + OpenPositionView + quant fields
```

---

## Conclusion

The 2026-05-22 analysis predicted "Phase-7 complete; ready for Phase-8 hardening." A day later, **CR-019 step 1 (b) closed and the operator surface is feature-complete at 543/543 REQs (100 %)**. The webapp now offers paper trading, backtest workflow, reports inline, recovery wizard, strategy registry, multi-account household roll-up, notifications inbox, and Phase-6 attribution — all with WCAG-AA accessibility audits in CI.

**Three forward paths:**

1. **Production hardening sprint** (~10 days) — coverage, logging, token rotation, container security.
2. **Operator-experience sprint** (~8 days) — Operations.md, yfinance BarSource, comparison view, paper-session metadata persistence.
3. **CR-019 step 2 design** (~10 days, plus 15–20 days implementation) — broker selection + live adapter lifecycle.

Paths 1 + 3 run cleanly in parallel; Path 2 fits in idle slots. The 543/543 baseline holds steady across whatever direction is chosen — every new slice extends the test suite + the traceability matrix in step.

---

**Document Version:** 1.0 (2026-05-23)
**Owner:** Operator
**Next Review:** After the first of Paths 1–3 completes (≈ 2026-06-06).
