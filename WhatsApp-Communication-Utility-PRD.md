# WhatsApp Communication Utility — Product Requirements

> Product intent, drafted from the owner interview on 8–9 November 2026. This is a follow-on utility after the File Management MVP. It does not authorize implementation or deployment. It also requires generic File Management extensions described below; those are separate from the historical File Management MVP scope.

## 1. Problem Statement

Application builders whose work happens in WhatsApp groups need to act on conversations inside their own products. Today, group messages, voice notes, files, replies, and group status are difficult to use as a dependable, app-owned record. Teams fall back to reading WhatsApp manually or repeatedly querying a provider, which slows recurring work and makes automation hard to trust.

The first observed case is a CPA office with more than 200 client groups. Each group normally includes two CPA partners and two client participants. Requests for reporting documents, payment amounts, client confirmations, questions, and reminders pass through these groups. Repeating that coordination manually limits the office's ability to serve more clients without adding staff.

## 2. Evidence

- **Owner observation:** The CPA office has more than 200 client groups and handles its recurring client communication manually in WhatsApp. In a typical reporting cycle, staff request documents in Paperless, communicate amounts, seek confirmation, and follow up when clients delay. This is a concrete workflow, but time spent and error rates have not been measured.
- **Approved consumer intent:** The [CPA conversation requirements](https://github.com/noamtz/cpa/blob/main/docs/specification/08-conversation-history.md) call for a group conversation record from the bot's connection onward, client media, interactive replies, delivery context, and AI-assisted interpretation. CPA owns its tax workflow and decisions.
- **Existing starting point:** The separate [communication-service group-discovery slice](https://github.com/noamtz/communication-service#readme) exposes a group directory for CPA. It does not yet establish a complete conversation record or sending service. The owner reports that the earlier “הקמת CRM לדורון” GREEN-API POC proved detection of whether the office bot joined or left a group; the limits and repeatability of that observation still need to be recorded.
- **Provider signal:** [GREEN-API documents](https://green-api.com/en/docs/api/) sending and receiving messages and media, group operations, and message history. Documentation is feasibility evidence, not proof of end-to-end reliability for this product.
- **Assumption — validate in the first live integration:** A service-owned conversation record will be more useful to application builders than direct provider integration. Only CPA is committed as an initial consumer, so demand from a second app remains unproven.

## 3. Thesis — Why Build It

The office has already reached a scale at which manually inspecting more than 200 conversations and sending repeated follow-ups constrains growth. Its CRM needs timely, dependable communication context to run deterministic workflows and authorized AI actions. A reusable communication utility can give the CRM that context and a way to send without making the utility itself understand tax reporting.

The reason to build this in Utility Services is reuse: an app should be able to access its own durable conversation record and communication capability without recreating the provider connection and state handling. That is the proposed advantage over using WhatsApp manually or integrating each app directly with GREEN-API. CPA can validate the first complete journey; another app must later validate the broader reuse claim.

## 4. Hypothesis

> **We believe** a reusable group communication capability with a durable, promptly available conversation record and app-directed sending will let CPA run its WhatsApp-dependent client workflows through its CRM across all current client groups, reducing manual conversation handling as the office grows.
>
> **We will know we are RIGHT if**, during one complete reporting cycle, every active CPA client group (currently more than 200) is covered; CPA can perform its required group sends and read the resulting messages, media, replies, and status through the utility; and staff do not need routine direct GREEN-API queries or WhatsApp checks to reconstruct the in-scope conversation.
>
> **We will know we are WRONG if** gaps or delays in the record force routine manual reconstruction, or if any confirmed missing or misattributed content, duplicate send, unauthorized send, or incorrect bot group status makes the utility untrustworthy for that cycle.

This first test validates usefulness for CPA. It does not by itself prove that another application will adopt the utility.

## 5. Target User and Job to Be Done

**Primary user:** A builder connecting an application that coordinates work in WhatsApp groups. The first builder is the CPA CRM team. Staff who manage those conversations are the first operational beneficiaries; group participants continue to communicate in WhatsApp.

> When my application depends on WhatsApp group conversations, I want to send through one reusable capability and read a reliable record of what happened, so my application can coordinate work and respond without staff manually reconstructing each chat.

**Initial non-users:** End clients seeking a replacement WhatsApp app; teams seeking a general CRM or AI decision engine; unauthorised external developers; applications requiring one-to-one WhatsApp conversations in the first release.

## 6. MVP — First Complete Journey

The first release serves CPA through one office bot number. It covers **groups**, including all active CPA client groups, and starts the conversation record when the bot connects. The complete journey is:

1. CPA can identify the groups available to its bot and tell whether the bot is currently in a selected group.
2. CPA can direct the utility to send group text, voice, files, and the interactive approval messages required by its approved workflows. A consuming app may allow its AI to initiate a send without staff approval; that policy belongs to the app.
3. The utility captures incoming and outgoing group text, voice, files, interactive replies, relevant message changes, and delivery/read status, with enough context for CPA to interpret the conversation correctly.
4. CPA can read the saved conversation and accessible media directly from the utility, and can react when new communication or bot group status becomes available.
5. The utility makes the start and freshness of the known record clear. It does not imply that messages before connection or during an unverified gap are present.

The first release must support the CPA-required communication forms as generic capabilities. CPA-specific tax rules, AI classification, reminder schedules, and approval policy remain in CPA. A controlled trial with representative conversations should precede full-group observation, but success is judged across **all** active groups over one complete reporting cycle.

Files received or sent through the communication utility belong to the same project in File Management as the application's other files. File Management owns their bytes, access, quota, and lifecycle; the communication record holds file references and shows when an incoming file is still being saved. The project storage quota and trash period must be configurable, retaining the existing 5 GB and 14-day defaults. Each file can be marked protected from deletion, with protection **off by default**. The consuming application decides whether and when to turn protection on; this PRD makes no CPA-specific protection choice.

The Utility Services application must support separate installations in different approved AWS accounts and regions. Each installation has its own projects, credentials, storage, conversation history, and regional cost rates. CPA starts with one bot number and one GREEN-API instance in its installation; this does not require a shared cross-region conversation store.

## 7. Success Metrics

| Outcome | First-test target | How measured |
| --- | --- | --- |
| Group coverage | 100% of CPA's active client groups, currently more than 200, covered for one full reporting cycle | Reconcile CPA's active group list with the utility's visible bot-group state at the beginning and end of the cycle |
| Complete communication journey | Every CPA-required group message, media, interactive reply, and status form can be sent or received and then read through the utility | Exercise each required form in controlled conversations; inspect its resulting saved record and CPA consumption |
| Routine provider independence | 0 routine CPA reads or sends through direct GREEN-API access during the trial | Review the CPA integration path and staff-reported fallback cases |
| Trusted record and sends | 0 confirmed lost or wrong-group messages, duplicate sends, unauthorized sends, or incorrect bot presence outcomes in the observed trial | Reconcile controlled and sampled real conversations with the utility record; investigate every discrepancy |
| Freshness | Make each received item available as soon as practicable after the utility receives it from GREEN-API; numeric target **TBD — needs validation** | Measure receipt-to-availability latency across the trial and agree a usable threshold before broad release |

The office has not yet measured manual time or staffing effects. This PRD does not claim a quantified time saving.

## 8. Non-goals

- Building CPA's tax workflow, AI classifier, message approval rules, or CRM interface inside the utility.
- One-to-one conversations in the first release; clients may communicate directly with the bot in a later phase.
- Importing group messages or files from before the bot was connected.
- Supporting multiple bot numbers for CPA's first release or proving multi-number product demand in this trial.
- Replacing WhatsApp for group participants, or proving broad external-market demand with CPA as the sole initial app.
- Deciding provider integration, authentication, retry, or delivery design in this product document; see the [architecture companion](WhatsApp-Communication-Utility-Architecture).

## 9. Open Questions

- [ ] **Freshness target:** What measured receipt-to-availability time is fast enough for CPA and future apps, including during busy reporting days?
- [ ] **Record completeness:** What should an app and its operators see when the bot or provider disconnects, messages are delayed, or the known history has a gap?
- [ ] **Conversation retention and deletion:** What retention, export, and deletion choices should future projects have for message and event records? Configurable File Management quota, trash period, and per-file protection do not answer this question for conversation records.
- [ ] **Bot ownership and onboarding:** For future projects, who supplies and manages the WhatsApp number and provider account?
- [ ] **More numbers:** When a future project needs several bot numbers, what user need justifies that additional cost and sender-selection complexity? [GREEN-API charges per Business instance](https://green-api.com/en/docs/about-tariffs/), and one instance serves one number.
- [ ] **Provider event coverage:** Preserve the owner-reported bot join/leave POC result and verify its limits during architecture planning; the [published webhook type list](https://green-api.com/en/docs/api/receiving/notifications-format/type-webhook/) does not itself describe participant join/leave events.
- [ ] **Reuse evidence:** Which second application will test whether this is a reusable utility rather than a CPA-specific integration?
- [ ] **Group participant expectations:** What notice or consent is appropriate when an application's bot retains group conversation content and makes it available to automation?

The [architecture companion](WhatsApp-Communication-Utility-Architecture) records the chosen approach and the provider and deployment questions that require a measured spike before implementation planning.

The [ticket breakdown](WhatsApp-Communication-Utility-Ticket-Breakdown) links the actionable Issues and their stable dependency graph. GitHub Issues and the Project track live delivery state.
