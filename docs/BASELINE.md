# Legacy evidence and reconciliation baseline

Version 0.4.0 | 2026-12-13 | read-only review

- Perfume repository: [master snapshot](https://github.com/thuan-NM/Perfume-Website/tree/cccc2ff6eaa929914ad0644e60f53bd934f43068). Default branch `master`. Connector returned a non-truncated tree and selected HTML, CSS and JS source from default branch. Snapshot SHA was retrieved separately, so re-fetch pinned revision before migration and confirm no drift.
- Lardva: [main snapshot](https://github.com/thuan-NM/Lardva/tree/75d276b47439dd2973540fda745320d428b07737). Read README, project profile, spec-driven-design, epic-delivery and tasks template. Lardva is an instruction harness with deterministic context/evidence utilities; it is not autonomous execution infrastructure.
- Deployment: https://perfume-website-mu.vercel.app/ — access attempt failed in the web reader. No live screenshots, browser execution, test run, database inspection, visual signoff or checkout verification. Treat all behavior below as static-source findings, not runtime proof.
- Labels: VERIFIED = observed source structure/logic; INFERRED = interpretation of intended behavior; UNKNOWN = insufficient evidence. `MATCH/DEVIATES/MISSING/UNKNOWN` below compare observed source with proposed target, not completed implementation. No target implementation exists in this package.

| Ref | Source path (relative to pinned tree) | Evidence / finding | Target | Drift |
|---|---|---|---|---|
| E-01 | [index.html](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/index.html) | VERIFIED: LA PARFUMANIA, hero, about/brand/fragrance/blog anchors, nav, product cards, newsletter 10% banner. | FR-001,002,031,035 | DEVIATES (marketing unverified) |
| E-02 | [index.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/index.js) | VERIFIED: 12 male/12 female slots; switches content through DOM; male Creed price assigned to PriceItem[5] then overwritten, not [4]. Home cart identity combines name/price/image. | FR-003,009,032 | DEVIATES |
| E-03 | [html/main-sp.html](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/html/main-sp.html) | VERIFIED: 36 CardItem occurrences; four page buttons; brand/gender/price controls; multiple search controls. Not unique SKU count. | FR-004..008,032 | DEVIATES |
| E-04 | [js/main-sp.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/js/main-sp.js) | VERIFIED: OR branches combine search/brand/gender/price; price parsing removes only first comma; gender inferred from image URL. | FR-005..007,009 | DEVIATES |
| E-05 | [html/cart.html](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/html/cart.html), [js/cart.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/js/cart.js) | VERIFIED: localStorage cart, line total, remove, discount zero, order button shows success overlay; no durable order creation in handler. Untrusted cart text interpolated into innerHTML. | FR-009..017,034 | DEVIATES |
| E-06 | [js/sign-up.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/js/sign-up.js), [js/sign-in.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/js/sign-in.js) | VERIFIED: single `username` storage object contains plaintext password; registration duplicate check uses a different key; login compares password without comparing stored email; rememberMe stores password; Google login alert/TODO. | FR-018..020,033 | DEVIATES |
| E-07 | [js/forgotpw.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/js/forgotpw.js), [js/user-info.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/js/user-info.js), [js/logout.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/js/logout.js) | VERIFIED: reset changes browser data, no email integration; profile script exposes password and changes it; logout removes remembered keys only. | FR-020..023 | DEVIATES |
| E-08 | [js/contact-form.js](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/js/contact-form.js) | VERIFIED: localStorage `contacts`, alert claims sent; no backend in handler. | FR-029,030 | DEVIATES |
| E-09 | [index.css](https://github.com/thuan-NM/Perfume-Website/blob/cccc2ff6eaa929914ad0644e60f53bd934f43068/index.css) | VERIFIED: IBM Plex Sans, neutral white/black/beige with dark blue/gray, media queries. Actual rendered UX UNKNOWN. | FR-001, NFR-004 | UNKNOWN |
| E-10 | [tree](https://github.com/thuan-NM/Perfume-Website/tree/cccc2ff6eaa929914ad0644e60f53bd934f43068) | VERIFIED: inspected tree contains static assets/HTML/CSS/JS; no package manifest, backend source, DB migrations or test runner in listed paths. | FR-024..028, NFR-001..012 | MISSING |

### Legacy route compatibility (proposed)

| Old path | Target canonical path |
|---|---|
| `/index.html` | `/` (retain `#main-mark`, `#smell-mark`, `#brand-mark`, `#blog-mark`) |
| `/html/main-sp.html` | `/products` |
| `/html/cart.html` | `/cart` |
| `/html/dangky.html` | `/register` |
| `/html/dangnhap.html` | `/login` |
| `/html/forgotpw.html` | `/forgot-password` |
| `/html/user-info.html` | `/account` (auth guard) |
| `/html/contact-form.html` | `/contact` |

### Discovery still required before implementation

1. Clone/pin the legacy SHA and capture file inventory, asset hashes, baseline desktop/mobile screenshots and representative browser flows locally. If Vercel is available, compare deployed version against source; do not assume equality. Record actual errors and all UNKNOWNs.
2. Parse catalog cards and homepage JS variants into staged normalized data; preserve provenance, detect duplicates, compare prices by name/brand/image. Do not invent capacity, concentration, fragrance notes, stock, real price or SKU mappings. Owner resolves publish blockers.
3. Inventory asset rights and approved brand text; confirm whether demo site is an old class project or operational shop. No migration of localStorage accounts/passwords/contact records/orders. No client-side code or legacy scripts copied into target runtime without review.
4. Reconcile every proposed FR with evidence; update `spec-drift.md` using Lardva conventions. Any runtime finding contradicting these source observations is recorded, not silently normalized.

## Engineering tooling baseline

Previous review found no Lardva/toolchain installation in the legacy repository tree. Actual local/global installations, tool versions, providers, hooks, licenses and graph coverage are UNKNOWN. v0.4.0 adds a target normal-delivery profile, not evidence of installation. Re-fetch pinned source, inspect target and toolchain read-only before reconciliation. Do not confuse missing legacy graph with a product defect.
