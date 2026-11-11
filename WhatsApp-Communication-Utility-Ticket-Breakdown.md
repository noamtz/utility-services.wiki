# Ticket Breakdown — WhatsApp Communication Utility

> Stable delivery scope and dependency map, sliced 9 November 2026. GitHub Issues own actionable work and native `blocked by` relationships determine readiness. [Utility Services Project](https://github.com/users/noamtz/projects/2) owns live Status and Wave. No AWS or provider action is authorized by this page.

## Epic summary

A reusable communication module lets an app send through GREEN-API and read a durable, timely record of WhatsApp group messages, statuses, and media. CPA is the first consumer, with one bot and more than 200 client groups. It owns workflow and AI policy; File Management owns the shared project's file bytes and lifecycle.

Sources: [PRD](https://github.com/noamtz/utility-services/wiki/WhatsApp-Communication-Utility-PRD) · [Architecture](https://github.com/noamtz/utility-services/wiki/WhatsApp-Communication-Utility-Architecture)

## Tickets

| Ticket | One testable outcome | Wave | Blocked by | Size |
| --- | --- | --- | --- | --- |
| [WCU-01](https://github.com/noamtz/utility-services/issues/27) — Support explicit account and region installation targets | One SST codebase can select a named, immutable installation target and refuse the wrong AWS identity without changing the existing Israel stage. | 1 | None | 900–1,400 |
| [WCU-02](https://github.com/noamtz/utility-services/issues/28) — Make usage pricing and download metering installation-regional | Each installation reports AWS-equivalent File Management usage using that installation's account, region, and immutable regional price version. | 2 | [WCU-01](https://github.com/noamtz/utility-services/issues/27) | 700–1,200 |
| [WCU-03](https://github.com/noamtz/utility-services/issues/29) — Configure File Management quota and trash duration per project | An owner can set a bounded project storage quota and trash duration while existing projects keep 5 GB and 14-day defaults. | 1 | None | 1,000–1,500 |
| [WCU-04](https://github.com/noamtz/utility-services/issues/30) — Add per-file deletion protection with default off | An authorized caller can protect an individual file from deletion without imposing a WhatsApp or CPA-specific policy. | 2 | [WCU-03](https://github.com/noamtz/utility-services/issues/29) | 800–1,200 |
| [WCU-05](https://github.com/noamtz/utility-services/issues/31) — Prove GREEN bot join and leave observations | A repeatable provider experiment establishes what evidence supports present, left, and unknown group states for the dedicated bot. | 1 | None | 300–700 (bounded spike) |
| [WCU-06](https://github.com/noamtz/utility-services/issues/32) — Enable the communication utility and register GREEN connections | A project owner can enable communication and bind an authorized GREEN instance without exposing provider credentials to the consuming app. | 2 | [WCU-03](https://github.com/noamtz/utility-services/issues/29) | 1,000–1,500 |
| [WCU-07](https://github.com/noamtz/utility-services/issues/33) — Serve a trustworthy group directory and bot presence state | A project can list its bot's groups and distinguish confirmed present from unknown state with observation time. Confirmed departure is deferred because GREEN-API has no authoritative bot-departure signal. | 3 | [WCU-05](https://github.com/noamtz/utility-services/issues/31), [WCU-06](https://github.com/noamtz/utility-services/issues/32) | 900–1,300 |
| [WCU-08](https://github.com/noamtz/utility-services/issues/34) — Persist incoming group text from authenticated webhooks | An authenticated GREEN group text webhook becomes a durable, idempotent, project-scoped message readable from local history within measured seconds. | 3 | [WCU-06](https://github.com/noamtz/utility-services/issues/32) | 1,200–1,500 |
| [WCU-09](https://github.com/noamtz/utility-services/issues/35) — Deliver versioned saved-conversation events to a consumer | A saved message or state change reaches an authorized application endpoint at least once, with stable event identity and recoverable delivery. | 4 | [WCU-08](https://github.com/noamtz/utility-services/issues/34) | 1,000–1,500 |
| [WCU-10](https://github.com/noamtz/utility-services/issues/36) — Send group text with durable commands and uncertain outcomes | A project can send group text once per command ID and inspect accepted, provider-accepted, failed, or uncertain outcomes without a blind resend. | 4 | [WCU-08](https://github.com/noamtz/utility-services/issues/34) | 1,200–1,500 |
| [WCU-11](https://github.com/noamtz/utility-services/issues/37) — Record rich group content, edits, replies, and statuses | The saved conversation preserves the provider context CPA needs beyond plain text without overwriting original content. | 4 | [WCU-08](https://github.com/noamtz/utility-services/issues/34) | 1,000–1,400 |
| [WCU-12](https://github.com/noamtz/utility-services/issues/38) — Save incoming voice and files through File Management | Incoming media becomes a same-project private File Management file, while the message remains visible with pending or failed media state during transfer. | 5 | [WCU-04](https://github.com/noamtz/utility-services/issues/30), [WCU-08](https://github.com/noamtz/utility-services/issues/34), [WCU-11](https://github.com/noamtz/utility-services/issues/37) | 1,200–1,500 |
| [WCU-13](https://github.com/noamtz/utility-services/issues/39) — Send files and voice from same-project file IDs | The send API can attach a ready private file or voice asset from the same File Management project without exposing a permanent URL. | 5 | [WCU-04](https://github.com/noamtz/utility-services/issues/30), [WCU-10](https://github.com/noamtz/utility-services/issues/36) | 900–1,300 |
| [WCU-14](https://github.com/noamtz/utility-services/issues/40) — Send interactive buttons and record replies | A project can send generic interactive messages and read which button or reply was received, without embedding CPA approval rules. | 5 | [WCU-10](https://github.com/noamtz/utility-services/issues/36), [WCU-11](https://github.com/noamtz/utility-services/issues/37) | 800–1,200 |
| [WCU-15](https://github.com/noamtz/utility-services/issues/41) — Reconcile provider gaps and uncertain sends | Operators can distinguish a complete known record from a delayed or expired gap and can investigate uncertain sends without silently replaying them. | 6 | [WCU-07](https://github.com/noamtz/utility-services/issues/33), [WCU-08](https://github.com/noamtz/utility-services/issues/34), [WCU-10](https://github.com/noamtz/utility-services/issues/36), [WCU-11](https://github.com/noamtz/utility-services/issues/37), [WCU-12](https://github.com/noamtz/utility-services/issues/38) | 900–1,400 |
| [WCU-16](https://github.com/noamtz/utility-services/issues/42) — Prove operational recovery and peak group load | The assembled utility has visible failure paths and measured capacity for the CPA-sized reporting peak before an authorized production cutover. | 7 | [WCU-02](https://github.com/noamtz/utility-services/issues/28), [WCU-09](https://github.com/noamtz/utility-services/issues/35), [WCU-12](https://github.com/noamtz/utility-services/issues/38), [WCU-13](https://github.com/noamtz/utility-services/issues/39), [WCU-14](https://github.com/noamtz/utility-services/issues/40), [WCU-15](https://github.com/noamtz/utility-services/issues/41) | 900–1,400 |
| [WCU-17](https://github.com/noamtz/utility-services/issues/43) — Validate the utility contract with CPA and plan cutover | CPA can consume the utility's authorized API/events across its active groups without a routine direct GREEN path, and the old group directory has a safe cutover plan. | 8 | [WCU-16](https://github.com/noamtz/utility-services/issues/42) | 600–1,100 |

## Dependency graph

```mermaid
graph LR
    WCU_01["WCU-01"]
    WCU_01 --> WCU_02
    WCU_03["WCU-03"]
    WCU_03 --> WCU_04
    WCU_05["WCU-05"]
    WCU_03 --> WCU_06
    WCU_05 --> WCU_07
    WCU_06 --> WCU_07
    WCU_06 --> WCU_08
    WCU_08 --> WCU_09
    WCU_08 --> WCU_10
    WCU_08 --> WCU_11
    WCU_04 --> WCU_12
    WCU_08 --> WCU_12
    WCU_11 --> WCU_12
    WCU_04 --> WCU_13
    WCU_10 --> WCU_13
    WCU_10 --> WCU_14
    WCU_11 --> WCU_14
    WCU_07 --> WCU_15
    WCU_08 --> WCU_15
    WCU_10 --> WCU_15
    WCU_11 --> WCU_15
    WCU_12 --> WCU_15
    WCU_02 --> WCU_16
    WCU_09 --> WCU_16
    WCU_12 --> WCU_16
    WCU_13 --> WCU_16
    WCU_14 --> WCU_16
    WCU_15 --> WCU_16
    WCU_16 --> WCU_17
```

## Suggested execution order

- **Wave 1:** [WCU-01](https://github.com/noamtz/utility-services/issues/27), [WCU-03](https://github.com/noamtz/utility-services/issues/29), [WCU-05](https://github.com/noamtz/utility-services/issues/31).
- **Wave 2:** [WCU-02](https://github.com/noamtz/utility-services/issues/28), [WCU-04](https://github.com/noamtz/utility-services/issues/30), [WCU-06](https://github.com/noamtz/utility-services/issues/32).
- **Wave 3:** [WCU-07](https://github.com/noamtz/utility-services/issues/33), [WCU-08](https://github.com/noamtz/utility-services/issues/34).
- **Wave 4:** [WCU-09](https://github.com/noamtz/utility-services/issues/35), [WCU-10](https://github.com/noamtz/utility-services/issues/36), [WCU-11](https://github.com/noamtz/utility-services/issues/37).
- **Wave 5:** [WCU-12](https://github.com/noamtz/utility-services/issues/38), [WCU-13](https://github.com/noamtz/utility-services/issues/39), [WCU-14](https://github.com/noamtz/utility-services/issues/40).
- **Wave 6:** [WCU-15](https://github.com/noamtz/utility-services/issues/41).
- **Wave 7:** [WCU-16](https://github.com/noamtz/utility-services/issues/42).
- **Wave 8:** [WCU-17](https://github.com/noamtz/utility-services/issues/43).

Wave mates are logically independent only where their listed modules do not overlap. The implementation plan for each branch must assign ownership of shared infrastructure composition and contracts before parallel worktrees begin. A dependent Issue becomes ready for planning when all its native GitHub blockers are closed; Project Status records execution only.

## Boundaries and decision gates

- The first ready Issues are WCU-01, WCU-03, and WCU-05. WCU-05's live provider experiment still needs separate owner authorization; local fixture and test planning can begin now.
- WCU-04 must settle who can clear file protection before implementation. The switch remains off by default and is never applied automatically to WhatsApp files.
- WCU-13 decides the temporary outgoing URL path from measured GREEN fetch behavior; WCU-15 treats inconclusive sends as uncertain, never as permission for automatic resend.
- WCU-17 coordinates with separately tracked CPA-owned changes. Its live trial and any installation, credential, or messaging action require separate owner authorization.
- Existing File Management Issues RUS-01 through RUS-11 are closed on `main`; WCU-03 and WCU-04 extend that implementation without reopening historical MVP scope. Open Issue #26 is a separate File Management product experiment.

## Next planning step

Start `$piv-plan-implementation` on any ready Issue after reading its per-ticket context and the current default branch. Plan dependent Issues only after their blockers are implemented, so later plans use the actual contracts.
