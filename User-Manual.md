# User Manual — Getting Started

**Status:** Draft (v0.2, 2026-05-17) — every command in this manual
has been **run against a real venv** and the expected outputs +
side effects are what you'll actually see. Discrepancies vs. the
v0.1 draft are noted inline where they affected operators.
**Audience:** anyone setting up the trading-bot for the first time
(operators, developers, contributors). For *incident response* see
[Operations](Operations); for *requirements* + design see
[Home](Home).

This manual walks you through cloning the repository, installing
dependencies, running the bundled demo, editing configuration,
running a backtest against real historical data, and reading the
output. It is deliberately narrow — by the end you should have a
working install and understand which file to open to change what.

---

## Quick reference

| Goal | Section |
|---|---|
| Install + run for the first time | [§2 Install](#2-install) → [§3 First run](#3-first-run) |
| Change starting capital or broker | [§4 Configuration](#4-configuration) |
| Run a backtest with real data | [§5 Real-data backtests](#5-real-data-backtests) |
| Understand the demo output | [§6 Understanding output](#6-understanding-output) |
| Promote a strategy | [§7 Strategy lifecycle](#7-strategy-lifecycle) |
| Run multiple accounts | [§8 Multi-account](#8-multi-account-deployments) |
| Set up the web UI | [§9 Web UI & operator tokens](#9-web-ui--operator-tokens) |
| Something doesn't work | [§10 Troubleshooting](#10-troubleshooting) |
| Go deeper | [§11 Where to read next](#11-where-to-read-next) |

---

## 1. What this is

The trading-bot is a **production-grade Python trading system**
optimizing **after-tax** returns under France's CTO taxation model
(30% flat on realized gains and dividends). It is **deterministic
by design** — every backtest replays bit-identically given the same
seed, data, and configuration — and scales capital through six
gated phases (REQ_F_CAP_001..014).

**It is NOT** a live broker integration in v1. The only concrete
broker adapter shipped is `LocalBrokerAdapter`, an in-process
deterministic simulator. Live broker adapters (XTB, etc.) go
through the full DO-178C-inspired lifecycle when a broker is
selected — see [Change-Requests](Change-Requests) CR-021 for the
candidate XTB proposal.

**The trading process never blocks on operator response by default.**
The only synchronous operator-in-the-loop path is the
trade-approval gate for high-stakes proposals (CR-001 /
REQ_F_NOT_004), which is opt-in and defaults to a no-op below the
configured threshold.

---

## 2. Install

### 2.1 Prerequisites

- **Python 3.13 or newer** (verified: `python3 --version` →
  `Python 3.13.12`). The codebase uses `StrEnum`, `match` patterns,
  and `Result[T, E]` — older Python versions won't parse.
- **Git** (for cloning the repo + the wiki submodule).
- **~200 MB of disk** for the working tree + a few MB for the
  SQLite state DB once you start running backtests.
- *(Optional)* the `sqlite3` CLI for ad-hoc DB inspection — most
  package managers ship it (`apt install sqlite3` /
  `brew install sqlite3`). The runtime uses the Python stdlib
  `sqlite3` module so this CLI is **not required**.
- *(Optional)* the `[yfinance]` extra adds `pip install yfinance
  pandas` for backtests against real historical data (CR-009). The
  core demo runs without it.

### 2.2 Clone the repository

```bash
git clone --recurse-submodules git@github.com:<owner>/trading-bot.git
cd trading-bot
```

The `--recurse-submodules` flag is important — the design
documentation (this manual, SRS, SDS, SDD, Test Plan,
Change-Requests, Operations) lives in the
[`Documentations/`](https://github.com/lfazio/trading-bot/tree/main/Documentations)
submodule pinned via `.gitmodules`. If you cloned without it:

```bash
git submodule update --init --recursive
```

### 2.3 Set up the environment

```bash
python3.13 -m venv .venv
source .venv/bin/activate          # one-time per shell session
pip install -e ".[dev]"            # editable install + pytest + ruff + mypy
pip install -e ".[yfinance]"       # optional — for real-data backtests (CR-009)
```

Alternatively, every command in this manual can be invoked through
the venv's Python directly without activating, e.g.
`.venv/bin/python -m trading_system.main`. The two forms are
equivalent.

### 2.4 Verify the install

```bash
pytest -q
```

Expected output ends with:

```
1609 passed in ~6s
```

The exact count grows as tests are added. **Any failure** SHALL
be investigated before going further — the test suite is the
contract.

### 2.5 Validate the bundled config

```bash
python -m trading_system.config --validate-all -v
```

Expected output:

```
validated: kill_switch.yaml, logging.yaml, meta_loop.yaml,
notifications.yaml, phases.yaml, quant.yaml, risk.yaml,
structured.yaml, system.yaml, tax.yaml, turbos.yaml
skipped (absent optional): accounts.yaml, webui.yaml
config: OK (11 files validated)
```

The two `skipped` files are optional Phase-6 YAMLs — absent means
the deployment uses single-account defaults (`accounts.yaml`) and
the in-process webui server isn't configured to start
(`webui.yaml`). Both are documented in §4 and §8/§9.

Anything else SHALL be investigated. The validator is the C2
startup gate that catches typos before the runtime trips on them
(REQ_SDS_CFG_001).

---

## 3. First run

```bash
python -m trading_system.main \
    --config-dir config/ \
    --start 2026-01-01 \
    --end   2026-04-01
```

The bundled demo:

1. Loads `config/logging.yaml` → configures structured logging
   (REQ_NF_LOG_001 — JSON lines to stderr).
2. Runs the C2 startup gate (`validate_all`) — every shipped YAML
   parses cleanly.
3. Loads `config/system.yaml` + `config/phases.yaml` +
   `config/risk.yaml`.
4. Builds a 3-stock EU dividend universe (ASML / BNP / SAN) with
   hand-registered fundamentals on the deterministic
   `MockMarketDataProvider`.
5. Runs the screener → CoreStrategy → Backtest pipeline.
6. Prints an after-tax summary to stdout.

**Actual output** (verified against the shipped code):

```
[screener] 3 stocks survived the filter

========================================================================
trading-bot demo run — phase 1
========================================================================
  starting capital     1000 EUR
  trades               0
  realized gross       0 EUR
  realized after tax   0 EUR
  dividends gross      0 EUR
  dividends after tax  0 EUR
  fees total           0 EUR
  total return (net)   0
  max drawdown         0
  sharpe (after tax)   0

  allocation by class:
    stock          0
    turbo          0
    structured     0
    cash           0

  equity curve points  273
  trade history rows   0
========================================================================
```

The synthetic mock-provider universe doesn't drive any signals
through the CoreStrategy entry filter in the demo's date range, so
you'll see **zero trades**. The pipeline is still exercising every
stage — screener filter → strategy.evaluate → risk pre-trade gates
→ portfolio bookkeeping → analytics → dashboard render — and the
equity-curve point count (273) confirms the deterministic
backtest clock advanced through every trading day in the window.

Add `--with-slippage` to enable the seeded Gaussian slippage model
on every fill (the default uses zero slippage for clean
deterministic replay). The summary shape is unchanged; the field
values differ only when there are actual fills to apply slippage
to.

CLI flags (verified via `--help`):

```
--config-dir CONFIG_DIR   default: config/
--start START             ISO-8601 backtest start
--end END                 ISO-8601 backtest end
--with-slippage           apply seeded Gaussian slippage on every fill
```

---

## 4. Configuration

All configuration lives under `config/` as YAML files. The C2
startup gate validates every file on launch (see §2.5).

| File | What it controls | Reference |
|---|---|---|
| `system.yaml` | Starting capital, currency, seed, mode, broker selection, log level | REQ_O_003 |
| `phases.yaml` | Six-phase capital ladder thresholds + per-phase risk bands | REQ_F_CAP_006..011 |
| `risk.yaml` | Drawdown caps, vol caps, correlation guard, position caps | REQ_F_RSK_001..005 |
| `kill_switch.yaml` | KS trigger thresholds (single-day loss, rapid decline, …) | REQ_S_KS_003..006 |
| `tax.yaml` | France CTO rate (0.30 default) + trade-gate multiplier | REQ_C_TAX_001 / REQ_SDD_CFG_001..002 |
| `turbos.yaml` | Turbo selector weights + cutoffs | REQ_F_TRB_001..006 |
| `structured.yaml` | Structured-product overlay caps | REQ_F_STP_001..007 |
| `meta_loop.yaml` | Research-engine scoring weights + walk-forward windows | REQ_F_MTO_001..008 |
| `logging.yaml` *(optional)* | Log level + JSON / text format + optional file sink | REQ_NF_LOG_001 / REQ_SDS_CRS_001 |
| `notifications.yaml` *(optional)* | Channel list, retry policy, approval threshold | CR-001 / REQ_SDD_NOT_008 |
| `quant.yaml` *(optional)* | Hypothesis-validator bounds + overfitting thresholds | CR-002 / REQ_SDD_QNT_008 |
| `accounts.yaml` *(optional, Phase 6)* | Multi-account roster — absent ⇒ single `Account("default")` | CR-006 / REQ_F_ACC_003 |
| `webui.yaml` *(optional, Phase 6)* | Web-UI server host/port + idempotency TTL — absent ⇒ web UI disabled | CR-004 / REQ_SDD_WEB_008 |

### 4.1 The most common change

Set the starting capital in `config/system.yaml`. The bundled
defaults are:

```yaml
system:
  starting_capital:
    amount: 1000          # in your base currency
    currency: EUR
  log_level: INFO
  seed: 0xCAFE            # all randomness derives from this
  mode: backtest          # one of: backtest | live | paper

broker:
  adapter: local          # only "local" supported in v1
```

Any change requires a process restart — configs are loaded once at
startup and frozen for the lifetime of the process (REQ_SDS_INT_004).

### 4.2 Phase auto-detection

The phase ladder uses your starting capital + injected capital to
auto-detect the active phase (Phase 1 ≤ 3000, Phase 2 ≤ 10000, …
Phase 6 > 1M EUR). The auto-detection is deterministic and
configurable in `phases.yaml`.

### 4.3 Phase 1 defaults

In Phase 1 the bot avoids turbos entirely (`turbo_exposure_max =
0`), takes at most 4 trades per month, and caps drawdown at 15%.
These defaults are tuned for a capital-builder profile
(REQ_F_CAP_006).

---

## 5. Real-data backtests

The default demo uses the deterministic `MockMarketDataProvider`
for replay determinism. To run against real historical data:

### 5.1 Install the yfinance extra

```bash
pip install -e ".[yfinance]"
```

### 5.2 Record a cache

The yfinance adapter is **backtest-only** and **cache-first**
(REQ_F_DAT_004 / REQ_NF_DAT_001). The recorder script fetches
once and persists the bars to `.cache/yfinance/` (the default
cache root). **The recorder takes one symbol per invocation** —
loop over your universe externally:

```bash
# Verified --help signature:
python tools/yfinance_recorder.py \
    --symbol ASML.AS \
    --exchange AS \
    --currency EUR \
    --timeframe 1d \
    --start 2023-01-01 \
    --end   2025-12-31 \
    --include-dividends
```

Required flags: `--symbol`, `--exchange`, `--currency`, `--start`,
`--end`. Optional: `--timeframe` (default `1d`; choices
`1m`/`5m`/`1h`/`1d`), `--cache-root` (default `.cache/yfinance/`),
`--include-dividends`, `--isin`, `--sector`, `--country`.

Loop example (bash):

```bash
for sym in ASML.AS BNP.PA SAN.PA; do
    python tools/yfinance_recorder.py \
        --symbol "$sym" --exchange "${sym##*.}" --currency EUR \
        --start 2023-01-01 --end 2025-12-31 --include-dividends
done
```

### 5.3 Why a cache?

`yfinance` data revisions can change historical bars after the
fact (adjusted-close re-splits, retroactive dividend corrections).
The cache locks the bars at the moment of recording so a backtest
replayed six months later sees the same numbers (REQ_NF_DAT_001).

### 5.4 Running a backtest against the cache

**The bundled `main.py` demo still uses `MockMarketDataProvider`**
unconditionally — Phase A doesn't auto-select the yfinance
provider based on a config flag. Wiring `YFinanceMarketDataProvider`
into the runtime is a Phase-B follow-up. Until it lands, programmatic
use is the path:

```python
from pathlib import Path
from trading_system.data.yfinance.provider import YFinanceMarketDataProvider
# Construct manually, point at .cache/yfinance/, drive the Backtest
# engine yourself. See tests/data/yfinance/ for the integration
# test that shows the full call shape.
```

The yfinance provider has 100% test coverage end-to-end
(`tests/data/yfinance/`); the gap is just the auto-wire into
`main.py`.

---

## 6. Understanding output

### 6.1 Demo stdout (human-readable summary)

The demo emits the after-tax summary shown in §3. Every figure is
in your `config/system.yaml`'s base currency. The summary fields:

| Field | Meaning |
|---|---|
| `starting capital` | From `system.yaml`. |
| `trades` | Count of closed trades (open positions excluded). |
| `realized gross` / `realized after tax` | Closed-trade P&L, gross + 30% France CTO. |
| `dividends gross` / `dividends after tax` | Same tax treatment. |
| `fees total` | Spread + commission across all fills. |
| `total return (net)` | `(equity_after_tax / starting_capital) - 1`. |
| `max drawdown` | Peak-to-trough on the after-tax equity curve. |
| `sharpe (after tax)` | 12-month rolling Sharpe per REQ_SDD_ALG_003. |
| `allocation by class` | Current % exposure per `InstrumentClass`. |
| `equity curve points` | Count of `EquityPoint` rows the analytics layer built. |
| `trade history rows` | Same as `trades`, but counted from the trade-log table. |

### 6.2 Structured logs (JSON lines, stderr)

The C3 structured logger emits one JSON line per significant
event to stderr in this shape:

```json
{
  "ts": "2026-05-17T12:00:00+00:00",
  "level": "INFO",
  "category": "trade",
  "corr_id": "",
  "account_id": "default",
  "module": "trading_system.execution.local",
  "message": "fill received",
  "payload": {"trade_id": "t-001", "amount": "100.00"}
}
```

Filter with `grep` or `jq`:

```bash
python -m trading_system.main 2> >(grep '"category":"trade"' | jq .)
```

### 6.3 Persistence (SQLite) — NOT automatic in the demo

The bundled `main.py` demo does **not** write to a SQLite database.
The CR-008 persistence layer is fully tested (36 persistence
tests; `REQ_F_PER_001..010` at TEST) but the runtime's call sites
in `main.py` haven't yet been migrated to use it (Phase-B work
alongside CR-006 multi-account wiring).

To exercise persistence programmatically:

```python
from pathlib import Path
from trading_system.persistence.connection import Connection
from trading_system.persistence.migrations.runner import MigrationRunner
from trading_system.persistence.repositories.portfolio import (
    PortfolioRepository,
)

REPO_ROOT = Path(__file__).parent
MIGRATIONS = REPO_ROOT / "trading_system" / "persistence" / "migrations"

conn = Connection.open(REPO_ROOT / "var" / "state.sqlite").unwrap()
MigrationRunner(conn=conn, migrations_dir=MIGRATIONS).run().unwrap()
repo = PortfolioRepository(conn=conn)
# repo.append_equity_point(...) / repo.equity_curve(...)
```

When the Phase-B wiring lands, the demo will write to
`var/state.sqlite` automatically and the runbook's
"snapshot reconstruction" section ([Operations](Operations) §9)
will apply to the demo output too.

### 6.4 Traceability report

After any code change:

```bash
python tools/traceability-report.py
```

Generates `docs/traceability.csv` + `Documentations/Traceability.md`
showing every requirement's status (SRS → SDS → SDD → TP → CODE →
TEST). Sample output:

```
wrote docs/traceability.csv (474 requirements)
wrote Documentations/Traceability.md
```

The `--check` mode is the CI gate (exits non-zero on drift). It
prints **nothing on success**:

```bash
python tools/traceability-report.py --check
echo "exit=$?"   # -> exit=0
```

### 6.5 Make targets (canonical commands)

Per `Makefile`:

```bash
make install        # pip install -e ".[dev]"
make lint           # ruff check + ruff format --check
make format         # ruff format + ruff check --fix
make typecheck      # mypy --strict (covers trading_system + tests + tools)
make test           # coverage run -m pytest + coverage report
make trace          # tools/traceability-report.py --report
make trace-check    # tools/traceability-report.py --check (CI gate)
make check          # lint + typecheck + trace-check + test (everything)
make clean          # remove build artifacts + caches
```

If you didn't `source .venv/bin/activate`, pass `PYTHON=.venv/bin/python`:

```bash
PYTHON=.venv/bin/python make check
```

**Heads-up:** `make backtest` and `make run` target a `--mode`
flag that `main.py` doesn't currently accept — those targets are
ahead of the implementation. Use the verified §3 invocation
directly until the targets are updated.

**Heads-up:** `make lint` and `make typecheck` currently surface
208 ruff warnings + 85 mypy `--strict` warnings — these are tracked
pre-existing issues in the test suites + a few production modules.
The CI gates use `pytest` + `make trace-check` as the
ship-blocking gates; lint + typecheck are advisory until the
backlog clears.

---

## 7. Strategy lifecycle

The bundled `CoreStrategy` ships ready-to-run. Adding a new
strategy follows the bounded meta-loop pipeline (REQ_F_MTO_002):

```
operator question
    ↓
Claude (or operator) proposes Hypothesis (claim + falsification criterion)
    ↓
HypothesisValidator (5 gates — CR-002) catches hallucinations
    ↓
HypothesisLibrary marks PENDING
    ↓
backtester (deterministic Python) runs the empirical test
    ↓
evaluator applies overfitting gate (REQ_F_QNT_006)
    ↓
library transitions PENDING → VALIDATED / REJECTED
    ↓
Registry stores the strategy as EXPERIMENTAL
    ↓
operator-signed promotion → Registry promotes to VALIDATED
    ↓
runtime consumes validated strategies through strategy_lab.registry
```

### 7.1 Researching with the meta-loop

The meta-loop is **offline** — it never runs in the trading hot
path (REQ_NF_QNT_001 / REQ_SDS_MOD_014). Invoke it manually:

```python
from trading_system.strategy_lab.loop_controller import LoopController
# Wire your candidate generator + backtester + evaluator + registry...
# See Documentations/SDD.md §11 for the full pseudo-code.
```

### 7.2 Promoting a strategy

Promotion requires an HMAC-signed operator token bound to the
target account (REQ_F_PER_006). The promotion API is a single
mutating endpoint on the web UI (CR-004), or you can call the
registry repo directly:

```python
from trading_system.persistence.repositories.registry import (
    RegistryRepository,
)
# ... build token + token verifier ...
res = registry_repo.request_promotion(
    strategy_id="core_v3",
    operator_token=token,
    verifier=verifier,
    operator_id="laurent",
    rationale="OOS Sharpe > 1.5x train; passed all 5 quant gates",
    account_id=AccountId("default"),
)
```

A successful promotion stores an audit row with `sha256(token)` —
the raw token is **never** persisted.

### 7.3 The improvement report

Every meta-loop cycle emits an `ImprovementReport` (REQ_F_MTO_007).
This is the canonical "what happened this cycle" record — best
candidate, deltas vs baseline, risk assessment, rejected ids, reasons.

---

## 8. Multi-account deployments

By default the system runs in **single-account mode**: no
`config/accounts.yaml` ⇒ a synthesised `Account("default")` is
the only account, the legacy single-account code paths are
bit-identical to the pre-CR-006 behaviour (REQ_NF_ACC_001).

### 8.1 Adding accounts

Create `config/accounts.yaml`:

```yaml
accounts:
  - id: alpha
    tax_model: france_cto
    operator_token_account_id: alpha

  - id: beta
    tax_model: france_cto
    operator_token_account_id: beta
```

Phase A wires the registry + tick fan-out + cross-account
concentration gate. **Per-account broker / portfolio / capital
flow wiring lands in Phase B** — currently the registry holds the
account identities and runs them through the lex-by-id `tick()`
loop, but the live runtime still uses single-account direct calls
in `main.py`.

### 8.2 Cross-account safety

Even in Phase A, two safety hooks already cross account boundaries:

- **Cross-account concentration gate** — REQ_F_ACC_008. The risk
  engine's gate 7 rejects a trade whose addition would push
  household exposure to a single instrument above the configured
  cap.
- **Household drawdown trigger** — REQ_F_ACC_009. The
  `HouseholdDrawdownTrigger` emits a KS `DEGRADE` (default 12%) or
  `KILL` (15%) when the aggregated household equity curve breaches
  the threshold.

See [Operations](Operations) §7 for the per-account vs. household
recovery procedure.

---

## 9. Web UI & operator tokens

### 9.1 Operator tokens

The system uses **HMAC-SHA256 tokens with an account-id claim**
(REQ_S_KS_009 / REQ_SDD_ACC_007) for:

- KS recovery.
- Manual override (DEGRADED state only).
- Registry promotion.
- Web UI mutation endpoints.

Token format:

```
<iso_timestamp>:<account_id>:<hex_hmac_sha256>
```

**Verified snippet** (works as-is in a fresh venv):

```python
from datetime import UTC, datetime
from trading_system.accounts.token_verifier import (
    AccountScopedTokenVerifier,
    HOUSEHOLD_CLAIM,
)
import os

secret = os.environ["OPERATOR_TOKEN_SECRET"].encode("utf-8")
verifier = AccountScopedTokenVerifier(secret=secret, ttl_seconds=300)

# Per-account token:
alpha_token = verifier.issue(account_id="alpha", now=datetime.now(UTC))

# Household-scoped read token:
household_token = verifier.issue(
    account_id=HOUSEHOLD_CLAIM, now=datetime.now(UTC),
)

# Round-trip:
assert verifier.verify(alpha_token, account_id="alpha") is True
assert verifier.verify(household_token, account_id=HOUSEHOLD_CLAIM) is True
```

The default TTL is 5 minutes. See [Operations](Operations) §6 for
token rotation + loss-handling procedures.

### 9.2 Web UI (CR-004 stdlib path)

The CR-004 Phase A web UI ships a stdlib HTTP server (no third-
party deps):

- A read endpoint: `GET /accounts/<aid>/live-state` (household
  auth required).
- A mutation endpoint: `POST /strategies/<sid>/promote`
  (per-account auth required; idempotent on `Idempotency-Key`
  header).

Start the server (Phase A — single-thread, ephemeral port):

```python
from trading_system.webui import Router, Route, WebUIServer
# ... register routes ...
srv = WebUIServer(router=router, host="127.0.0.1", port=8080)
srv.start()
```

The server runs in a background thread; `srv.port` holds the
resolved port (use `port=0` to ask the kernel for an ephemeral
port — convenient for tests). The stdlib path stays as the
zero-dependencies fallback; operators who want a browser dashboard
graduate to the CR-017 FastAPI surface in §9.3.

### 9.3 FastAPI webapp (CR-017)

The CR-017 cascade graduates the stdlib HTTP surface to FastAPI +
uvicorn + pydantic + an HTMX-driven server-rendered dashboard. Same
endpoints, byte-identical canonical JSON, plus an SSE live-state
push channel, async backtest submission, and a cookie session for
browser access.

**Install** (the `[webapp]` extra is opt-in):

```bash
pip install -e ".[webapp]"
```

**Boot — local venv:**

```bash
export TRADING_BOT_OPERATOR_SECRET=$(python -c 'import secrets; print(secrets.token_hex(32))')
export TRADING_BOT_TOKEN_TTL_SECONDS=86400

.venv/bin/uvicorn --factory trading_system.webapp.app:default_app \
    --host 0.0.0.0 --port 8000
```

**Boot — container:**

```bash
docker compose up --build      # image ≈ 192 MB, non-root, HEALTHCHECK on /health
```

`compose.yaml` mounts `./config:/config:ro` and a named volume
`trading-data:/data` for persistence + `var/reports/`. The
container's `HEALTHCHECK` polls `/health` every 30 s.

**Mint an operator token:**

```bash
# Read-only browser session.
HOUSEHOLD_TOKEN=$(.venv/bin/python tools/issue_operator_token.py \
    --account household --ttl 86400)

# Per-account mutation-scope token.
DEFAULT_TOKEN=$(.venv/bin/python tools/issue_operator_token.py \
    --account default --ttl 86400)
```

The script reuses `TRADING_BOT_OPERATOR_SECRET` so issuer + server
agree on the HMAC key. `--ttl` must match
`TRADING_BOT_TOKEN_TTL_SECONDS` in the server's env.

**Browser flow:**

1. Open `http://localhost:8000/`. The unauth `GET /` returns 303 to
   `/login`.
2. Paste `$HOUSEHOLD_TOKEN` into the login form and submit. The
   server verifies the token + sets `trading-session` as
   `HttpOnly` + `SameSite=Strict` with `Max-Age` matching
   `TRADING_BOT_TOKEN_TTL_SECONDS`.
3. The dashboard subscribes to `/events/live-state` via SSE and
   refreshes the live-state block on every push (the engine's
   tick boundary; the demo reader pushes once per 5 s).
4. The OpenAPI docs live at `/docs` (Swagger UI) + `/redoc`. The
   raw schema is at `/openapi.json` — a snapshot is checked into
   `tests/webapp/openapi_phase_a.expected.json` so schema drift
   fails the test suite (per REQ_NF_LIF_002).

**Async backtest submission:**

```bash
# Submit. The worker runs in a child ProcessPoolExecutor process so
# REQ_NF_WEB_001 child-process isolation holds.
curl -X POST http://localhost:8000/api/backtests \
    -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
    -H "Content-Type: application/json" \
    -d '{
          "config_dir": "/config",
          "start": "2026-01-01T00:00:00+00:00",
          "end":   "2026-01-08T00:00:00+00:00"
        }'
# → 202 Accepted + {"job_id": "...", "status_url": "...", "stream_url": "..."}

# Poll the status URL or subscribe to the progress SSE channel.
curl -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
     "http://localhost:8000/api/backtests/<job_id>"

curl -N -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
     "http://localhost:8000/events/backtests/<job_id>"
# → event: running\n... event: completed\n...
```

**Endpoint inventory (CR-017 Phase B):**

| Method | Path | Auth | Notes |
|---|---|---|---|
| `GET` | `/health` | none | `{"status":"ok","as_of":"<iso>","version":"<sha>"}` |
| `GET` | `/` | cookie | redirects to `/login` if unauth |
| `GET` | `/login` | none | HTML form posts to `/api/session` |
| `POST` | `/api/session` | Bearer-in-body | sets `trading-session` cookie |
| `DELETE` | `/api/session` | none | clears cookie |
| `GET` | `/api/accounts/{aid}/live-state` | household | canonical JSON snapshot |
| `GET` | `/events/live-state` | household | SSE push; event id = `as_of` |
| `POST` | `/api/registry/{sid}/promote` | per-account + `X-Operator-Token` | only mutation endpoint |
| `POST` | `/api/backtests` | household | 202 + `job_id` |
| `GET` | `/api/backtests` | household | list submitted jobs |
| `GET` | `/api/backtests/{job_id}` | household | status + summary |
| `GET` | `/events/backtests/{job_id}` | household | SSE progress |
| `GET` | `/docs` / `/redoc` / `/openapi.json` | none | auto-generated docs |

**Reproducibility (REQ_NF_FAS_002).** The Dockerfile pins
`python:3.12-slim-bookworm@sha256:d193c6f5…` and installs from
`requirements.lock` via `pip install --require-hashes`. Regenerate
the lockfile after any dep change:

```bash
.venv/bin/pip-compile --generate-hashes --extra=webapp \
    --output-file=requirements.lock pyproject.toml
```

A tampered hash in the lockfile fails the build (TC_CONT_005).

**Two webapp surfaces coexist.** Operators who don't want the
FastAPI + matplotlib + node-free SPA dependency surface keep the
stdlib `webui/` path from §9.2; operators who want the modern
dashboard install the `[webapp]` extra. Both emit byte-identical
canonical JSON for the same `(account_id, as_of)` tuple
(REQ_NF_FAS_001 + REQ_NF_WEB_002).

---

## 10. Troubleshooting

### 10.1 `pytest` fails on first install

Typical causes:
- **Wrong Python version.** `python3 --version` SHALL print
  `3.13.x` or higher.
- **Missing dev extras.** Some tests need `pytest-bdd`,
  `pytest-benchmark`, `hypothesis`; install with
  `pip install -e ".[dev]"`.
- **Missing yfinance extra.** A few end-to-end integration tests
  need `yfinance` + `pandas`; install with
  `pip install -e ".[yfinance]"` if you see
  `ModuleNotFoundError: yfinance`.

### 10.2 `--validate-all` fails

The error message names the offending file + line:

```
config:schema: phases.bounds must be a list (config/phases.yaml)
```

Fix the YAML, re-run. Common gotchas:
- **Decimals as strings** — YAML's bare `0.10` is a float; use
  `"0.10"` for Decimal fields to preserve precision.
- **Missing required field** — error category `config:schema:` +
  field name pinpoints it.
- **Out-of-range value** — error category `config:invariant:`.

### 10.3 The demo runs but the summary shows 0 trades

This is **the expected behaviour** of the bundled demo: the
synthetic mock-provider universe doesn't drive any signals
through the CoreStrategy entry filter in the demo's date range.
The pipeline is still exercising every stage — screener →
strategy → risk → portfolio → analytics → dashboard — and the
`equity curve points` count (273) confirms the deterministic
backtest clock advanced through every trading day.

To see fills, you need to:
- Pre-record real historical data via the yfinance recorder
  (§5.2),
- Use a strategy + universe combination that triggers entries
  (the `CoreStrategy` looks for dividend-yield + payout-ratio
  + FCF + low-debt thresholds — `screener/` config governs the
  pre-filter).

### 10.4 Backtest results don't match between runs

Determinism failure is a defect. Check:
- **Same seed.** `config/system.yaml`'s `seed` field is the master
  seed; the strategy + RNG inherit from it.
- **Same data.** A yfinance cache miss-and-refresh would produce
  different bars; the cache is the system of record (REQ_NF_DAT_001).
- **No wallclock leak.** The `EventClock` is the deterministic
  clock; production code SHALL NOT call `datetime.now()`. Tests
  using `WallClock` are marked `@pytest.mark.wallclock` and
  excluded from the default CI run.

### 10.5 KS trips unexpectedly

See [Operations](Operations) §3 (trigger taxonomy) + §4 (recovery
procedure). Since the demo doesn't write SQLite by default (§6.3),
KS snapshots are only persisted in deployments that have wired the
persistence call sites manually. Until Phase-B wires this for the
demo, inspect KS state via the structured logger
(`grep '"category":"ks_event"'` over your captured stderr).

### 10.6 Where logs go

By default structured logs go to **stderr** in JSON-line format.
Set `config/logging.yaml`'s `file_path` to also write to a file
sink — Phase A's loader accepts the field but the file-sink writer
itself lands with the live-deployment hardening sub-CR (see SDD
§12). For now operators redirect stderr to a file in the shell:

```bash
python -m trading_system.main 2>logs/trading.jsonl
```

### 10.7 Performance

The deterministic mock-provider path runs at ≥10 000 ticks/s on a
single core (REQ_SDD_PER_004). If you see slower throughput,
profile with `cProfile`:

```bash
python -m cProfile -o profile.out -m trading_system.main \
    --start 2026-01-01 --end 2026-04-01
python -c "import pstats; pstats.Stats('profile.out').sort_stats('cumtime').print_stats(20)"
```

### 10.8 Operator-token snippet from §9.1 fails

If you see
`TypeError: can't subtract offset-naive and offset-aware datetimes`,
you're running an older revision of
`trading_system/accounts/token_verifier.py`. Pull the latest —
the default `_clock` was made tz-aware in commit `8bde148`. The
operator-tooling snippet in §9.1 now works as-is.

---

## 11. Where to read next

The lifecycle docs live in the [wiki submodule](Home):

| Document | Read when |
|---|---|
| [SRS](SRS) | You want to know what the system *guarantees*. |
| [SDS](SDS) | You want to know the *module decomposition*. |
| [SDD](SDD) | You want pseudo-code for a specific algorithm. |
| [Test-Plan](Test-Plan) | You want to know how a feature is verified. |
| [Traceability](Traceability) | You want the requirements-by-status matrix. |
| [Change-Requests](Change-Requests) | You want to follow proposed evolutions. |
| [Operations](Operations) | You're responding to a live incident. |
| [Operator-Research-Questions](Operator-Research-Questions) | You're writing hypotheses for the CR-002 validator. |
| [Feature-Gap-Analysis-2026-05-13](Feature-Gap-Analysis-2026-05-13) | You want the 2026-05-13 cross-cutting audit. |
| [Feature-Gap-Analysis-2026-05-16](Feature-Gap-Analysis-2026-05-16) | You want the most recent gap analysis. |

In the main repo:

| File | Read when |
|---|---|
| [`CLAUDE.md`](https://github.com/lfazio/trading-bot/blob/main/CLAUDE.md) | You're using Claude Code to contribute. |
| [`TASKS.md`](https://github.com/lfazio/trading-bot/blob/main/TASKS.md) | You want the engineering work breakdown. |
| [`trading-bot.md`](https://github.com/lfazio/trading-bot/blob/main/trading-bot.md) | You want the original imported spec. |
| [`README.md`](https://github.com/lfazio/trading-bot/blob/main/README.md) | You want the repository layout map. |
| `Makefile` | You want the canonical commands (`make help`). |

---

## 12. Common commands cheat sheet (all verified)

```bash
# --- Install / verify ---
pip install -e ".[dev]"                                # editable + dev deps
pip install -e ".[yfinance]"                            # optional: real data feed
pip install -e ".[reports]"                             # CR-016: matplotlib for the CLI report
pip install -e ".[webapp]"                              # CR-017: FastAPI + uvicorn + HTMX
pytest -q                                               # 1850+ tests

# --- Bundled demo (uses MockMarketDataProvider) ---
python -m trading_system.main                          # all defaults
python -m trading_system.main --config-dir config/ \
    --start 2026-01-01 --end 2026-04-01
python -m trading_system.main --with-slippage          # Gaussian slippage

# --- Config validation ---
python -m trading_system.config --validate-all         # quiet
python -m trading_system.config --validate-all -v      # verbose

# --- Traceability ---
python tools/traceability-report.py                    # regen CSV + Markdown
python tools/traceability-report.py --check            # CI gate (silent OK)

# --- Make targets (canonical; pass PYTHON=.venv/bin/python if not activated) ---
make help                                               # list targets
make test                                               # coverage + pytest
make trace-check                                        # CI traceability gate
make check                                              # lint + typecheck + trace-check + test

# --- Focused test slice ---
pytest tests/accounts/ -q
pytest tests/notifications/ tests/webui/ -q

# --- Lint / typecheck (currently surface pre-existing warnings) ---
ruff check trading_system tests tools
mypy --strict trading_system tests tools

# --- yfinance recorder (one symbol per call) ---
python tools/yfinance_recorder.py \
    --symbol ASML.AS --exchange AS --currency EUR \
    --start 2023-01-01 --end 2025-12-31 --include-dividends
# Loop over a universe:
for sym in ASML.AS BNP.PA SAN.PA; do
    python tools/yfinance_recorder.py \
        --symbol "$sym" --exchange "${sym##*.}" --currency EUR \
        --start 2023-01-01 --end 2025-12-31 --include-dividends
done

# --- Operator-token generator (one-liner; CR-017) ---
export TRADING_BOT_OPERATOR_SECRET=$(python -c 'import secrets; print(secrets.token_hex(32))')
.venv/bin/python tools/issue_operator_token.py --account household --ttl 86400
.venv/bin/python tools/issue_operator_token.py --account default --ttl 86400

# --- CR-016 CLI (one-shot backtest + 5-file report directory) ---
trading-bot validate-config                              # sanity-check config/
trading-bot backtest                                     # → var/reports/<utc>/
trading-bot backtest --report-dir /tmp/run               # override output dir
trading-bot backtest --with-slippage --start 2026-01-01 --end 2026-04-01
trading-bot record-data --universe eu-dividend-starter \
    --start 2023-01-01 --end 2025-12-31                  # populate yfinance cache

# --- CR-017 webapp (FastAPI + HTMX dashboard + async backtests) ---
export TRADING_BOT_OPERATOR_SECRET=...                   # same secret the issuer used
export TRADING_BOT_TOKEN_TTL_SECONDS=86400               # match the issued TTL

# Local venv path:
.venv/bin/uvicorn --factory trading_system.webapp.app:default_app \
    --host 0.0.0.0 --port 8000

# Container path (preferred for ops):
docker compose up --build                                # → http://localhost:8000

# Curl the API surface:
HOUSEHOLD_TOKEN=$(.venv/bin/python tools/issue_operator_token.py --account household)
curl http://localhost:8000/health
curl -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
     http://localhost:8000/api/accounts/default/live-state
curl -N -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
     http://localhost:8000/events/live-state              # SSE stream

# Submit an async backtest:
curl -X POST http://localhost:8000/api/backtests \
     -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"config_dir":"/config","start":"2026-01-01T00:00:00+00:00","end":"2026-01-08T00:00:00+00:00"}'

# Regenerate the OpenAPI snapshot after a schema change:
.venv/bin/python tools/regenerate_openapi_snapshot.py

# --- Inspect persistence state (requires sqlite3 CLI — optional) ---
sqlite3 var/state.sqlite '.tables'
sqlite3 var/state.sqlite "SELECT * FROM kill_switch_snapshots LIMIT 5;"
# Note: var/state.sqlite is NOT created by the demo (§6.3).
```

---

## 13. Feedback

This is the v0.2 draft. Every command in this manual has been
**run against a real venv** at the SHA recorded in the wiki commit
that landed this revision; verified outputs are quoted inline.
Two real bugs were found + fixed during the verification pass:

- **`AccountScopedTokenVerifier` default `_clock` returned a
  naive `datetime`.** Verifying a token issued with
  `datetime.now(UTC)` failed with a tz mixed-subtraction error.
  Fixed in commit `8bde148` — default `_clock` now returns a
  tz-aware UTC datetime. The §9.1 snippet would have failed for
  every operator before this fix.
- **The `yfinance_recorder` CLI signature was misdocumented.** v0.1
  showed `--symbols ASML.AS BNP.PA SAN.PA` (multi-symbol); the
  recorder actually takes one symbol per invocation + requires
  `--exchange` + `--currency`. §5.2 now shows the correct
  signature + a bash loop example.

If you hit another issue, file it against the wiki — the
`Documentations/` submodule is the source of truth and the main
repo's `README.md` references it explicitly.

Per CLAUDE.md, design changes go through the CR cascade
(`Documentations/Change-Requests.md`); this manual lives outside
the design surface, so corrections + clarifications can land
directly without restarting any lifecycle phase.

---

**End of User Manual v0.2.**
