# MVP Roadmap — from "1609 tests pass" to "operator can use it"

**Date:** 2026-05-17
**Status:** Proposal for operator review.
**Author:** Claude Code on behalf of Laurent Fazio.
**Trigger:** Running every command in the user manual surfaced a
core problem — the system is engineering-complete (1609 tests pass,
474 REQs tracked, full DO-178C cascade) but **operationally
unusable**. This document is the proposal for what to fix and in
what order.

---

## 1. Honest assessment — what's broken today

After running every command in [User-Manual](User-Manual) against
a real venv, the path from `git clone` to "I see a meaningful
backtest" is broken at multiple steps:

| What an operator wants | What actually happens |
|---|---|
| Install + run the demo | ✅ Works. Output: `0 trades, 3 stocks survived`. |
| Get real historical data | ❌ `python tools/yfinance_recorder.py --symbol ASML.AS --exchange AS --currency EUR --start 2023-01-01 --end 2025-12-31` failed in the user's env with `curl: (7) Failed to connect to fc.yahoo.com`. Recorder requires network access; no offline-bundled fixture path. |
| Loop over a universe | ❌ Recorder takes ONE symbol per invocation. Multi-symbol requires a bash loop the operator wires themselves. |
| Curated starter universe | ❌ None bundled. Operator has to know EU dividend tickers off the top of their head. |
| Run a backtest against the recorded cache | ❌ `main.py` always uses `MockMarketDataProvider`. No config field selects yfinance. The recorder is useless to the bundled demo. |
| Adjust strategy thresholds without editing code | ❌ `CoreStrategy` parameters are hardcoded. No `strategies.yaml`. |
| See actionable output (CSV trade log, equity curve chart) | ❌ Demo prints a stdout summary. No CSV, no chart, no JSON for tooling integration. |
| Persist state across runs | ❌ Demo doesn't write `var/state.sqlite` despite CR-008 being shipped. Persistence call sites haven't been wired into `main.py`. |
| Promote a strategy | ❌ Requires writing a Python snippet that constructs a Connection + RegistryRepository + token. No CLI subcommand. |
| See live state in a browser | ❌ Web UI Phase A ships 2 endpoints + a Router + a server; nothing in `main.py` starts it. |
| Catch a config typo at startup | ✅ Works (`make validate-all`). |
| Determinism, audit, kill switch, multi-account safety | ✅ Architecturally sound but unreachable through anything other than direct Python use. |

**Verdict:** what's shipped is a **library** (excellent: 474 REQs,
1609 tests, full lifecycle documented) but **not a usable
application**. The gap between the two is roughly **7–10 days of
focused, non-architectural plumbing work**.

There's also a real bug surfaced during the verification pass:
`AccountScopedTokenVerifier`'s default `_clock` returned a naive
`datetime`, so the user-manual snippet for issuing an operator
token crashed. **Fixed in commit `8bde148`.** The class of bug —
"documented operator-facing snippet has never actually been run by
anyone" — is symptomatic of the broader unusability and motivates
this roadmap.

---

## 2. MVP definition

An **MVP** here means: an operator who has never seen the code can
run the following sequence in under 5 minutes and learn something
useful:

```bash
git clone --recurse-submodules <repo>
cd trading-bot
make install
trading-bot backtest --universe eu-dividend-starter \
                     --start 2023-01-01 --end 2025-12-31
open var/reports/<latest>/equity-curve.html
cat var/reports/<latest>/trades.csv
```

Output: a backtest against **real historical data** (bundled,
offline) for a **curated 10-stock universe**, producing a **CSV
trade log**, an **equity-curve chart**, and a **summary JSON**.
No Python required, no manual data fetching, no editing
`main.py`.

This is the minimum bar for "this is software you can use", not
"this is software you can study".

---

## 3. Critical path to MVP-v1

Six items, ordered by dependency. Total effort estimate: **6–8
days** of focused work.

### MVP-1 — Bundled offline fixtures (1 day)

**Problem:** the yfinance recorder requires network. Air-gapped
hosts and first-time evaluators can't run a real-data backtest at
all. The recorder also produces opaque errors when the network is
down (the failure quoted above is a `curl: (7)` message in the
middle of an otherwise-quiet recorder).

**Solution:** check 10–15 EU dividend tickers' worth of `1d` bars
+ dividend history into the repo under
`data/yfinance-fixtures/<symbol>/<timeframe>.jsonl`. The
`YFinanceCache` already reads JSON Lines fixtures (the unit tests
use this path). Wire the runtime to fall back to the bundled
fixture root when `--cache-root` isn't set + the operator's
cache is empty.

**Deliverables:**
- `data/yfinance-fixtures/{ASML.AS,BNP.PA,SAN.PA,...}/1d.jsonl`
- `data/yfinance-fixtures/{...}/dividends.jsonl` per symbol
- `tools/yfinance_recorder.py --use-bundled-fixtures` flag (skips
  network entirely; copies fixtures into the cache).

**REQ refs:** none new; uses the existing REQ_F_DAT_004 cache
contract.

### MVP-2 — `main.py` consumes a config-driven data provider (1 day)

**Problem:** `main.py` hardcodes `MockMarketDataProvider`. Even if
the operator records yfinance data, the bundled demo ignores it.

**Solution:** add a `data:` section to `config/system.yaml`:

```yaml
data:
  provider: yfinance              # one of: mock | yfinance
  cache_root: .cache/yfinance/    # for yfinance only
  bundled_fixtures: true          # fall back to data/yfinance-fixtures/
```

`trading_system/config/system.py` parses this; `main.py` constructs
the right provider via a small factory.

**Deliverables:**
- `SystemConfig.data: DataProviderConfig` field.
- `trading_system/main.py` factory selecting the provider.
- Integration test running the demo against the bundled
  fixtures end-to-end.

**REQ refs:** REQ_O_003 (configured at startup).

### MVP-3 — Bundled universe presets (0.5 day)

**Problem:** the recorder + the demo both need a list of
`(symbol, exchange, isin, sector, country)` rows. Today the
operator types these by hand into bash loops.

**Solution:** check curated universe YAMLs into the repo:

- `data/universes/eu-dividend-starter.yaml` — 10 stocks
  (ASML / BNP / SAN / TotalEnergies / Unilever / Nestlé / Roche /
  Novartis / LVMH / L'Oréal)
- `data/universes/cac40.yaml` — 40 stocks
- `data/universes/eu-aristocrats.yaml` — 30+ stocks with ≥10y of
  dividend history

Each YAML lists rows compatible with the existing `Stock`
constructor + the recorder's CLI.

**Deliverables:**
- Three universe YAMLs.
- `trading_system/data/universes.py` loader + frozen `Universe`
  dataclass.
- `tools/yfinance_recorder.py --universe <name>` reads the
  preset + loops internally.

**REQ refs:** none new.

### MVP-4 — Actionable output artifacts (2 days)

**Problem:** the demo prints a stdout summary. Operators want:
- A **CSV of every fill** for spreadsheet import.
- An **equity-curve chart** for visual inspection.
- A **summary JSON** for tooling integration (Streamlit, Grafana,
  etc.).

**Solution:** add `trading_system/analytics/report.py` that takes
a `BacktestResult` + emits a report directory:

```
var/reports/2026-05-17T12-00-00/
├── trades.csv             # date, symbol, side, qty, price, fees, pnl_gross, pnl_net
├── equity-curve.html      # static HTML wrapping a matplotlib PNG
├── equity-curve.png       # for embedding in emails
├── summary.json           # the dashboard payload (machine-readable)
└── manifest.json          # run metadata (config_hash, seed, timestamps)
```

The HTML is a single static file with the PNG embedded base64 —
no JavaScript dependencies, opens in any browser. matplotlib is
already in the `dev` extra (transitively via `pandas`).

**Deliverables:**
- `analytics/report.py` with `write_report(result, out_dir)`.
- `--report-dir var/reports/<timestamp>/` flag on `main.py`.
- Integration test writing a fresh report + asserting the four
  files exist + the manifest's `config_hash` is stable.

**REQ refs:** new — proposed `REQ_F_RPT_001..003` (CR-016
follow-up; see §5).

### MVP-5 — `trading-bot` CLI entry point (1 day)

**Problem:** `python -m trading_system.main --start ... --end ...`
is the only entry. Operators expect a `trading-bot` command with
subcommands.

**Solution:** entry point in `pyproject.toml`:

```toml
[project.scripts]
trading-bot = "trading_system.cli:main"
```

`trading_system/cli.py` is an `argparse` dispatcher with three
subcommands:

| Subcommand | Purpose |
|---|---|
| `backtest --universe <name> --start <iso> --end <iso>` | The MVP path — bundled fixtures, default report dir. |
| `record-data --universe <name> --start <iso> --end <iso>` | Loops the yfinance recorder over a universe. |
| `validate-config` | Existing `python -m trading_system.config --validate-all`. |
| `status` *(stretch)* | Print KS state + recent snapshot id (requires MVP-6). |

**Deliverables:**
- `trading_system/cli.py` with argparse subcommands.
- `[project.scripts]` in `pyproject.toml`.
- Tests for each subcommand's happy path + bad-args path.

**REQ refs:** new — proposed `REQ_O_004` (operator CLI entry).

### MVP-6 — Quickstart guide replacing the install marathon (0.5 day)

**Problem:** the current User-Manual gets operators to ~30 minutes
of reading + setup. MVP needs a 5-minute path.

**Solution:** add `Documentations/Quickstart.md`:

```
1. pip install trading-bot              (or pip install -e ".[dev]")
2. trading-bot backtest --universe eu-dividend-starter
3. open var/reports/<latest>/equity-curve.html
```

Three lines. Everything else stays in User-Manual.md for the
operator who wants to go deeper. The quickstart page links to
the manual + Operations.md for what's next.

**Deliverables:**
- `Documentations/Quickstart.md` (~50 lines).
- Home.md link.
- A pre-recorded `var/reports/2024-baseline/` shipped in the
  repo so the operator can see the expected output shape before
  running anything.

**REQ refs:** none new.

---

## 4. Dependency map

```
MVP-1 (bundled fixtures) ──┐
                           ├─► MVP-2 (config-driven provider) ──┐
MVP-3 (universes) ─────────┘                                    ├─► MVP-4 (report artifacts)
                                                                │
MVP-3 (universes) ─────────────────────────────────────────────►├─► MVP-5 (CLI entry)
                                                                │
                                              MVP-4 (artifacts) │
                                                                │
                                                                └─► MVP-6 (Quickstart)
```

Items 1, 2, 3 can run in parallel. Items 4 + 5 can run in parallel
once 1+2+3 land. Item 6 closes the loop. Realistic calendar at one
focused developer's pace: **5 working days** with parallelism, **8
working days** serialised.

---

## 5. Post-MVP — what comes after

The following items are NOT MVP-blocking but are the natural next
steps once MVP-v1 ships. Each was identified during the User-Manual
verification pass + the prior Phase-6 Phase-B audit
([Feature-Gap-Analysis-2026-05-16](Feature-Gap-Analysis-2026-05-16)).

### MVP-v2 — operator workflows (5–7 days)

- **CR-006 runtime wiring** (~3 days): `main.py` consumes
  `AccountRegistry`; per-account tax dispatch; household drawdown
  subscriber; persistence call-site account_id threading.
  Until this lands the demo is single-account-only at runtime.
- **CR-008 persistence wired into main.py** (~1 day): every run
  appends equity points + trade rows; `var/state.sqlite` becomes
  the system of record. The `trading-bot status` subcommand (MVP-5
  stretch) becomes useful.
- **CR-004 webui brought up by default** (~2 days): `trading-bot
  serve` runs the HTTP API + a minimal SPA. Wire the 4 remaining
  read endpoints (summary, registry, backtest archive, improvement
  reports). Now operators see live state in a browser.
- **CR-001 email channel** (~1 day): the `EmailNotificationChannel`
  ships behind the existing fan-out. KS events + summary digests
  reach the operator's inbox.

### MVP-v3 — research workflow (3–5 days)

- **CR-002 loop_controller step-0 hook**: drains PENDING hypotheses
  through the runner during meta-loop cycles.
- **`trading-bot strategy {list, promote, reject}` CLI**: HMAC-
  signed promotion without a Python snippet.
- **ImprovementReport.hypothesis_ids field** (REQ_F_QNT_005 — last
  CR-002 Phase B REQ at CODE).

### MVP-v4 — live deployment readiness (10–15 days)

- **Live broker adapter** (XTB candidate per CR-021 — operator
  decision pending): the only path from "deterministic simulator"
  to "real money". Full lifecycle cascade required.
- **CR-012 hedge overlay implementation**: REQ_F_HOV_* design
  cascade is done; code is Phase 6/7.
- **CR-007 Monte Carlo runner implementation**: same — design
  done; code is Phase 6/7. CR-012's overlay sizing consumes MC
  shock distributions as a follow-up sub-CR.
- **REQ_F_ACC_004 / REQ_F_ACC_006**: the last 2 ACC REQs still at
  CODE — per-account phase resolution + RiskConfig overlay
  enforcement. Both are blocked on the bigger Phase-B "main.py
  consumes the registry for tick fan-out" refactor.

### MVP-v6 — FastAPI webapp (~17 days; tracked as CR-017)

Once MVP-v1 ships the CLI + report artefacts AND CR-004 Phase B
fills the stdlib webui's concrete read endpoints + JobQueue +
persistence integration, the natural next step is graduating the
HTTP surface to a **professional webapp**: FastAPI + uvicorn +
pydantic on the backend; a SPA frontend (React + Vite + TanStack
Query — recommendation, see CR-017 §open question 1) on the
client.

- **Phase A (~7 days):** FastAPI app skeleton + `/health` + port
  the live-state read endpoint + port the registry-promotion
  mutation endpoint; OpenAPI auto-doc enabled; minimal placeholder
  frontend (single `index.html` linking the OpenAPI docs).
- **Phase B (~10 days):** Port the remaining Phase-B CR-004 read
  endpoints (financial summary, registry, backtest archive,
  ImprovementReport history); add a WebSocket / SSE live-state
  push channel; ship the React frontend with 4 pages (dashboard,
  equity-curve viewer, registry, backtests).

The stdlib webui (CR-004) stays as the no-dependencies fallback.
Operators choose at deploy time via `config/webapp.yaml`'s
`enabled: true` flag. `pip install trading-bot[webapp]` pulls in
the heavy dependencies; default install stays lean.

Tracked as **CR-017** in
[Change-Requests](Change-Requests#cr-017--fastapi-webapp-backend--frontend-post-mvp-6).
Five open questions for operator decision (frontend framework,
WebSocket vs SSE, auth scheme, dependency surface, Phase 7
hardening scope).

### MVP-v5 — production hardening (5–10 days)

- Web UI **child-process isolation** (REQ_NF_WEB_001 kill-the-webui
  drill).
- **Concrete `EmailNotificationChannel` + `WhatsAppNotificationChannel`**
  (REQ_F_NOT_002 / REQ_SDD_NOT_007).
- **`TradeApprovalAuditRepository` persistence** (CR-008
  follow-up + `0002_approvals.sql` migration).
- **`safety/` AnomalyAlert emitters in upstream subsystems**
  (REQ_F_NOT_007 / REQ_SDD_NOT_006).
- **REQ_NF_NOT_003 privacy invariant** cross-cutting verification.
- **`config/webui.yaml` typed loader** (REQ_SDD_WEB_008 — only
  Phase-A YAML still on shape-only validation).

---

## 6. What this proposal explicitly does NOT do

- **It does not advance Phase 6 gate readiness.** MVP-v1 is
  perpendicular to the gate criteria from
  [Feature-Gap-Analysis-2026-05-16](Feature-Gap-Analysis-2026-05-16).
  The gate is about "is the architecture good enough to ship to
  production"; MVP is about "is the UX good enough to use it at all".
- **It does not weaken any safety guarantee.** Every gate, every
  invariant, every audit hook stays exactly as designed. MVP-v1 is
  thin connective tissue — wiring + presets + artifacts — over
  the existing implementation.
- **It does not require any new lifecycle cascade.** Items 1–6
  reuse existing REQs. The two proposed new REQ ids
  (`REQ_F_RPT_001..003`, `REQ_O_004`) would land via small SRS /
  SDS / SDD / Test-Plan amendments (~2 days total cascade work);
  acceptable to fold into CR-016 (proposed new CR for this MVP
  effort).
- **It does not unblock CR-006 / CR-007 / CR-012 runtime wiring.**
  Those remain Phase B follow-ups. MVP-v1 keeps the
  single-account default path the demo already uses.

---

## 7. Recommendation

**Accept this roadmap as CR-016.** Sequence MVP-v1 first; ship
MVP-v2 / v3 / v4 / v5 in subsequent operator-approved batches.

Concrete next action if approved:

1. Open CR-016 in `Documentations/Change-Requests.md` ("MVP
   Hardening — operator-usable v1").
2. Land MVP-1 (bundled fixtures) first — it unblocks every later
   item AND fixes the immediate network-failure mode that
   surfaced this proposal.
3. Land MVP-2 + MVP-3 in parallel (config-driven provider +
   universe presets).
4. Land MVP-4 + MVP-5 in parallel (report artifacts + CLI entry).
5. Close with MVP-6 (Quickstart.md + the pre-recorded baseline
   report).

At the end the operator runs:

```
git clone --recurse-submodules <repo>
cd trading-bot
make install
trading-bot backtest --universe eu-dividend-starter \
                     --start 2023-01-01 --end 2025-12-31
open var/reports/<latest>/equity-curve.html
```

…and sees a real backtest in under 5 minutes.

That's MVP.

---

## 8. Open questions for the operator

1. **MVP-1 fixture data.** Are we OK checking ~15 MB of
   yfinance-derived JSON Lines into the repo? Alternative: host
   a CI-published artifact + a fetch step that doesn't go to
   Yahoo. Recommendation: **bundle the fixtures**. The
   licensing question (Yahoo TOS) is the only catch — bundled
   public market data is generally acceptable but worth a 5-minute
   review.

2. **MVP-3 universe scope.** Three universes feels right for v1
   (starter / CAC40 / EU aristocrats). Need operator input on the
   exact tickers — recommendations: lock the 10-ticker starter on
   well-known names (ASML / Nestlé / Roche / Novartis / Unilever
   / LVMH / TotalEnergies / Sanofi / Schneider / Air Liquide).

3. **MVP-4 chart aesthetics.** Plain matplotlib is the minimum.
   Operators may prefer a more polished chart (plotly?). For MVP-v1
   plain works; v2 can swap.

4. **MVP-5 CLI vs Make.** Both? The CLI is the new primary;
   `make` stays for engineers. Recommendation: **both**, with the
   Makefile delegating to the CLI for the user-facing commands.

5. **Live broker timeline.** MVP-v4 names XTB (CR-021 candidate);
   no firm decision in the wiki. Hold this decision until MVP-v1
   ships and operator has confidence the simulation is correct
   against real data.

---

**End of MVP Roadmap.**
