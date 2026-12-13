# Lardva bootstrap — planning first

Version 0.4.0. Owner direction: Bun + Turborepo + Next.js + NestJS + Motion locked for planning; supporting libraries and deployment runtime compatibility pending D-05. Based on Lardva main README and `payload/.agents/skills/spec-driven-design/SKILL.md`, `epic-delivery/SKILL.md`, `payload/.agents/PROJECT.md`, and `payload/.agents/templates/TASKS.md` at the referenced main snapshot. Verify installed version and actual capabilities before using. Lardva is an instruction harness, not an autonomous scheduler.

## 1. Set up local target (human action)

After deciding D-01, choose a clean working tree in a new repo or separate branch of Perfume-Website. Example for same repo, PowerShell or bash (one command per line):

```sh
git clone https://github.com/thuan-NM/Perfume-Website.git
cd Perfume-Website
git switch -c rebuild/spec-first cccc2ff6eaa929914ad0644e60f53bd934f43068
```

Copy project `docs/` and `LARDVA-BOOTSTRAP.md` into the target. Do not replace an existing project README with the pack README. Do not overwrite existing docs. Then (Python 3.11+, uv installed; use pipx as equivalent):

```sh
uv tool install lardva==2.0.1
lardva init --dry-run
lardva init
lardva doctor
```

Version 2.0.1 is the documented reproducible pin in reviewed README, not a claim of latest version. If init reports conflicts, stop and resolve manually; do not overwrite or use trust-record confirmation blindly. Restart provider session. Review/fill `.agents/PROJECT.md` (user-owned), set proposed mode `hybrid` only after D-01 approved, paths `docs/BA.md`, `docs/SRS.md`, `docs/SAD.md`, `docs/SDD.md`, `docs/TRACEABILITY.md`, `docs/UI-UX.md`, `docs/MONOREPO.md`, `docs/AGENT-ENGINEERING.md`, `docs/RESEARCH-PROTOCOL.md`, future `docs/TASKS.md`. Set allowed provider, data classification, local write scope, protected test paths, task/time/retry budget, no production. Keep unknown commands TBD. Never overwrite managed skills or fabricated generated context.

## 2. Paste this prompt into Claude Code or Codex

```text
Read AGENTS.md, .agents/PROJECT.md and the canonical skills for this job.
You are the planning agent for LA PARFUMANIA rebuild. No implementation yet.

INPUTS (project-owned specs):
- docs/BASELINE.md (legacy evidence, not normative)
- docs/BA.md (business scope, BR and D-IDs)
- docs/SRS.md (FR/NFR and AC/NAC)
- docs/SAD.md (architecture and constraints)
- docs/SDD.md (design contracts)
- docs/TRACEABILITY.md (planned coverage, not verification)
- docs/UI-UX.md (visual design and motion gates)
- docs/MONOREPO.md (Bun/Turbo boundaries and runtime compatibility)
- docs/AGENT-ENGINEERING.md (mandatory AE/AEC toolchain gates)
- docs/RESEARCH-PROTOCOL.md (routine telemetry and separately approved research)
Legacy repo: thuan-NM/Perfume-Website, pinned commit
cccc2ff6eaa929914ad0644e60f53bd934f43068.
Core stack direction is confirmed; all other specs are DRAFT unless the owner explicitly approves the version and D-IDs.

PHASE 0 — TOOLCHAIN PREFLIGHT (read-only first)
Inventory Lardva, GitNexus, RTK, Caveman and Ponytail on each intended
provider. These are required for normal delivery, not application dependencies.
Follow AE-001..012; record pinned versions/upstreams/licenses and smoke checks.
D-11 must approve installation/config/network/provider/model/budget and protected
paths. No unpinned installs, global hooks, proxies or uploads. GitNexus license
requires review; use verified index-only mode or isolated checkout, preserve
Lardva managed hashes. GitNexus status, known caller and source confirmation
required before approved decomposition. RTK only supported exploration; raw
final verification. Caveman only concise communication; Ponytail minimality
without cutting requirements. If missing, report BLOCKED; read-only discovery
may continue but approved gated work may not. No fabricated tool results.

PHASE A — DISCOVERY AND RECONCILIATION
Use context-sync, investigate-first, spec-reconciliation, docs-traceability.
Confirm actual target repo/branch and proposed hybrid mode with the owner.
Inspect pinned source locally; do not treat existing defects, localStorage demo
credentials or success alerts as business requirements. Capture legacy route,
asset/catalog, UI and functional evidence where runnable. Record UNKNOWNs,
MATCH/DEVIATES/MISSING/UNKNOWN and contradictions with exact source citations.
Do not fabricate screenshots, test results, production inventory, price, policy,
provider permission, runtime compatibility, stack version, commands or budgets. Core stack is Bun + Turborepo + Next.js + NestJS + Motion; never substitute package manager or backend without explicit approval. Do not scaffold until relevant D-05 supporting decisions are approved. Plan a runtime compatibility spike first; no silent Node runtime fallback. No domain logic in Next.js. Include workspace boundary/cache gates, OpenAPI drift, real DB concurrency/security and visual evidence work. Use context.py per
installed skill instructions; freeze/capture/stamp/check using actual CLI help.
Do not edit project source, delete legacy files, migrate accounts or deploy.
Review cross-document contracts and record unresolved D-IDs and conflicts.
Output a decision summary and stop before planning approved implementation
if blocking decisions are open. An explicitly labeled tentative plan may be
produced for discussion, but must not be runnable or marked approved.

PHASE B — EPIC DECOMPOSITION (only after owner scope approval and applicable tool preflight)
Use spec-driven-design, docs-traceability and epic-delivery for planning only.
Generate docs/TASKS.md from the installed template and a detailed dependency
ordered plan under docs/epics/ (or another owner-approved location).
For each epic EP-nn: goal, rationale, FR/NFR/AC/NAC/BR and applicable AE/AEC IDs, D-ID approvals,
dependencies, exact scope and non-goals, risk L0/L1/L2, affected modules,
expected proof, definition of done and hard stop. Split into small vertical,
independently verifiable tasks EP-nn/Tnn. Every P0 requirement and all stage-applicable AE/AEC gates must be covered
by at least one task or explicit cross-cutting gate; every task must trace to approved requirements. P1 is
DEFERRED unless approved. Separate scaffolding, legacy evidence/migration,
public UX, security, inventory/ordering and release proof logically according
to real dependencies; do not invent epics beyond approved business scope.
Use risk L2 for credential/session/authorization, checkout/stock concurrency,
PII/migration and any high-risk contract; reviewer must be independent if
allowed. Identify tests that must be protected from builders. Provide negative
and concurrent cases, actual commands once available, not a success claim.
Use GitNexus and source/Turbo/OpenAPI evidence for graph coverage and scope;
include pre/post impact, raw verification and local telemetry per task.
Check graph for cycles and uncovered IDs; report counts and blockers. Use
TODO, IN_PROGRESS, BLOCKED, VERIFIED, DEFERRED per Lardva; nothing VERIFIED
without actual test evidence. Generate verification/context plan, not code.

OUTPUT: toolchain registry/preflight report, readiness report, decision register, evidence-backed reconciliation,
coverage report, dependency DAG, proposed TASKS/epic files, verification gates,
first unblocked epic and explicit next approval needed. Do not run epic-delivery
implementation loop. No auto commit, push, merge, deploy, production access,
paid services, guest provider calls or unbounded loops. Owner approves changes.
```

## 3. Later execution (separate approval, not part of this prompt)

After owner approves epics, fill PROJECT.md provider permissions, data classification, protected paths, task/time/model/retry caps. Approve one epic at a time or a finite ordered set explicitly. Use `epic-delivery` and `agent-orchestrator`, independent cross-provider review only if authorized, `verify-and-stop`, `context-refresh` after verified changes and `session-handoff` SAVE/RESUME. Never declare complete from code existence, never change acceptance tests to pass. Stop on budget/time, repeated failures, unresolved contract or high finding, required reviewer unavailable or dirty/unsafe state. Owner merges and authorizes deployment. Use actual installed commands and current context check, not assumed runtime automation.

## 4. Engineering profile during approved delivery

For every code task apply AE gates: fresh graph and context; pre-change impact; smallest complete implementation; raw uncached verification; independent L2 review if authorized; compare diff and detect changes; re-index verified snapshot; context refresh and handoff; local redacted telemetry. Use AE-012 stops for missing tools or permission. Research experiments require separate explicit approval and isolated arms; ordinary delivery is not experimental proof. Never modify Lardva-managed files or tests to enable tools.
