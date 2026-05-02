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

*Status:* **Proposed**
*Proposed:* 2026-05-02 by Laurent Fazio
*Last update:* 2026-05-02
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
