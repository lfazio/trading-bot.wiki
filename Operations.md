# Operator Runbook

**Status:** Draft (v0.1, 2026-05-17) — written alongside CR-001 +
CR-004 Phase A. Finalised after Phase B wires safety/alert_system.py
through `NotificationFanOut`, the webui ships its full route
catalogue, and CR-006 runtime wiring lands.

This is the operator-facing recovery + override reference for the
trading-bot. Read this **before** going live; consult the relevant
section during an incident.

REQ refs: `REQ_S_KS_001..012` (kill switch), `REQ_NF_AUD_001` (state
snapshots on every KS event), `REQ_S_KS_009` (manual recovery with
operator token), `REQ_F_ACC_009` (household drawdown trigger),
`REQ_F_PER_006` (HMAC-gated registry promotion), `REQ_NF_LIF_002`
(this file is a Phase-7 deliverable per CLAUDE.md).

---

## Quick reference

| Situation | Section |
|---|---|
| Bot just went DEGRADED — what now? | [§3 Trigger taxonomy](#3-trigger-taxonomy) |
| Bot is in KILL state | [§4 Recovery](#4-recovery-procedure) |
| Need to flip back to ACTIVE | [§4 Recovery](#4-recovery-procedure) |
| Need a manual override (DEGRADED only) | [§5 Manual override](#5-manual-override) |
| Operator token expired / lost | [§6 Operator tokens](#6-operator-token-management) |
| Multi-account incident scoping | [§7 Multi-account](#7-multi-account-recovery) |
| SQLite database is missing / corrupt | [§8 Persistence recovery](#8-persistence-recovery) |
| Need to restore from a snapshot | [§9 Snapshot recovery](#9-snapshot-recovery) |
| Broker rejection rate spiked | [§10 Common issues](#10-common-issues) |
| Emergency: kill everything NOW | [§11 Emergency stop](#11-emergency-stop) |

---

## 1. Overview

The trading-bot ships with a **non-bypassable kill switch** that
gates every order before it reaches the broker. Override priority
(per `CLAUDE.md`):

```
KillSwitch > RiskEngine > Strategy > Execution
```

When the kill switch trips, no module may submit orders until an
operator (you) explicitly approves recovery. The runbook below is
the procedure operators follow during incidents.

**The runbook never makes trade decisions.** Trading semantics live
in the deterministic Python engine; operator actions here are
limited to: confirming recovery, triggering a manual override (only
in DEGRADED state), promoting validated strategies, and restoring
state from backups.

---

## 2. Kill switch state machine

The kill switch carries one of three states:

```
                ┌──────────┐
        ┌──────►│  ACTIVE  │
        │       └────┬─────┘
        │            │ trigger raised
        │            ▼
        │      ┌──────────┐
        │      │ DEGRADED │ ─── new trades blocked; existing positions held
        │      └────┬─────┘
        │           │ KILL severity trigger or operator escalation
        │           ▼
        │     ┌──────────┐
        │     │   KILL   │ ─── all trading suspended; closing-only
        │     └────┬─────┘
        │          │ operator-signed recovery
        └──────────┘
```

| State | Allowed actions | Blocked actions |
|---|---|---|
| **ACTIVE** | All trading | — |
| **DEGRADED** | Closing existing positions; risk-reducing trades only; operator-approved manual overrides; reads via web UI | New positions (other than via manual override); strategy promotion |
| **KILL** | Only the recovery procedure | All trading; manual override; strategy promotion |

**Transitions only fire via `SafetyLayer.raise_trigger`** — no
module is allowed to call `set_state` directly (REQ_S_KS_002). The
StateManager is the single writer (REQ_SDS_MOD_010); the kill
switch's `must_halt()` is O(1) atomic read (REQ_SDD_API_003).

Every transition writes an audit snapshot to the
`kill_switch_snapshots` SQLite table (REQ_NF_AUD_001) — query that
table to reconstruct what happened:

```sql
SELECT * FROM kill_switch_snapshots
ORDER BY at DESC
LIMIT 10;
```

---

## 3. Trigger taxonomy

Categorised triggers, by `TriggerCategory`. Each carries a
`severity` (DEGRADE / KILL) and a `code` string the runbook
references below.

### 3.1 Financial triggers (`TriggerCategory.FINANCIAL`)

| Code | Severity | Default threshold | Source |
|---|---|---|---|
| `financial:single_day_loss` | DEGRADE | 5% of after-tax equity | REQ_SDD_ALG_006 |
| `financial:rapid_decline` | DEGRADE | ≥10% DD over 5 trading days | REQ_SDD_ALG_007 |
| `financial:household_drawdown:degrade` | DEGRADE | 12% household drawdown | REQ_F_ACC_009 |
| `financial:household_drawdown:kill` | KILL | 15% household drawdown | REQ_F_ACC_009 |
| `financial:vol_cap_breach` | DEGRADE | Phase-derived (12% / 8%) | REQ_SDD_ALG_009 |
| `financial:max_drawdown_per_phase` | KILL | Per-phase config (15% / 20% / 15% / 12%) | `config/risk.yaml` |

**Recovery rule of thumb:** financial DEGRADEs need a market-condition
reassessment before recovery; financial KILLs need both a
reassessment *and* an explicit strategy review.

### 3.2 Strategy triggers (`TriggerCategory.STRATEGY`)

| Code | Severity | Source |
|---|---|---|
| `strategy:walk_forward_collapse` | DEGRADE | REQ_F_BCT_009 — OOS Sharpe < 0.5× train Sharpe |
| `strategy:overfitting_detected` | DEGRADE | REQ_F_QNT_006 — parameter-to-data ratio > 0.10 or IC < 0.30 |
| `strategy:fake_growth` | DEGRADE | REQ_SDD_ALG_015 — 30d gain > 30% OR single trade > 50% capital OR realised vol > 2× rolling |
| `strategy:regime_transition` | DEGRADE | REQ_F_RGM_005 — confirmed regime shift |
| `strategy:hypothesis_rejected` | INFO* | REQ_NF_QNT_001 — meta-loop validator rejection |

\* Phase B wires the AnomalyAlert; not a KS trigger today.

### 3.3 Execution triggers (`TriggerCategory.EXECUTION`)

| Code | Severity | Source |
|---|---|---|
| `execution:rejection_rate_spike` | DEGRADE | `config/kill_switch.yaml` — default 20% rejection over 1h |
| `execution:slippage_anomaly` | DEGRADE | `config/kill_switch.yaml` — default 3σ |
| `execution:broker_unreachable` | DEGRADE | Network or auth failure surfaced by `BrokerAdapter` |

### 3.4 Integrity triggers (`TriggerCategory.INTEGRITY`)

| Code | Severity | Source |
|---|---|---|
| `integrity:data_provider_outage` | DEGRADE | `MarketDataProvider.latest` returns Err for > N consecutive ticks |
| `integrity:config_validation_failed` | KILL | Startup (REQ_SDS_CFG_001) — should never reach this in steady-state |
| `integrity:tax_invariant_breach` | KILL | REQ_F_TAX_004 — equity_after_tax accounting inconsistency |

### 3.5 Cross-account / household (CR-006)

The `HouseholdDrawdownTrigger` synthesises FINANCIAL triggers
(`financial:household_drawdown:degrade` / `:kill`) by inspecting the
household equity curve assembled across every registered account
(REQ_F_ACC_009).

### 3.6 Cross-account concentration (CR-006)

The `cross_account_concentration_gate` is **not** a KS trigger —
it's a per-trade rejection (`risk:cross_account_concentration:<symbol>`)
that fires when adding a new position would push the household's
exposure to a single instrument above the configured cap. The trade
is rejected; no state transition happens.

---

## 4. Recovery procedure

**Eligibility:** the system is in DEGRADED or KILL state, AND you
have a valid operator token bound to the targeted account (or the
household sentinel for cross-account recovery).

**Goal:** transition the kill switch back to ACTIVE.

### 4.1 Pre-flight

1. **Read the recent snapshot.** Query
   `kill_switch_snapshots` for the most recent rows and review:
   - `state_from` / `state_to` — what fired the trip?
   - `trigger_code` — match against §3.
   - `snapshot_payload` — JSON dump of positions / pending orders /
     after-tax equity at the moment of trip.

2. **Read the audit logs.** The structured logger emits one JSON
   line per KS event under category `ks_event`:
   ```bash
   grep '"category":"ks_event"' logs/*.jsonl | tail -20
   ```

3. **Confirm the trigger no longer holds.** For each trigger code:
   - Financial: equity has recovered above the threshold for at
     least one full tick.
   - Strategy: the offending strategy has been retired or its
     hypothesis re-validated.
   - Execution: broker is reachable + rejection rate normalised.
   - Integrity: config / data sources verified clean.

4. **Validate config:**
   ```bash
   python -m trading_system.config --validate-all
   ```
   This MUST exit 0 (REQ_SDS_CFG_001).

### 4.2 Signed recovery (REQ_S_KS_009)

The recovery action is HMAC-signed by the operator's token, bound
to the targeted account id. The token format is documented in §6.

```python
from datetime import UTC, datetime
from trading_system.accounts.token_verifier import (
    AccountScopedTokenVerifier,
    HOUSEHOLD_CLAIM,
)

# 1. Operator obtains the secret out-of-band (env var or secret manager).
secret = os.environ["OPERATOR_TOKEN_SECRET"].encode("utf-8")
verifier = AccountScopedTokenVerifier(secret=secret, ttl_seconds=300)

# 2. Operator issues a fresh token bound to the targeted scope.
#    Household-wide recovery (multi-account):
token = verifier.issue(account_id=HOUSEHOLD_CLAIM, now=datetime.now(UTC))
# Per-account recovery:
# token = verifier.issue(account_id="alpha", now=datetime.now(UTC))

# 3. Submit the recovery request via the web UI (Phase B route) or
#    the recovery CLI:
#    python -m trading_system.safety.recovery \
#        --token <token> \
#        --account-id <aid-or-household> \
#        --rationale "single-day loss recovered; broker confirmed stable"
```

The recovery is **rejected** if:
- The token has expired (default TTL 300s).
- The token's claim doesn't match the targeted account.
- The trigger that caused the original trip is still active.
- The rationale is empty.

A successful recovery writes a new `kill_switch_snapshots` row with
`state_from=KILL` (or DEGRADED) and `state_to=ACTIVE`. The audit row
stores `sha256(token)` — never the raw token (REQ_F_PER_006 /
REQ_SDD_PER_005).

### 4.3 Post-recovery

- Watch the dashboard or the webui live-state endpoint for the next
  10 minutes. If the same trigger fires again, the recovery was
  premature: re-investigate before retrying.
- File an incident note in the team log naming the snapshot id, the
  trigger code, and the rationale used.

---

## 5. Manual override

A manual override lets the operator place a single trade *while the
system is in DEGRADED state*. **Manual overrides are NOT available
in KILL state** — fix the underlying issue and recover to ACTIVE first.

### 5.1 When to use

- A position needs to be unwound urgently (e.g., a tactical
  position whose thesis is broken) and the strategy isn't reaching
  it because the kill switch is suppressing new orders.
- A hedge needs to be opened ahead of the strategy's own
  rebalance cadence.

### 5.2 Procedure

1. **Issue a per-account operator token** scoped to the targeted
   account (NOT the household sentinel — overrides are per-account
   per REQ_F_ACC_010).

2. **POST the trade through the manual-override route** (Phase B
   webui endpoint — landing as part of CR-004 follow-up). For now,
   the override path is operator-only via the safety CLI:
   ```bash
   python -m trading_system.safety.manual_override \
       --token <token> \
       --account-id <aid> \
       --instrument ASML.AS \
       --side SELL \
       --quantity 50 \
       --stop-loss 720.00 \
       --rationale "thesis broken: dividend cut announced 2026-05-17"
   ```

3. The override:
   - Passes through the **full risk engine** (gates 1-7 — the kill
     switch in DEGRADED doesn't block existing-position-reducing
     trades; new positions are gate-2 risk-band-rejected).
   - Records a TradeRationale row (CR-015) with `signal_reason` set
     to `manual_override:<rationale>`.
   - Fires an AnomalyAlert (`safety:manual_override_executed`,
     severity URGENT) through the notification fan-out so the rest
     of the operator team sees what happened.

### 5.3 Constraints

- **One override per tick per account.** Repeated override attempts
  in the same tick are rejected with
  `safety:manual_override_throttled`.
- **No leverage adjustment.** The override's stop-loss SHALL be
  *tighter* than the position's existing stop-loss; a wider stop
  rejects with `safety:manual_override_widens_stop`.
- **No structured products + no turbos.** Manual overrides on
  leveraged instruments require KILL-state escalation + a separate
  procedure not covered in v1.

---

## 6. Operator token management

The system uses HMAC-SHA256 tokens with an account-id claim
(REQ_S_KS_009 / REQ_SDD_ACC_007). Three classes of token, **with
different scopes**:

| Token | Issued by | Scope | TTL |
|---|---|---|---|
| Recovery token | Operator (`verifier.issue`) | One per recovery attempt | 5 min |
| Manual-override token | Operator (`verifier.issue`) | One per override attempt | 5 min |
| Registry-promotion token | Operator (`verifier.issue`) | One per promotion attempt | 5 min |

### 6.1 Token format

```
<iso_timestamp>:<account_id>:<hex_hmac_sha256>
```

Where `account_id` is either a concrete `AccountId` (e.g.,
`"alpha"`) or the literal sentinel `"household"`
(`HOUSEHOLD_CLAIM`) for cross-account reads / household-wide
recovery. The `<iso_timestamp>` SHALL include the timezone
(typically UTC).

The HMAC is computed over `<iso_timestamp>:<account_id>` so altering
either field invalidates the token.

### 6.2 Generating a token

```python
from datetime import UTC, datetime
from trading_system.accounts.token_verifier import (
    AccountScopedTokenVerifier,
    HOUSEHOLD_CLAIM,
)

secret = os.environ["OPERATOR_TOKEN_SECRET"].encode("utf-8")
verifier = AccountScopedTokenVerifier(secret=secret, ttl_seconds=300)

# Per-account:
alpha_token = verifier.issue(account_id="alpha", now=datetime.now(UTC))

# Household-wide reads / recovery:
household_token = verifier.issue(
    account_id=HOUSEHOLD_CLAIM, now=datetime.now(UTC),
)
```

### 6.3 Secret rotation

The operator-token secret SHOULD rotate every 90 days. To rotate:

1. Generate a new secret (e.g., `python -c "import secrets;
   print(secrets.token_urlsafe(64))"`).
2. Update `OPERATOR_TOKEN_SECRET` in the deployment's environment.
3. **Restart the trading process** — the secret is loaded once at
   startup; runtime updates are not supported (REQ_SDS_INT_004).
4. Re-issue any active long-running tokens (typically zero — TTL is
   5 minutes).

### 6.4 Token loss

If the secret leaks, rotate immediately (§6.3). All in-flight
tokens become invalid. Audit the `kill_switch_snapshots` and
`registry_promotions` tables for any rows whose `at >` the leak
window for unauthorised activity.

---

## 7. Multi-account recovery

CR-006 introduces per-account state; recovery semantics depend on
which account(s) tripped.

### 7.1 Identify the affected account(s)

```sql
SELECT account_id, COUNT(*) AS trips
FROM kill_switch_snapshots
WHERE at >= '2026-05-16T00:00:00Z'
GROUP BY account_id
ORDER BY trips DESC;
```

### 7.2 Per-account recovery

When a single account is in DEGRADED / KILL state:

1. Issue a per-account token (§6.2 with that account's id).
2. Follow §4 with `--account-id <aid>`.
3. The other accounts in the registry stay unaffected. The
   household drawdown trigger (§3.5) does NOT re-fire as long as
   the aggregated drawdown is below the household threshold.

### 7.3 Household recovery

When the **household drawdown trigger** has fired (§3.5):

1. Investigate which accounts contributed to the drawdown via the
   household-equity curve (the dashboard or webui live-state with a
   household-claim token).
2. Issue a household-scoped recovery token (§6.2 with
   `HOUSEHOLD_CLAIM`).
3. Follow §4 with `--account-id household`.
4. The recovery transitions the safety layer's state; per-account
   triggers that fired independently must also be cleared (one
   household recovery does NOT clear per-account financial trips).

### 7.4 Single-account deployments

A deployment without `config/accounts.yaml` synthesises a single
`Account("default")` (REQ_F_ACC_003 / REQ_NF_ACC_001). All recovery
flows use `--account-id default` — the household sentinel route
also works (it's a no-op in single-account deployments per
REQ_NF_ACC_001).

---

## 8. Persistence recovery

The system uses SQLite with WAL mode (REQ_F_PER_001 / REQ_SDD_PER_001).
SQLite's WAL is robust to process crashes; this section covers the
rare cases where the database file is missing, corrupt, or
out-of-sync with a backup.

### 8.1 Detecting corruption

```bash
sqlite3 var/state.sqlite "PRAGMA integrity_check;"
# Should print "ok". Anything else SHALL block startup.
```

The migration runner verifies SHA-locked applied files
(REQ_SDD_PER_004); a mismatch returns
`config:migration_sha_mismatch:<file>` and prevents startup.

### 8.2 WAL checkpoint

On clean shutdown the WAL collapses into the main DB file. If the
process crashed mid-write, the WAL replays automatically on next
open. To force a checkpoint:

```bash
sqlite3 var/state.sqlite "PRAGMA wal_checkpoint(TRUNCATE);"
```

### 8.3 Restoring from a snapshot

If the DB is unrecoverable:

1. Stop the trading process (`pkill -SIGTERM trading-bot` or via
   the deployment's supervisor).
2. Move the corrupt file aside:
   ```bash
   mv var/state.sqlite var/state.sqlite.corrupt-$(date +%s)
   ```
3. Copy the latest known-good backup to `var/state.sqlite`.
4. Run the migration runner to verify schema match:
   ```bash
   python -m trading_system.persistence.migrations --apply
   ```
5. Restart the trading process. The startup gate
   (`validate_all`) SHALL exit 0 before any decisioning module
   initialises.

### 8.4 Account-id integrity

After a restore, verify the persisted `account_id` columns match
the configured `AccountRegistry`:

```sql
SELECT DISTINCT account_id
FROM portfolio_equity_points
UNION
SELECT DISTINCT account_id
FROM kill_switch_snapshots
UNION
SELECT DISTINCT account_id
FROM backtest_results;
```

Each `account_id` SHALL appear in the registry (or be the
`DEFAULT_ACCOUNT_ID` sentinel for legacy single-account
deployments).

---

## 9. Snapshot recovery

The kill switch writes an `AuditSnapshot` on every state transition
(REQ_NF_AUD_001). Snapshots are the system of record for
"what was the world like at the moment of the trip" — they include:

- The state transition (`state_from` / `state_to`).
- The trigger (`category` / `code` / `severity` / `message`).
- The portfolio's open positions + pending orders.
- The after-tax equity at trip time.
- The most recent decisions (last 20 by default).

### 9.1 Reading a snapshot

```python
from trading_system.persistence.repositories.snapshot import (
    KillSwitchSnapshotRepository,
)
from trading_system.persistence.connection import Connection

conn = Connection.open("var/state.sqlite").unwrap()
repo = KillSwitchSnapshotRepository(conn=conn)

# Get the most recent snapshot.
latest = repo.latest(account_id=AccountId("alpha")).unwrap()
print(latest)
```

### 9.2 Reconstructing portfolio state

The snapshot's `positions` field is the canonical view at trip
time. A post-incident review SHALL compare it against the
`portfolio_positions` table to detect any divergence (which would
indicate a bug — file as a defect).

### 9.3 Snapshot retention

Snapshots accumulate indefinitely in v1; operators may prune via:

```sql
DELETE FROM kill_switch_snapshots
WHERE at < datetime('now', '-365 days');
```

Phase-B follow-ups add a retention policy + a `--compact` CLI.

---

## 10. Common issues

### 10.1 Broker connection failures

**Symptom:** `execution:broker_unreachable` triggers; rejection
rate spikes.

**Procedure:**
1. Verify broker credentials in the deployment's secret store.
2. Test connectivity: `curl https://<broker-host>/health`.
3. Check rate-limit headers — the broker may be throttling.
4. If transient (< 5 min), wait + monitor. If persistent, escalate
   to the broker's support channel and switch the deployment to a
   read-only `LocalBrokerAdapter` mock until resolved.

### 10.2 Feed lag

**Symptom:** `integrity:data_provider_outage` triggers; quotes are
stale.

**Procedure:**
1. Verify the upstream feed (`yfinance` cache, broker quotes).
2. Check the cache freshness:
   ```bash
   ls -la var/cache/yfinance/
   ```
3. If the cache is stale and the network is the bottleneck, run
   the recorder to refresh:
   ```bash
   python tools/yfinance_recorder.py --symbols ASML.AS BNP.PA
   ```
4. If quote freshness is acceptable but the trigger fired falsely,
   investigate the `MockMarketDataProvider` configuration.

### 10.3 Phase flux

**Symptom:** the phase engine bounces between two phases on
consecutive ticks (e.g., 4 → 5 → 4 → 5).

**Procedure:**
1. Inspect the equity curve around the boundary; the
   downgrade hysteresis (REQ_SDD_ALG_002, default 10% below the
   lower bound) should prevent flux but a marginal-equity boundary
   case may still flap.
2. Tighten `phases.yaml`'s `hysteresis_pct` for that boundary.
3. Restart to apply (config is loaded once at startup).

### 10.4 KS retry loop

**Symptom:** a recovery succeeds, then the same trigger fires
within minutes, then recovers, etc.

**Procedure:**
1. **Stop recovering.** Each recovery has a cost (audit row,
   notification fan-out, operator attention) and a flapping trigger
   indicates the underlying issue isn't resolved.
2. Move the kill switch to KILL manually (operator escalation —
   command coming with CR-001 Phase B):
   ```bash
   python -m trading_system.safety.escalate \
       --token <token> \
       --account-id <aid> \
       --rationale "trigger keeps re-firing — needs root-cause"
   ```
3. Investigate the root cause + only recover once it's resolved.

### 10.5 Notification fan-out failures

**Symptom:** the LocalLogChannel writes successfully but operators
don't see WhatsApp / email alerts.

**Procedure (Phase A — LocalLogChannel only):**
- The LocalLogChannel is the conformance baseline (REQ_F_NOT_002);
  every deployment has it. Phase A doesn't ship the email /
  WhatsApp adapters.
- For Phase A, "fan-out failure" reduces to "the LocalLogChannel's
  file path is unwritable". Check disk space + permissions on
  `var/logs/notifications.jsonl`.

**Procedure (Phase B — once email + WhatsApp adapters ship):**
- The fan-out retries each channel up to 3 times with exponential
  backoff (REQ_SDD_ERR_005); permanent failures log as
  `notification:permanently_failed` but the trading critical path
  is unaffected (REQ_NF_NOT_001).
- Check the channel-specific config (SMTP credentials, WhatsApp
  Cloud API key) in env vars; rotate if leaked.

---

## 11. Emergency stop

If you need to halt all trading **immediately** — broker spike,
runaway loss, suspected compromise:

1. **Stop the process.**
   ```bash
   pkill -SIGTERM trading-bot
   ```
   The structured logger flushes pending records on SIGTERM
   (handler installed in `main.py`). All open broker
   subscriptions are closed cleanly.

2. **Verify positions in the broker UI.** The persistence layer
   reflects the last applied state; in a runaway scenario the
   broker's positions may briefly diverge if the process was killed
   mid-tick. Reconcile manually.

3. **Don't restart until you understand why.** Restarting clears
   nothing — the kill switch state is loaded from the latest
   snapshot. If KILL persists, follow §4 to recover.

4. **Optional nuclear option:** rotate the operator-token secret
   (§6.3). This invalidates every in-flight token, blocking any
   automated recovery attempts.

---

## 12. Post-incident checklist

After every KS event, complete the following:

- [ ] Snapshot id + trigger code recorded in the team's incident log.
- [ ] Root cause identified (or marked "unresolved — monitoring").
- [ ] Recovery rationale archived (already in
      `kill_switch_snapshots.rationale`).
- [ ] If a config change is warranted, file a Change Request
      against the affected YAML (per CLAUDE.md repository workflow).
- [ ] If a hypothesis-shaped concern arose (a strategy assumption
      broke), file it through CR-002's `HypothesisLibrary` so the
      meta-loop validates it next cycle.
- [ ] If a recurring trigger needs a tighter threshold, raise it
      via a CR amendment per `REQ_NF_LIF_002` — never edit the
      design docs in place during an incident.

---

## 13. References

- `Documentations/SRS.md` — kill switch requirements
  (`REQ_S_KS_001..012`), tax / risk constraints, audit invariants.
- `Documentations/SDS.md` §3.13 — `safety/` module decomposition.
- `Documentations/SDD.md` §11 — safety pseudo-code; §12 — log schema.
- `Documentations/Test-Plan.md` §3.9 — `TC_SAF_*` test cases.
- `Documentations/Change-Requests.md` — CR-006 (multi-account),
  CR-008 (persistence), CR-001 (notifications), CR-004 (web UI).

---

**Maintenance:** this runbook lands in v0.1 alongside CR-001 +
CR-004 Phase A. It SHALL be re-reviewed after each Phase B slice
ships (concrete email/whatsapp adapters; webui mutation routes;
safety-layer ⇒ fan-out bridge; persistence audit-row schema).
The wiki page is the source of truth; the operator runbook PDF
(if produced for an air-gapped deployment) SHALL match this page
at the `Documentations/` submodule pointer recorded in the main
repo at deploy time.
