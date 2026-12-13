# Requirements traceability matrix

Version 0.4.0 | DRAFT | planned mapping only. Every ID below is referenced in SRS. Tests are proposed identifiers, not existing files or successful runs. Lardva must map them to real tests, evidence paths and task IDs during planning; P0 stays TODO/BLOCKED until approval, P1 DEFERRED. No fake proof.

| Requirement | Priority | Acceptance | Module | Planned test ID / proof | Status |
|---|---|---|---|---|---|
| FR-001 | P0 | AC-001 | storefront/content | TEST-FR-001: E2E + accessibility | TODO (unapproved) |
| FR-002 | P0 | AC-002 | storefront/content | TEST-FR-002: E2E + accessibility | TODO (unapproved) |
| FR-003 | P0 | AC-003 | storefront/content | TEST-FR-003: E2E + accessibility | TODO (unapproved) |
| FR-004 | P0 | AC-004 | catalog | TEST-FR-004: unit + DB integration + E2E | TODO (unapproved) |
| FR-005 | P0 | AC-005 | catalog | TEST-FR-005: unit + DB integration + E2E | TODO (unapproved) |
| FR-006 | P0 | AC-006 | catalog | TEST-FR-006: unit + DB integration + E2E | TODO (unapproved) |
| FR-007 | P0 | AC-007 | catalog | TEST-FR-007: unit + DB integration + E2E | TODO (unapproved) |
| FR-008 | P0 | AC-008 | catalog | TEST-FR-008: unit + DB integration + E2E | TODO (unapproved) |
| FR-009 | P0 | AC-009 | cart | TEST-FR-009: DB integration + E2E | TODO (unapproved) |
| FR-010 | P0 | AC-010 | cart | TEST-FR-010: DB integration + E2E | TODO (unapproved) |
| FR-011 | P0 | AC-011 | cart | TEST-FR-011: DB integration + E2E | TODO (unapproved) |
| FR-012 | P0 | AC-012 | checkout/orders/inventory | TEST-FR-012: DB integration + race/fault + E2E | TODO (unapproved) |
| FR-013 | P0 | AC-013 | checkout/orders/inventory | TEST-FR-013: DB integration + race/fault + E2E | TODO (unapproved) |
| FR-014 | P0 | AC-014 | checkout/orders/inventory | TEST-FR-014: DB integration + race/fault + E2E | TODO (unapproved) |
| FR-015 | P0 | AC-015 | checkout/orders/inventory | TEST-FR-015: DB integration + race/fault + E2E | TODO (unapproved) |
| FR-016 | P0 | AC-016 | orders | TEST-FR-016: DB integration + authorization + E2E | TODO (unapproved) |
| FR-017 | P0 | AC-017 | orders | TEST-FR-017: DB integration + authorization + E2E | TODO (unapproved) |
| FR-018 | P0 | AC-018 | identity | TEST-FR-018: integration + security + E2E | TODO (unapproved) |
| FR-019 | P0 | AC-019 | identity | TEST-FR-019: integration + security + E2E | TODO (unapproved) |
| FR-020 | P0 | AC-020 | identity | TEST-FR-020: integration + security + E2E | TODO (unapproved) |
| FR-021 | P0 | AC-021 | identity | TEST-FR-021: integration + security + E2E | TODO (unapproved) |
| FR-022 | P0 | AC-022 | identity | TEST-FR-022: integration + security + E2E | TODO (unapproved) |
| FR-023 | P0 | AC-023 | identity | TEST-FR-023: integration + security + E2E | TODO (unapproved) |
| FR-024 | P0 | AC-024 | admin/identity | TEST-FR-024: security + integration | TODO (unapproved) |
| FR-025 | P0 | AC-025 | catalog/admin | TEST-FR-025: DB integration + E2E | TODO (unapproved) |
| FR-026 | P0 | AC-026 | catalog/admin | TEST-FR-026: DB integration + E2E | TODO (unapproved) |
| FR-027 | P0 | AC-027 | inventory/orders/admin | TEST-FR-027: race + integration + E2E | TODO (unapproved) |
| FR-028 | P0 | AC-028 | inventory/orders/admin | TEST-FR-028: race + integration + E2E | TODO (unapproved) |
| FR-029 | P0 | AC-029 | support/admin | TEST-FR-029: integration + security + E2E | TODO (unapproved) |
| FR-030 | P0 | AC-030 | support/admin | TEST-FR-030: integration + security + E2E | TODO (unapproved) |
| FR-031 | P0 | AC-031 | storefront/SEO | TEST-FR-031: E2E + SEO | TODO (unapproved) |
| FR-032 | P0 | AC-032 | migration | TEST-FR-032: migration + integration | TODO (unapproved) |
| FR-033 | P1 | AC-033 | deferred extension | TEST-FR-033: separate acceptance plan | DEFERRED |
| FR-034 | P1 | AC-034 | deferred extension | TEST-FR-034: separate acceptance plan | DEFERRED |
| FR-035 | P1 | AC-035 | deferred extension | TEST-FR-035: separate acceptance plan | DEFERRED |
| FR-036 | P1 | AC-036 | deferred extension | TEST-FR-036: separate acceptance plan | DEFERRED |
| FR-037 | P1 | AC-037 | deferred extension | TEST-FR-037: separate acceptance plan | DEFERRED |
| FR-038 | P0 | AC-038 | shipping/admin | TEST-FR-038: integration + E2E | TODO (unapproved) |
| NFR-001 | P0 | NAC-001 | security/identity | TEST-NFR-001: security integration + scan | TODO (unapproved) |
| NFR-002 | P0 | NAC-002 | checkout/inventory | TEST-NFR-002: DB race/fault | TODO (unapproved) |
| NFR-003 | P0 | NAC-003 | platform/catalog | TEST-NFR-003: load benchmark | TODO (unapproved) |
| NFR-004 | P0 | NAC-004 | storefront | TEST-NFR-004: UI-UX.md visual states, normal/reduced Motion, keyboard, viewport; axe + manual keyboard | TODO (unapproved) |
| NFR-005 | P0 | NAC-005 | storefront | TEST-NFR-005: UI-UX.md screenshot rubric, motion, Lighthouse + interaction | TODO (unapproved) |
| NFR-006 | P0 | NAC-006 | platform/privacy | TEST-NFR-006: privacy review + integration | TODO (unapproved) |
| NFR-007 | P0 | NAC-007 | platform/logging | TEST-NFR-007: fault injection + log review | TODO (unapproved) |
| NFR-008 | P0 | NAC-008 | CI/build | TEST-NFR-008: MONOREPO.md Bun frozen install, Turbo graph, runtime compatibility, module isolation, contract drift and uncached CI gates | TODO (unapproved) |
| NFR-009 | P0 | NAC-009 | platform/DB | TEST-NFR-009: restore drill | TODO (unapproved) |
| NFR-010 | P0 | NAC-010 | storefront | TEST-NFR-010: cross-browser E2E | TODO (unapproved) |
| NFR-011 | P0 | NAC-011 | outbox/rate-limit | TEST-NFR-011: worker fault + rate-limit | TODO (unapproved) |
| NFR-012 | P0 | NAC-012 | Lardva/delivery | TEST-NFR-012: traceability and evidence audit | TODO (unapproved) |

## Cross-cutting gates

Before an epic is VERIFIED, capture test command, exit code, artifact path, commit/snapshot SHA, acceptance IDs, reviewer findings and disposition. Independently review authentication/authorization, transaction correctness, inventory concurrency, imports and PII. Do not alter protected evaluation artifacts to achieve a pass. Before release verify every approved P0 row, owner approval of D-IDs, staging/UAT, backup/restore and context/handoff freshness. Unknown or unexecuted tests remain TODO/BLOCKED.

## Engineering requirements mapping (v0.4.0)

All rows link to NFR-012 / NAC-012; all are required for normal delivery, scoped per stage and pending actual proof. AEC definitions in AGENT-ENGINEERING; TEST-AE identifiers are proposed, not existing tests.

| Requirement | Acceptance | Verification artifact / planned check | Status |
|---|---|---|---|
| AE-001 | AEC-001 | TEST-AE-001: tool registry, licenses and per-provider smoke | TODO / unverified |
| AE-002 | AEC-002 | TEST-AE-002: correct indexed snapshot, known caller and unchanged managed hash | TODO / unverified |
| AE-003 | AEC-003 | TEST-AE-003: pre-change impact vs source/Turbo/contract consumers | TODO / unverified |
| AE-004 | AEC-004 | TEST-AE-004: post-diff impact, reindex and context invalidation | TODO / unverified |
| AE-005 | AEC-005 | TEST-AE-005: RTK supported/raw/failure exit smoke | TODO / unverified |
| AE-006 | AEC-006 | TEST-AE-006: Caveman skill discovery and technical fidelity | TODO / unverified |
| AE-007 | AEC-007 | TEST-AE-007: Ponytail reuse/minimality review without scope loss | TODO / unverified |
| AE-008 | AEC-008 | TEST-AE-008: authorized independent L2 findings/rulings and rerun | TODO / unverified |
| AE-009 | AEC-009 | TEST-AE-009: protected-path and secret-handling checks | TODO / unverified |
| AE-010 | AEC-010 | TEST-AE-010: redacted run telemetry, missing values preserved | TODO / unverified |
| AE-011 | AEC-011 | TEST-AE-011: context check and stale handoff rejection | TODO / unverified |
| AE-012 | AEC-012 | TEST-AE-012: stop simulation, budget and tool exception audit | TODO / unverified |
