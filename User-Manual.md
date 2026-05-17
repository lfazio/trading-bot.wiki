# User Manual — Getting Started

**Status:** Draft (v0.1, 2026-05-17).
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
trade-approval gate for high-stakes proposals (CR-001 / REQ_F_NOT_004),
which is opt-in and defaults to a no-op below the configured
threshold.

---

## 2. Install

### 2.1 Prerequisites

- **Python 3.13 or newer.** The codebase uses `StrEnum`, `match`
  patterns, and `Result[T, E]` — older Python versions won't parse.
- **Git** (for cloning the repo + the wiki submodule).
- **~200 MB of disk** for the working tree + a few MB for the
  SQLite state DB once you start running backtests.
- **Optional:** the `[yfinance]` extra adds `pip install yfinance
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
source .venv/bin/activate
pip install -e .                 # core install
pip install -e ".[yfinance]"     # optional — real-data backtests
```

### 2.4 Verify the install

```bash
pytest -q                        # runs ~1600 tests in <30s
```

A clean install ends with `Pytest: 1608 passed` (or higher — the
test count grows). Any failure SHALL be investigated before going
further.

### 2.5 Validate the bundled config

```bash
python -m trading_system.config --validate-all -v
```

You should see:

```
validated: kill_switch.yaml, logging.yaml, meta_loop.yaml,
notifications.yaml, phases.yaml, quant.yaml, risk.yaml,
structured.yaml, system.yaml, tax.yaml, turbos.yaml
config: OK (11 files validated)
```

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

1. Loads `config/system.yaml` + `config/phases.yaml` +
   `config/risk.yaml`.
2. Configures structured logging (REQ_NF_LOG_001 — JSON lines to
   stderr).
3. Builds a 3-stock EU dividend universe (ASML / BNP / SAN) with
   hand-registered fundamentals on the deterministic
   `MockMarketDataProvider`.
4. Runs the screener → CoreStrategy → Backtest pipeline.
5. Prints an after-tax summary to stdout.

Expected stdout (numbers vary slightly with the seeded provider):

```
========================================================================
trading-bot demo run — phase 1
========================================================================
  starting capital     1000 EUR
  trades               2
  realized gross       45.30 EUR
  realized after tax   31.71 EUR
  dividends gross      18.20 EUR
  dividends after tax  12.74 EUR
  ...
  total return (net)   0.044
  max drawdown         0.012
```

Add `--with-slippage` to enable the Gaussian slippage model (the
default uses zero slippage for clean deterministic replay).

---

## 4. Configuration

All configuration lives under `config/` as YAML files. The C2
startup gate validates every file on launch (see §2.5).

| File | What it controls | Reference |
|---|---|---|
| `system.yaml` | Starting capital, currency, seed, broker selection | REQ_O_003 |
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

### 4.1 The most common change

Set the starting capital in `config/system.yaml`:

```yaml
system:
  starting_capital:
    amount: 5000
    currency: EUR
  seed: 42
  mode: backtest         # one of: backtest | live | paper

broker:
  adapter: local         # only "local" supported in v1
```

Any change requires a process restart — configs are loaded once at
startup and frozen for the lifetime of the process (REQ_SDS_INT_004).

### 4.2 Bounds checking

The phase ladder uses your starting capital + injected capital to
auto-detect the active phase (Phase 1 ≤ 3000, Phase 2 ≤ 10000, …
Phase 6 > 1M EUR). The auto-detection is deterministic and
configurable in `phases.yaml`.

### 4.3 Phase 1 defaults

In Phase 1 the bot avoids turbos entirely (`turbo_exposure_max =
0`), takes at most 4 trades per month, and caps drawdown at 15%.
These defaults are tuned for a capital-builder profile (REQ_F_CAP_006).

---

## 5. Real-data backtests

The default demo uses the deterministic `MockMarketDataProvider`
for replay determinism. To run against real historical data:

### 5.1 Install the yfinance extra

```bash
pip install -e ".[yfinance]"
```

### 5.2 Record a cache

The yfinance adapter is **backtest-only** and **cache-first** (REQ_F_DAT_004
/ REQ_NF_DAT_001). The recorder script fetches once and persists
the bars to `var/cache/yfinance/`:

```bash
python tools/yfinance_recorder.py \
    --symbols ASML.AS BNP.PA SAN.PA \
    --timeframe 1d \
    --start 2023-01-01 \
    --end   2025-12-31
```

The recorder writes JSON Lines fixtures; backtests then read from
the cache deterministically.

### 5.3 Run the backtest with the cached data

The runtime auto-selects the yfinance provider when
`config/system.yaml`'s `data.provider` is set to `yfinance` (Phase
B wiring — until then the demo uses Mock by default; the unit tests
verify the yfinance path end-to-end).

### 5.4 Why a cache?

`yfinance` data revisions can change historical bars after the
fact (adjusted-close re-splits, retroactive dividend corrections).
The cache locks the bars at the moment of recording so a backtest
replayed six months later sees the same numbers (REQ_NF_DAT_001).

---

## 6. Understanding output

### 6.1 Demo stdout (human-readable summary)

The `--print-summary` flag (default on) emits the after-tax summary
shown in §3. Every figure is in your `config/system.yaml`'s base
currency.

### 6.2 Structured logs (JSON lines, stderr)

The C3 structured logger emits one JSON line per significant event
to stderr in this shape:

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

### 6.3 Persistence (SQLite)

The system writes durable state to `var/state.sqlite` via the
CR-008 persistence layer:

- `portfolio_equity_points` — the equity curve.
- `kill_switch_snapshots` — one row per KS state transition.
- `backtest_results` — every archived run.
- `registry_entries` — strategy candidates (validated + experimental).
- `regime_transitions` — confirmed regime shifts.

The schema is SHA-locked + idempotent (REQ_F_PER_004). Query
directly with `sqlite3 var/state.sqlite`.

### 6.4 Backtest result archive

Every `Backtest.run()` invocation archives its result through
`BacktestResultRepository` (REQ_F_PER_007). Two runs against the
same `(strategy_sha, config_hash, seed)` round-trip
bit-identically (REQ_NF_PER_001). Use the archive to compare
strategy versions:

```python
from trading_system.persistence.connection import Connection
from trading_system.persistence.repositories.backtest import (
    BacktestResultRepository,
)

conn = Connection.open("var/state.sqlite").unwrap()
repo = BacktestResultRepository(conn=conn)
result = repo.lookup(
    strategy_sha="abc123",
    config_hash="def456",
    seed=42,
).unwrap()
```

### 6.5 Traceability report

After any code change:

```bash
python tools/traceability-report.py
```

Generates `docs/traceability.csv` + `Documentations/Traceability.md`
showing every requirement's status (SRS → SDS → SDD → TP → CODE →
TEST). The `--check` mode is the CI gate (exits non-zero on drift).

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

Generate one:

```python
from datetime import UTC, datetime
from trading_system.accounts.token_verifier import (
    AccountScopedTokenVerifier,
    HOUSEHOLD_CLAIM,
)
import os

secret = os.environ["OPERATOR_TOKEN_SECRET"].encode("utf-8")
verifier = AccountScopedTokenVerifier(secret=secret, ttl_seconds=300)
token = verifier.issue(account_id="default", now=datetime.now(UTC))
```

The default TTL is 5 minutes. See [Operations](Operations) §6 for
token rotation + loss-handling procedures.

### 9.2 Web UI (CR-004)

The Phase A web UI ships:

- A read endpoint: `GET /accounts/<aid>/live-state` (household
  auth required).
- A mutation endpoint: `POST /strategies/<sid>/promote` (per-account
  auth required; idempotent on `Idempotency-Key` header).

Start the server (Phase A — single-thread, ephemeral port):

```python
from trading_system.webui import Router, Route, WebUIServer
# ... register routes ...
srv = WebUIServer(router=router, host="127.0.0.1", port=8080)
srv.start()
```

Phase B wires concrete read endpoints (financial summary,
strategy registry, backtest archive, ImprovementReport history),
the async backtest invocation queue, and the SPA bundle.

---

## 10. Troubleshooting

### 10.1 `pytest` fails on first install

Typical causes:
- **Wrong Python version.** `python3.13 --version` SHALL print
  3.13.x or higher.
- **Missing yfinance extra.** Most tests don't need it, but a few
  end-to-end integration tests do — install with `pip install -e
  ".[yfinance]"` if you see `ModuleNotFoundError: yfinance`.
- **Stale `var/state.sqlite`.** Some tests use `tmp_path` fixtures
  so this shouldn't matter, but if you see SQLite errors, remove
  `var/state.sqlite` and re-run.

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

### 10.3 The demo runs but the summary is empty

The screener filters by yield (3-7%), payout (<70%), FCF (>0), and
debt/equity (<1.5). With the synthetic 3-stock universe, all three
pass. If you're using a custom universe, check that the fundamentals
satisfy these defaults (REQ_F_SCR_001).

### 10.4 Backtest results don't match between runs

Determinism failure is a defect. Check:
- **Same seed.** `config/system.yaml`'s `seed` field is the master
  seed; the strategy + RNG inherit from it.
- **Same data.** A yfinance cache miss-and-refresh would produce
  different bars; the cache is the system of record (REQ_NF_DAT_001).
- **No wallclock leak.** The `EventClock` is the deterministic
  clock; production code SHALL NOT call `datetime.now()`. Tests
  using `WallClock` are marked `@pytest.mark.wallclock` and excluded
  from the default CI run.

### 10.5 KS trips unexpectedly

See [Operations](Operations) §3 (trigger taxonomy) + §4 (recovery
procedure). Read the latest snapshot:

```sql
sqlite3 var/state.sqlite \
  "SELECT * FROM kill_switch_snapshots ORDER BY at DESC LIMIT 1;"
```

### 10.6 Where logs go

By default structured logs go to **stderr** in JSON-line format.
Set `config/logging.yaml`'s `file_path` to also write to a file
sink (Phase A wires stderr only; file sink lands with the
live-deployment hardening sub-CR — see SDD §12).

### 10.7 Performance

The deterministic mock-provider path runs at ≥10 000 ticks/s on a
single core (REQ_SDD_PER_004). If you see slower throughput,
profile with `cProfile`:

```bash
python -m cProfile -o profile.out -m trading_system.main \
    --start 2026-01-01 --end 2026-04-01
python -c "import pstats; pstats.Stats('profile.out').sort_stats('cumtime').print_stats(20)"
```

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

---

## 12. Common commands cheat sheet

```bash
# Run the demo end-to-end.
python -m trading_system.main

# Validate every YAML in ./config/.
python -m trading_system.config --validate-all -v

# Regenerate the traceability matrix.
python tools/traceability-report.py

# CI-equivalent: validate the matrix didn't drift.
python tools/traceability-report.py --check

# Run the full test suite.
pytest -q

# Run a focused test slice.
pytest tests/accounts/ -q

# Lint + type-check (project standards).
ruff check trading_system/ tests/
mypy trading_system/ tests/

# Record real historical data for backtests.
python tools/yfinance_recorder.py \
    --symbols ASML.AS BNP.PA \
    --start 2023-01-01 --end 2025-12-31

# Generate an operator token (interactive Python).
python -c "
from datetime import UTC, datetime
from trading_system.accounts.token_verifier import AccountScopedTokenVerifier
import os
v = AccountScopedTokenVerifier(secret=os.environ['OPERATOR_TOKEN_SECRET'].encode('utf-8'))
print(v.issue(account_id='default', now=datetime.now(UTC)))
"

# Inspect persistence state.
sqlite3 var/state.sqlite '.tables'
sqlite3 var/state.sqlite "SELECT * FROM kill_switch_snapshots LIMIT 5;"
```

---

## 13. Feedback

This is a v0.1 draft alongside the CR-001 + CR-004 Phase A
implementations. If something here is wrong or unclear, file
an issue against the wiki — the `Documentations/` submodule is
the source of truth and the main repo's `README.md` references
it explicitly.

Per CLAUDE.md, design changes go through the CR cascade
(`Documentations/Change-Requests.md`); this manual lives outside
the design surface, so corrections + clarifications can land
directly without restarting any lifecycle phase.

---

**End of User Manual v0.1.**
