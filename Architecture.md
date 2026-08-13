# Architecture — Reusable Utility Services

**Status:** Approved for implementation planning  
**Date:** 2026-08-12  
**Intent:** [Reusable Utility Services PRD](./Product-Requirements-Epic)

## Problem & goals

Solo and AI-assisted builders need to add generic capabilities to independent applications without rebuilding the same infrastructure for every project. The MVP must let an invited dashboard user create an owner-only project, enable File Management, issue a project API key, follow short REST instructions, manage public and private files, see per-project usage expressed in USD, and complete a first integration within five minutes. The architecture therefore optimizes for a small managed/serverless AWS footprint, language-independent contracts, direct and scalable file transfer, strict project isolation, deterministic usage charging, and a clean boundary for future utilities.

## First principles

- A project is the security, usage, and future billing boundary.
- Every file and usage event belongs to exactly one project.
- Project identity comes from a verified credential, never from an untrusted project ID supplied by a caller.
- File bytes must not pass through Lambda or API Gateway.
- The S3 bucket remains private regardless of a file's product-level visibility.
- Dashboard users and consuming applications are different security principals and use different authentication mechanisms.
- Billable usage is a product-defined charge derived from metered quantities and versioned rates; it is not an allocation of the AWS invoice.
- The first utility must be modular enough to establish a repeatable boundary without creating independently deployed microservices prematurely.

## Approaches considered

### 1. Control API with direct S3 transfer — selected

The REST API authenticates a project and authorizes a specific operation, then returns a short-lived S3 presigned URL. Applications upload or download file bytes directly with S3.

**Advantages:** smallest operational footprint; no AWS credentials or service SDK required by consumers; avoids API Gateway's payload limit; S3 handles transfer scaling, streaming, range requests, and retries; CloudFront can be added later without changing the REST contract if transfer URLs remain opaque.

**Trade-offs:** transfers require an authorization request followed by an S3 request; exact download usage is asynchronous; direct downloads are not edge-cached.

### 2. Proxy file bytes through the REST API

The application would upload and download through API Gateway and Lambda.

**Advantages:** superficially simpler single-request client flow and synchronous application-level metering.

**Trade-offs:** API Gateway HTTP APIs have a fixed 10 MB payload limit; Lambda adds transfer cost, latency, memory pressure, and failure modes. It is unsuitable for a generic file service.

### 3. Give projects scoped AWS access

Projects would receive AWS credentials or assume roles and call S3 directly.

**Advantages:** exposes S3 capabilities without a custom transfer API.

**Trade-offs:** couples consumers to AWS, IAM, SigV4, and AWS tooling; complicates onboarding and violates the language-agnostic five-minute integration goal.

## Recommended approach

Build one modular SST application in TypeScript. It contains a React/Vite static dashboard, a control plane for dashboard operations, a utility API for project applications, a File Management module, and an asynchronous usage-metering path. These are cohesive modules and deployment units inside one repository rather than independent microservices.

The dashboard is hosted as an SST `StaticSite` backed by private S3 assets and CloudFront. API Gateway v2 invokes Node.js Lambda functions. Cognito authenticates invited dashboard users. Custom high-entropy project credentials authenticate server-side application integrations. DynamoDB on-demand tables are divided by bounded context. A private S3 bucket stores project-scoped file objects. S3 presigned URLs carry file bytes directly between consuming applications and S3.

The production stage runs in `il-central-1`. SST stages isolate personal development, pull-request previews, and production. SST Console Autodeploy can build on Git pushes and create/remove PR stages; production data resources retain their contents if the production stack is removed.

## System shape

```text
Invited owner ── Cognito ──> React/Vite dashboard (CloudFront + S3)
                                  │
                                  ▼ JWT
                          Dashboard/control API
                                  │
                         projects, keys, usage

Server-side application ── project API key ──> Utility REST API
                                                   │
                                      authorize + create transfer URL
                                                   │
                         ┌─────────────────────────┴────────────────────────┐
                         ▼                                                  ▼
                 DynamoDB metadata                               Private S3 file bucket
                                                                          ▲
                                                 direct presigned PUT/GET │

S3 events + CloudTrail S3 data events ──> metering processor ──> usage ledger/aggregates
```

## Key decisions

### Stack & libraries

- **Language:** TypeScript on a current SST-supported Node.js Lambda runtime. TypeScript provides one language across the dashboard, API, shared contracts, metering, and infrastructure. SST officially supports Node.js functions; its Python runtime support is community-maintained.
- **Infrastructure and workflow:** SST. It owns AWS resources, stages, local development, resource linking, Git-based deployment, and PR environments.
- **Dashboard:** React with Vite, deployed by `sst.aws.StaticSite` to S3 and CloudFront. The dashboard has no server-rendering or SEO requirement, so a static SPA is the leanest fit.
- **API:** Amazon API Gateway HTTP API with Lambda integrations. Keep dashboard/control routes and project utility routes logically separate even if SST initially deploys them through one gateway.
- **AWS integration:** modular AWS SDK for JavaScript v3 packages.
- **Runtime foundations:** schema validation at every REST boundary plus structured logging, metrics, and tracing. AWS Lambda Powertools is the preferred managed-runtime helper; the exact schema library may be finalized during implementation planning.
- **Infrastructure alternative rejected:** AWS CDK directly. It is viable, but SST supplies a more efficient full-stack development and stage workflow for this product.
- **Frontend-hosting alternative rejected:** Amplify Hosting. It is viable, but SST already provides Git deployments and whole-stack PR stages while keeping the deployment model unified.

### Deployment and region

- Deploy regional resources to **AWS Israel (Tel Aviv), `il-central-1`** for low latency to the initial users.
- Use one independently named SST stage per developer, branch/PR environment, and production environment.
- Use one private file bucket per stage, not one bucket per project.
- Keep object-transfer URLs opaque to clients so file delivery can move behind CloudFront or S3 Transfer Acceleration later without changing the control API.
- A multi-Region design is deliberately deferred; it does not help validate the MVP hypothesis.

### Module boundaries

- **Identity and control plane:** dashboard identity, owner-only projects, enabled utilities, project API-key lifecycle, integration instructions, and project usage views.
- **Project authentication:** project-key parsing, hash verification, revocation, and enabled-utility checks. It returns trusted project context to utility handlers.
- **File Management utility:** file metadata and the upload, download, list, inspect, and delete contracts.
- **Transfer data plane:** private S3 storage and time-limited presigned operations; no Lambda file proxy.
- **Usage and pricing:** immutable billable events, versioned rates, current-period aggregates, and metering freshness.
- **Shared foundations:** validated REST envelopes, error semantics, idempotency, logging, tracing, and project-context propagation.

Future utilities should use the same project-authentication and usage contracts but own their domain behavior and storage. They should not be forced into the File Management data model.

### Data model

Use DynamoDB on-demand tables separated by bounded context rather than one cross-domain table or a relational database.

#### Core/control table

- **Project:** exactly one Cognito owner; includes an opaque internal ID, a separate opaque public project ID, and File Management settings including bounded upload/download URL lifetimes.
- **Enabled utility:** records which utility contracts a project may use. Only File Management exists in the MVP.
- **API key:** belongs to one project; stores a public key identifier, secret hash, display metadata, status, and lifecycle timestamps. It never stores the plaintext secret.

#### File table

- **File:** belongs to exactly one project; records an opaque file ID, optional public file ID, product-level visibility, original name, media type, size, storage key, status, and lifecycle timestamps.
- File access is keyed or queried through project identity. A file ID alone is never treated as authorization.
- Object keys are opaque and project-scoped:

```text
projects/{internalProjectId}/files/{fileId}
```

S3 prefixes are an organization and IAM-policy boundary, not folders exposed to users.

#### Usage table

- **Pricing plan/version:** immutable rates with effective times and USD as the MVP currency.
- **Usage event:** append-only project, metric, quantity, occurrence time, source event ID/idempotency key, and applied price version.
- **Usage aggregate:** project and calendar-month totals by metric plus the accrued USD charge and metering watermark.
- **Storage interval/checkpoint:** enough state to calculate byte-time from completed upload until deletion and to split usage across pricing changes and billing periods.

Raw events remain authoritative; aggregates are rebuildable projections for fast dashboard reads.

### Authentication and authorization

#### Dashboard users

- Amazon Cognito User Pools provides invite-only authentication; public self-registration is disabled.
- API Gateway validates Cognito access tokens on dashboard/control routes.
- Project operations require the token subject to match the project's owner. Shared projects, teams, and roles are non-goals.

#### Consuming applications

- Project credentials are opaque high-entropy secrets sent as bearer credentials over HTTPS.
- Use a split key shape containing a non-secret lookup identifier and secret material. Store only a cryptographic hash of the secret and compare it safely.
- Show the plaintext key only once. Permit revocation and replacement; never return stored credentials later.
- Do not use native API Gateway API keys as authentication. They may be considered later for usage-plan throttling, but AWS does not recommend them as an authorization mechanism.
- The authorizer resolves the project from the verified key and ensures File Management is enabled. Handlers use only that trusted project context.
- Project API keys are **server-side credentials only**. They must not be embedded in browser JavaScript, mobile binaries, repositories, URLs, or logs. Browser-safe delegated upload/download authorization is deferred.

### File contracts and project isolation

The MVP exposes REST operations for:

- request upload authorization;
- request private download authorization;
- retrieve file metadata;
- list project files;
- move a file to trash;
- restore a trashed file;
- permanently delete a file with an explicit `force=true` flag.

Public and private visibility is chosen when the file is created and is immutable in the MVP. Rename, folders, visibility changes, arbitrary metadata, file versioning, and advanced processing are deferred.

Public access uses a stable, project-scoped URL such as:

```text
/files/public/{publicProjectId}/{publicFileId}
```

The endpoint verifies that the file belongs to that public project identity and is public, then redirects to a short-lived S3 GET URL. It does not expose the bucket or make a prefix browsable. Private download authorization requires the project key and returns a short-lived S3 GET URL.

Upload authorization generates the server-owned project prefix and file identity; callers cannot select an S3 key or project prefix. The upload request is constrained to the intended object and declared properties. S3 completion events finalize file metadata and make the upload billable.

Normal deletion changes the file state to `trashed`, makes private and public downloads unavailable, and sets a `purgeAt` time 14 days later. The object remains under the same project-scoped key so the owner can restore it during that window. A scheduled EventBridge-triggered Lambda queries a DynamoDB purge-time index and permanently removes due objects and their active metadata; it is idempotent and retries partial failures. This avoids S3 lifecycle expiration for trash because S3 expiration age is based on object creation, not the time an existing object was trashed. An explicit `force=true` delete bypasses trash and permanently removes the object immediately through the same purge operation. Trashed bytes continue to count toward storage usage, AWS-equivalent cost, and the project storage quota until permanent removal.

The bucket has S3 Block Public Access enabled. Lambda permissions are least-privilege and scoped to the service bucket and required project-prefixed operations as closely as runtime policy construction permits.

### Presigned transfers

- Use short-lived presigned S3 `PUT` URLs for direct uploads and `GET` URLs for direct downloads.
- Presigned URLs are always temporary. A project owner may configure upload and download lifetimes independently from 1 to 60 minutes. Defaults are 15 minutes for uploads and 5 minutes for downloads. There is no permanent-presigned-URL flag; a client requests a fresh URL from the REST API when one expires.
- The stable public service URL is not a presigned URL. Each valid request is checked against project/file state and redirected to a newly generated temporary S3 `GET` URL.
- Limit each MVP file to 100 MB and use a single `PUT`. Multipart upload is deferred.
- Do not route file bodies through API Gateway or Lambda.
- Do not put CloudFront in front of the file bucket for the MVP. CloudFront remains only in front of the dashboard.
- Defer CloudFront file delivery, CloudFront uploads, and S3 Transfer Acceleration until measured geography, latency, file size, or traffic justifies their cost and complexity.

### Usage pricing and metering

The project page shows **current calendar-month AWS-equivalent usage cost in USD**. It is a deterministic calculation of metered, project-attributable usage multiplied by versioned published AWS list rates. It is not an allocation of the AWS account invoice and excludes free-tier effects, discounts, credits, taxes, and shared dashboard/API/Lambda/DynamoDB infrastructure.

The MVP cost includes project-attributable:

- S3 storage byte-time for completed files, including files retained in trash;
- S3 upload and download request quantities;
- actual outbound download bytes recorded by S3 `GetObject` data events; and
- CloudTrail S3 data-event quantities used for download metering.

Rates are copied from the applicable published AWS prices into versioned deployment configuration and applied to immutable usage events. Historical amounts never change when a new rate becomes effective. The dashboard shows a current calendar-month total, breakdown by metric, the rate version, and `last metered at` time. A pricing-management UI is deferred.

#### Download metering

Enable a CloudTrail trail with advanced selectors limited to required read data events on the service's file bucket. Deliver logs to a separate private log bucket. S3 object-created notifications for delivered CloudTrail log objects invoke an asynchronous metering processor.

The processor:

1. accepts successful `GetObject` data events for the file bucket;
2. obtains project identity from the enforced object-key prefix;
3. uses `additionalEventData.bytesTransferredOut` as the metered quantity;
4. deduplicates by CloudTrail `eventID`;
5. records an immutable usage event with the applicable price version;
6. updates the current project-period aggregate and watermark.

An unused or expired presigned URL produces no successful `GetObject` event and therefore no download charge. Reuse generates separate actual requests. Range requests are charged according to recorded transferred bytes rather than full object size.

CloudTrail data events are inexpensive at MVP scale but not free. Delivery is normally delayed by minutes and is not a real-time contract. Events lacking a trustworthy byte value or representing failures are quarantined rather than billed. Keep compressed raw CloudTrail logs and processed-event deduplication records for 90 days, compact usage-ledger detail for 14 months, and monthly aggregates indefinitely.

#### Storage and upload metering

S3 completion notifications confirm that bytes actually arrived. File-state transitions are idempotent so duplicate notifications cannot double-count. Storage accrues while a completed object physically exists, including its 14-day trash period, using its recorded size and time interval. Periodic aggregation/checkpointing closes elapsed storage intervals and updates the dashboard; permanent removal closes the current interval.

### Usage reliability and reconciliation

- Treat all asynchronous sources as at-least-once and design processors to be idempotent.
- Retain raw metering sources long enough to replay and rebuild aggregates.
- Store separate source identifiers for upload completion and CloudTrail events.
- Never silently bill malformed or incomplete events; record them for reconciliation.
- Monitor the age of the metering watermark and surface stale usage on the dashboard instead of presenting an outdated number as current.
- Account-level reconciliation against AWS usage/billing data is deferred until external billing is introduced. AWS billing data is not the source of per-project cost attribution.

### Security, abuse, and cost guardrails

- Require HTTPS for all dashboard, API, and S3 transfer interactions.
- Encrypt S3 and DynamoDB data at rest with AWS-managed encryption for the MVP; customer-managed KMS keys are deferred unless a later requirement justifies their operational cost.
- Enforce the 1-to-60-minute presigned-URL bounds and never log full URLs or credentials.
- Validate declared file size, media type, and name before issuing upload authorization; verify completion metadata before marking the file ready.
- Enforce the MVP guardrails before issuing transfer URLs: 100 MB per file, 5 GB of retained storage per project including trash, and 60 control-API requests per project per minute.
- Allow project keys and entire projects to be suspended rapidly.
- Use structured logs with secret and presigned-query redaction.
- Enable production alarms for authentication failures, metering failures/staleness, asynchronous backlogs, Lambda errors, and unexpected request rates.

### API evolution and integration instructions

- Version the public REST contract under `/v1`.
- Keep response/error envelopes consistent across utilities.
- Provide copyable `curl` examples as the canonical language-agnostic integration path. Additional examples may be generated from the same contract but dedicated SDKs are deferred.
- The dashboard must warn that project API keys are server-side secrets.
- Return complete transfer URLs and require clients to treat them as opaque. Do not require clients to construct S3 endpoints or understand AWS.

## Missing pieces

The greenfield repository currently has no application implementation. The chosen architecture requires the following building blocks to exist before the MVP can operate:

- SST application and stage policy for personal, PR, and production environments.
- React/Vite dashboard and invite-only Cognito sign-in.
- Dashboard/control and project utility REST contracts.
- Core, file, and usage DynamoDB tables with their access patterns defined.
- Project-key issuance, one-time display, verification, revocation, and replacement.
- Private file and CloudTrail log buckets with lifecycle and retention policies.
- File upload finalization, 14-day recoverable trash, restore, scheduled purge, and force-delete behavior.
- CloudTrail read-data-event trail, log ingestion, metering ledger, aggregates, and replay/reconciliation path.
- A versioned snapshot of the applicable published AWS rates for the metered S3 and CloudTrail dimensions.
- Per-project usage display with freshness state.
- End-to-end integration instructions and observable timing for the five-minute activation test.
- AWS-generated CloudFront and API endpoints for the MVP; custom domains and DNS are deferred.

## Spikes & experiments

No separate pre-implementation spike is required for the chosen architecture. The expensive decisions are either managed-service boundaries or have been made reversible by returning opaque transfer URLs.

CloudTrail byte metering has documented support but a few transfer-edge semantics are not contractual. Handle this as an implementation acceptance gate rather than a standalone spike:

**Question:** Do ordinary presigned S3 downloads produce trustworthy, deduplicable metering for the MVP's actual traffic patterns?

**Acceptance exercise:** In a non-production SST stage, observe CloudTrail events for a full download, range download, cancelled download, repeated use of one URL, expired/failed URL, and unused URL. Verify project attribution, success/error handling, `bytesTransferredOut`, duplicate delivery behavior, and aggregate replay.

**Decision rule:** Enable non-zero download pricing only when successful transfers are measured as intended, duplicates do not double-count, and ambiguous events are quarantined. If transferred bytes are not dependable for ordinary S3 traffic, keep the same API and switch the file delivery implementation to CloudFront with delivery-log metering.

The product hypothesis remains its own experiment: both invited owners must connect real projects within three days and complete the public/private flow within five minutes.

## Open questions

No blocking architecture questions remain for MVP implementation planning. The first production deployment must capture the then-current applicable AWS rates as an immutable pricing version; rate-refresh automation is not required for the MVP.

## Deferred decisions

- Additional utility services and their domain models.
- Browser/mobile-safe delegated client tokens.
- Public self-registration, shared projects, teams, and roles.
- Billing collection, invoices, credits, taxes, refunds, and an external billing provider.
- AWS invoice reconciliation, variance alerts, and allocation of shared infrastructure costs.
- Custom domains and DNS names.
- Pricing-management UI and automated AWS rate refresh.
- Multipart uploads and files larger than the initial limit.
- Rename, folders, visibility changes, arbitrary metadata, versioning, and file processing.
- CloudFront file delivery/uploads, S3 Transfer Acceleration, and multi-Region storage.
- Dedicated client SDKs.
- Enterprise compliance, customer-managed encryption keys, and formal service-level commitments.

## Decision references

- [SST StaticSite](https://sst.dev/docs/component/aws/static-site/)
- [SST Console Autodeploy and PR stages](https://sst.dev/docs/console/)
- [AWS Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html)
- [S3 presigned uploads and downloads](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [AWS presigned-upload architecture pattern](https://aws.amazon.com/blogs/compute/patterns-for-building-an-api-to-upload-files-to-amazon-s3/)
- [API Gateway HTTP API quotas](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-quotas.html)
- [API Gateway API-key guidance](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-api-usage-plans.html)
- [DynamoDB on-demand capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/on-demand-capacity-mode.html)
- [CloudTrail S3 data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [CloudTrail event identifiers and addenda](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- [CloudTrail log delivery and duplicate events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/get-and-view-cloudtrail-log-files.html)
- [CloudTrail pricing](https://aws.amazon.com/cloudtrail/pricing/)
- [AWS Israel (Tel Aviv) Region](https://aws.amazon.com/blogs/aws/now-open-aws-israel-tel-aviv-region/)
