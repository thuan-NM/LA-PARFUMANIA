# BA — LA PARFUMANIA / Perfume Website Rebuild

- Version: 0.4.0 | 2026-12-13 | DRAFT — OWNER APPROVAL REQUIRED
- Reference baseline: `thuan-NM/Perfume-Website@cccc2ff6eaa929914ad0644e60f53bd934f43068`.
- Vocabulary: MUST/SHALL in target specs means a proposed normative requirement, not an owner-approved decision. P0 = proposed MVP; P1 = optional later release; OUT = excluded. `D-xx` decisions are recorded in this document. No production activation or implementation until relevant scope is approved.

Owner direction (2026-12-13): Bun (package manager and task runner), Turborepo monorepo, Next.js frontend, independent NestJS backend, and Motion for React (Framer Motion). These core technology constraints are locked for planning; supporting libraries and production runtime compatibility remain D-05 proposals. All business decisions remain draft. Owner-directed engineering profile (normal delivery): Lardva, GitNexus, RTK, Caveman and Ponytail; exact upstreams, licenses, versions, permissions, provider/model and budgets remain D-11 gates. Engineering tools are not customer features. Collect local redacted telemetry; controlled experiments only with separate approval (RESEARCH-PROTOCOL).

## 1. Executive brief

LA PARFUMANIA is a Vietnamese perfume storefront. The legacy site demonstrates discovery, product cards, filters, cart, account screens and contact. The rebuild preserves the brand/content intent, replaces browser-only commerce simulations with durable server-backed behavior and makes a small shop operable by an authorized administrator. The recommended target is a single-store, VND, Vietnam-oriented, mobile-friendly commerce application with COD checkout, not a multi-vendor platform. The source is a UI and catalog reference, not evidence of an operating business, stock, verified prices, supplier authenticity or actual transactions.

### Goals and success measures

| ID | Goal | Proposed acceptance measure (not measured baseline) |
|---|---|---|
| BG-01 | Preserve brand and discovery | All eight legacy page routes resolve or redirect; four home editorial sections and catalog/cart journeys pass UAT. |
| BG-02 | Make ordering real and correct | Every accepted order has durable ID, line/price snapshots, inventory reservation and exact total; no duplicate order on retry. |
| BG-03 | Protect customers and data | No plaintext password, cross-account reads, public admin actions or fake success. |
| BG-04 | Enable small-shop operations | Admin can maintain catalog/stock, confirm/ship/complete/cancel orders and handle contact tickets without code changes. |
| BG-05 | Improve discovery and quality | Combined filter semantics and responsive/accessibility/performance gates in SRS pass. |
| BG-06 | Make delivery auditable | Every P0 FR/NFR maps to test evidence; owner approves scope, risky change review and release. |

Business KPIs after real launch (not release blockers): browse-to-cart conversion = distinct sessions with add / catalog sessions; checkout completion = unique submitted orders / checkout starts; cancellation rate = canceled / placed orders for same cohort; contact first-response time = first staff response minus ticket creation. Establish a 30-day baseline only after privacy/analytics approval; no invented targets or PII in analytics.

## 2. Stakeholders and actor model

| Actor | Intent | Permissions |
|---|---|---|
| Visitor | Discover fragrance; read content; contact; build cart | Public published catalog/content, own guest cart, contact, registration/login. |
| Customer | Buy and track orders | Visitor capabilities, own profile, cart, checkout, order history, permitted cancellation. |
| Admin | Maintain single-shop catalog, stock and fulfill orders | Explicit server-verified ADMIN role; catalog, inventory, order operations, tickets; no password access. |
| Owner | Own business scope, price/stock, policies, credentials and release | Approve decisions, grant admin through trusted operational process, approve release/merge. |
| System | Enforce invariants and persist events | Service identity with least privilege; email delivery via approved provider if configured. |

No public admin registration. Customer and administrator may share an identity but public customer signup always grants CUSTOMER. No assumed separate warehouse/finance teams. For MVP one admin role; granular role permissions are future scope.

## 3. Product scope

| Area | P0 (proposed) | P1 / out of scope |
|---|---|---|
| Brand | Home hero, about, fragrance families, brands, editorial/blog teasers, contact, accessible design | P1 full editorial CMS and newsletter campaign automation |
| Catalog | Listing, search, brand/gender/family/price filters, sort, pagination, product detail, variants, availability | P1 recommendations, favorites, reviews; OUT scraping external product facts |
| Accounts | Registration/login/logout, profile, password change/reset through real email flow | P1 Google OAuth; OUT migrating legacy passwords |
| Cart | Guest cart, add/update/remove, merge on login, canonical price/availability | P1 saved carts across devices beyond authenticated cart |
| Ordering | Authenticated checkout, address, configured shipping fee, COD, confirmation, history, cancel while pending | P1 coupons and online payment; OUT automatic returns/refunds, carrier APIs in MVP |
| Operations | Admin product/variant/brand/family, stock, orders, contact inbox, audit | P1 dashboards, batch import UI, fine-grained RBAC; OUT multi-store, ERP, AI chatbot |

No automatic parity for placeholder buttons. Coupon field, newsletter 10% banner and Google login may be hidden until their actual workflows are approved and implemented. Existing editorial text must not imply an active discount or service guarantee without owner approval. No claim of genuine stock or authorized distribution unless verified by owner.

## 4. AS-IS evidence and TO-BE gap

See `BASELINE.md` for exact paths, source findings and verification limits. The legacy deployment URL could not be retrieved; browser visual and functional baseline remains pending. Static code shows 36 cards on catalog page, not necessarily 36 unique sellable SKUs. Preserve verified assets and data where permitted; do not reproduce code bugs or import local passwords/contacts.

## 5. Business rules (normative proposed)

| ID | Rule |
|---|---|
| BR-01 | Catalog shows only published products with at least one active variant. Out-of-stock active variants may be displayed but cannot be ordered. Archived records retain historic order links. |
| BR-02 | Product is descriptive; variant/SKU is sellable. SKU and slugs unique; variant attributes (volume/concentration) optional when unknown and never fabricated. |
| BR-03 | Money is integer VND, nonnegative and within configured safe bounds. Unit price > 0 for published sellable variants. Subtotal = sum(unit price × quantity); discount = 0 in P0; total = subtotal + configured shipping. Server computes all amounts. |
| BR-04 | Search accent/case insensitive for name and brand; OR within brand/gender/family filter group, AND across groups and search. Price range inclusive, evaluated on one active variant; stable ordering with ID tie-break. |
| BR-05 | Guest cart is anonymous and local device cookie-scoped; authenticated cart is per customer. Same SKU merges quantities; default max 99 per line subject to stock; cart does not reserve stock. |
| BR-06 | On login merge guest quantities into customer cart once; cap at allowed quantity, report adjusted/unavailable lines; never silently discard them. Old guest token invalidated after successful merge. |
| BR-07 | Checkout requires authenticated customer, verified email (proposed), nonempty valid cart and explicit address/fee confirmation. No order if shipping fee not configured or address not serviceable. |
| BR-08 | Price or fee changed since review ⇒ return updated quote and require explicit reconfirmation, not silent charge. Quote expires after 15 minutes (proposed). |
| BR-09 | Order creation atomically snapshots SKU/name/price/qty/address/fee, reserves inventory and writes initial status PENDING. Idempotent for same customer and key; different payload under same key conflicts. |
| BR-10 | Inventory `available = on_hand - reserved`; 0 ≤ reserved ≤ on_hand; quantity integral. Checkout reserves, cancellation releases, shipment consumes both on_hand and reserved once; adjustment cannot reduce below reserved. |
| BR-11 | Status transitions: PENDING→CONFIRMED or CANCELED; CONFIRMED→SHIPPED or CANCELED (admin only); SHIPPED→DELIVERED; terminal DELIVERED/CANCELED. Customer may cancel own PENDING only. No direct status editing. |
| BR-12 | COD payment UNPAID until admin confirms collection at DELIVERED; cancellation remains unpaid. Failed delivery/return/refund is manual exception outside automated P0 lifecycle; no misleading delivered state. |
| BR-13 | Order snapshots immutable; no product deletion cascades into orders. Address and contact PII accessible only to owner/customer as appropriate. |
| BR-14 | Email unique case-normalized; password never returned, logged, locally persisted or imported. Reset token single-use and short-lived; login/reset throttled; sessions revocable. |
| BR-15 | Contact success means durable ticket recorded, not email sent. Admin marks OPEN→RESOLVED; duplicate retry with same key creates one ticket. |
| BR-16 | Server authorizes every privileged action, records actor/action/entity/time and safe changed fields. No self-elevation, shared account, client role trust or sensitive fields in audit. |
| BR-17 | No unapproved discounts, inventory, legal policies, marketing consent or product claims. Demo fixtures are visibly demo and never deployed as real inventory. |
| BR-18 | Legacy imports idempotent with provenance and exception report; duplicate/ambiguous values, missing images and inconsistent price resolve manually before publish. |
| BR-19 | Public search/SEO excludes drafts and admin/customer PII. Old URLs redirect to corresponding canonical page; no open redirects. |
| BR-20 | Checkout, cancellation and stock adjustments are transactionally consistent and recoverable. External email failure cannot undo committed order; retry notification only, not business mutation. |

## 6. Business process / use cases

### UC-01 — Find a fragrance (BG-01/BG-05)
Visitor opens home, explores a gender tab or fragrance family, opens catalog with relevant filter, combines filters, opens PDP, selects an available variant. Empty results offer reset; missing product returns 404; sold-out variant remains readable with disabled add. Acceptance FR-001..008.

### UC-02 — From cart to order (BG-02)
Visitor adds SKU from card (direct add only if unambiguous) or PDP, edits quantities, signs in, reviews merged cart. Customer enters name/phone/address, sees shipping and COD, confirms exact total, submits. Server persists order and reserves stock atomically. Customer receives order number and navigates to history. Alternatives: unauthorized → login, changed quote → review, insufficient stock → correct cart, unavailable fee → no submit, network timeout → retry same key, no duplicate. FR-009..017.

### UC-03 — Account lifecycle (BG-03)
Register with full name/email/password, verify email, log in, view/edit allowed profile, change password using current credential, log out. Forgot password sends real reset link when eligible while UI responds generically. Expired/reused token fails; other account data never exposed. FR-018..023.

### UC-04 — Fulfillment (BG-04)
Admin reviews pending order, confirms, ships, records delivery and COD collection. May cancel before shipment with reason; pending customer cancel also allowed. Concurrent invalid transition rejected. Stock is reserved on order, deducted on shipment, released on pre-shipment cancellation. Failed delivery handled as exception by owner, not false status. FR-024..028.

### UC-05 — Catalog operation (BG-04)
Admin creates draft product with required name, brand, slug and approved media, adds SKU and price, initializes inventory and publishes. Updates affect future checkout only; archiving blocks new sales. Stock adjustments require reason; insufficient unreserved stock blocks decrease. FR-024..027.

### UC-06 — Support (BG-04)
Visitor submits contact name/email/message; service validates/rate limits and persists ticket, returns receipt. Admin sees tickets and resolves after handling outside site; UI never claims email sent if no actual email. FR-029..030.

## 7. Decision register / approval gates

All D-IDs are OPEN until owner signs off. A scoped approval may unblock only its dependent work. Rejected decisions require updating affected SRS/SAD/SDD and traceability before planning. These defaults are recommendations, not historical facts.

| ID | Proposed choice | Alternative / owner input needed | Blocks |
|---|---|---|---|
| D-01 | Hybrid rebuild: preserve brand/data, replace runtime; same repo on separate branch or new repo | Owner chooses target repo/branch and cutover; baseline remains read-only | implementation, cutover |
| D-02 | Real single-store e-commerce, Vietnamese/VND, registered checkout, COD | UI-only portfolio rebuild, guest checkout, other geography/payment | commerce scope |
| D-03 | One configurable flat shipping fee for approved domestic service area; no fee configured = blocked checkout | Exact regions/fee/free-shipping, returns and failed delivery handling | production checkout |
| D-04 | Reservation at placement; consumption at shipment; customer cancel PENDING only | Reservation timeout/manual cancellation rules; return/failed-delivery procedure | order/stock implementation & release |
| D-05 | Core locked: Bun + Turborepo + Next.js + NestJS + Motion; proposed Fastify, Prisma/PostgreSQL, server sessions, separate admin app | Approve supporting stack/hosting/DB/email and runtime compatibility evidence; no alternative backend without approved change | scaffold and infra |
| D-06 | Reuse legally permitted legacy assets, import into drafts; owner checks prices/stock/variant facts | Brand/media rights, actual inventory, content verification | catalog publish |
| D-07 | Real verification/reset email through provider; no legacy credential import; Google OAuth deferred | Provider, sender domain, admin bootstrap and verification policy | auth release |
| D-08 | No coupons/newsletter automation in MVP | 10% campaign terms, expiry, consent, redemption limits if P1 approved | marketing features |
| D-09 | VN policies and privacy/retention reviewed by owner; no analytics until approved | Real business identity, policy text, retention/delete workflow, applicable legal review | production launch |
| D-10 | Quality targets in SRS, owner approves test environment and budget | Traffic scale, hosting costs, RPO/RTO and SLA | release gates |
| D-11 | Lardva planning only initially; required GitNexus/RTK/Caveman/Ponytail profile; no auto commit/merge/deploy, external provider access or unattended execution | Owner confirms sources, exact versions, license/use category, safe install/config, data classification, provider/model, permissions, protected paths, budget, risk, approved epics and any temporary tool exception or isolated research arm | gated planning, implementation, external review and experiments |

## 8. UAT and acceptance ownership

Owner signs off representative mobile/desktop journey: homepage→filter→PDP→cart→login→checkout→order detail; duplicate retry; price/stock changes; account isolation; admin catalog/publish/stock and fulfill/cancel; contact receipt; legacy route mapping. Independent reviewer checks security, inventory concurrency and migration. Every P0 acceptance criterion needs evidence, not merely a checked box. P1 requirements are deferred unless separately approved. Owner supplies legal and commercial content before public release; no legal advice or fabricated policy text in this spec.

## Engineering and research success criteria (non-product)

Every normal delivery task has traceable requirements and stage-appropriate AEC proof; no unresolved high-risk finding or unapproved protected-file modification. Tool failures are reported, not hidden; collect observed cost/time/tokens where available without presupposing savings. `AGENT-ENGINEERING.md` owns AE/AEC; `RESEARCH-PROTOCOL.md` is proposed, not approved as a formal study.
