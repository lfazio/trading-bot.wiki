# Feature-Gap Analysis — 2026-05-22

> ⚠️ **SUPERSEDED 2026-05-23.** This snapshot was written against a
> 508-REQs / 89 %-coverage baseline, BEFORE the CR-019 step 1 (b)
> cascade + Phase-6 attribution reporter landed. Current baseline is
> **543 / 543 REQs at TEST (100 %)**. The CR numbering used here for
> Parts B2 / C2 / C3 collides with the actual CR-019 (operator
> webapp) and CR-020 (Plotly + Kaleido) that shipped later. Read
> [`Feature-Gap-Analysis-2026-05-23.md`](Feature-Gap-Analysis-2026-05-23.md)
> for the current snapshot; keep this one as the archival record of
> the Phase-7 gate.

**Date Generated:** May 22, 2026  
**Status:** Final analysis at Phase 7 gate open  
**Scope:** Complete system survey for MVP hardening + Phase 8 roadmap  
**Audience:** Operator triage + engineering planning

---

## Executive Summary

**The trading-bot has achieved engineering completion (Phase 7 gate open, 2224 tests pass, 508 REQs at TEST, 89% coverage).** The system is **production-grade in architecture** but **operationally incomplete**. This analysis identifies:

1. **MVP-v1 blocking gaps** (need fixing before "operator usable"): 6 items ~8 days
2. **High-priority Phase-8 hardening** (coverage, docs, edge cases): 12 items
3. **Deferred features** (Phase 9+, broker selection, ML loop): 8 items

---

## Part A: MVP-v1 Blocking Gaps (Operator Usability)

These prevent the operator from running a meaningful backtest without Python code edits.

### Gap A1: Bundled offline historical-data fixtures

**Status:** ❌ Missing  
**Why it matters:** Operators can't run backtests without network access to Yahoo Finance. First-time evaluators and air-gapped environments fail silently.  
**Impact:** The only entry-level path today is the MockMarketDataProvider (3-stock demo).

**Solution:**
- Check 10–15 real EU dividend tickers' bars + dividends into `data/yfinance-fixtures/{symbol}/{timeframe}.jsonl`
- Wire `YFinanceCache` to fall back to bundled fixtures when operator cache is empty
- Add `tools/yfinance_recorder.py --use-bundled-fixtures` flag

**Effort:** 1 day  
**CR ref:** CR-016 MVP-1 (Accepted, DONE 2026-05-17)

**Status:** ✅ **COMPLETE** — fixtures landed in commit `23a1660`

---

### Gap A2: Config-driven market-data provider selection

**Status:** ❌ Missing wiring  
**Why it matters:** `main.py` hardcodes `MockMarketDataProvider` even if yfinance data is available. Operator has to edit Python code to switch.  
**Impact:** Recorder output is useless for the bundled demo.

**Solution:**
- Add `data:` section to `config/system.yaml` (provider, cache_root, bundled_fixtures)
- Factory in `main.py` selects provider based on config

**Effort:** 1 day  
**CR ref:** CR-016 MVP-2

**Status:** ✅ **COMPLETE** — config factory landed in `c5fe390`

---

### Gap A3: Curated universe presets

**Status:** ❌ Missing  
**Why it matters:** Operators must manually construct universe lists or use default 3-stock demo. No beginner-friendly starting point.  
**Impact:** "How do I backtest 10 real dividend stocks?" requires research.

**Solution:**
- Check in `data/universes/{eu-dividend-starter.yaml, cac40.yaml, eu-aristocrats.yaml}`
- Loader + frozen `Universe` dataclass
- `yfinance_recorder.py --universe <name>` loops internally

**Effort:** 0.5 day  
**CR ref:** CR-016 MVP-3

**Status:** ✅ **COMPLETE** — universes landed in `c5fe390`

---

### Gap A4: Actionable output artifacts

**Status:** ❌ Missing  
**Why it matters:** Demo prints stdout summary. Operators want CSV trade logs, equity charts, JSON for tooling.  
**Impact:** Results are hard to inspect or integrate with external tools.

**Solution:**
```
var/reports/2026-05-22T12-00-00/
├── trades.csv             # each fill
├── equity-curve.html      # static chart
├── summary.json           # dashboard payload
└── manifest.json          # metadata
```

**Effort:** 2 days  
**CR ref:** CR-016 MVP-4

**Status:** ✅ **COMPLETE** — report writers landed in `73bd0cb`

---

### Gap A5: `trading-bot` CLI entry point

**Status:** ❌ Missing  
**Why it matters:** Operator must type `python -m trading_system.main`. Real CLI with subcommands is expected.  
**Impact:** `trading-bot backtest --universe eu-dividend-starter` is not possible.

**Solution:**
- Entry point in `pyproject.toml` → `trading_system/cli.py`
- Subcommands: `backtest`, `record-data`, `validate-config`

**Effort:** 1 day  
**CR ref:** CR-016 MVP-5

**Status:** ✅ **COMPLETE** — CLI landed in `73bd0cb`

---

### Gap A6: Quickstart guide

**Status:** ⚠️ Partial (exists but pre-recorded baseline missing)  
**Why it matters:** 30-minute User-Manual is too long for first-time evaluation. Operators want 5-minute "does this work?" path.  
**Impact:** New evaluators bounce at the setup phase.

**Solution:**
- `Documentations/Quickstart.md` (3 lines)
- Pre-recorded `var/reports/2024-baseline/` so operator sees expected output before running anything

**Effort:** 0.5 day  
**CR ref:** CR-016 MVP-6

**Status:** ✅ **COMPLETE** — Quickstart + baseline report landed in `73bd0cb`

---

**MVP-v1 Summary:**
- **6/6 items COMPLETE** (2026-05-17 @ `73bd0cb`)
- **Status:** ✅ **Operator can run a real backtest in 5 minutes without Python edits**
- **Next:** Phase 8 hardening + extended testing

---

## Part B: High-Priority Phase-8 Hardening (Technical Debt)

These are non-blocking but improve reliability, debuggability, and operator experience.

### Gap B1: Test coverage cleanup (↑ from 89% → ≥ 95%)

**Status:** 🟡 Partial (89% overall; 95% on core logic)  
**Gap:** 25 modules below 90% gate (mostly YAML loaders, Protocol stubs, edge cases)  
**Effort:** 3–4 days (parametrized loaders + edge case expansion)  
**Priority:** HIGH — coverage gaps on financial logic are risk factors

**Modules to address:** backtesting/config, structured_products/decomposition, safety/protocol, strategy_lab/quant

**Recommendation:** Phase-8 Sprint-1, weeks 1–2

---

### Gap B2: Live-broker adapter for XTB

**Status:** 🟡 Proposed (CR-019 deferred)  
**Scope:** Full lifecycle (SRS → code) for XTB REST API adapter  
**Impact:** First live-trading deployment possible  
**Effort:** 15–20 days (full lifecycle + conformance suite)  
**Blocker for:** Production deployment

**Recommendation:** Operator decision; schedule after Phase-8 core hardening

---

### Gap B3: Configuration schema validation (CR-016 adjacent)

**Status:** ⚠️ Ad-hoc (works but error messages are cryptic)  
**What's needed:** JSON Schema or Pydantic validation at startup  
**Impact:** Typos in `config/*.yaml` cause late failures  
**Effort:** 2 days  
**Priority:** MEDIUM

**Recommendation:** Phase-8 Sprint-1, week 2

---

### Gap B4: Structured logging (not just stdout)

**Status:** ⚠️ Scattered (print + logging calls; no correlation IDs)  
**What's needed:** JSON-lines structured logs + request IDs for multi-account correlation  
**Impact:** Live debugging is hard; alerting is opaque  
**Effort:** 2–3 days  
**Priority:** MEDIUM

**Recommendation:** Phase-8 Sprint-2 (post CR-001 Phase-B email/Slack shipping)

---

### Gap B5: Operator-token rotation & lifecycle management

**Status:** ⚠️ Partial (generated via CLI, no lifecycle)  
**What's needed:** Token expiry + rotation policy + compromised-token revocation  
**Impact:** Security risk in long-running deployments  
**Effort:** 2 days  
**Priority:** MEDIUM

**Recommendation:** Phase-8 Sprint-2

---

### Gap B6: Kill-switch incident post-mortem tooling

**Status:** ⚠️ Manual (snapshots exist in SQLite; no query DSL)  
**What's needed:** CLI to query + export snapshots; timeline reconstruction  
**Impact:** Debugging incidents requires SQL knowledge  
**Effort:** 1–2 days  
**Priority:** LOW

**Recommendation:** Phase-8 Sprint-3 (operational tooling)

---

### Gap B7: Backtest-result archive search

**Status:** ⚠️ Manual (SQLite; no query builder)  
**What's needed:** DSL to search by date / strategy / metric band  
**Impact:** Operators can't efficiently compare strategy versions  
**Effort:** 1 day  
**Priority:** LOW

**Recommendation:** Phase-8 Sprint-3

---

### Gap B8: Multi-account testing drill (comprehensive)

**Status:** ⚠️ Partial (foundation tests pass; orchestration drill missing)  
**What's needed:** End-to-end drill: 3 accounts, cross-account risk gate, household KS trip  
**Impact:** CR-006 wiring reliability confidence  
**Effort:** 1 day  
**Priority:** MEDIUM

**Recommendation:** Phase-8 Sprint-2 (before first live multi-account run)

---

### Gap B9: Performance profiling guide

**Status:** ❌ Missing  
**What's needed:** Benchmark suite + flame-graph guide for operators to diagnose slowness  
**Impact:** Operator unsure if backtest slowness is config issue or CPU limit  
**Effort:** 1 day  
**Priority:** LOW

**Recommendation:** Phase-8 Sprint-3

---

### Gap B10: Docker container hardening

**Status:** ⚠️ Phase A shipped (Dockerfile, 191.7 MB compressed); no scanning  
**What's needed:** Container image scanning (CVE, crypto-hash reproducibility), secure defaults  
**Impact:** Security posture unknown for containerized deployments  
**Effort:** 1 day (trivy scanning + build reproducibility audit)  
**Priority:** MEDIUM

**Recommendation:** Phase-8 Sprint-2

---

### Gap B11: Persistence schema versioning & migration testing

**Status:** ⚠️ Partial (migrations exist; no downgrade path)  
**What's needed:** Tested upgrade + downgrade paths; data corruption detection  
**Impact:** Rolling back code version is risky; data loss on corruption  

**Solution:**
Replace custom `MigrationRunner` with **SQLAlchemy Core + Alembic**:
- **SQLAlchemy Core** (not ORM): Type-safe query builders eliminate raw-SQL typos; keeps mappers.py intact
- **Alembic**: Battle-tested versioning with SHA-locked revisions, downgrade paths, and audit trail
- **Integration**: `Connection` wraps `sqlalchemy.Engine` internally; public `.raw` interface unchanged; repositories use Core builders (`sqlalchemy.text()`, `insert()`, `select()`)
- **Rationale**: Full ORM adds session overhead for transactional aggregates; Core gives schema safety without mapper rewrite or N+1 query traps

**Testing scope:** Up/down migrations for schema changes (10 scenarios), data round-trip verification, WAL recovery drill

**Effort:** 2 days  
**Priority:** MEDIUM

**Recommendation:** Phase-8 Sprint-2

---

### Gap B12: Operator runbook finalization (Operations.md v1.0)

**Status:** ⚠️ Draft v0.1 (2026-05-17)  
**What's needed:** Finalize after CR-001 Phase-B email + CR-004 Phase-B webapp ship  
**Sections to add:** Email/Slack channel setup, webhook troubleshooting, common error codes  
**Effort:** 1 day  
**Priority:** HIGH

**Recommendation:** Phase-8 Sprint-1, after CR-001 Phase-B (2026-05-27)

---

**Phase-8 Hardening Summary:**
- **12 gaps identified** (3 HIGH, 5 MEDIUM, 4 LOW)
- **Total effort:** ~18–22 days
- **Recommended sprint structure:** 3 sprints of 5-6 days each (weeks 1–3 of Phase 8)

---

## Part C: Deferred Features (Phase 9+)

These are not required for production but add value post-launch.

### Feature C1: News-feed secondary signal (CR-003)

**Status:** 🔴 Deferred indefinitely  
**Scope:** NLP-based news sentiment as a regime/trade filter  
**Why deferred:** Orthogonal to portfolio mechanics; uncertain ROI  
**Recommendation:** Revisit after live trading results; consider Phase 9

---

### Feature C2: Parameter grid search automation (CR-020)

**Status:** ⏸️ Proposed  
**Scope:** Operator specifies `period ∈ [10, 50]`; system auto-generates 40 hypotheses  
**Impact:** Reduces manual hypothesis work  
**Effort:** ~4 days  
**Recommendation:** Phase 9

---

### Feature C3: Paper/live account split (CR-019)

**Status:** ⏸️ Proposed  
**Scope:** Paper accounts shadow live portfolio with zero fees/tax  
**Impact:** Dry-run before production deployment  
**Effort:** ~5 days  
**Recommendation:** Phase 9 (post live-broker adapter)

---

### Feature C4: Consortium/family-office mode (CR-022)

**Status:** ⏸️ Proposed  
**Scope:** Household-level aggregation + shared hedge overlay  
**Impact:** Multi-family deployments  
**Effort:** ~10 days  
**Recommendation:** Phase 9 (requires CR-006 runtime + CR-012 hedge overlay maturity)

---

### Feature C5: Live data feeds beyond Yahoo Finance (CR-023)

**Status:** ⏸️ Proposed  
**Scope:** Polygon.io, Quandl, Bloomberg  
**Impact:** Operator choice of data quality  
**Effort:** ~3 days per source  
**Recommendation:** Phase 9 (parallel to live-broker selection)

---

### Feature C6: Advanced hedge-overlay strategies

**Status:** ⏸️ Proposed (CR-012 ships index futures only)  
**Scope:** Individual-stock collars, OTC options, dynamic strike selection  
**Impact:** Precise tail-risk cap  
**Effort:** ~8 days  
**Recommendation:** Phase 10

---

### Feature C7: ML strategy generation (AutoML)

**Status:** ⏸️ Proposed  
**Scope:** AutoML loop for feature engineering + model selection  
**Impact:** Reduce manual hypothesis work  
**Effort:** ~15 days  
**Risk:** Overfitting; requires CR-002 hypothesis validator hardening first  
**Recommendation:** Phase 10 (after Phase-8 validation suite maturity)

---

### Feature C8: Multi-strategy ensemble optimization

**Status:** ⚠️ Partial (Phase-6 risk-parity ships; advanced Markowitz deferred)  
**Scope:** Markowitz-style optimization + correlation matrix updating  
**Impact:** Better capital allocation across strategies  
**Effort:** ~7 days  
**Recommendation:** Phase 9

---

---

## Part D: Risk Register (What Could Go Wrong)

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| XTB adapter fails conformance | Medium | Live trading blocked | Maintain LocalBrokerAdapter as reference; run conformance suite on any adapter. |
| Performance degrades under live load | Low | Operator SLA miss | Phase-8 perf profiling + load tests. |
| Multi-account cross-contamination | Low | Data loss / leakage | Phase-8 comprehensive drill (B8). |
| SQLite corruption mid-trade | Low | Recovery burden | Phase-8 migration testing (B11) + WAL recovery drill. |
| Operator token compromised | Medium | Unauthorized registry changes | Phase-8 token rotation (B5). |
| Coverage gaps hide financial bugs | Medium | Risk regulatory issue | Phase-8 coverage cleanup (B1) focused on financial modules. |

---

## Part E: Recommended Phase-8 Sprint Plan

### Sprint 1 (Weeks 1–2)

- [x] MVP-v1 final validation (all 6 items DONE by May 17)
- [ ] Test coverage cleanup: backtesting/, tax/, risk/ (targets ≥ 95%)
- [ ] Config schema validation (CR-016 follow-up)
- [ ] Operations.md v1.0 finalization
- [ ] XTB adapter scoping (design document)

**Effort:** ~8 days  
**Owner:** Phase-8 team  
**Output:** 100+ new tests, finalized operational runbook

---

### Sprint 2 (Weeks 3–4)

- [ ] Multi-account comprehensive drill (B8)
- [ ] Structured logging (JSON-lines + correlation IDs)
- [ ] Operator-token rotation (B5)
- [ ] Docker container hardening (B10)
- [ ] Persistence schema testing (B11)
- [ ] CR-001 Phase-B (Email + Slack adapters)

**Effort:** ~9 days  
**Owner:** Phase-8 team  
**Output:** Multi-account confidence, production-grade logging, live-ready containers

---

### Sprint 3 (Weeks 5–6)

- [ ] Kill-switch post-mortem tooling (B6)
- [ ] Backtest-result search DSL (B7)
- [ ] Performance profiling guide (B9)
- [ ] XTB adapter Phase-1 (SRS → SDS)

**Effort:** ~5 days  
**Owner:** Phase-8 team + operator  
**Output:** Operational tooling, XTB design approval

---

---

## Part F: Success Criteria for Phase 8 Gate

Phase 8 is "production hardening ready" when:

- [ ] All 25 coverage-gap modules ≥ 90%
- [ ] Multi-account drill passing (3 accounts, full cross-account risk)
- [ ] Operations.md v1.0 signed off + all 15 sections verified
- [ ] XTB adapter SDS/SDD approved (ready for Phase-9 implementation)
- [ ] Structured logging integrated into all alert paths
- [ ] Docker image scanned + reproducible build confirmed
- [ ] Traceability matrix shows 0 regressions from Phase-7 baseline

---

## Appendix: File Organization (What Exists Today)

**Documentation (May 22, 2026):**
```
Documentations/
├── Home.md                            ✅ Updated (CR status table current)
├── SRS.md                             ✅ Approved @ 7424909
├── SDS.md                             ✅ Approved @ 26ce913
├── SDD.md                             ✅ Approved @ 9ee11d5
├── Test-Plan.md                       ✅ Approved @ wiki 2127a35
├── Change-Requests.md                 ✅ 18 CRs tracked (15 DONE, 1 In-Progress, 2 proposed)
├── MVP-Roadmap.md                     ✅ All 6 items DONE
├── Quickstart.md                      ✅ New (MVP-6 outcome)
├── User-Manual.md                     ✅ v0.2 verified
├── Operations.md                      ⚠️  v0.1 draft (needs finalization post CR-001 Phase-B)
├── Operator-Research-Questions.md     ✅ Technical note
├── Validation.md                      ✅ Phase-7 summary
├── Traceability.md                    ✅ Auto-generated (508 REQs at TEST)
├── Feature-Gap-Analysis-2026-05-13.md ✅ Archival (early audit)
├── Feature-Gap-Analysis-2026-05-16.md ✅ Archival (3-day checkpoint)
└── Feature-Gap-Analysis-2026-05-22.md ✅ This document
```

**Code Status:**
```
trading_system/
├── main.py                         ✅ Config-driven CLI entry; report outputs
├── cli.py                          ✅ 4 subcommands (backtest, record-data, validate-config, status)
├── config/                         ✅ System / phases / risk / kill_switch / etc (23 configs)
├── models/                         ✅ 23 core domain entities (frozen dataclasses)
├── data/yfinance/                  ✅ CR-009 (cached, offline-fallback)
├── data/fundamentals/              ✅ CR-014 (CSV-seeded)
├── data/universes.py               ✅ CR-016 MVP-3 (eu-dividend-starter, cac40, etc)
├── tax/                            ✅ CR-002, CR-006, CR-011 (tax-loss harvest, FX, multi-account)
├── execution/                      ✅ LocalBrokerAdapter (deterministic mock)
├── backtesting/                    ✅ Monte Carlo (CR-007), walk-forward, injection schedule
├── portfolio/                      ✅ After-tax equity curve, attribution
├── phase_engine/                   ✅ 6-phase scaling
├── screener/                       ✅ EU dividend filter
├── strategies/                     ✅ Core + Tactical + Ensemble (Phase-6 risk-parity)
├── turbo_selector/                 ✅ 3-step pipeline (filter/score/select)
├── structured_products/            ✅ Decomposer, stress tests, regime gating
├── risk/                           ✅ Kill-switch integration, cross-account gate
├── safety/                         ✅ KS state machine, 3 states, recovery tokens
├── strategy_lab/                   ✅ 8-step meta-loop + hypothesis validator (CR-002)
├── regime/                         ✅ CR-013 (BULL/BEAR/SIDEWAYS/HIGH_VOL detector)
├── wealth_ops/                     ✅ tax_harvester, sector_rotator (CR-010), fx_hedger (CR-011)
├── accounts/                       ✅ CR-006 (foundation + runtime wiring DONE)
├── persistence/                    ✅ CR-008 (SQLite, 6 repositories)
├── analytics/                      ✅ CR-016 MVP-4 (report writers: CSV, HTML, JSON)
├── notifications/                  ✅ CR-001 (LocalLogChannel, EmailChannel, SlackChannel; approval gate)
├── webui/                          ✅ CR-004 (FastAPI, HTMX, SSE, async backtest jobs)
├── institutional/                  ✅ CR-012 (hedge overlay, index futures only)
└── __init__.py                     ✅ Result / Option unions
```

---

## Conclusion

**The trading-bot has achieved Phase-7 completion and is ready for operator use.** The 6 MVP-blocking gaps were all closed by May 17 (commit `73bd0cb`), enabling the 5-minute quickstart path. 

**Phase 8 is a 3-sprint hardening cycle (~18–22 days) focused on:**
1. **Coverage cleanup** (89% → 95% on financial logic)
2. **Operational maturity** (logging, token rotation, multi-account drills)
3. **Production readiness** (container security, broker adapter prep)

**Phase 9** opens the door to live-broker adapters, advanced features (grid search, paper/live split), and extended ecosystem support.

**Recommendation:** Proceed to Phase 8 Sprint-1 immediately; XTB adapter scoping can begin in parallel.

---

**Document Version:** 1.0 (May 22, 2026)  
**Next Review:** 2026-05-29 (post Sprint-1 checkpoint)  
**Owner:** Phase-8 team + Operator
