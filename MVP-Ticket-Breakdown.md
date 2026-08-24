# Ticket Breakdown — Reusable Utility Services MVP

**Status:** Ready for implementation planning  
**Epic:** [Product Requirements (Epic)](./Product-Requirements-Epic)  
**Architecture:** [Architecture](./Architecture)  
**Execution Project:** [Utility Services MVP](https://github.com/users/noamtz/projects/2)

**Issues:** [Repository issue tracker](https://github.com/noamtz/utility-services/issues)

**Last updated:** 2026-08-14

## Epic summary

Build an invite-only reusable File Management service that lets an owner create a project, issue a server-side credential, integrate through a language-agnostic REST API, manage public and private files, and see project-attributable AWS-equivalent usage cost. The MVP is successful when the owner and one invited developer each connect a real project within three days and complete the public/private upload-and-download flow within five minutes of receiving access.

This is a greenfield build. The repository has no application scaffold, manifests, or established application paths, so RUS-01 establishes the physical layout. Later tickets inherit that layout and are described here by logical ownership area rather than speculative filenames.

## Tracking rules

- **Ready:** the issue is open and has no open native GitHub `blocked by` relationships; it may enter `$piv-plan-implementation`.
- **Blocked:** one or more native GitHub `blocked by` relationships point to an open issue. This is derived state, not a label or Project status.
- **In progress:** implementation has started.
- **Done:** acceptance criteria and ticket-level validation have passed.
- GitHub Issues own actionable ticket content and native dependency relationships. The GitHub Project owns live execution status and wave. This wiki page owns stable scope and the human-readable dependency map.
- Do not create `ready` or `queued` labels or copy transient readiness into this page. Native issue relationships are the only readiness source.
- Plan dependent tickets just in time, after their dependencies are implemented.
- Do not deploy or modify AWS resources until the owner explicitly authorizes that external action.
- Keep deferred architecture decisions and PRD non-goals out of these tickets.

## Ticket index

| Ticket | Testable concern | Initial readiness | Depends on | Execution wave |
|---|---|---|---|---:|
| [RUS-01](https://github.com/noamtz/utility-services/issues/1) | Deployable application foundation | Ready | None | 1 |
| [RUS-02](https://github.com/noamtz/utility-services/issues/2) | Invite-only owner and project control | Queued | RUS-01 | 2 |
| [RUS-03](https://github.com/noamtz/utility-services/issues/3) | Project credential lifecycle and authentication | Queued | RUS-02 | 3 |
| [RUS-04](https://github.com/noamtz/utility-services/issues/4) | Versioned pricing and usage ledger foundation | Queued | RUS-02 | 3 |
| [RUS-05](https://github.com/noamtz/utility-services/issues/5) | Direct upload and file metadata lifecycle | Queued | RUS-03, RUS-04 | 4 |
| [RUS-06](https://github.com/noamtz/utility-services/issues/6) | Private download and stable public access | Queued | RUS-05 | 5 |
| [RUS-07](https://github.com/noamtz/utility-services/issues/7) | Trash, restore, purge, and force deletion | Queued | RUS-05 | 5 |
| [RUS-08](https://github.com/noamtz/utility-services/issues/8) | Download metering, reconciliation, and pricing gate | Queued | RUS-04, RUS-05, RUS-06 | 6 |
| [RUS-09](https://github.com/noamtz/utility-services/issues/9) | Complete dashboard and integration experience | Queued | RUS-03 through RUS-08 | 7 |
| [RUS-10](https://github.com/noamtz/utility-services/issues/10) | Service protection and production observability | Queued | RUS-03, RUS-05, RUS-07, RUS-08 | 7 |
| [RUS-11](https://github.com/noamtz/utility-services/issues/11) | End-to-end activation and release-readiness proof | Queued | RUS-09, RUS-10 | 8 |

## Tickets

### RUS-01 — Establish the deployable application foundation

**Outcome:** A minimal modular SST application can be installed, checked, tested, built, and synthesized for isolated stages without yet implementing product behavior.

**Acceptance criteria**

- Establish one TypeScript workspace covering infrastructure, Lambda code, shared contracts, tests, and the React/Vite dashboard while preserving the architecture's logical module boundaries.
- Establish a local Git checkout connected to `noamtz/utility-services` while preserving the existing AI-layer files; create or push the initial application branch only with the owner's explicit authorization.
- Add the SST configuration with `il-central-1` as the regional default and deterministic developer, pull-request, and production stage naming.
- Add an `sst.aws.StaticSite` React/Vite shell and an API Gateway HTTP API with a health operation; no file bytes pass through the API.
- Establish shared runtime validation, response/error envelopes, request correlation, structured logging, tracing, and sensitive-value redaction seams. Select and record the concrete schema-validation library during this ticket's implementation planning.
- Establish verified install, development, test, type-check, lint, build, and infrastructure-synthesis commands and record them in `AGENTS.md` and `README.md`.
- Configure production data-resource retention defaults so later stateful resources cannot be accidentally destroyed with the production stack.
- Add automated tests for stage/region policy, shared envelopes, validation failures, and redaction behavior.
- Keep all AWS changes local to synthesis/tests unless the owner separately authorizes deployment.

**Per-ticket context**

- Architecture: Recommended approach; Stack & libraries; Deployment and region; Module boundaries; API evolution and integration instructions.
- Repository seam: this ticket creates the physical layout that every later ticket must inherit.
- Guardrails: one modular SST application, TypeScript throughout, AWS-generated domains, no invented microservice deployments.

**Estimated touch points:** root workspace/manifests, SST infrastructure entry point, dashboard shell, API/shared foundations, test configuration, `AGENTS.md`, and `README.md` (final paths selected in the implementation plan).  
**Rough size:** 900–1,500 lines including tests.  
**Depends on:** None.  
**Parallelization:** Run alone; it defines shared paths and contracts.

### RUS-02 — Deliver invite-only owner identity and project control

**Outcome:** An invited owner can sign in to the dashboard and create, list, and inspect owner-only projects with File Management enabled.

**Acceptance criteria**

- Provision an invite-only Cognito User Pool with public self-registration disabled and connect it to API Gateway authorization for dashboard/control routes.
- Implement dashboard sign-in/sign-out/session handling and a minimal authenticated project view.
- Add the core/control DynamoDB table and access patterns for owner-only projects, opaque internal/public project identifiers, enabled utilities, and bounded File Management settings.
- Implement validated create, list, and inspect project operations; File Management is the only utility available in the MVP.
- Persist upload/download URL lifetimes independently with 1–60 minute bounds and 15/5 minute defaults.
- Derive owner context only from the validated Cognito token; never authorize from a caller-supplied owner or project identifier.
- Apply production retention behavior to the control table.
- Prove unauthenticated, wrong-owner, malformed-input, and cross-owner access are denied without exposing authorization internals.

**Per-ticket context**

- PRD: MVP items 1–2; Target User & JTBD; invite-only product constraint.
- Architecture: Identity and control plane; Core/control table; Dashboard users; Deployment and region.
- Security seam: verified dashboard identity is the only source of owner context.

**Estimated touch points:** identity/control infrastructure, core data access, control API slices, dashboard authentication/project slices, and boundary tests.  
**Rough size:** 1,000–1,600 lines including tests.  
**Depends on:** RUS-01.  
**Parallelization:** Run alone after RUS-01; RUS-03 and RUS-04 may branch from its implemented project contract.

### RUS-03 — Implement project credential lifecycle and authentication

**Outcome:** An owner can issue, replace, and revoke a server-side project credential, and utility handlers receive trusted project context only after cryptographic verification.

**Acceptance criteria**

- Implement a split credential shape with a non-secret lookup identifier and high-entropy secret material.
- Store only a cryptographic hash of the secret; display plaintext once at issuance and never return it later.
- Implement validated issue, list-metadata, revoke, and replace control operations owned by the authenticated project owner.
- Implement project bearer-credential parsing and safe verification that resolves trusted internal project context and enabled-utility state.
- Reject revoked, replaced, malformed, suspended, unknown, and wrong-project credentials with the shared error envelope.
- Prevent credentials and full bearer headers from appearing in application logs, traces, URLs, examples, or stored records.
- Preserve multiple-key/replacement semantics needed for safe rotation without exposing stored secret material.
- Add explicit tests for one-time display, hash-only persistence, revocation/replacement, utility enablement, constant-behavior failure handling, and cross-project isolation.

**Per-ticket context**

- PRD: MVP item 3; five-minute activation goal.
- Architecture: API key data model; Consuming applications; Project authentication module; Security, abuse, and cost guardrails.
- Contract seam: downstream utility routes consume only the verified project context produced here.

**Estimated touch points:** control-plane credential slice, project-authentication module, API authorizer/middleware, secret-redaction tests, and shared project-context contract.  
**Rough size:** 800–1,400 lines including tests.  
**Depends on:** RUS-02.  
**Parallelization:** Can run in parallel with RUS-04 after RUS-02; keep credential and usage modules separate.

### RUS-04 — Establish versioned pricing and the usage ledger

**Outcome:** Project-attributable usage can be recorded idempotently against immutable prices and projected into a current-calendar-month AWS-equivalent USD view.

**Acceptance criteria**

- Add the usage/pricing DynamoDB table and access patterns for immutable pricing versions, append-only usage events, monthly aggregates, storage intervals/checkpoints, deduplication, quarantine, and metering watermarks.
- Capture applicable published AWS list rates through versioned deployment configuration; do not build a pricing-management UI or automated refresh.
- Resolve the effective price version by event occurrence time and never rewrite historical event amounts after a later rate becomes effective.
- Provide an idempotent usage-recording contract for project, metric, quantity, source identifier, occurrence time, and applied price version.
- Build rebuildable current-calendar-month projections by metric and total USD, explicitly labeled AWS-equivalent usage cost rather than an AWS invoice allocation.
- Establish storage byte-time interval/checkpoint semantics that can split across month and pricing-version boundaries.
- Track freshness independently from cost and expose stale/incomplete state to consumers.
- Test idempotency, rate-boundary selection, month boundaries, fractional quantities/rounding, aggregate rebuild, quarantine, and exclusion of free tiers, discounts, credits, taxes, and shared infrastructure.

**Per-ticket context**

- PRD: MVP item 6; useful project attribution success metric.
- Architecture: Usage table; Usage pricing and metering; Storage and upload metering; Usage reliability and reconciliation.
- Contract seam: file workflows record usage through this module without owning pricing logic.

**Estimated touch points:** usage/pricing infrastructure, pricing configuration, ledger/aggregate services, query contracts, and calculation/idempotency tests.  
**Rough size:** 1,000–1,600 lines including tests.  
**Depends on:** RUS-02.  
**Parallelization:** Can run in parallel with RUS-03 after RUS-02.

### RUS-05 — Deliver direct upload and file metadata lifecycle

**Outcome:** An authenticated project can request a constrained upload URL, send bytes directly to S3, and observe one correctly finalized file record and its usage.

**Acceptance criteria**

- Add the file DynamoDB table, one private stage file bucket with Block Public Access, and production retention behavior.
- Implement validated `/v1` upload authorization using trusted project context, server-generated file/public identifiers, immutable visibility, and object keys shaped as `projects/{internalProjectId}/files/{fileId}`.
- Validate name, media type, declared size, 100 MB per-file limit, URL lifetime, and the 5 GB retained-storage quota before issuing the upload URL.
- Return a complete opaque presigned `PUT` URL constrained to the intended object and declared properties; never expose bucket names, object keys, or AWS internals in the public response.
- Model pending, ready, and failed upload states explicitly so unused/expired authorizations do not become completed files or accrue storage.
- Process S3 completion notifications idempotently, verify completion metadata, finalize the file exactly once, and record upload/storage usage through RUS-04.
- Implement project-scoped list and metadata operations that never treat a file ID as authorization.
- Test duplicate/out-of-order notifications, missing or mismatched objects, quota races, wrong-project access, caller-chosen key attempts, URL expiry, and the guarantee that file bytes bypass Lambda/API Gateway.

**Per-ticket context**

- PRD: MVP item 5, upload half; public/private trust guardrail.
- Architecture: File table; File contracts and project isolation; Presigned transfers; Storage and upload metering.
- Seams: verified project context from RUS-03 and usage-recording contract from RUS-04.

**Estimated touch points:** file infrastructure, upload/list/metadata vertical slices, S3 completion processor, quota service, presigning adapter, and integration/boundary tests.  
**Rough size:** 1,200–1,900 lines including tests.  
**Depends on:** RUS-03 and RUS-04.  
**Parallelization:** Run alone; it establishes the file repository/state contract used by RUS-06 and RUS-07.

### RUS-06 — Deliver private download and stable public access

**Outcome:** Private files are available only to the owning project, while public files have stable service URLs that revalidate state and redirect to fresh temporary S3 downloads.

**Acceptance criteria**

- Implement authenticated `/v1` private download authorization using only trusted project context and project-scoped file lookup.
- Implement the stable `/files/public/{publicProjectId}/{publicFileId}` service route and allow it only for ready, public files belonging to that public project identity.
- Generate fresh bounded presigned `GET` URLs and return complete URLs as opaque values; the public route redirects without exposing bucket/key internals.
- Keep visibility immutable after file creation and reject private, missing, pending, trashed, purged, or mismatched files through the public route.
- Apply the project-specific 1–60 minute download lifetime with the five-minute default.
- Never log full presigned URLs or sensitive query strings.
- Preserve S3 range/retry behavior by keeping bytes out of Lambda and API Gateway.
- Add explicit tests for cross-project file IDs, guessed public IDs, private-file exposure, state transitions, expired URLs, range-capable redirects, and redacted logs.

**Per-ticket context**

- PRD: public/private upload-and-download flow and trust guardrail.
- Architecture: File contracts and project isolation; Presigned transfers; private bucket invariant.
- Release blocker: any cross-project access or private-file exposure fails the ticket.

**Estimated touch points:** private-download and public-redirect slices, file lookup policies, presigning adapter extensions, route tests, and security tests.  
**Rough size:** 700–1,200 lines including tests.  
**Depends on:** RUS-05.  
**Parallelization:** Can run in parallel with RUS-07 after RUS-05 if both preserve the established file repository contract.

### RUS-07 — Implement trash, restore, scheduled purge, and force deletion

**Outcome:** Normal deletion is recoverable for 14 days, restoration preserves identity, and permanent deletion is explicit, idempotent, and reflected correctly in quota and storage cost.

**Acceptance criteria**

- Implement normal delete as an idempotent transition to `trashed` with `purgeAt` 14 days later; immediately block private and public downloads.
- Keep the object at the same project-scoped key and continue counting its bytes toward retained quota and storage cost while trashed.
- Implement restore within the retention window using the same project, file, public, and object identities.
- Add a purge-time access pattern and scheduled EventBridge/Lambda worker that permanently removes due objects and closes active storage intervals.
- Implement explicit `force=true` deletion through the same permanent-removal operation, bypassing trash without duplicating behavior.
- Make partial object/metadata/usage failures retryable and idempotent; repeated deliveries must not corrupt state or double-close usage.
- Ensure purged files cannot be restored and leave only the retention/usage evidence required by policy.
- Test state-transition legality, repeated trash/restore/purge calls, purge timing, force-delete confirmation, partial retries, quota release only after physical removal, and cross-project denial.

**Per-ticket context**

- Architecture: File lifecycle; Storage and upload metering; 14-day trash decision; scheduled purge rationale.
- Security/release blockers: irreversible unintended deletion and cross-project deletion.
- Seams: file state contract from RUS-05 and storage interval contract from RUS-04.

**Estimated touch points:** deletion/restore API slices, purge index/repository extension, scheduled worker infrastructure, storage-interval integration, and lifecycle tests.  
**Rough size:** 900–1,500 lines including tests.  
**Depends on:** RUS-05.  
**Parallelization:** Can run in parallel with RUS-06 after RUS-05.

### RUS-08 — Implement download metering, reconciliation, and the pricing gate

**Outcome:** Successful S3 downloads produce replayable, deduplicated project usage with trustworthy byte quantities, while failures and ambiguity are quarantined and non-zero download pricing remains gated by evidence.

**Acceptance criteria**

- Provision a CloudTrail trail with advanced selectors limited to required `GetObject` data events for the stage file bucket and deliver compressed logs to a separate private log bucket.
- Apply 90-day retention to raw CloudTrail logs and processed-event deduplication records, 14-month retention to compact usage-ledger detail, and indefinite retention to monthly aggregates.
- Trigger an asynchronous log processor from delivered log objects and accept only successful in-scope `GetObject` events.
- Attribute project identity from the enforced object prefix, meter `additionalEventData.bytesTransferredOut`, deduplicate by CloudTrail `eventID`, and record usage through RUS-04.
- Count actual reuse/range request activity; expired, failed, and unused URLs must not create successful download usage.
- Quarantine missing, malformed, ambiguous, failed, or unattributable events with enough evidence for review; never silently charge them.
- Implement replay/reconciliation that can rebuild projections without double-counting and advance the metering watermark only through processed evidence.
- Pass the non-production acceptance exercise for full, range, cancelled, repeated, expired/failed, and unused presigned downloads, verifying bytes, attribution, deduplication, quarantine, and replay. Keep non-zero download pricing disabled unless the decision rule passes.

**Per-ticket context**

- Architecture: Download metering; Usage reliability and reconciliation; Spikes & experiments acceptance gate.
- Release blocker: double-counting or silent metering loss.
- Seams: successful download paths from RUS-06 and usage ledger from RUS-04.

**Estimated touch points:** CloudTrail/log-bucket infrastructure, delivered-log processor, dedup/quarantine/replay services, pricing feature gate, retention policies, fixtures, and acceptance tests.  
**Rough size:** 1,200–1,900 lines including tests and acceptance harness.  
**Depends on:** RUS-04, RUS-05, and RUS-06.  
**Parallelization:** Starts after the download path is implemented; RUS-07 may finish independently.

### RUS-09 — Complete the dashboard and five-minute integration experience

**Outcome:** An invited owner can complete the entire project, credential, file, settings, and usage journey from one dashboard and copy a safe REST integration path.

**Acceptance criteria**

- Turn the authenticated shell into project create/select/detail flows with File Management as the sole enabled utility.
- Add project settings for bounded upload/download lifetimes with defaults and clear expiry behavior.
- Add credential issue, one-time reveal/copy, metadata, revoke, and replace flows with a prominent server-side-secret warning.
- Add file upload authorization, list, inspect, private download, public URL copy, trash, restore, and explicit force-delete interactions.
- Display current calendar-month AWS-equivalent usage cost in USD, metric breakdown, pricing version, and `last metered at`/stale state; never label it as an AWS invoice or customer bill.
- Provide canonical copyable `/v1` `curl` examples that use complete opaque transfer URLs and do not place real credentials in browser code, URLs, logs, or repository content.
- Make loading, eventual-consistency, expired-URL, empty, validation, authorization, stale-metering, and destructive-confirmation states understandable.
- Add frontend component/integration tests for the critical owner journey and secret/public/private safety messaging.

**Per-ticket context**

- PRD: all six MVP journey items; five-minute time-to-first-value metric.
- Architecture: Identity and control plane; API evolution and integration instructions; per-project usage display.
- Seams: consume implemented control, credential, file, lifecycle, and usage contracts without duplicating domain logic in the dashboard.

**Estimated touch points:** dashboard routes/components/state/API client, integration-instruction content, UI tests, and end-to-end browser fixtures.  
**Rough size:** 1,200–1,900 lines including tests.  
**Depends on:** RUS-03, RUS-04, RUS-05, RUS-06, RUS-07, and RUS-08.  
**Parallelization:** Can run in parallel with RUS-10 after its dependencies are implemented; ownership is dashboard-only.

### RUS-10 — Add service protection and production observability

**Outcome:** Transfer authorization and asynchronous processing fail safely under abuse, suspension, backlog, and operational faults, with actionable production signals and no secret leakage.

**Acceptance criteria**

- Enforce 60 control-API requests per verified project per minute before issuing transfer URLs, with deterministic retry/error behavior.
- Support rapid suspension of a project key and an entire project; suspended context cannot authorize file or transfer operations.
- Verify least-privilege IAM for each Lambda and stage resource, including project-prefixed S3 operations wherever runtime policy construction allows.
- Enforce HTTPS assumptions, AWS-managed encryption at rest, private buckets, Block Public Access, and production retention/lifecycle policies.
- Apply structured redaction to credentials, bearer headers, presigned query strings, and other sensitive values across logs, traces, errors, and metrics.
- Add production alarms/metrics for authentication failures, throttling, Lambda errors, asynchronous backlog, metering failures/quarantine, stale watermarks, and unexpected request rates.
- Make retries, dead-letter/quarantine paths, and operational correlation identifiers observable without revealing authorization internals.
- Add automated abuse, suspension, redaction, policy, and alarm-configuration tests.

**Per-ticket context**

- Architecture: Security, abuse, and cost guardrails; Usage reliability and reconciliation; least-privilege rule.
- Release blockers: credential leakage, silent metering loss, and unintended public access.
- Boundary: operational controls may wrap domain slices but must not change public contracts established earlier.

**Estimated touch points:** shared authorization/rate-limit middleware, suspension checks, IAM/resource policy definitions, observability configuration, redaction fixtures, and operational tests.  
**Rough size:** 800–1,400 lines including tests.  
**Depends on:** RUS-03, RUS-05, RUS-07, and RUS-08.  
**Parallelization:** Can run in parallel with RUS-09 after RUS-08; avoid dashboard files.

### RUS-11 — Prove end-to-end activation and release readiness

**Outcome:** The complete MVP is demonstrably safe, attributable, recoverable, and usable within the product's five-minute activation target.

**Acceptance criteria**

- Add an automated end-to-end journey covering invited sign-in, project creation, key issuance, upload, completion, list/inspect, private download, stable public access, trash, restore, force delete, and usage visibility.
- Exercise two independent owners/projects and prove cross-owner, cross-project, guessed-ID, and private-through-public-path access fails at every relevant boundary.
- Prove key replacement/revocation, URL expiry, quota boundaries, rate limiting, duplicate asynchronous delivery, purge retry, quarantine, replay, and stale-metering presentation.
- Verify all externally visible errors use the shared envelope and expose no AWS internals, bucket names, keys, secrets, stack traces, or full presigned URLs.
- Produce a clean, copyable `curl` activation walkthrough and time it from key availability to first successful upload/download; the target is five minutes without project-specific infrastructure work.
- When the owner authorizes a non-production deployment, run the CloudTrail transfer matrix from RUS-08 with disposable files and retain the evidence and pricing-gate decision.
- Run the full test, type-check, lint, build, synthesis, and security validation suite and record results.
- Conduct the two-user/three-day product experiment when the MVP is available; record observed activation time, trust failures, attribution usefulness, repeated work avoided, and follow-up product decisions on the epic.

**Per-ticket context**

- PRD: Hypothesis; MVP; all Success Metrics; disposable-file validation constraint.
- Architecture: Spikes & experiments; all release-blocking security and metering rules.
- Boundary: this proves the assembled system; scope expansion and deferred features are defects in the ticket, not bonuses.

**Estimated touch points:** end-to-end suites/fixtures, integration walkthrough, validation scripts, release evidence, and wiki experiment results.  
**Rough size:** 700–1,200 lines including tests and documentation.  
**Depends on:** RUS-09 and RUS-10.  
**Parallelization:** Run after all implementation waves; external deployment remains separately authorized.

## Dependency graph

```mermaid
flowchart TD
    R01[RUS-01 Foundation] --> R02[RUS-02 Owner and project control]
    R02 --> R03[RUS-03 Project credentials]
    R02 --> R04[RUS-04 Pricing and usage ledger]
    R03 --> R05[RUS-05 Direct upload]
    R04 --> R05
    R05 --> R06[RUS-06 Private/public download]
    R05 --> R07[RUS-07 Trash and purge]
    R04 --> R08[RUS-08 Download metering]
    R05 --> R08
    R06 --> R08
    R03 --> R09[RUS-09 Dashboard and integration]
    R04 --> R09
    R05 --> R09
    R06 --> R09
    R07 --> R09
    R08 --> R09
    R03 --> R10[RUS-10 Protection and observability]
    R05 --> R10
    R07 --> R10
    R08 --> R10
    R09 --> R11[RUS-11 Activation proof]
    R10 --> R11
```

## Suggested execution order

1. **Wave 1:** RUS-01.
2. **Wave 2:** RUS-02 after RUS-01 is implemented.
3. **Wave 3 (parallel):** RUS-03 and RUS-04 after RUS-02 is implemented.
4. **Wave 4:** RUS-05 after RUS-03 and RUS-04 are implemented.
5. **Wave 5 (parallel):** RUS-06 and RUS-07 after RUS-05 is implemented.
6. **Wave 6:** RUS-08 after RUS-06; RUS-07 may complete independently before the next wave.
7. **Wave 7 (parallel):** RUS-09 and RUS-10 after their dependencies are implemented.
8. **Wave 8:** RUS-11 after RUS-09 and RUS-10 are implemented.

Plan each ticket just in time after its native GitHub blockers have closed so its plan uses real paths, contracts, and lessons rather than guesses.

## MVP coverage check

| Required outcome or architecture block | Owning ticket(s) |
|---|---|
| Deployable SST/TypeScript/React foundation and isolated stages | RUS-01 |
| Invite-only dashboard access and owner-only projects | RUS-02 |
| One-time project API keys, revocation, replacement, trusted project context | RUS-03 |
| Immutable prices, append-only usage, aggregates, freshness | RUS-04 |
| Direct constrained upload, metadata, quota, finalization | RUS-05 |
| Private download and stable revalidated public access | RUS-06 |
| 14-day trash, restore, purge, force delete | RUS-07 |
| CloudTrail bytes, deduplication, quarantine, replay, pricing gate | RUS-08 |
| Complete dashboard, cost view, and copyable integration guidance | RUS-09 |
| Rate limits, suspension, least privilege, redaction, alarms | RUS-10 |
| Cross-project/security regression suite and five-minute product experiment | RUS-11 |

## Explicitly deferred

Public signup, teams/roles, billing collection, invoices, custom domains, dedicated SDKs, multipart uploads, files larger than 100 MB, mutable visibility, rename/folders/versioning/processing, CloudFront file delivery, S3 Transfer Acceleration, multi-Region storage, customer-managed encryption keys, formal compliance/SLA work, automated rate refresh, and additional utility services remain outside this epic.
