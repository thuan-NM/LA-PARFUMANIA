# SAD — Software Architecture Document

LA PARFUMANIA | 0.4.0 | PROPOSED / DRAFT | 2026-12-13

Architecture decisions are recommendations subject to BA D-01..11. Target, not implemented. SRS defines behavior; SDD defines contracts; any conflict is a planning blocker. Architecture drivers BG-01..06, NFR-001..012.

## 1. Context, constraints and architectural style

Small single-store VND application, Vietnamese UI. Core stack locked by owner direction: Bun workspaces and task runner, Turborepo, strict TypeScript, Next.js App Router and Motion for React (`motion/react`), separate NestJS modular monolith. Proposed supporting stack: Fastify adapter, PostgreSQL + Prisma, Tailwind + shadcn/ui/Radix storefront, separate Next.js admin with Refine + Ant Design, TanStack Query for interactive server state, Zustand only for ephemeral UI, React Hook Form + Zod for form UX. Nest controllers validate wire input with reviewed DTO validation; guards enforce policies, services own invariants, repositories own persistence. OpenAPI is the canonical wire contract; frontend consumes generated TS types/client, never Prisma models or Nest classes. Proposed email adapter, S3-compatible storage, PostgreSQL transactional outbox and separate worker entrypoint, Docker Compose local, GitHub Actions. Redis/BullMQ optional only after measured need and an ADR. No microservices, Kafka, Elasticsearch, AI or Kubernetes in MVP. Lardva, GitNexus, RTK, Caveman and Ponytail are mandatory normal-delivery engineering tools, outside application runtime. Operational approval and exceptions follow D-11/AE contract.

Bun is mandatory for dependency management and root task invocation; use one root bun.lock and pinned packageManager, no nested competing lockfiles. Bun runtime is preferred but not guaranteed by package management. Verify exact Bun, Nest/Fastify, Prisma, Next, decorator metadata, crypto, test runner, worker and deployment compatibility with a minimal executable spike. Compile Nest with a metadata-compatible TypeScript pipeline; do not assume direct TS execution works. If Bun runtime fails a reproducible gate, document blocker and request D-05 approval for pinned Node.js LTS runtime for affected deployable; retain Bun for install/tasks. No silent fallback. Prefer Jest + Nest testing/Fastify inject for API and Vitest + Playwright for frontend; exact versions require verification, not invented latest pins.

```mermaid
flowchart LR
  V[Visitor browser] --> WEB[Storefront / SSR + client UI]
  C[Customer browser] --> WEB
  A[Admin browser] --> ADM[Admin UI]
  WEB --> API[NestJS REST API]
  ADM --> API
  API --> APP[Backend application services]
  APP --> DB[(PostgreSQL)]
  APP --> AS[Approved media storage]
  JOB[Bounded outbox worker] --> DB
  JOB --> EMAIL[Transactional email provider]
  APP --> OBS[Redacted logs / metrics]
  JOB --> OBS
```

Browser is untrusted even if admin. Application is sole authority for identity/authorization, price and stock. DB is system of record. Object storage is binary authority only; metadata and approved keys stored in DB. Email provider delivers notifications, never decides order outcome. CI and Lardva live outside runtime boundary.

## 2. Containers and deployment

| Container | Responsibility | Interface / runtime | Scaling/failure |
|---|---|---|---|
| Next.js storefront | SSR/SEO, customer UI, thin same-origin proxy only | HTTPS, Motion client islands, verified runtime | No database or business authority; public read cache only |
| Next.js admin | Refine/Ant Design candidate, management UI, separate origin | HTTPS, verified runtime | No DB; separate admin authorization and no shared public cache |
| Backend API | REST/OpenAPI, authentication, authorization, services, transactions | NestJS/Fastify container; compatibility-gated runtime | Stateless instances; PostgreSQL owns durable state |
| PostgreSQL | Identity/session, catalog, cart, quote, order, inventory, contact, audit, outbox | TLS + restricted DB roles; transaction boundaries | Pool per deployment; backups; DB unavailable → controlled 503, never fake success |
| Object storage/CDN | Approved product/editorial images | Signed upload or server-only upload; public reads approved media only | Invalid/missing image fallback; no HTML/SVG uploads in P0 unless sanitized/approved |
| Outbox worker | Claim, send and retry email jobs | Scheduled/worker execution with lease and bounded batches | At-least-once; provider dedup when available; no external call inside checkout transaction |
| CI/observability | Test, build, redacted logging, monitoring | GitHub Actions and approved monitoring | CI uses ephemeral DB; alerts on error rate/outbox age/DB; no auto production deploy |

Deploy candidate: Next.js on Vercel + separate API/worker containers + managed PostgreSQL; alternative all containers behind a same-origin reverse proxy; owner chooses based on costs and runtime support. Use a separate migration job with direct DB connection; never run destructive migrations at request time. Environment isolation: local, CI, staging, production (distinct database, buckets, domains and keys). Preview builds cannot access production credentials. TLS, secure cookie, HSTS in prod; disable sensitive cache; protect worker trigger using service credential, not public route.

## 2.1 Monorepo boundaries and build graph

- `apps/storefront`, `apps/admin`, `apps/api`: independently deployable applications; worker is a separate process built from API-owned code. No app imports another app's source.
- `packages/contracts`: reviewed OpenAPI schema and generated public wire types; `packages/api-client`: transport and typed operations; `packages/ui` and `packages/motion`: reusable storefront-safe components/tokens; `packages/validation`: client-safe form primitives only. `packages/database`: Prisma schema, migrations, client and server-only exports, imported only by API and its worker/CLI. Config packages hold TypeScript/ESLint conventions.
- Shared packages must not import app code, private DTOs, credentials or database clients. Public bundles must not contain server-only modules. Admin and storefront share protocol, not privileged session or data caches. Cookies host-only by default; both proxies preserve origin validation and Set-Cookie; no shared broad-domain auth cookie unless separately reviewed.
- Turbo build/typecheck follow workspace dependency order; code generation is deterministic with declared inputs/outputs. Dev/watch, migration, live DB integration, E2E, security and release gates are uncached; no secrets or PII in cache artifacts. Remote cache disabled until explicitly authorized. Exact task graph in MONOREPO.md.

## 3. Logical modules and dependencies

| Module | Owns data | Dependencies / responsibilities | SRS |
|---|---|---|---|
| Content/Storefront | approved static/editorial content | UI shell, navigation, SEO, accessible design; reads catalog through query service | FR-001..003,031 |
| Catalog | products, variants, taxonomy, media | public query projection, publication validation; no order mutation | FR-004..008,025,026 |
| Identity | users, sessions, tokens | auth library, credential verification, rate limits, principal | FR-018..023,024 |
| Cart | carts, cart items, merge receipts | identity, catalog availability; no reservation | FR-009..011 |
| Checkout/Orders | quotes, orders, snapshots, events, idempotency records | identity, cart, catalog, shipping, inventory transaction; coordinates fulfillment | FR-012..017,028 |
| Inventory | balances, movements | transactional operations and locks; invoked by order/stock service | FR-014,015,017,027,028 |
| Shipping/Settings | approved regions, flat fee/version | read for quote; admin mutation/audit; no carrier call | FR-013,038 |
| Support | tickets | public input + rate limit; admin ticket access | FR-029,030 |
| Admin | no duplicate domain ownership | authorization + service calls; safe read models; audit | FR-024..030,038 |
| Platform | audit, idempotency, outbox, logging, config, migration scripts | shared typed errors and transactional utilities; no circular business deps | FR-032, NFR-001..012 |

Rule: Next.js UI → same-origin /api/v1 proxy → backend HTTP handlers → application services → repositories/domain → DB. The proxy forwards cookies, Set-Cookie, request IDs and status without caching or transforming business semantics. Public SSR may call the internal API; personalized requests forward only required credentials with no-store. Use configured trusted origins, no permissive CORS and validate CSRF/Origin at backend. No Prisma, direct DB connections, Next.js business mutations or duplicate auth in frontend. Domain services do not import React/HTTP. Admin invokes same domain services as ordinary actors with separate policy checks. Cross-module writes only via explicit application transaction boundary; no direct UI database query, no importing repository internals from another domain. Keep business modules in one backend API deployable, sharing domain code with a separate worker. Auth provider and storage/email are adapters with test doubles for unit tests, real sandbox integration tests where required.

## 4. Key flows and security boundaries

```mermaid
sequenceDiagram
  actor C as Customer
  participant A as Checkout service
  participant D as PostgreSQL
  participant W as Outbox worker
  C->>A: Submit quote ID + idempotency key
  A->>D: Begin; lock cart + shipping + sorted SKUs
  A->>D: Revalidate quote, reserve, snapshot, event, outbox
  alt Invalid/changed stock or quote
    D-->>A: rollback
    A-->>C: 409 + review required
  else Valid
    D-->>A: commit
    A-->>C: Order ID, PENDING
    W->>D: Claim notification after commit
    W-->>W: Send and retry independently
  end
```

Threat model: anonymous attackers, malicious customer, compromised session, mistaken admin, malicious import/media, compromised dependency. Assets: customer/address, credential/session, stock/price/order, provider keys. Controls: deny-by-default guards; owner-scoped queries; server validated schemas; parametrized DB; encoded output; CSRF + origin checks for cookie mutations; rate limits shared across instances; password hashing via approved maintained crypto library and reviewed backend auth adapter; token digest/revocation; session cookie HttpOnly/Secure/SameSite; RBAC; signed limited media upload, type/size validation, no user-controlled external image fetch; audit; least privilege. Do not store credentials, tokens, contact content or addresses in logs. Protect reset links, signed URLs, database URLs and migration secrets. Abuse limiter uses a shared durable store (DB initially), not process memory. Admin role granted by owner-controlled documented command, never from request body. External provider review requires separate approval under D-11 and redacted/synthetic data.

## 5. Data, caching and consistency

- All money integer VND with safe serialization; all timestamps UTC, local display only. FK/check/unique constraints complement application validation. Order line/address snapshots immutable. Never cascade-delete orders from catalog.
- Checkout is a transactional operation, locks cart, shipping config and sorted SKU/stock rows, verifies version/quote, reserves, writes order/event/audit/outbox/idempotency and clears cart lines together. Admin transitions lock order then stock; use consistent global lock ordering within flows, bounded deadlock retry with same idempotency key. No calls to email/media provider inside transaction.
- Public catalog/content cache may be short-lived (proposed ≤60s); invalidate on publish/price changes. Availability and checkout always authoritative DB read. No caching of account/cart/checkout/admin or personalized data in shared CDN. Use `Cache-Control: private, no-store` for sensitive endpoints.
- Search initially PostgreSQL indexed normalized name/brand, simple filters/pagination. Benchmark before adding specialized search. Filter matching variants and displayed price semantics specified in SDD.
- Notifications: durable outbox, at-least-once send; do not promise exactly-once delivery if provider lacks idempotency. Backoff and dead-letter state with audited manual retry. Business transactions never replay because mail failed.

## 6. Quality, operational and failure design

| Concern | Design / recovery |
|---|---|
| Security NFR-001/006 | Auth library, role and ownership checks at service boundary, no PII in logs, approved data retention; independent security review before release. |
| Correctness NFR-002 | Constraints + transaction/locking, idempotency and real DB concurrent tests; after crash retry same request key; reconciliation queries on order/stock. |
| Performance NFR-003/005 | SSR/public cache, responsive optimized images, pagination, indexed joins, avoid N+1; record cold and warm separately; only optimize after baseline. |
| Accessibility NFR-004/010 | semantic HTML, focus management, explicit status/error/live regions, keyboard accessible dialog/filters; no color-only state. |
| Observability NFR-007/011 | request correlation, redacted structured logs, metrics for latency/error, checkout conflict and outbox age; no secrets. |
| Delivery NFR-008/012 | frozen dependencies, migration/test CI, review risky changes, evidence snapshot and handoff; owner-only merge/release. |
| Disaster recovery NFR-009 | daily/approved backups, restore drill, expansion-compatible migrations, rollback deploy only if schema compatible; pause writes and owner decision if integrity uncertain. |

## 7. Proposed architecture decision records (approve or revise)

| ADR | Decision / rationale | Alternatives / consequence |
|---|---|---|
| ADR-001 / D-01 | Hybrid rebuild from read-only legacy snapshot. | Pure refactor preserves unsafe demo semantics; greenfield loses trace. Separate branch/new repo, staged cutover. |
| ADR-002 / D-05 | Next.js + Motion frontend, standalone NestJS modular monolith API in Bun/Turborepo workspace. Core locked; supporting dependencies pending. | Separate deployments cost more than Next.js fullstack, but enforce service boundary; shared TS tooling reduces duplication; Nest remains sole business authority. |
| ADR-003 / D-05 | PostgreSQL + Prisma relational system of record. | Document DB possible but stock/order constraints less natural. Transactions/migrations operational cost. |
| ADR-004 / D-04 | Reserve at placement, consume on ship. | Deduct at placement complicates cancellation; reserve at payment unavailable for COD. Pending abandoned orders require admin handling. |
| ADR-005 / D-07 | Server session and reviewed backend auth adapter; no legacy passwords. | Avoid bespoke cryptography; verify library support, reset/session implementation, threat model and provider costs. |
| ADR-006 / D-02,03 | COD and configurable single fee for approved regions. | Gateway/carrier APIs later; owner must supply delivery/exception policy. |
| ADR-007 / D-11 | Evidence-based Lardva planning plus local GitNexus, RTK, Caveman and Ponytail; no runtime orchestration. | Independent L2 review, raw gates and protected instruction ownership; license and version preflight, isolated tools; owner retains release authority. |

ADR-002 core Bun/Turborepo/Next.js/NestJS/Motion constraints are owner-directed; supporting dependencies and runtime remain PROPOSED. Each full ADR remains PROPOSED pending owner review; Lardva may expand into `docs/adr/` after approval; do not mark accepted automatically. Record exact versions and environments when selected.

## Engineering plane (outside deployable architecture)

```text
Owner-approved spec + PROJECT.md
  -> Lardva planning / context / evidence
     -> GitNexus local index + source/Turbo impact checks
     -> authorized Claude Code / Codex builder and independent reviewer
        -> RTK exploration only; raw gate output
        -> Caveman concise communication; Ponytail minimality review
     -> local .agent-runs evidence / redacted telemetry / handoff
  -> Owner approval (merge and release)
```

Trust boundary: no application dependencies, graph upload, remote embeddings, provider proxy, unauthorized hooks or production data. GitNexus index-only or isolated mode protects Lardva-managed instructions; exact pinned license and CLI verified. Tool findings are advisory and must be backed by source/real tests. See AGENT-ENGINEERING for gates, RESEARCH-PROTOCOL for optional controlled study.
