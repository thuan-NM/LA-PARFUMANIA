# SDD — Software Design Document

LA PARFUMANIA | 0.4.0 | DRAFT / target contracts | 2026-12-13

Inputs BA, SRS, SAD, UI-UX and MONOREPO. All contracts proposed; not implementation evidence. P1 excluded from these concrete contracts. IDs are stable; route naming may change only through recorded approval. Examples synthetic.

## 1. Proposed source layout

```text
apps/storefront/             # Next.js App Router + Tailwind + Motion
  src/app/                   # public, account, checkout routes
  src/components/            # domain-specific UI
apps/admin/                  # Next.js + Refine/Ant Design proposed; /admin base path
  src/app/
apps/api/                    # NestJS + Fastify proposed
  src/main.ts
  src/worker.ts              # separate process, no HTTP listener
  src/modules/{identity,catalog,cart,checkout,orders,inventory,shipping,support,content,admin}/
  src/platform/{auth,db,outbox,audit,ratelimit,config}/
  src/cli/                   # owner-controlled migration/import/bootstrap commands
packages/contracts/openapi.yaml # canonical reviewed wire contract
packages/api-client/         # generated client + transport
packages/ui/                 # shared public primitives
packages/motion/             # reusable Motion tokens and client wrappers
packages/validation/         # client-safe form primitives only
packages/database/prisma/    # schema + migrations; server-only package
packages/{typescript-config,eslint-config}/
infra/                       # Docker Compose, container configs
tests/                       # cross-boundary E2E, security, perf
docs/                        # specs + Lardva plan
package.json                 # private, workspaces, pinned Bun packageManager
bun.lock                     # single root lockfile
turbo.json
```

Nest modules expose service/query ports and typed input/output; controllers map HTTP DTOs to application commands, guards resolve principal/role, pipes validate strict request schemas and an exception filter emits the specified error envelope. No server secret imported into client bundle. Frontend formats money and validates form UX, never determines authoritative price/stock. OpenAPI generates wire types and client; compare runtime schema/response tests to contract in CI. Prisma schema/migrations and generated client are server-only. Use interactive transactions with transaction-scoped repositories; explicit parameterized `SELECT ... FOR UPDATE` via Prisma SQL API where row locking is required, reviewed SQL migration for check constraints/partial indexes Prisma cannot express. No unsafe SQL interpolation or global Prisma client within a transaction. Bound transaction timeout and retry only documented retryable conflicts; preserve idempotency semantics. BigInt/Decimal never leaked over JSON: validate safe integer VND and map explicitly. See MONOREPO.md for script and runtime gates, UI-UX.md for visual design.

## 2. UI / information architecture

| Route | Actor | Components / states |
|---|---|---|
| `/` | All | header/global search, hero, about, gender featured tabs, fragrance families, brand grid, approved article teasers, footer; loading/error/empty where data fetched |
| `/products` | All | search input, desktop sidebar/mobile filter drawer, active chips, sort, cards, pagination, count; URL state, skeleton, no results + reset, retry |
| `/products/[slug]` | All | gallery, product/brand attributes, variant picker, price/stock, add CTA; sold-out and unavailable states, 404 |
| `/cart` | Guest/customer | SKU line thumbnail, qty controls, remove, totals, availability/price warnings, checkout CTA or login |
| `/checkout` | Verified customer | address/contact, COD, quote summary, fee and consent to approved policy, submit disabled during pending, conflict re-review |
| `/register`, `/login` | Guest | field errors, password visibility, remember-session, safe redirect, generic auth failure |
| `/verify-email`, `/forgot-password`, `/reset-password` | Token/guest | generic request confirmation, invalid/expired token, no secret in page/log/referrer |
| `/account`, `/account/security` | Customer | own profile, password change, logout |
| `/account/orders`, `/account/orders/[id]` | Customer | order list/status, immutable details, permitted cancel, empty/error/404 |
| `/contact` | All | name/email/message, inline validation, ticket receipt only on commit |
| `/admin`, `/admin/products`, `/admin/products/[id]`, `/admin/taxonomy`, `/admin/inventory`, `/admin/orders`, `/admin/orders/[id]`, `/admin/contacts`, `/admin/settings` | Admin | explicit server guard, paged/filterable lists, confirmation for destructive actions, audit feedback and version conflict refresh |

Legacy redirects as BASELINE. Keep original typography concept (IBM Plex Sans if allowed), cream/white/charcoal, warm accent; design tokens `surface`, `text`, `muted`, `accent`, `border`, `danger`, `focus`; verify contrast. Proposed style is editorial luxury, not generic admin dashboard for storefront. Mobile nav/filter drawer must trap/restore focus, Escape closes; quantity controls labeled, status announced via polite live region; button and links semantically correct. Do not reproduce unverified promotional banners. Responsive image sizes, aspect ratios, meaningful alt text; decorative images empty alt. Review screenshots at 360/768/1440 against locally captured legacy and approved redesign; no pixel-perfect claim until signoff.

### 2.1 Motion and luxury design contract (owner direction)

Use Motion for React (npm `motion`, imports from `motion/react`) in small client islands; keep public content server-rendered and readable before hydration. Design: editorial perfume gallery, ivory/charcoal/warm bronze, generous whitespace, high-quality approved photography, typography hierarchy, restrained transitions. Define semantic color/type/space/motion tokens. Candidate durations: micro 120–200ms, panel 200–350ms, hero 400–700ms; tune against NFR-004/005. Prefer transform/opacity; no scroll-jacking, mandatory splash, blocking navigation, hidden SSR content or infinite decorative animation. Use reduced-motion configuration and explicit static alternatives; ensure focus, Escape, live feedback and keyboard parity. Motion does not own cart/order state. No extra animation libraries without ADR.

| Surface | Required experience | Failure / accessibility |
|---|---|---|
| Home | Hero typography/image entrance, brand/fragrance sections reveal, featured tab transition | Content visible without JS; reduced motion static; no autoplay or forced parallax |
| Catalog | Card hover/focus treatment, filter drawer, subtle list layout transition | Touch/keyboard equivalent, filter state and pagination remain deterministic |
| PDP | Gallery transition, variant selection feedback, add-to-cart acknowledgement | No layout shift; actual API success required; sold-out/error visible |
| Cart | Drawer or page line update/removal transition, quantity feedback | Focus restored on close, no animation delaying action, no optimistic success on rejected mutation |
| Checkout/admin | Minimal state changes and status feedback | Pending/failed/success never inferred from animation; no distracting motion |

Acceptance: NAC-004/005 extended with screenshots at 360/768/1440, Playwright reduced-motion and normal-motion flows, hydration/error checks and measured existing performance budgets. Visual review by owner; exact art direction and media rights remain pending. Use no invented product claims or asset rights.

## 3. Data model / relational contracts

UUID opaque primary keys unless stated; FK indexed where used; created_at/updated_at UTC; integer quantities; money BIGINT nonnegative with API safe-integer bounds. Initial cap proposed 1,000,000,000 VND per SKU and 99 quantity/line, quote/order totals ≤ 9,000,000,000,000 VND; check bounds in service and DB where applicable. Unique case-insensitive email via normalized column. SQL migrations explicitly create CHECK/unique constraints.

| Entity | Core fields | Constraints / indexes |
|---|---|---|
| User | id, email_normalized, display_name, phone?, role, email_verified_at?, disabled_at? | unique email; enum CUSTOMER/ADMIN; no public role writes |
| Credential/Session/AuthToken | backend-auth-adapter credential hash, user_id, session digest/opaque token ref, expiry/revoked_at; token digest, purpose, consumed_at | follow approved auth adapter schema, unique token digest, expiry; no plaintext passwords |
| Brand | id, name, slug, active | unique slug; referenced records restrict delete |
| FragranceFamily | id, name, slug, active | unique slug; restrict delete |
| Product | id, slug, name, normalized_name, brand_id, gender, description?, status, featured, version | unique slug, index status/brand/gender/featured; gender MEN/WOMEN/UNISEX/UNKNOWN; DRAFT/PUBLISHED/ARCHIVED |
| ProductFamily | product_id, family_id | composite PK; indexed family_id |
| Variant | id, product_id, sku, volume_ml?, concentration?, notes?, price_vnd, active, version | unique sku; positive price if published; volume positive if provided; unknown null, not guessed |
| ProductMedia | id, product_id, object_key, alt, sort_order, approved_at? | allowed key prefix; ordered; one primary approved image before publish |
| Inventory | variant_id PK, on_hand, reserved, version | CHECK 0≤reserved≤on_hand; available derived not persisted |
| StockMovement | id, variant_id, order_id?, kind, delta_on_hand, delta_reserved, actor_id?, reason, operation_key, created_at | append-only; unique operation_key per movement; index variant/time |
| Cart | id, user_id? unique, guest_token_digest? unique, version, expires_at?, merged_at? | exactly one owner identity; active guest token invalid after merge; lock row on mutation |
| CartItem | cart_id, variant_id, quantity | composite PK, CHECK 1..99; no price authority |
| CartMergeReceipt | guest_cart_id unique, user_id, result_safe, created_at | one merge per guest, store capped/unavailable outcome |
| ShippingConfig | singleton id, fee_vnd, allowed_region_codes, enabled, version | fee nonnegative; approved explicit service region identifiers; version increments |
| CheckoutQuote | id, user_id, cart_id/version, config_version, normalized address snapshot, item snapshot, total_vnd, expires_at, consumed_at? | owner-bound; immutable payload; 15-min expiry proposed; consumed once |
| Order | id, order_number, user_id, status, payment_method, payment_status, subtotal_vnd, discount_vnd, shipping_vnd, total_vnd, address_snapshot, version, created_at | unique public order_number; status enum; COD only; check total arithmetic, discount 0 P0 |
| OrderItem | id, order_id, variant_id, sku_snapshot, name_snapshot, brand_snapshot, unit_price_vnd, quantity, line_total_vnd | immutable; CHECK total=price×qty; restricted FK (no cascade delete from variant) |
| OrderEvent | id, order_id, from_status?, to_status, actor_id?, reason?, operation_key, created_at | append-only; unique order_id/operation_key |
| ContactTicket | id, public_ref, name, email, message, status, resolved_at?, resolved_by? | unique ref; OPEN/RESOLVED; admin only detail |
| AuditEvent | id, actor_id?, action, entity_type, entity_id, safe_diff, request_id, created_at | append-only; no raw password/token/address/message |
| IdempotencyRecord | actor_scope, operation, key, request_hash, outcome_ref, created_at | composite unique; committed result; keep checkout/order operation identity with order lifetime; contact retry ≥24h proposed |
| OutboxEvent | id, kind, aggregate_id, dedup_key, payload_ref, status, attempts, next_attempt_at, lease_until?, last_error_code? | unique dedup_key; PENDING/PROCESSING/SENT/DEAD; index ready work; no raw secret in logs |
| ImportStaging | id, source_sha, source_path, source_key, raw_safe, normalized, status, conflicts | unique source_sha/path/key; no credential/customer data |

```mermaid
erDiagram
 USER ||--o{ ORDER : places
 USER ||--o| CART : owns
 PRODUCT ||--|{ VARIANT : has
 BRAND ||--o{ PRODUCT : brands
 PRODUCT ||--o{ PRODUCT_FAMILY : tagged
 FRAGRANCE_FAMILY ||--o{ PRODUCT_FAMILY : groups
 PRODUCT ||--o{ PRODUCT_MEDIA : illustrates
 VARIANT ||--|| INVENTORY : tracks
 INVENTORY ||--o{ STOCK_MOVEMENT : records
 CART ||--o{ CART_ITEM : contains
 VARIANT ||--o{ CART_ITEM : selected
 ORDER ||--|{ ORDER_ITEM : snapshots
 VARIANT ||--o{ ORDER_ITEM : references
 ORDER ||--o{ ORDER_EVENT : history
 CART ||--o{ CHECKOUT_QUOTE : quotes
```

Order/public number is not authorization. Use opaque UUID in route and owner filter. Personal address snapshot encrypted at rest via approved DB platform and protected by access controls; retention/erasure follows D-09. Public DTO excludes wholesale/supplier/internal info, raw inventory reserved, contact data and secrets. Stock visibility: in-stock/sold-out publicly; exact inventory admin only. For customers cart may report max allowed quantity without exposing warehouse internals beyond needed purchase limit.

## 4. HTTP API contracts (proposed)

Base `/api/v1`. JSON success `{data, meta?}`; error `{error:{code,message,fieldErrors?,requestId,details?}}`, Vietnamese user-facing message, machine code stable. 400 invalid syntax, 401 missing auth, 403 prohibited role/verification, 404 missing/not-owned resource, 409 conflict/stale/out-of-stock/key reuse, 422 semantic validation, 429 throttling, 503 dependency failure. Never include stack traces. Mutation auth + CSRF/origin protection; idempotency header `Idempotency-Key` for critical operations. All sensitive responses no-store. Auth endpoints are backend-owned; use maintained crypto primitives and approved auth/session adapter, with explicit tests and L2 review; Next.js never implements separate authentication.

| Method/path | Actor | Request → response / key errors | FR |
|---|---|---|---|
| GET `/products` | public | q, brand[], gender[], family[], minPrice,maxPrice,sort,page,pageSize → products,total,page; 422 invalid | 004–007 |
| GET `/products/{slug}` | public | published detail + active variant summary; 404 | 008 |
| GET `/taxonomy` | public | active published-linked brands/families | 002,006 |
| GET `/cart` | guest/customer | canonical lines, subtotal, warnings, version; guest cookie | 009–010 |
| POST `/cart/items` | guest/customer | {variantId,quantity} add; cart response; 409 stock | 009 |
| PATCH `/cart/items/{variantId}` | guest/customer | {quantity,expectedVersion}; cart response; 409 stale | 010 |
| DELETE `/cart/items/{variantId}` | guest/customer | expectedVersion via If-Match; cart response | 010 |
| POST `/cart/merge` | customer | guest cookie, key; merged cart + adjustments; server invoked after auth | 011 |
| POST `/checkout/quote` | verified customer | {cartVersion,address,paymentMethod:COD} → quote ID, lines, subtotal, fee,total,expiry; 409 cart stale, 422 unsupported region | 012–013 |
| POST `/orders` | verified customer | {quoteId}, key → 201 created or 200 replay same order; 409 stale/key reused/stock | 014–015 |
| GET `/orders`, `/orders/{id}` | customer | paginated own history / snapshot; 404 not owned | 016 |
| POST `/orders/{id}/cancel` | customer | {reason,expectedVersion}, key → order; 409 transition | 017 |
| POST `/auth/register`, `/auth/verify`, `/auth/login`, `/auth/logout` | public / token / user | library mapped signup, verify, login, revoke; generic public failures | 018–020 |
| GET/PATCH `/me` | customer | safe fields only; {displayName,phone?}; reject role/email | 021 |
| POST `/auth/change-password` | user | current/new password; revoke other sessions | 022 |
| POST `/auth/forgot-password`, `/auth/reset-password` | public/token | email / token,newPassword; generic request result; token single-use | 023 |
| GET `/admin/summary` | admin | operational counts without redundant PII | 024 |
| GET/POST `/admin/products`; GET/PATCH `/admin/products/{id}` | admin | paginated list/draft/edit + expectedVersion; validation and audit | 025 |
| POST `/admin/products/{id}/publish` or `/archive` | admin | expectedVersion/key → product; 422 incomplete | 025 |
| POST `/admin/products/{id}/variants`; PATCH `/admin/variants/{id}` | admin | variant data/expectedVersion; stock initialization via domain service | 025,027 |
| POST `/admin/media` | admin | constrained upload → object key; approved asset metadata attached to draft; 413/422 | 025 |
| GET/POST `/admin/brands`, `/admin/families`; PATCH/DELETE `/{id}` under each | admin | taxonomy data, conflict if referenced | 026 |
| GET `/admin/inventory`; POST `/admin/inventory/{variantId}/adjust` | admin | {deltaOnHand,reason,expectedVersion}, key; 409 reserved | 027 |
| GET `/admin/orders`, `/admin/orders/{id}` | admin | filters/status + paginated details | 028 |
| POST `/admin/orders/{id}/transition` | admin | {toStatus,reason?,expectedVersion,codCollected?}, key | 028 |
| POST `/contacts` | public | {name,email,message}, key → receipt reference; 429 abuse | 029 |
| GET `/admin/contacts`, `/admin/contacts/{id}`; POST `/admin/contacts/{id}/resolve` | admin | safe inbox/detail, idempotent resolve | 030 |
| GET/PATCH `/admin/shipping` | admin | {feeVnd,allowedRegions,enabled,expectedVersion}; config version/audit | 038 |

Example catalog query `?q=dior&gender=MEN&minPrice=1500000&maxPrice=3000000&sort=price_asc&page=1`. Query arrays repeated values; default page 1/size12, max size48. Normalize accents (including đ→d), whitespace and case using tested deterministic function. Group OR and AND across groups. Price filters qualify a product only if at least one active variant in range; displayed list price and price sort use lowest matching active variant (or lowest active variant when no range); direct-add only if a single active variant exists, not merely one matching filter. Availability for card refers to matching variants. Sort tie-break product ID; no snapshot consistency across changing catalog promised. Page resets on changed filters. Search term max 120 chars; names max 200, contact message 2,000, display name 2..100, email max254, phone 8..15 digits normalized (+ optional), address line max250. Region IDs verified against owner-approved configured service area; unknown area blocked. Other form bounds documented in implementation schemas and tests, not silently expanded.

## 5. Critical algorithms and states

### 5.1 Checkout and idempotency (FR-012..015)

1. Validate principal, verified email, quote ID and key (random UUID; reuse on network retry). Look up prior outcome scoped by customer+operation+key; if hash differs return `IDEMPOTENCY_CONFLICT`; if same return stored order before checking quote expiration/cart state. Hash canonical request (quote ID). Do not accept price, role or stock from client.
2. Transaction: claim idempotency unique key (concurrent same-key request waits/reloads prior result); lock customer cart, quote, shipping config, relevant product/variant + inventory rows sorted by IDs; verify ownership, quote not consumed/expired, cart version, current prices/active status, shipping version/region, stock and quantity. Publish/archive/price changes use compatible locks and versions. Use consistent lock order per resource group; bounded DB serialization/deadlock retries, reusing key.
3. Compare authoritative line totals and fee to quote. If stale, roll back all writes and return conflict with safe reason and ability to request new quote. User must explicitly review before submit using fresh key for changed quote. Insufficient stock no order/no reservation. No checkout if fee disabled.
4. Atomically create order + lines + initial event, increment reservations with guarded updates, write movements, mark quote consumed, remove ordered lines and increment cart version, record idempotency outcome and notification outbox if configured. Commit, then return persisted order ID. Failure before commit rolls back all. Lost response after commit retrieves same order. Same quote with different key cannot create another order. No emails inside DB transaction.
5. Client navigates to persisted order detail; on ambiguous transport failure keep same key and do not clear UI until confirmed. If explicit 409 refresh quote/cart. All amounts are safe integers; do not trust browser totals.

### 5.2 Inventory and order state machine (FR-017,027,028)

```mermaid
stateDiagram-v2
 [*] --> PENDING: order + reserve
 PENDING --> CONFIRMED: admin confirm
 PENDING --> CANCELED: owner customer/admin cancel + release
 CONFIRMED --> CANCELED: admin cancel + release
 CONFIRMED --> SHIPPED: admin ship + consume
 SHIPPED --> DELIVERED: admin records COD collection
 CANCELED --> [*]
 DELIVERED --> [*]
```

| Operation | Guard | Δ on_hand | Δ reserved |
|---|---|---:|---:|
| Place | available≥qty | 0 | +qty |
| Confirm | PENDING, admin | 0 | 0 |
| Cancel | PENDING owner/admin or CONFIRMED admin | 0 | −qty |
| Ship | CONFIRMED, admin | −qty | −qty |
| Deliver | SHIPPED, admin, COD collected | 0 | 0 |
| Adjust | admin, reason, new on_hand≥reserved | delta | 0 |

Transition idempotency lookup precedes version validation; repeated same-key returns previous result. Otherwise lock order and sorted inventory, verify expectedVersion/current state and role, write stock movement(s), order version/state and event atomically, plus audit/outbox if applicable. `SHIPPED` cannot cancel in P0. `DELIVERED` requires explicit COD collected, updates payment `PAID` in same transaction. Failed delivery remains operational exception; owner provides process before production; never mark delivered without collection. Reconciliation query: reserved equals sum qty of PENDING/CONFIRMED orders by SKU; on_hand and reserved movements reconcile to initial stock; discrepancy blocks release and alerts owner. No automatic reservation expiry until D-04 approved.

### 5.3 Cart and identity

Guest cookie contains opaque high-entropy token, server stores digest, HttpOnly/Secure in prod/SameSite=Lax, TTL proposed 30 days. Do not store credentials or authority in localStorage. Customer cart persists DB; cart quantity validation checks available on add/update, but availability may change. Merge transaction locks guest and customer carts in stable order; once-only receipt; merge quantity min(total,99,available) and reports requested vs kept for capped lines; unavailable lines reported, not silently discarded. Inactive or unknown lines cannot be checked out. Logout revokes auth; customer cart remains server-side, guest cookie new/independent. Backend auth adapter must support password hash (Argon2id preferred, approved alternative), normalized email uniqueness, generic login/reset messages, secure sessions and real email. Proposed session TTL 24h normal / 30d remember, reset token 30min, verify token 24h. Changing password revokes other sessions; reset revokes all. Do not store plaintext reset token in durable outbox: use approved auth provider mechanism or encrypted short-lived delivery payload, delete after use/expiry; never log token or link. Admin bootstrap via explicitly owner-authorized operational command; never seed production default credentials. Rate limit per IP/normalized identity with shared store, proposed login 5 failures/15min, reset 5 requests/hour, contact 5/hour/IP; tune via D-10. Generic responses avoid user enumeration; trusted proxy IP config tested.

### 5.4 Outbox / media / import

Outbox worker claims due jobs using DB lease/skip-locked; renew or expire lease; retry transient errors with exponential backoff, max 5 attempts proposed, terminal DEAD visible to operator. Provider calls idempotency key where supported; duplicates possible otherwise, do not replay order. Media upload admin-only, allow JPEG/PNG/WebP, max 5 MB proposed, inspect actual type, randomized key, no HTML/script, avoid executable public uploads; approved images only published. Import script reads pinned HTML and JS data offline, maps brand/product/price/image, records source SHA/path/card key and raw approved data, normalizes VND strict all separators, reports conflicts (e.g. Creed index bug), deduplicates with explicit mapping, stages drafts. Never infer real inventory from legacy catalog; no credentials/browser data migration. Dry-run default, idempotent apply only approved staged rows; backup and reconcile counts; rollback by batch before publication, after publication preserve references and archive instead of destructive deletion.

## 6. Verification design

| Test family | Plan |
|---|---|
| Unit | money bounds/format/overflow, normalized search, filter predicates, transition policy, quote comparison, validation and DTO redaction |
| Integration (real PG) | migrations, unique/check constraints, cart merge, checkout atomicity/fault injection, idempotency and races, customer/role authorization, shipping versions, audit/outbox |
| E2E (Playwright) | mobile/desktop home→PDP→cart→login→checkout→history; admin maintain/fulfill; contact; auth reset via test mail; legacy redirects and keyboard |
| Security | CSRF, IDOR, unauthorized admin, session revocation, injection, rate limits, no sensitive logs, dependency/secret scan, media validation |
| Performance | synthetic dataset and defined SRS load; raw timings and Lighthouse artifacts; no claims before actual runs |
| Migration/recovery | twice-run import, conflict report, empty DB setup, backup restore and compatibility rollback |

Proposed root commands after scaffold: `bun install --frozen-lockfile`, `bun run lint`, `bun run typecheck`, `bun run test:unit`, `bun run build`, `bun run contracts:check`, `bun run test:integration`, `bun run test:e2e`, `bun run security:check`, `bun run runtime:check`. Database migrations and import commands must be documented and verified in local/CI against ephemeral PostgreSQL. Fastify tests use Nest testing module and app.inject; concurrency is tested with distinct connections/transactions, not mocked repositories. Frontend tests include Motion/reduced-motion and Playwright cross-app flows. See MONOREPO.md for task graph and cache exclusions. These are intended names, not existing commands. Confirm package manifests and actual executable commands in Lardva verification context. Use independently protected acceptance tests; implementation agents cannot weaken them without owner approval. TRACEABILITY lists requirement-to-test IDs and components; every result must be captured at a frozen SHA. No automatic commit, merge or deploy.

## Engineering verification integration

Task evidence links FR/NFR/BR/AC and AE/AEC IDs to snapshot-bound raw gates, graph impact, cited review and context freshness. Do not claim success from RTK summaries, graph inference or skill activation. Before code edits record affected symbols, consumers, OpenAPI/DB/migration/UI dependencies and tests; after changes compare actual diff, review and run uncached tests, then re-index and refresh verified context. Protect specs and Lardva-managed instructions against tool setup changes; do not change managed schemas or compress canonical requirements. See AGENT-ENGINEERING sections 2–5 for actual proof fields and stop rules; use RESEARCH-PROTOCOL for telemetry definitions and separate evaluation arms. Proposed commands must be verified in local environment, not presumed supported.
