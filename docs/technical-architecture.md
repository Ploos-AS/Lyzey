# PR3 — Technical architecture

Status: proposed architecture; supplier feasibility remains open. No live integration authorized.

## Deployment
SvelteKit web frontend and Go modular monolith API, PostgreSQL, private S3-compatible object storage, and a worker built from the same Go codebase. Caddy terminates TLS; use Ploos Deploy conventions and Alpine images where compatible. PostgreSQL-backed durable jobs/outbox initially; Valkey only if measured need. libvips is a candidate for image processing. No Kubernetes or microservice fleet required.

## Modules
catalogue (product, variant, template revision, collection, provider mapping, offer); projects (ownership, revisions, editor session); media (upload, validation, lifecycle); quotes (destination, expiry, integer minor-unit amounts, currency); checkout (payment attempts); orders (immutable approved proof and offer snapshots); fulfillment (provider adapters, status reconciliation); support (restricted access and audit); jobs (outbox, retries, dead-letter handling).

## Boundaries
Web calls authenticated Go API; provider secrets remain server-side. Evaluate Ploos Identity via OIDC before choosing it; use a test identity only in explicitly local development. Evaluate Stripe for payments, Vipps later; neither is approved yet. Separate editor integration from print fulfillment. Prodigi Studio is first spike candidate; do not assume project portability, long-term reopen or direct export. Persist only permitted provider references and metadata. Never automatically substitute a provider.

## Proposed endpoints
GET /healthz, /readyz; GET /v1/catalogue; POST /v1/projects; GET /v1/projects/{id}; POST /v1/projects/{id}/editor-session; POST /v1/projects/{id}/proof; POST /v1/quotes; POST /v1/checkout; GET /v1/orders/{id}; POST /v1/webhooks/{provider}. All private resource access must enforce ownership. Mutations validate state, input and idempotency. Public catalogue excludes draft offers. Endpoint names are provisional.

## Data and state
Project: draft -> proof-ready -> approved; changes invalidate approval and quotes. Order: pending-payment -> paid -> submission-pending -> submitted -> production -> shipped -> delivered; separate failed, cancelled and refund states with explicit transitions. A payment webhook must be verified and reconciled against amount/currency/order before fulfillment. Persist deduplicated webhook events and outbox transactionally. Stable provider idempotency keys and reconciliation before retrying ambiguous submissions; manual review if provider cannot safely deduplicate. No production call from browser. Do not infer shipment from payment.

## Media and privacy
Private buckets, short-lived scoped signed URLs, upload size/type limits, actual decoding, decompression/pixel limits, malware checks as appropriate, EXIF removal from derivatives, restricted originals, encryption and deletion jobs. Do not log signed URLs, images, credentials or addresses. Verify provider data retention and deletion separately; no AI training or advertising use. Define retention before live launch, distinguish financial records from photo assets, and test backup restoration and deletion propagation. No personal data in public Git.

## Local prototype
Suggested layout: web/, cmd/api/, cmd/worker/, internal/{catalogue,projects,media,quotes,orders,fulfillment,jobs}, migrations/, deploy/, docs/. First executable PR should provide local Compose, health/readiness, migrations, fixture catalogue and mock editor/provider with synthetic data. No payment credentials or real orders. Use explicit sandbox/live separation and fail closed when configuration is missing.

## Tests and operations
Unit tests for catalogue activation, money and state transitions; integration tests for database constraints, authorization, job retries and webhook deduplication; browser smoke test for accessible Norwegian catalogue/project flow. CI runs Go tests, frontend checks/build and container builds. Structured redacted logs, request IDs, job metrics, health checks, backups and restore drills. Production launch requires verified supplier, sample quality, privacy, tax and payment gates from PR0–PR2.

## Next
PR4: runnable local prototype, mock provider only. Defer native canvas editor, actual payments, real uploads and live fulfillment until their respective feasibility gates pass.
