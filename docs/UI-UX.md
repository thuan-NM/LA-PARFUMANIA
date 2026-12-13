# UI/UX and Motion design specification

LA PARFUMANIA | 0.4.0 | Proposed design direction, not approved mockups | 2026-12-13

Owner requires Next.js and Motion for React. This document refines existing AC-001..017, AC-018..023, AC-024..031, NAC-004/005/010; no new product scope. Legacy source is an identity/content reference only; visual parity is unverified. No asset generation or licensed font acquisition is authorized by this document.

## 1. Art direction and visual system

Luxury editorial commerce: fragrance is the focal point, not a dashboard. Use warm neutral canvas, dramatic editorial headings, thoughtful spacing, real approved perfume imagery and restrained movement. Avoid generic SaaS card stacks, arbitrary gradients, decorative overlays, auto-playing carousels, excessive rounded pills and large third-party widgets. Storefront in Vietnamese with genuine brand names unchanged; do not invent fragrance notes, claims, authenticity seals or customer reviews. Admin is utilitarian, not a cinematic duplicate.

| Token | Candidate value/use |
|---|---|
| canvas | #F8F5EF ivory |
| surface | #FFFFFF |
| text | #292724 charcoal |
| muted text | #625A51 (verify contrast) |
| decorative bronze | #A38A65 (not low-contrast body copy) |
| interactive accent | #70543F (verify contrast) |
| divider | #E1D4C2 |
| strong | #111111 |
| danger | #9D2828 (text/icon + label) |
| focus | high-contrast ring, distinct from border |
| typography | Vietnamese-capable serif display + sans body; legacy IBM Plex Sans candidate; approved licensing and measured fallback |
| type scale | mobile display 36–44px, desktop 56–76px; H2 28–40px; body 16px; captions ≥12px; use clamp and real line wrapping |
| grid | 4 cols mobile / 8 tablet / 12 desktop; content max ~1440px; gutters 16/24/48px |
| spacing | 4/8/12/16/24/32/48/64/96px |
| radius | 4–8px controls, cards mostly squared; drawers/modals context-appropriate |

All values except locked Motion/Next.js are proposed. Verify WCAG AA contrast in actual backgrounds and all states, including accent text; do not rely on token names. Use `next/image`, sizes and explicit aspect ratios, approved images only. Font files via licensed local assets or approved next/font source; no font fetch surprise during CI. Preload only critical assets; no video or 3D in P0.

## 2. Page design and responsive behavior

| Surface | Design composition and interaction | Acceptance anchors |
|---|---|---|
| Home | editorial hero with clear shop CTA, compact header, featured men/women tabs, brand/fragrance grid, story, approved articles; image/text entrance, scroll reveal only when visible | AC-001..003 |
| Catalog | title/count, filters/search/sort, URL state, 2/3/4 responsive columns as room permits, image ratio consistent, price/stock readable; mobile drawer, clear active filters | AC-004..008 |
| PDP | large responsive gallery, brand/name, variant/dung tích, price, availability and primary CTA; notes only if verified, image switch/zoom accessible, sold-out disabled | AC-008..009 |
| Cart | compact line items, quantity controls, remove, subtotal and price/stock warnings; optional cart drawer mirrors same cart service; empty CTA | AC-009..011 |
| Checkout | form + order summary, explicit COD/fee, policy and quote changes, submit progress; single flow or accessible steps, no surprise fees | AC-012..015 |
| Orders | status text/timeline, immutable snapshot, cancel only if eligible, explicit confirmation, no tracking promises absent data | AC-016..017 |
| Auth/account | simple labeled forms, field + global errors, password visibility, safe recovery flow; no plaintext or prefilled password | AC-018..023 |
| Admin | sidebar/resource navigation, paginated table/filter, forms, inventory movement and order transition confirmation, role-denied view; stock numbers readable | AC-024..030,038 |
| Support/legacy | contact validation, pending/committed receipt, redirects and not-found page; no fake success | AC-029..032 |

Use /admin base path in separate Next.js admin app; customer navigation does not expose protected content. Primary header: brand, products, family/brand discovery, about, blog, contact, account/cart. Mobile compact navigation with accessible drawer. Keep first meaningful content available without animation. Sticky controls must not obscure content, dialogs or keyboard focus. At 360/768/1440 widths check long Vietnamese labels and 200% zoom; use mobile list layout for admin tables or labelled scroll region. Mobile target size 44px where practical (minimum WCAG target with exceptions). No horizontal viewport overflow. Price displays vi-VN integer VND; no frontend-authoritative money calculation.

## 3. Motion behavior contract

Use Motion with client boundaries (`motion/react`); static/SSR content must be visible even without JS. MotionConfig/reduced-motion hook and CSS media query provide static fallback. Animation is not the source of state or authorization. Durations proposed: micro 120–200ms, panels 200–350ms, editorial 400–700ms; avoid transition chains that delay interaction. Prefer transform/opacity; reserve geometry before load. No scroll hijacking or mandatory splash screen.

| ID | Surface | Motion intent | Reduced motion / failure |
|---|---|---|---|
| UX-M01 | Hero | one entrance per page mount, stagger eyebrow/heading/CTA, image reveal without layout movement | visible immediately, no transform |
| UX-M02 | Collection / cards | subtle image/underline hover, focus-equivalent, short list layout transition | static focus, no reordering ambiguity |
| UX-M03 | Navigation/filter drawer | open/close via AnimatePresence, overlay; focus trap/restore, Escape | instant state change, same focus behavior |
| UX-M04 | PDP gallery | short crossfade and selected thumbnail; no forced auto-play | immediate image swap |
| UX-M05 | Cart/add | short spring drawer, nonblocking toast and polite live message after confirmed mutation | instant drawer/toast; never claim success on error |
| UX-M06 | Forms/checkout | short conditional reveal and pending state, errors immediately announced | no travel/scale, preserve fields and focus |
| UX-M07 | Loading and route changes | restrained skeleton with fixed layout; no global transition blocking navigation | static skeleton, no shimmer |

Avoid GSAP/Lenis/Three.js in P0 unless a separately justified ADR proves requirement unmet by Motion. Never animate admin workflows at cost of readability. Respect reduced motion in both code and screenshots. Do not animate on every rerender; no infinite decorative motion. No blocking pointer/keyboard actions while animation runs.

## 4. State and accessibility checklist

Every fetched screen has deterministic loading, success, empty, error/retry and offline/network-failure states as applicable. Every form has untouched/editing, invalid, submitting, server-rejected and committed state; preserve input on recoverable error. Cart stale quote, price change, sold out, session expired and 409 conflict require visible action, not silent reset. No toast-only critical error; inline recovery message and focus. Auth errors generic, tokens never logged. Semantic landmarks, heading order, label/control association, keyboard parity, visible focus, aria-live for cart/alerts, accessible names, alt text, dialog focus trap and restore, Escape where appropriate. Color is never the only status cue. No unsupported claims or decorative fake controls.

## 5. Verification and approval

Map UX-M01..07 to existing NAC-004/NAC-005 tests, not new FRs. Playwright screenshot candidates: home, catalog normal/empty/error/filter drawer, PDP active/sold out, cart empty/full, checkout normal/conflict, auth invalid and admin order/inventory at 360/768/1440. Capture Chromium normal + reduced motion; representative keyboard and Safari/WebKit/Firefox flows as NAC-010. Test real data fixtures (synthetic approved-like content), deterministic viewport/fonts, no sensitive records. Verify no clipping, unexpected layout shifts, duplicate toast or incorrect focus. Axe + manual keyboard, contrast and zoom checks; measure Lighthouse per SRS. Store screenshot paths and actual test metadata; visual baselines must be owner-approved, not silently regenerated to pass. Owner reviews art direction and critical screens; agent cannot claim visual approval. No actual screenshots, performance runs or rendered UI are included in this specification.

## Agent delivery constraints

Ponytail minimality and Caveman concise communication must not remove motion, accessibility, responsive states, error handling, visual evidence or approved interaction requirements. Capture actual screenshots/test output under approved local run evidence; no generated mockup or compressed report substitutes for rendered browser verification. See AE-006/007/009.
