# Architecture — WhatsApp Communication Utility

> Local review draft, 9 November 2026. Companion to [WhatsApp Communication Utility — Product Requirements](WhatsApp-Communication-Utility-PRD). It records architecture choices, not an implementation plan or deployment approval. The existing Utility Services and CPA architecture pages need reconciliation before this becomes canonical.

## Problem and goals

An application needs to send through a WhatsApp bot and read a dependable, prompt record of group conversations without repeatedly querying GREEN-API. The first consumer is CPA, with one bot number and more than 200 client groups. The utility must remain generic: applications own workflows, AI actions, approvals, and business retention decisions. Its first complete journey covers group presence, incoming and outgoing text/voice/files, interactive replies, message changes, send status, and history from the bot connection onward. One-to-one conversations can follow later.

## Approaches considered

| Choice | Benefit | Cost or limit | Decision |
| --- | --- | --- | --- |
| Add a communication module to the existing modular Utility Services SST app | Reuses project identity, API keys, file catalog, usage foundations, and one deployment per installation | Requires extending project contracts and existing deployment configuration | **Chosen** |
| Expand the separate `communication-service` deployment | Isolates WhatsApp changes from the current app | Duplicates project authorization and complicates shared File Management ownership | Rejected for the target architecture; its group discovery code remains transition material |
| Let CPA call GREEN-API directly | Few new components | No reusable saved record or common reliability boundary | Rejected |

GREEN-API webhooks are the primary message path. Polling for every message would add delay and repeated provider reads. A separate, modest group directory check is necessary because the [documented webhook types](https://green-api.com/en/docs/api/receiving/notifications-format/type-webhook/) do not include bot group join/leave. The existing POC uses `getChats` and `getGroupData`; its observed behavior and delay must be repeated with the dedicated bot.

## Recommended shape

Each installation is one modular SST application deployed to one explicitly approved **AWS account and region**. The installation owns its own Cognito users, projects, API keys, DynamoDB tables, file bucket, queues, event delivery, prices, and GREEN credentials. There is no cross-region replication or shared global control plane in this phase. Each project is the authorization and quota boundary. A project can have a communication connection; CPA uses one number and one GREEN-API instance. The model can allow several connections per project later without sharing messages between them.

The existing `dev-rus02` Israel installation stays bound to its present account and region. A CPA installation in its dedicated Frankfurt account would be a **new installation**, with independent data and a distinct immutable target identity. Changing a target's region is not an in-place switch: [SST warns that moving an existing app or stage between regions requires removing the old resources](https://sst.dev/docs/basics). The deployment interface therefore selects a named target with account, region, stage, and authorized principal, checks that exact identity before any AWS access, and refuses an unrecognized or mismatched target. No credential values belong in the target manifest. Current single-target guards in `AGENTS.md`, `tooling/aws-access.mjs`, and infrastructure code must be revised before any new target is accessed. This decision does **not** authorize an AWS read, deployment, credential creation, or change to the existing stage.

## Key decisions

### Stack and data ownership

Keep the existing TypeScript, Node.js, SST, Zod, API Gateway, Lambda, DynamoDB, S3, and React stack. A new communication bounded context owns connection metadata, group snapshots, messages, message change events, send commands, provider status, and consumer delivery state in its **own on-demand DynamoDB table**. File Management owns file metadata, S3 bytes, download authorization, quota, trash, and protection. Communication stores stable file IDs and media state; CPA keeps client/group assignment and all tax, approval, AI, and reminder rules. A direct provider read is a repair tool, not the normal application read path.

The main relationships are `installation → project → connection → group → message/events`; a message may reference zero or more File Management file IDs. Each provider message and event carries stable source identity for conditional writes and deduplication. Edits and deletes append linked events while retaining the original received content. History reads are project-authorized, by conversation, and paginated. The record exposes when observation began and when a gap or connection problem prevents a completeness claim. The initial CPA installation does not automatically expire saved conversation records; future generic retention and deletion controls remain an open product decision. CPA needs history from bot connection onward, not a pre-connection import.

### Incoming events and group state

Authenticate a GREEN-API webhook, validate its shape and connection mapping, and return success **only after durable queue acceptance**. A short worker saves messages and status changes idempotently, then makes them readable and schedules any separate media or consumer-delivery work. It does not download media or run AI in the webhook path. Failed work remains retryable and visible through a dead-letter queue, alerts, and a repair path. Provider history can help reconcile a suspected gap; it cannot prove that an absent item never existed. [GREEN-API documents webhook retries](https://green-api.com/en/docs/api/receiving/technology-webhook-endpoint/) and [limited provider history](https://green-api.com/en/docs/api/journals/GetChatHistory/).

Group presence uses `getChats` and, where necessary, `getGroupData`, based on the existing group-discovery slice. Record the observation time and whether the scan was complete. A missing group in an incomplete or stale snapshot is **unknown**, not a confirmed leave; do not silently unlink an application client. WCU-05 confirmed that the documented provider surface can establish presence but does not provide an authoritative bot-departure signal, so WCU-07 delivers `present` and `unknown` only; confirmed departure is deferred until such evidence exists. The exact confirmation rule and achievable delay need the group-presence spike below.

### Sending and application events

The project API accepts a stable `commandId`, destination, approved content or same-project file IDs, and optionally an expected conversation version. The utility records the immutable command and attempt before calling GREEN-API. Repeating the same command returns its state; changing content under the same ID is a conflict. Once an attempt may have reached GREEN-API, a timeout or crash leads to **uncertain**, not a blind resend. Reconciliation uses provider message IDs, status webhooks, and provider journals where available. No external exactly-once promise is made because [GREEN-API sending methods have no idempotency key](https://green-api.com/en/docs/sdk/grpc/). CPA's [approved send policy](https://github.com/noamtz/cpa/blob/main/docs/architecture/communication-service-contract.md) already requires this behavior and treats queue acceptance separately from provider success and delivery/read status.

Only a server-side project credential can call project send/read routes. The utility does not decide whether a human or AI may initiate a send; the consuming application enforces that policy before using its key. An optional expected conversation version lets an app reject a send prepared against an older known conversation state, without embedding CPA rules in the utility. It does not guarantee that no WhatsApp message is still in flight.

Consumers get the saved record through `/v1` REST and a versioned event envelope for new messages, status, media readiness, and group-state changes. Delivery is at least once; event IDs remain stable and consumer processing must be idempotent. For CPA, retain its approved EventBridge bus/API Destination route to one configured authenticated CPA endpoint, with durable acceptance there and a repair path for failed delivery. The utility must durably retain work needed to publish after its own database write, so a crash cannot silently lose a consumer event. A general multi-subscriber product is deferred.

### Media and File Management

Use **the same project** for WhatsApp files and the application's other files. Incoming media first appears as a saved message with media pending. A separate idempotent worker registers a private file through File Management's internal quota and lifecycle contract, then streams bytes from GREEN-API's download URL into the stage file bucket. The chosen bounded exception allows **this provider media bridge** to pass bytes through Lambda; ordinary client uploads/downloads still transfer directly to S3 and never pass through API Gateway or Lambda. The worker must validate provider hosts, size and type, avoid logging tokenized URLs, and surface a failed or quota-blocked media state instead of implying a file is available. [GREEN-API supplies media download URLs](https://green-api.com/en/docs/api/receiving/notifications-format/incoming-message/ImageMessage/), whose availability is limited by WhatsApp.

Outgoing media uses an existing ready, same-project file ID. The utility requests a fresh temporary File Management download URL and asks GREEN-API to [send the file by URL](https://green-api.com/en/docs/api/sending/SendFileByUrl/). Because provider fetching can occur after send acceptance, a spike must verify URL lifetime and failure status before relying on this route; an upload-to-GREEN fallback would be designed only if the trial requires it. Provider acceptance is not proof of delivery.

Extend File Management with configurable **per-project storage quota and trash duration**, retaining 5 GB and 14 days as defaults. Add a **per-file deletion protection switch, off by default**. When on, normal and force deletion are blocked until the protection is cleared through an authorized operation; when off, the existing lifecycle applies. Communication does not set protection automatically or assign a CPA file policy. Protected files still count against quota. The existing 100 MB per-file limit remains unless a separate product decision changes it.

### Usage and cost

Each installation needs regional, versioned AWS-equivalent rates. The current pricing contracts and seed rates assume `il-central-1`; a Frankfurt installation must use verified Frankfurt rates, not reuse Israel prices. Keep actual AWS account billing separate from project-attributable usage estimates.

The media bridge has no standing container or NAT gateway in the recommended design. As an illustration, **1,000 media transfers/month**, **512 MB Lambda memory**, and **20 seconds per transfer** consume 10,000 GB-seconds: about **$0.13 of Arm compute** before free tier at the [published $0.0000133334/GB-second example rate](https://aws.amazon.com/lambda/pricing/), plus less than a cent of invocation charges. S3 storage, PUT requests, logs, retries, and the GREEN-API plan are additional. This is an example, not a quote; measure actual file sizes, transfer duration, and region rates. Lambda has [internet access without attaching it to our VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html), avoiding a NAT gateway's fixed hourly charge.

## Missing pieces

- Target-aware configuration and identity preflight, with explicit approved account/region/principal per installation; safe regional pricing and metering configuration; no in-place target region change.
- Communication module and public contracts, GREEN connection credential handling, queues, idempotent workers, group observation, history, send-command state, and event delivery.
- File Management's project quota/trash settings, per-file protection, and an internal media registration/completion boundary that preserves its existing authorization and accounting rules.
- CPA integration and cutover from the separate group-discovery endpoint; reconcile CPA's older dedicated-service architecture pages with this approved modular deployment choice.
- Monitoring for webhook delay, queue age, gap/uncertain send, media failures, group freshness, and failed consumer delivery.

## Spikes and experiments

| Question | Small test | Decision rule |
| --- | --- | --- |
| Can the bot's join and leave be observed reliably without a webhook? | Repeat the existing `getChats`/`getGroupData` POC on the dedicated bot, including delayed sync, provider error, and a real leave | Publish confirmed transitions only with repeatable evidence; otherwise expose unknown state and choose a stronger provider method |
| Can provider media be copied through File Management? | Stream representative voice, image, document, and near-limit files through the internal file path; inject retry, expiration, and quota failure | Use Lambda bridge if bytes, metadata, quota, and recovery remain correct within time/memory limits; reconsider worker runtime if not |
| Can GREEN fetch temporary outgoing file URLs reliably? | Send files after queue delay and test expired URLs, failure status, and repeated attempts | Keep direct URL sending only if fetch and status behavior are reliable; otherwise test a staged GREEN upload path |
| Can a timed-out send be reconciled? | Inject timeout/crash around the provider call and compare status webhook, GetMessage, and outgoing journal evidence | Preserve uncertain state unless evidence proves accepted or rejected; never infer rejection from an empty search |
| Does one installation cover CPA's peak? | Run representative 200+ group, message, media, and consumer-delivery load in an isolated stage | Agree freshness and recovery thresholds from measurements before broad use |

## Open questions

- Exact conversation-record retention, export, and deletion choices for future projects; CPA's own retention remains its application policy.
- Which credential or role may clear a protected file, and whether protection is an accidental-deletion guard or a stronger administrative hold. The switch remains off by default either way.
- Measured group-state and message freshness targets, provider gap recovery window, and operational owner for inconclusive sends.
- How future applications register and authenticate their event endpoint, beyond the first configured CPA consumer.

No material new library is required at this architecture level. Detailed schemas, routes, IAM, capacity, and testing belong to the later implementation plan.

The [ticket breakdown](WhatsApp-Communication-Utility-Ticket-Breakdown) links the implementation slices and their dependency graph.
