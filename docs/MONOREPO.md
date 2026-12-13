# Monorepo and engineering contract

LA PARFUMANIA | 0.4.0 | Core stack locked; supporting decisions draft | 2026-12-13

Normative proposed implementation detail for NAC-008, NAC-001, NAC-002 and NAC-012. No scaffold exists in this pack; names below are target contracts. BA D-05/D-11 govern approval.

## 1. Toolchain and workspace

| Layer | Selection | Status |
|---|---|---|
| Package manager and task entrypoint | Bun, `bun install`, `bun run`, `bun.lock` | Owner-directed, mandatory |
| Repository/task graph | Turborepo + Bun workspaces | Owner-directed, mandatory |
| Web | Next.js App Router + TypeScript strict | Owner-directed |
| Animation | Motion for React, `motion/react` | Owner-directed |
| Backend | NestJS | Owner-directed |
| HTTP adapter | Fastify | Proposed |
| Data | PostgreSQL + Prisma | Proposed |
| Storefront UI | Tailwind, shadcn/ui/Radix | Proposed |
| Admin | separate Next.js app, Refine, Ant Design | Proposed |
| Tests | Nest testing/Jest + Fastify inject; Vitest; Playwright | Proposed |
| API schema and client | reviewed OpenAPI + deterministic generated TS client | Proposed |
| Runtime | Bun preferred for web/API/worker, exact pinned Node LTS exception only by approval | Compatibility gate |
| Local infra | Docker Compose, PostgreSQL, test SMTP, S3-compatible storage | Proposed |

Root private `package.json` declares `workspaces: ["apps/*", "packages/*"]`, exact `packageManager: "bun@<verified-version>"` and root scripts. One committed text `bun.lock`; no alternate manager manifests or nested lockfiles. Every workspace has unique `@repo/*` or `@app/*` name and explicit dependencies (`workspace:*` for internal ones); no phantom dependencies. Resolve exact compatible versions in the first approved scaffold, record in lockfile and runtime ADR. Do not blindly execute remote scaffold scripts or unpinned generators. Review lifecycle/trusted dependency scripts and document why each needs execution. CI uses pinned Bun and `bun install --frozen-lockfile`; no auto lockfile mutation.

## 2. Import and ownership matrix

| Package | Allowed dependencies | Forbidden |
|---|---|---|
| apps/storefront | api-client, contracts, UI/motion/validation/config | API source, database, admin source, secrets |
| apps/admin | api-client, contracts, shared UI/validation/config | API source, database, storefront source |
| apps/api and worker/CLI | contracts, database, config, own domain modules | frontend source, UI/motion, generated browser transport |
| packages/database | Prisma and server-only infrastructure | frontend or app imports |
| packages/api-client | contracts and transport utilities | Nest internals, Prisma, frontend app source |
| packages/ui / motion / validation | client-safe shared primitives and config | private DTOs, API/database, app imports |
| packages/contracts | canonical OpenAPI schema, generated wire types | app imports, DB entities, credentials |

Use lint/import restrictions and production bundle inspection to prove boundaries. Domain logic belongs to API. Shared form validation is not authorization or authoritative pricing. A private admin URL is not a security boundary. Client imports must remain browser-safe and not expose server-only code. Do not introduce a new shared package unless it has a real owner/consumer or explicit planned boundary; keep leaf packages lean.

## 3. Turbo target graph and commands

Proposed root script names (verify after scaffold; not commands claimed to exist):

| Root command | Target / dependencies | Cache |
|---|---|---|
| `bun run dev` | turbo run dev; per-app long-running tasks | off, persistent |
| `bun run lint` | turbo run lint; codegen prerequisite if required | local only |
| `bun run typecheck` | turbo run typecheck; generated contracts/client and upstream type outputs | local only |
| `bun run test:unit` | turbo run test:unit; deterministic fixtures | local only |
| `bun run build` | turbo run build; `^build`, codegen, explicit env inputs | local only if outputs free of secrets |
| `bun run contracts:check` | regenerate in clean checkout, compare reviewed schema/client and runtime schema | off |
| `bun run test:integration` | ephemeral DB migration + actual API/worker integration | off |
| `bun run test:e2e` | start fresh built apps/DB, Playwright | off |
| `bun run runtime:check` | start built artifacts on exact target runtime, smoke and compatibility matrix | off |
| `bun run security:check` | secret/dependency/boundary checks | off |
| `bun run db:migrate` | explicitly selected local/CI database, no production | off |

Turbo declares exact per-task inputs including lockfile, tsconfig, schema, migrations, generated sources and public build config. Outputs: actual `dist/**`, `.next/**` excluding ephemeral cache, generated nonsecret client/contract outputs; verify paths and workspace graph with dry run. Do not cache DB writes, worker runs, external network, acceptance tests, deploy, migrations, release, or secret-bearing outputs. Private runtime env injected at execution only; never NEXT_PUBLIC for secrets. Remote cache disabled until D-11 authorization and secret review. Changes in contract invalidate client/consumers; database change invalidates API/worker build and relevant tests. Run all gates uncached for final release evidence, e.g. Turbo `--force` for otherwise cacheable tasks. Save exact task graph and results, not a cache hit as independent proof.

## 4. Runtime compatibility spike (mandatory first approved scaffold gate)

Bun package management is independent of JS runtime. Explicitly test Bun runtime with the selected Next.js production server, Nest compiled output and reflect metadata/DI, Fastify adapters/cookies/multipart, Prisma engine/driver and migration CLI, password hashing and token entropy, OpenAPI generation, test runner, SMTP/S3 adapters, outbox worker shutdown and signal handling. Build using pinned TypeScript compiler/Nest build pipeline with appropriate legacy decorator metadata; do not assume Bun transpilation emits required metadata. Verify production container architecture, native dependencies and TLS. Use `bun run --bun <script>` or explicit `bun <built-entrypoint>` when testing Bun execution; prove runtime by version output and process evidence, not by invocation of Bun as package manager alone. Include a minimal integration roundtrip and real database migration/transaction rollback under deployed runtime.

Record exact dependency versions, OS/architecture, build/test/start commands, runtime and result for each application/worker. A failed gate blocks delivery until corrected or owner approves a narrowly scoped Node.js LTS runtime exception in D-05/ADR; package manager and task runner remain Bun. Do not add alternative backend or manager. Node-based dev tool subprocesses may be necessary; document exact versions and distinction from deployed runtime. No claim of fully Bun-native execution until proven.

## 5. Environments and release

Local Compose services: DB, test SMTP and optional object storage; apps may run locally via Turbo. Staging/prod use distinct credentials, DBs, buckets, origins. Admin separate host with /admin base path; proxy each app's `/api/v1` to private API preserving host-specific cookies, Origin and Set-Cookie; explicit approved origin list. No public API bypass of auth/CSRF. CORS only as needed and deny by default. Migration job separately authorized, DB restore drill before release, rollback compatible schema. Worker separately supervisable with lease/retry and graceful shutdown. No Redis/BullMQ unless outbox or shared limiter fails measured target and ADR approved. Build logs redacted, no production deploy/merge by agent. Lardva context and protected acceptance paths must reference actual package manifests, turbo.json, lockfile, schema, tests and CI after creation.

References (technology docs, not evidence of repo compatibility): https://bun.com/docs/runtime ; https://bun.com/guides/ecosystem/nextjs ; https://turborepo.dev/docs/crafting-your-repository/structuring-a-repository ; https://docs.nestjs.com/openapi/introduction ; https://docs.nestjs.com/fundamentals/testing .

## 6. Engineering-only tool isolation and graph

Do not add GitNexus, RTK, Caveman, Ponytail or provider SDKs to application workspaces, app lockfile, production images or Turbo cached artifacts merely for agent use. Pin and verify tools externally in approved environment; Node host runtime may be needed for GitNexus independently of Bun product/runtime decisions. Graph snapshot includes exact repo/worktree identity, source fingerprint and coverage limits; combine GitNexus impact with actual Turbo graph, package exports, OpenAPI consumers, DB migrations and source search (dynamic Nest DI, Next routes and generated clients may not be represented). Use index-only or isolated checkout; no generated instructions over Lardva-managed paths. Exclude graph/index artifacts, raw run evidence and secrets from commits, remote cache and release. Raw uncached final gates remain authoritative. See AGENT-ENGINEERING AE-002..005, AE-009.
