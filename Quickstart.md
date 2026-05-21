# Quickstart — 5 minutes from clone to first report (or browser dashboard)

Five-minute path from a fresh clone to a working backtest report,
**or** to a browser dashboard you can poke. Everything else lives in
[User-Manual](User-Manual); this page is for the operator who wants
to confirm the system runs *before* reading the detailed manual.

Pick a path:

- **CLI path** — `pip install` + `trading-bot backtest` → report
  directory under `var/reports/`. Best for batch + automation.
- **Browser path** — `docker compose up` → log in at
  `http://localhost:8000/` → live-state dashboard + async
  backtest submission. Best for interactive review.

Both paths are CR-017 Phase B (2026-05-17). The CLI path needs only
the `[reports]` extra; the browser path needs the `[webapp]` extra
or the bundled container.

## What you get

A `trading-bot` console script that emits a 5-file report directory
into `var/reports/<utc-timestamp>/`:

| File | Content |
|---|---|
| `trades.csv` | Every executed trade, chronological |
| `equity-curve.html` | Static HTML viewer (no JS, no network) |
| `equity-curve.png` | Standalone PNG of the after-tax equity curve |
| `summary.json` | Machine-readable run summary |
| `manifest.json` | Config hash + seed + window + data-provider + PNG sha-256 |

## Three commands

```bash
git clone --recurse-submodules <repo-url> trading-bot
cd trading-bot

python -m venv .venv && source .venv/bin/activate
pip install -e ".[reports]"

trading-bot backtest
```

That's it. A run completes in seconds against the in-process mock
provider; switching to the bundled offline yfinance fixtures is a
one-line config change covered in [User-Manual §4](User-Manual#data-providers).

## See the expected output before running

`var/reports/2024-baseline/` is a **pre-recorded** report shipped in the
repo. Open `var/reports/2024-baseline/equity-curve.html` in any browser
to see the report shape before installing or running anything. It is
generated from the bundled offline fixtures (3 EU dividend stocks,
2024 weekday closes) via:

```bash
.venv/bin/python tools/generate_baseline_report.py
```

The script is deterministic (no network, no clock, no env reads) — a
re-run lands identical artefacts modulo matplotlib pixel-level drift
on different matplotlib versions. The manifest records the PNG
SHA-256 so byte-level integrity is verifiable per `REQ_NF_RPT_001`.

## The three subcommands

```bash
trading-bot validate-config       # Sanity-check config/ before a run
trading-bot backtest              # Run the default deterministic backtest
trading-bot record-data --help    # Populate the yfinance cache offline
```

Every subcommand takes `--help` and exits with code 0 on success / 1
on a categorised error / 2 on bad argparse.

## Browser path — webapp + dashboard

`pip install -e ".[webapp]"` (or `docker compose up`) boots a
FastAPI surface on port 8000 with an HTMX dashboard, SSE-pushed
live state, and async backtest submission.

### Step 1 — mint a secret + an operator token

```bash
# 32-byte hex secret — keep this out of git (see .gitignore).
export TRADING_BOT_OPERATOR_SECRET=$(python -c 'import secrets; print(secrets.token_hex(32))')
export TRADING_BOT_TOKEN_TTL_SECONDS=86400

# Issue an operator token bound to TRADING_BOT_OPERATOR_SECRET.
HOUSEHOLD_TOKEN=$(.venv/bin/python tools/issue_operator_token.py --account household --ttl 86400)
echo "$HOUSEHOLD_TOKEN"
```

Repeat with `--account default` for a mutation-scope token.

### Step 2 — boot the webapp

**Local venv path:**

```bash
pip install -e ".[webapp]"
.venv/bin/uvicorn --factory trading_system.webapp.app:default_app --host 0.0.0.0 --port 8000
```

**Container path:**

```bash
docker compose up --build
# image ≈ 192 MB, multi-stage, non-root, HEALTHCHECK on /health
```

### Step 3 — log in from the browser

1. Open `http://localhost:8000/`.
2. The dashboard route redirects to `/login` because no cookie is set.
3. Paste the `$HOUSEHOLD_TOKEN` into the form, click **log in**.
4. The server verifies the token + sets a `trading-session` cookie
   (`HttpOnly` + `SameSite=Strict`). The browser navigates to `/`.
5. The dashboard subscribes to `/events/live-state` via SSE and
   updates as the engine ticks.

The cookie is per-browser-session; click **log out** in the nav to
clear it. Tokens expire after `TRADING_BOT_TOKEN_TTL_SECONDS`.

### Step 4 — submit an async backtest

From the OpenAPI page at `http://localhost:8000/docs` (auto-generated):

```bash
curl -X POST http://localhost:8000/api/backtests \
  -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"config_dir":"/config","start":"2026-01-01T00:00:00+00:00","end":"2026-01-08T00:00:00+00:00"}'
# → 202 Accepted + {"job_id": "...", "status_url": "...", "stream_url": "..."}

# Poll the status endpoint:
curl -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
     "http://localhost:8000/api/backtests/<job_id>"
# → {"status":"completed","summary":{"trades_count":"0","final_equity_after_tax":"1000",...}}

# Or subscribe to progress via SSE:
curl -N -H "Authorization: Bearer $HOUSEHOLD_TOKEN" \
     "http://localhost:8000/events/backtests/<job_id>"
```

Jobs run in a child `ProcessPoolExecutor` so a worker crash doesn't
touch the FastAPI worker.

### Step 5 — attach the dashboard to real runtime state

By default the webapp boots with an *empty* `RuntimeStateBag` —
the dashboard reports Phase 1, KS ACTIVE, zero positions, and an
equity figure pulled from the `TRADING_BOT_STARTING_CAPITAL`
environment variable (defaults to `0`). That's intentional: a
fresh webapp deployment honestly shows "no trading process
attached" instead of fabricated numbers.

To wire the dashboard to a live trading process, the operator
builds a populated bag and re-creates the app from a tiny wiring
script:

```python
# trading_system_wiring.py — operator-supplied entry point
from fastapi import FastAPI
from trading_system.accounts.token_verifier import AccountScopedTokenVerifier
from trading_system.webapp import WebappState, create_app
from trading_system.webapp.job_queue import InProcessJobQueue
from trading_system.webapp.state_readers import (
    RuntimeLiveStateReader,
    RuntimeStateBag,
)

# Construct the live trading instances (Portfolio, StateManager,
# PhaseEngine) however your deployment does — typically a small
# bootstrap that loads config and assembles the engine.
from my_deployment import build_trading_runtime

def app() -> FastAPI:
    runtime = build_trading_runtime()  # returns (portfolio, safety, phase_engine, secret)
    bag = RuntimeStateBag(
        portfolio=runtime.portfolio,    # any object with .equity_after_tax() + .positions()
        safety=runtime.safety,          # any object with .state: KillSwitchState
        phase_engine=runtime.phase,     # any object with .current() -> Phase
    )
    return create_app(WebappState(
        token_verifier=AccountScopedTokenVerifier(secret=runtime.secret.encode(), ttl_seconds=3600),
        live_state_reader=RuntimeLiveStateReader(bag=bag, tick_seconds=5.0),
        job_queue=InProcessJobQueue(workers=2),
    ))
```

Boot with: `uvicorn --factory trading_system_wiring:app`. The
dashboard's stat grid + SSE stream now reflect whatever the
Portfolio / StateManager / PhaseEngine report at request time;
the trading loop can mutate those objects in the same process
(or across a shared SQLite database via the CR-008 repositories)
without restarting the webapp.

The bag's view fields are typed against
``PortfolioStateView`` / ``SafetyStateView`` / ``PhaseStateView``
Protocols — any object satisfying the method signatures works
(no inheritance required), so production wiring stays free of
imports on the webapp package.

### Webapp endpoint inventory

| Method | Path | Auth | Notes |
|---|---|---|---|
| `GET` | `/health` | none | container HEALTHCHECK target |
| `GET` | `/` | cookie | redirects to `/login` if unauth |
| `GET` | `/login` | none | HTML form posts to `/api/session` |
| `POST` | `/api/session` | Bearer-in-body | sets `trading-session` cookie |
| `DELETE` | `/api/session` | none | clears the cookie |
| `GET` | `/api/accounts/{aid}/live-state` | household | one-shot snapshot |
| `GET` | `/events/live-state` | household | SSE push, event id = `as_of` |
| `POST` | `/api/registry/{sid}/promote` | per-account + `X-Operator-Token` | only mutation |
| `POST` | `/api/backtests` | household | 202 + `job_id` |
| `GET` | `/api/backtests` | household | list submitted jobs |
| `GET` | `/api/backtests/{job_id}` | household | status + summary |
| `GET` | `/events/backtests/{job_id}` | household | SSE progress |
| `GET` | `/docs` / `/redoc` / `/openapi.json` | none | auto-generated docs |

## Next steps

- [User-Manual](User-Manual) — the deep dive (custom configs, all
  providers, multi-phase runs, persistence, registry promotion).
- [Operations](Operations) — what to monitor when the bot is running
  for real money.
- [MVP-Roadmap](MVP-Roadmap) — what's already in v1 and what's coming
  next.

## Troubleshooting

### CLI

| Symptom | Fix |
|---|---|
| `ModuleNotFoundError: matplotlib` | `pip install -e ".[reports]"` — the `reports` extra is opt-in |
| `command not found: trading-bot` | The venv isn't activated; or run via `.venv/bin/trading-bot` |
| `config: FAILED` | Check the path: `trading-bot validate-config --config-dir <path>` |
| Empty trades.csv | The mock provider's synthetic random walk doesn't trigger entries on the shipped strategy. Switch to `provider: yfinance` in `config/system.yaml` and populate the cache; see [User-Manual §4.2](User-Manual#yfinance-provider). |

### Webapp / browser

| Symptom | Fix |
|---|---|
| `webapp:missing_operator_secret` at boot | Export `TRADING_BOT_OPERATOR_SECRET` before starting uvicorn / docker. Generate one with `python -c 'import secrets; print(secrets.token_hex(32))'`. |
| `registry:token_invalid` on every request | Token expired or signed with a different secret. Mint a fresh one via `tools/issue_operator_token.py` (uses `TRADING_BOT_OPERATOR_SECRET`). Confirm `TRADING_BOT_TOKEN_TTL_SECONDS` matches between issuer and server. |
| Browser bounces between `/` and `/login` | The cookie was set with `Secure` but the connection is plain HTTP. Set `secure=False` in `routers/api/session.py:open_session` for local dev, or run behind TLS in production. |
| `webapp:reader_missing` on live-state | The deployment wired a verifier but no `LiveStateReader`. `default_app()` ships a demo reader; custom factories must populate `WebappState.live_state_reader`. |
| Container image > 200 MB | The `[reports]` extra is in the Dockerfile builder. Phase A intentionally drops it (matplotlib + pandas ≈ 188 MB). |
| `pip install --require-hashes` fails | The lockfile was generated under a different Python version. Regenerate via `.venv/bin/pip-compile --generate-hashes --extra=webapp pyproject.toml`. |

For anything else, the operator-facing log lives at stderr; the
trading-engine error categories (`config:io:`, `config:schema:`,
`broker:rejected:`, `webui:report_io:`, …) document the failure mode
unambiguously.
