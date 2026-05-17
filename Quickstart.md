# Quickstart — 5 minutes from clone to first report

Five-minute path from a fresh clone to a working backtest report.
Everything else lives in [User-Manual](User-Manual); this page is for
the operator who wants to confirm the system runs *before* reading the
detailed manual.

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

## Next steps

- [User-Manual](User-Manual) — the deep dive (custom configs, all
  providers, multi-phase runs, persistence, registry promotion).
- [Operations](Operations) — what to monitor when the bot is running
  for real money.
- [MVP-Roadmap](MVP-Roadmap) — what's already in v1 and what's coming
  next.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `ModuleNotFoundError: matplotlib` | `pip install -e ".[reports]"` — the `reports` extra is opt-in |
| `command not found: trading-bot` | The venv isn't activated; or run via `.venv/bin/trading-bot` |
| `config: FAILED` | Check the path: `trading-bot validate-config --config-dir <path>` |
| Empty trades.csv | The mock provider's synthetic random walk doesn't trigger entries on the shipped strategy. Switch to `provider: yfinance` in `config/system.yaml` and populate the cache; see [User-Manual §4.2](User-Manual#yfinance-provider). |

For anything else, the operator-facing log lives at stderr; the
trading-engine error categories (`config:io:`, `config:schema:`,
`broker:rejected:`, `webui:report_io:`, …) document the failure mode
unambiguously.
