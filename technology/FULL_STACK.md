# Cloud-Neutral Full-Stack Reference Architecture

## Purpose

This document describes a reusable full-stack application architecture without describing the product or business domain that originally motivated it. It is intended to be handed to another engineering agent as a technical blueprint.

The system is a pnpm monorepo containing:

- a public React/Vite site;
- an authenticated React/Vite web application;
- a Node.js/Fastify API;
- PostgreSQL as the authoritative database;
- MinIO as the local S3-compatible object store;
- optional background compute and media workers;
- Infisical for environment-scoped secret injection;
- root-level pnpm scripts as the operational interface.

The design is cloud-neutral. Local development runs against containers and local processes, while production-facing code depends on portable protocols: HTTP, PostgreSQL, S3-compatible object storage, and environment variables.

---

## 1. Stack at a Glance

| Layer | Primary technology | Role |
|---|---|---|
| Workspace | pnpm 10 | Monorepo dependency installation and script orchestration |
| Language | TypeScript 6 | Shared implementation language for browser, site, API, and tooling |
| Web application | React 19 + Vite 8 | Authenticated interactive application |
| Public site | React 19 + Vite 8 | Public pages, with static HTML generation for crawler-visible routes |
| Styling | Tailwind CSS 4 | Utility-first design system |
| Components | shadcn, Radix UI, Lucide | Accessible primitives and consistent application components |
| API | Node.js + Fastify 5 | Authentication, authorization, persistence, orchestration, and signed contracts |
| Database | PostgreSQL 16 + pgvector | Relational state, transactions, jobs, full-text search, and vector columns |
| Database driver | `pg` | Raw parameterized SQL and transaction control; no ORM |
| Object storage | S3-compatible API | Binary originals, derivatives, imports, and exports |
| Local object storage | MinIO | Local S3 API, bucket, signed URL, CORS, and lifecycle testing |
| Local infrastructure | Docker | PostgreSQL, MinIO, API/worker images, and reproducible native dependencies |
| Secrets | Infisical CLI | Runtime injection of development and operator secrets |
| Browser QA | Playwright | Focused end-to-end and smoke validation |
| Optional mobile shell | Capacitor | Native mobile packaging around the web application |
| Optional desktop shell | Tauri | Lightweight desktop packaging around the web application |

The versions above describe the concrete implementation this architecture was derived from. Minor upgrades are expected; the boundaries and operational model matter more than exact version numbers.

---

## 2. Architectural Principles

### 2.1 One repository, several independently buildable packages

The application, public site, and API live in one pnpm workspace. They share lockfile resolution, TypeScript conventions, root tooling, and release metadata, but each package has its own build and lint scripts.

### 2.2 PostgreSQL is authoritative

Clients never connect directly to the database. The Node API owns:

- authentication and authorization;
- database transactions;
- schema migrations;
- record validation;
- object-storage contracts;
- background-job creation;
- real-time stream authorization;
- audit and operational logging.

### 2.3 Object storage holds bytes; PostgreSQL holds meaning

Large binary data is stored in an S3-compatible object store. PostgreSQL stores logical asset records, ownership, status, hashes, dimensions, media metadata, derivative relationships, and job state. An object key is not itself an authorization decision.

### 2.4 Root pnpm scripts are the operator interface

Developers should not need to remember a chain of Docker, migration, worker, and Vite commands. Root scripts compose those operations into memorable commands such as:

```bash
pnpm install
pnpm dev
pnpm rdev
pnpm build
pnpm lint
pnpm db:migrate
pnpm secrets:scan
```

Package-specific implementation commands remain available, but the root scripts define the supported workflow.

### 2.5 Secrets enter at process startup

Infisical injects environment variables into the root development process. Every process spawned by that orchestrator inherits the environment. Secrets are not written into generated source files, committed `.env` files, browser bundles, or container images.

### 2.6 Local development exercises production-shaped protocols

The local stack uses PostgreSQL and MinIO rather than replacing persistence with in-memory mocks. This catches SQL, transaction, signed URL, CORS, multipart upload, and object-lifecycle failures before deployment.

### 2.7 Node owns control; workers own expensive computation

The API controls permissions, records, queues, and result publication. Optional worker processes perform media conversion, document processing, or model inference. Workers receive scoped job payloads or staged files and do not become a second application backend.

---

## 3. Reference Monorepo Layout

The names below are intentionally generic. The important property is the boundary between packages, not the literal directory names.

```text
repository/
├── package.json                 # root scripts and workspace policy
├── pnpm-lock.yaml               # one dependency graph
├── pnpm-workspace.yaml          # workspace packages and build approvals
├── tsconfig.base.json           # optional shared compiler defaults
├── version.json                 # generated/release build identity input
├── .infisical.json              # non-secret Infisical project binding
├── apps/
│   ├── web/                     # React/Vite authenticated application
│   │   ├── src/
│   │   ├── public/
│   │   ├── package.json
│   │   └── vite.config.ts
│   ├── site/                    # React/Vite public site
│   │   ├── src/
│   │   ├── scripts/
│   │   ├── package.json
│   │   └── vite.config.ts
│   └── server/                  # Fastify API and worker entrypoints
│       ├── src/
│       ├── migrations/
│       ├── package.json
│       └── tsconfig.json
├── workers/
│   └── compute/                 # optional Python/native compute runtime
├── scripts/
│   ├── dev.mjs                  # local process/container orchestrator
│   ├── rdev.mjs                 # resilient restart supervisor
│   ├── local-postgres.mjs       # PostgreSQL lifecycle helper
│   ├── local-storage.mjs        # MinIO lifecycle helper
│   └── tools/                   # validation, builds, migrations, release tasks
└── docs/
```

The concrete implementation may keep packages directly under the repository root instead of under `apps/`; pnpm treats both arrangements equivalently.

### Workspace policy

`pnpm-workspace.yaml` declares only JavaScript/TypeScript packages:

```yaml
packages:
  - apps/web
  - apps/site
  - apps/server

allowBuilds:
  esbuild: true
  ffmpeg-static: true
```

Explicit build-script approval is useful because pnpm otherwise warns about or blocks dependency lifecycle scripts. Only dependencies that genuinely need install-time binaries should be approved.

The compute worker can remain outside the pnpm package list if it uses Python or another runtime. Root scripts still build and run it.

---

## 4. Runtime Topology

```text
                         Browser / native webview
                                  │
                         same-origin HTTP/SSE
                                  │
                       ┌──────────▼──────────┐
                       │ React/Vite web app  │
                       └──────────┬──────────┘
                                  │ /api, /health
                       ┌──────────▼──────────┐
                       │ Node/Fastify API    │
                       │ auth + policy + SQL │
                       └──────┬────────┬─────┘
                              │        │
                    SQL/queue │        │ signed contracts
                              │        │
                   ┌──────────▼───┐  ┌─▼────────────────┐
                   │ PostgreSQL   │  │ S3-compatible    │
                   │ + pgvector   │  │ object storage   │
                   └──────┬───────┘  └─▲────────────────┘
                          │            │
                    claim │ jobs       │ scoped object I/O
                          │            │
                    ┌─────▼────────────┴─┐
                    │ compute/media      │
                    │ worker processes   │
                    └────────────────────┘

      Public HTTP ──► React/Vite public site ──► prerendered static HTML
```

In development, Vite proxies `/api` and `/health` to the local Fastify server. Browser code therefore uses same-origin paths instead of embedding a development API hostname.

---

## 5. pnpm Monorepo Conventions

### 5.1 Root scripts

The root `package.json` is a command catalog rather than an application package. A representative subset is:

```json
{
  "private": true,
  "packageManager": "pnpm@10.13.1",
  "scripts": {
    "infisical:dev": "infisical run --silent --env=dev --path=/",
    "dev": "pnpm infisical:dev -- pnpm dev:runtime",
    "dev:runtime": "node scripts/generate-build-info.mjs && node scripts/dev.mjs",
    "rdev": "node scripts/rdev.mjs",
    "build": "pnpm -r build",
    "lint": "pnpm -r lint",
    "db:migrate": "node scripts/migrate.mjs",
    "secrets:scan": "node scripts/scan-secrets.mjs"
  }
}
```

The exact script list can be extensive. Domain-specific smokes, migration checks, native builds, backup checks, and source validation should still be exposed through root pnpm commands.

### 5.2 Recursive commands

`pnpm -r build` and `pnpm -r lint` run the corresponding script in every workspace package. Each package decides the actual implementation:

- web: generate build information, TypeScript project build, then Vite build;
- site: TypeScript, browser build, SSR helper build, then route prerendering;
- server: TypeScript compilation to `dist`;
- workers: usually orchestrated separately if they are not pnpm packages.

### 5.3 One lockfile

A single `pnpm-lock.yaml` gives deterministic dependency resolution across all packages. CI and container builds use `pnpm install --frozen-lockfile`. Local helper scripts can verify that required workspace dependencies exist after installation and fail with a focused message when the installation is incomplete.

### 5.4 Package isolation

Code may share generated contracts or deliberately exported utilities, but application packages should not reach into one another's private source trees casually. HTTP and persisted schemas are more stable boundaries than importing server internals into browser code.

---

## 6. React/Vite Web Application

### 6.1 Build model

The authenticated application uses:

- React and React DOM;
- Vite with the React plugin;
- TypeScript project references or `tsc -b`;
- Tailwind CSS through the Vite plugin;
- ES modules;
- strict compiler settings;
- an `@/` alias mapped to `src/`.

A typical build is:

```bash
node scripts/generate-client-build-info.mjs
tsc -b
vite build
```

The Vite development server binds to `0.0.0.0` when LAN testing is desired. It may expose port `5173` and proxy:

```text
/api     -> http://127.0.0.1:8787
/health  -> http://127.0.0.1:8787
```

The listener may bind on all interfaces while the proxy target remains loopback. This permits other devices on the LAN to load the web UI without accidentally telling Vite to proxy API requests to `0.0.0.0` as a destination.

### 6.2 UI system

The component layer combines:

- Tailwind utilities and design tokens;
- shadcn component source kept inside the application;
- Radix accessible interaction primitives;
- `class-variance-authority`, `clsx`, and `tailwind-merge` for variants;
- Lucide icons;
- a variable web font;
- animation utilities that respect reduced-motion preferences.

This provides a practical balance: accessible behavior is delegated to established primitives, while visual styling remains locally editable rather than hidden in a black-box component package.

### 6.3 Rich client capabilities

Optional libraries can support:

- Markdown rendering with GitHub-flavored Markdown;
- a structured Markdown editor and CodeMirror source view;
- syntax highlighting;
- charts and compact data visualizations;
- QR code generation;
- passkey/WebAuthn browser ceremonies;
- ULID generation for client-originated idempotency keys;
- optional analytics through a browser-only adapter.

These capabilities are not architectural requirements. They should be included only where the product needs them.

### 6.4 API access

Browser code uses a centralized request layer that handles:

- same-origin API paths;
- credentials/session headers;
- request IDs when useful;
- structured error payloads;
- abort signals;
- idempotency keys for retryable mutations;
- SSE parsing and polling fallback;
- signed upload workflows.

Server-only environment variables must never use Vite's public prefix. Any variable intentionally exposed through `import.meta.env` or Vite `define` is public at build time.

---

## 7. React/Vite Public Site

The public site is a separate, intentionally smaller React application. It can reuse the visual system while avoiding authenticated-app dependencies and state.

### 7.1 Why a separate site package

- Public content can ship and cache independently.
- Marketing/legal/documentation routes do not load the full application bundle.
- Search engines and automated compliance crawlers receive meaningful HTML.
- Public route changes cannot accidentally pull authenticated application code into the static surface.

### 7.2 Static route generation

Vite builds the browser bundle and a temporary SSR entry:

```bash
tsc -b
vite build
vite build --ssr src/static-render.tsx --outDir .static-render
node scripts/render-static-routes.mjs
```

The renderer uses React's static rendering API for an explicit route manifest. For every route it:

1. renders the route to static markup;
2. writes a real `path/index.html` file;
3. injects route-specific title, description, canonical, Open Graph, and social metadata;
4. preserves browser hydration/bootstrap scripts;
5. removes the temporary server-render bundle.

This is stronger than relying on a host rewrite that serves one SPA shell for every path. A crawler, `curl`, or `wget` receives the actual page at the actual URL.

### 7.3 Public-site constraints

- Keep the route list explicit.
- Do not require database access during static rendering.
- Treat public runtime configuration as non-secret.
- Validate that generated paths return the correct HTML without JavaScript.
- Keep authenticated application redirects out of the public renderer.

---

## 8. Node.js/Fastify API

### 8.1 Runtime and compilation

The API is strict TypeScript compiled to Node-targeted ESM:

```text
target: ES2023
module: NodeNext
moduleResolution: NodeNext
output: dist/
```

Development can use `tsx watch`; production-like execution uses compiled JavaScript:

```bash
tsx watch src/index.ts
tsc -p tsconfig.json
node dist/index.js
```

### 8.2 Fastify composition

Fastify supplies:

- route registration and typed handlers;
- request IDs;
- content-type parsing and body limits;
- CORS integration;
- lifecycle hooks;
- centralized error handling;
- explicit health/readiness routes.

Routes should be grouped into cohesive modules and registered by the main entrypoint. Database queries belong in query/repository modules, not inline throughout handlers.

### 8.3 Configuration

Configuration is parsed once at startup into a typed object. Fail early for invalid required values instead of discovering configuration errors during a user request.

Recommended groups include:

- HTTP host, port, public origins, and proxy trust;
- database URL or split database fields;
- session, cookie, and signing material;
- storage endpoint, bucket, region, credentials, and URL TTLs;
- worker mode, concurrency, and queue polling;
- feature flags and optional integration credentials;
- structured logging thresholds.

Sensitive values should never be included in startup dumps or error messages.

### 8.4 Readiness boundary

The process can open its health endpoint before the full database bootstrap has completed, while returning a temporary unavailable response for ordinary API routes. This distinguishes "process exists" from "application is ready."

Startup commonly performs:

1. configuration parsing;
2. database connection verification;
3. migration/schema compatibility checks;
4. required bootstrap records;
5. scheduler initialization;
6. route readiness transition.

### 8.5 Logging and request telemetry

Use structured logs in machine environments and a readable formatter locally. Attach:

- timestamp;
- level;
- request ID;
- method and normalized route;
- response status;
- total duration;
- database query count;
- pool-wait time;
- database execution time;
- slowest normalized SQL operation;
- worker/job identifiers where relevant.

Normalize SQL in logs to avoid leaking bound values. Slow-request summaries are especially valuable because a fast individual query can still become a slow request when repeated hundreds of times.

### 8.6 Multiple server modes from one source tree

One compiled server image can select an entry mode through a variable such as `SERVER_MODE`:

- `api`: HTTP routes and lightweight schedulers;
- `compute-worker`: expensive CPU/model jobs;
- `media-worker`: image/video/audio processing;
- optional maintenance modes.

This keeps database contracts and queue code shared while allowing processes to scale and restart independently.

---

## 9. PostgreSQL Architecture

### 9.1 Local database

Local development runs a pinned PostgreSQL 16 image with pgvector installed. A helper script owns the container lifecycle:

```bash
pnpm db:start
pnpm db:migrate
pnpm db:reset
pnpm db:stop
```

The helper should:

1. ensure the pinned image exists;
2. create or replace the named container when configuration changes;
3. attach a persistent named volume;
4. publish the database only on loopback by default;
5. wait for the TCP port and `pg_isready`;
6. print connection fields without printing sensitive production values.

A nonstandard host port, such as `5434`, avoids collisions with a separately installed PostgreSQL. All names, credentials, ports, and volumes remain configurable.

### 9.2 Connection configuration

Support either a full URL or split fields:

```text
DB_URL / DATABASE_URL

or

DB_HOST
DB_PORT
DB_NAME
DB_USER
DB_PASSWORD
DB_SSL_MODE
DB_POOL_MAX
DB_CONNECTION_TIMEOUT_MS
DB_IDLE_TIMEOUT_MS
```

The application uses a `pg.Pool`. Pool sizing must consider the total across API replicas and workers, not just one process.

### 9.3 Raw SQL instead of an ORM

Parameterized SQL is kept in focused query modules. Benefits include:

- full access to PostgreSQL features;
- transparent query plans;
- explicit transaction boundaries;
- predictable migrations;
- no hidden N+1 loading behavior;
- easy use of JSONB, full-text search, advisory locks, and vector operators.

The tradeoff is that query-result mapping and schema evolution require discipline. Strong TypeScript result types, contract tests, and migration validation compensate for the absence of ORM metadata.

### 9.4 Transaction context

An `AsyncLocalStorage` transaction context allows nested repository functions to use the current transaction client without passing it through every call. The outer transaction helper:

1. checks out one pool client;
2. starts the transaction;
3. places the client in async-local context;
4. runs the callback;
5. commits or rolls back;
6. releases the client.

Nested database helpers detect the active context and reuse the same client. A serialized query tail can prevent accidentally issuing concurrent operations on one transaction connection.

Retry only well-understood transient failures, such as serialization conflicts or deadlocks, and cap retries with jitter. Do not blindly retry arbitrary mutation errors.

### 9.5 Migration system

SQL files under the server package are the schema source of truth:

```text
migrations/
├── 0001_init.sql
├── 0002_feature_patch.sql
└── 0003_index_patch.sql
```

The migrator:

- sorts filenames lexically;
- computes a checksum for each file;
- stores applied filename, checksum, and timestamp in a migration ledger;
- takes a PostgreSQL advisory lock so only one migrator runs;
- applies only pending files in transactions where possible;
- fails if an already-applied migration's checksum changes;
- supports plan/dry-run output;
- sets useful lock and statement timeouts.

Applied migrations are immutable. Fixes are new forward migrations, not edits to old files.

For disposable local databases, the development orchestrator may detect migration-ledger drift, reset the local database, and reapply everything. It must never apply that behavior to a non-local or unmanaged database.

### 9.6 PostgreSQL features used well by this architecture

- foreign keys, unique constraints, check constraints, and triggers for invariants;
- JSONB for bounded polymorphic payloads and snapshots;
- generated or normalized search columns;
- PostgreSQL full-text search;
- pgvector columns and indexes where semantic retrieval is needed;
- `FOR UPDATE SKIP LOCKED` for distributed job claiming;
- advisory locks for migrations and singleton maintenance;
- partial indexes for active/pending subsets;
- append-only audit/outbox records;
- cursor pagination based on stable timestamps and IDs.

Relational columns should carry identifiers, permissions, lifecycle state, and common filters. JSONB is not a substitute for modeling every record as one document.

---

## 10. S3-Compatible Storage and Local MinIO

### 10.1 Storage contract

Application code targets the S3 HTTP/signing model instead of a provider-specific SDK surface. Typical configuration is:

```text
STORAGE_PROVIDER=s3
STORAGE_ENDPOINT=http://minio.localhost:9000
STORAGE_REGION=local
STORAGE_BUCKET=app-dev
STORAGE_ACCESS_KEY=...
STORAGE_SECRET_KEY=...
STORAGE_PUBLIC_BASE_URL=http://minio.localhost:9000/app-dev
STORAGE_UPLOAD_URL_TTL_SECONDS=900
```

Names may differ, but the configuration must distinguish the API endpoint from any public object base URL.

### 10.2 MinIO development runtime

The development orchestrator starts a pinned MinIO server image and a pinned MinIO client image. It provides:

- S3 API on a configurable loopback port, conventionally `9000`;
- administration console on a configurable loopback port, conventionally `9001`;
- persistent named volume;
- a development root account supplied through Infisical;
- automatic bucket creation;
- an optional public-download policy for explicitly public development assets;
- CORS configuration for local and LAN web origins.

The bucket-provisioning operation should be idempotent:

```bash
mc alias set local http://minio.localhost:9000 "$MINIO_ROOT_USER" "$MINIO_ROOT_PASSWORD"
mc mb --ignore-existing "local/$MINIO_BUCKET"
```

The exact alias and bucket names are local details and should not be baked into application logic.

### 10.3 Host/container addressability

The browser, host processes, and Docker containers must agree on how to reach signed URLs. A useful pattern is:

- map `minio.localhost` to loopback for browsers and host tools;
- add `minio.localhost:host-gateway` to API and worker containers;
- generate development signed URLs using that shared hostname.

Do not generate a browser upload URL containing a Docker-only service name such as `minio`, because the browser cannot resolve the container network alias.

### 10.4 CORS lifecycle

Signed browser uploads require MinIO to allow the web application's origins and methods. The development CORS origin set can be derived from:

- the configured public application URL;
- loopback Vite origins;
- LAN origin overrides when explicitly enabled.

If the chosen MinIO image reads CORS environment only at container creation, the helper should inspect the running container and recreate it when the desired CORS value changes. The named data volume can remain intact.

### 10.5 Direct upload flow

The preferred browser upload is:

1. client requests an upload contract from the API;
2. API authenticates the user and authorizes the intended asset use;
3. API allocates an object key and pending asset record;
4. API returns a short-lived signed URL plus required headers;
5. client uploads bytes directly to MinIO/S3;
6. client asks the API to verify/seal the asset;
7. API checks object existence, size, content type, and expected metadata;
8. API marks the logical asset ready and queues derivatives if needed.

The browser receives a scoped, expiring URL, never the storage access key.

### 10.6 Reads and derivatives

- Private originals use permission-checked signed reads.
- Explicitly public derivatives can use a stable public base URL.
- Image, audio, and video derivatives are separate logical records or relationships.
- Object metadata is treated as evidence, not as the sole application record.
- Workers may use image libraries, media encoders, compact preview hashes, and PDF libraries.

### 10.7 Cleanup

Use a two-stage lifecycle:

1. database transaction tombstones or makes the logical asset unreachable;
2. a durable cleanup job deletes physical objects and records the result.

This avoids making an irreversible S3 call in the middle of a database transaction. A garbage collector also expires abandoned uploads that were signed but never sealed.

### 10.8 Local storage smoke

The local startup smoke should verify:

- signed upload generation;
- browser-compatible CORS preflight;
- object upload;
- object verification/read;
- private read denial without a signature;
- deletion or cleanup behavior.

That smoke is more valuable than merely checking whether port `9000` is open.

---

## 11. Infisical Secret Management

### 11.1 Repository binding

Commit a small `.infisical.json` containing only non-secret project binding and a default environment. It can tell the CLI which secret project belongs to this checkout, but must not contain a universal access token.

### 11.2 Development startup

The supported development command wraps the real orchestrator:

```bash
infisical run --silent --env=dev --path=/ -- pnpm dev:runtime
```

or, through root aliases:

```bash
pnpm dev
```

The sequence is:

1. Infisical CLI authenticates the local operator;
2. it reads the `dev` environment at `/`;
3. it injects values into the child process environment;
4. the root orchestrator starts containers and processes;
5. all descendants inherit the same injected environment.

There is no need to render a temporary `.env` file. If the CLI is missing, logged out, bound to the wrong project, or lacks access, startup should fail before infrastructure changes begin.

### 11.3 Environment separation

Use distinct Infisical environments such as:

- `dev`: local infrastructure and tightly limited development integrations;
- `test`: automated isolated test resources if needed;
- `prod`: production values, unavailable to ordinary local development.

Local development can read all values in its own environment because the orchestrator spans the web build, API, workers, database, and MinIO. This does not mean the browser receives all values; only the Node process environment does.

### 11.4 Tags as consumer routing

Tags are useful when one secret environment supplies several consumers. Example tags:

- `runtime`: application server/worker runtime;
- `cli`: operator scripts such as migration, backup, or release preparation;
- `ci`: continuous integration jobs;
- `mobile`: native mobile signing/build jobs;
- `desktop`: desktop signing/build jobs.

One secret can carry several tags without being duplicated. A command that only needs operator values can filter to `cli`; a server deployment adapter can filter to `runtime`; local development can intentionally consume the whole `dev` environment.

Tags are routing metadata, not authorization by themselves. Infisical identities and environment permissions remain the security boundary.

### 11.5 Machine access

Automated systems should authenticate through an Infisical machine identity. Prefer short-lived identity/OIDC exchange when the runner supports it. If a static universal-auth credential is unavoidable, scope it to:

- one project;
- one environment;
- read-only access;
- the narrowest path;
- an explicit expiry/rotation policy.

The bootstrap credential is the only secret that must exist outside Infisical for that consumer. It should live in the consumer's encrypted secret store, not in source.

### 11.6 Secret naming

Use names based on the technical contract, not the current hosting provider:

```text
DB_*
STORAGE_*
MAIL_*
SESSION_*
AUTH_*
WEB_*
WORKER_*
```

This reduces migration cost and keeps configuration meaningful in a local or self-hosted installation.

### 11.7 Public Vite values

Vite substitutes public variables at build time. Therefore:

- `VITE_*` values are always considered public;
- server credentials never receive the `VITE_` prefix;
- public endpoints and non-secret feature switches may use it;
- the API should provide runtime public configuration when build-time substitution is too rigid.

### 11.8 Secret hygiene

- Keep `.env.example` as names and placeholders only.
- Run a repository secret scanner from pnpm.
- Detect private-key blocks, common access-key formats, JWTs, credentials in URLs, and suspicious high-entropy assignments.
- Never print the environment or Infisical values in CI logs.
- Use `infisical run --silent`.
- Log missing variable names, not their values.
- Rotate a value in Infisical without requiring a source-code change when its contract name stays the same.

---

## 12. Local `pnpm dev` Orchestration

`pnpm dev` is an infrastructure-aware launcher, not just `vite` plus `tsx`.

### 12.1 Startup sequence

A robust sequence is:

1. inject the `dev` Infisical environment;
2. generate source/build identity metadata;
3. validate required executables and configuration;
4. stop stale development API/worker containers;
5. free configured API/web ports left by crashed local processes;
6. ensure local PostgreSQL is running and ready;
7. apply pending SQL migrations;
8. run a focused schema/query preflight;
9. fingerprint API/worker build inputs;
10. rebuild only missing or stale Docker images;
11. ensure MinIO is running, correctly configured, and bucket-ready;
12. start worker processes;
13. start the API;
14. start the Vite web application;
15. wait for health and feature readiness;
16. run lightweight route/storage smokes;
17. keep supervising every child.

If one required child exits, the launcher stops the remaining stack and exits nonzero. This prevents a misleading half-running environment.

### 12.2 Process handling

The orchestrator should:

- stream child stdout/stderr directly;
- prefix logs by subsystem where helpful;
- create process groups when the platform supports them;
- forward `SIGINT` and `SIGTERM`;
- attempt graceful termination before forced termination;
- avoid killing unrelated system processes;
- run cleanup in a `finally` path.

### 12.3 LAN access

Bind the web and API listeners to `0.0.0.0` when another device on the LAN needs access. Keep infrastructure administration ports, such as PostgreSQL and the MinIO console, on loopback unless there is an explicit reason to expose them.

CORS and cookie configuration must include the selected LAN origin. Avoid wildcard credentialed CORS.

### 12.4 Source-fingerprinted Docker images

Full worker images can be expensive to build. Instead of rebuilding every startup, compute fingerprints over relevant input groups:

- Dockerfile and lockfile;
- server package/source/migrations;
- compute-worker source and dependency lock;
- model/prefetch declarations if present;
- build/version metadata.

Store these fingerprints as image labels. At startup, inspect the local image and rebuild only when a label differs. Provide `pnpm dev:rebuild` to force a clean rebuild.

This makes the common no-change startup quick without allowing stale source to masquerade as current.

### 12.5 Development modes

Useful root variants include:

```text
pnpm dev             full local stack
pnpm rdev            full stack with restart supervision
pnpm dev:api-only    web + API without expensive compute workers
pnpm dev:rebuild     force local API/worker image rebuild
pnpm dev:stop        stop managed local containers/processes
pnpm dev:storage     run only the storage smoke or helper
```

Flags should be implemented through environment variables consumed by one orchestrator rather than several drifting copies of the startup logic.

### 12.6 Resilient development supervisor

`pnpm rdev` runs `pnpm dev` with inherited terminal I/O. When the child exits unexpectedly, it logs the exit, waits a short delay, and starts it again in the same terminal.

Representative controls:

```text
RDEV_RESTART_DELAY_MS=5000
RDEV_MAX_RUNS=0                 # zero means unlimited
RDEV_COMMAND=pnpm
RDEV_ARGS='["dev"]'
```

`Ctrl+C` stops the current child and the supervisor rather than triggering another restart.

---

## 13. Background Jobs and Compute Workers

### 13.1 PostgreSQL-backed queue

Durable jobs live in PostgreSQL. Workers claim rows using transactional locking such as:

```sql
SELECT id
FROM operation_job
WHERE state = 'queued'
  AND available_at <= now()
ORDER BY priority DESC, created_at ASC
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

The claim transaction records worker identity, attempt number, lease deadline, and state. Jobs include idempotency metadata and retry policy.

### 13.2 Process boundaries

The Node layer remains responsible for:

- validating and authorizing job creation;
- storing durable state;
- staging or signing object access;
- selecting a worker lane;
- publishing completion/failure;
- retry and dead-letter policy.

Specialized workers handle:

- image normalization and derivatives;
- audio/video inspection and transcoding;
- document conversion;
- CPU-intensive analysis;
- optional model inference and vectorization.

When a Python worker is used, the Node runner can send JSON commands over stdio and stage scoped local files. The Python process should not become an unrestricted network-facing API.

### 13.3 Shared image, separate modes

A multi-stage Dockerfile can produce:

- a small Node API image without heavy compute dependencies;
- a full worker image containing Python/native tools;
- an optional media-only image.

Compile server TypeScript once in a shared stage. Keep dependency locks architecture-specific when native wheels differ between `amd64` and `arm64`.

---

## 14. Real-Time Updates

The browser does not subscribe directly to PostgreSQL. The API exposes permission-scoped Server-Sent Events and a polling fallback.

### 14.1 Outbox pattern

Mutations append a lightweight row to a live outbox in the same transaction as the state change. A typical record contains:

- monotonic or sortable ID;
- topic/resource scope;
- operation kind;
- revision cursor;
- creation time;
- minimal non-sensitive routing metadata.

The SSE handler:

1. authenticates the connection;
2. authorizes the requested scope;
3. sends an authoritative snapshot or revision;
4. polls/reads outbox entries after the cursor;
5. emits keepalives and bounded update events;
6. terminates or reauthorizes when claims expire.

The client reconnects with a cursor and falls back to bounded polling when streaming is unavailable.

### 14.2 Why SSE

SSE fits server-to-client invalidation and status updates without requiring a bidirectional socket protocol. Ordinary HTTP mutations remain easy to audit, retry, and authorize.

The event usually means "this resource changed; refetch the authoritative slice," not "trust this event payload as the new database."

---

## 15. Authentication and Security Boundaries

The architecture supports conventional sessions plus passkeys/WebAuthn.

### Server-owned responsibilities

- user/session authentication;
- WebAuthn challenge creation and verification;
- secure, HTTP-only cookie configuration;
- CSRF/origin policy for credentialed mutations;
- role/resource authorization;
- upload/read signing;
- rate limiting and abuse controls;
- audit events;
- sensitive-field redaction.

### Client responsibilities

- collecting the browser ceremony response;
- rendering permission-aware controls for usability;
- sending idempotency keys;
- handling structured authorization errors;
- never treating hidden UI as the real security boundary.

Local development may use relaxed secure-cookie behavior on HTTP loopback/LAN, but production defaults should require secure transport.

---

## 16. Build Identity and Runtime Versioning

A root build-info generator can combine:

- a human release version;
- Git commit count or build number;
- short commit hash;
- branch/reference;
- dirty-tree state;
- build timestamp.

Generate separate artifacts for the browser and server rather than importing arbitrary repository files at runtime. Vite can receive public build fields through `define`; the server can load a generated JSON module copied into its image.

Version changes should happen at deliberate release boundaries when possible. Routine feature commits should not all modify the same version file, because that creates low-value merge conflicts in a multi-agent repository.

---

## 17. Optional Native Shells

The same React/Vite application can be packaged in native shells without changing the server contract.

### Capacitor

Capacitor can provide mobile packaging and plugins for:

- secure storage;
- camera and media selection;
- push and local notifications;
- haptics;
- barcode scanning;
- passkeys;
- deep links.

### Tauri

Tauri can provide desktop packaging and plugins for:

- filesystem and native dialogs;
- deep links;
- native notifications;
- platform information;
- application updates;
- window-state persistence;
- opening external resources.

Browser capability detection should keep the web application usable without a native bridge. Native secrets and signing credentials belong in Infisical/CI identities, never in the web source or local development bundle.

---

## 18. Testing and Quality Gates

### 18.1 Baseline commands

```bash
pnpm -r typecheck
pnpm -r lint
pnpm -r build
pnpm secrets:scan
git diff --check
```

Not every package must use an identical command internally, but root aliases should make the expected validation obvious.

### 18.2 Focused smokes

Maintain small, executable smokes for risky system seams:

- clean migration and existing-ledger migration;
- database reset/wipe ordering;
- API readiness and a representative authenticated route;
- MinIO signed upload/read/delete/CORS;
- job claim, retry, and completion;
- SSE authorization/reconnect and polling fallback;
- generated public-site route HTML;
- browser login and one meaningful product flow;
- optional native dependency/source validation.

Smokes should create uniquely named fixtures and clean them up where practical.

### 18.3 Browser QA

Playwright can test against the already-running `pnpm dev` stack. Prefer behavior checks over page-load-only tests:

- authenticated navigation;
- form/editor interactions;
- uploads against MinIO;
- live updates;
- mobile-width layout;
- route reload and deep-link behavior.

### 18.4 Migration checks

Validate both:

- applying all migrations to an empty database;
- applying only new migrations to a database representing the previous release.

Also verify migration checksums, expected indexes/constraints, and development wipe order.

### 18.5 Build caching

Useful caches include:

- pnpm store keyed by lockfile;
- Vite/TypeScript intermediate caches where safe;
- Docker layers;
- source-fingerprinted local worker images;
- native toolchain caches keyed by lock and platform.

Cache restored artifacts must never contain injected secrets.

---

## 19. Environment Contract

The exact set evolves, but grouping by subsystem keeps it understandable.

```text
# Public web/API
WEB_HOST
WEB_PORT
API_HOST
API_PORT
PUBLIC_APP_URL
ALLOWED_ORIGINS

# PostgreSQL
DB_URL
DB_HOST
DB_PORT
DB_NAME
DB_USER
DB_PASSWORD
DB_SSL_MODE
DB_POOL_MAX

# Object storage
STORAGE_PROVIDER
STORAGE_ENDPOINT
STORAGE_REGION
STORAGE_BUCKET
STORAGE_ACCESS_KEY
STORAGE_SECRET_KEY
STORAGE_PUBLIC_BASE_URL
STORAGE_UPLOAD_URL_TTL_SECONDS

# Local managed infrastructure
DEV_POSTGRES_MANAGED
DEV_POSTGRES_PORT
DEV_MINIO_MANAGED
DEV_MINIO_PORT
DEV_MINIO_CONSOLE_PORT

# Session/authentication
SESSION_SIGNING_KEY
COOKIE_DOMAIN
COOKIE_SECURE
WEBAUTHN_RP_ID
WEBAUTHN_ORIGIN

# Workers
SERVER_MODE
WORKER_CONCURRENCY
WORKER_POLL_INTERVAL_MS
WORKER_LEASE_MS

# Logging/diagnostics
LOG_LEVEL
SLOW_REQUEST_MS
SLOW_QUERY_MS
```

Defaults should be safe for local use, while non-local environments should fail closed when critical values are absent. Avoid default passwords or signing material outside a clearly detected disposable local runtime.

---

## 20. Local Service Reference

Representative defaults:

| Service | Listener | Exposure | Persistence |
|---|---:|---|---|
| Vite web application | `0.0.0.0:5173` | LAN-capable | none |
| Fastify API | `0.0.0.0:8787` | LAN-capable | PostgreSQL/object storage |
| PostgreSQL | `127.0.0.1:5434` | host only | named Docker volume |
| MinIO S3 API | `127.0.0.1:9000` | host/browser via local hostname | named Docker volume |
| MinIO console | `127.0.0.1:9001` | host only | same volume |
| Public site dev server | `127.0.0.1:4174` | host only by default | none |

Ports and bind addresses are configurable. The principle is to expose only the web/API surfaces needed for device testing while keeping administration services local.

---

## 21. Failure Handling and Operational Behavior

### Database unavailable

- health distinguishes liveness from readiness;
- ordinary routes return temporary unavailable while bootstrapping;
- pool connection failures are logged without credentials;
- workers release or time out leases rather than losing jobs.

### MinIO unavailable

- startup storage smoke fails clearly;
- metadata transactions do not falsely mark uploads complete;
- signed contracts have short TTLs;
- cleanup jobs retry physical deletion.

### Worker crash

- lease expiry returns the job to a retryable state;
- idempotency prevents duplicate published results;
- local `pnpm dev` stops the coordinated stack;
- `pnpm rdev` restarts it after a short delay.

### Browser disconnect

- SSE reconnect uses a revision cursor;
- polling provides a bounded fallback;
- authoritative slices are refetched after invalidation.

### Stale local schema

- migration checksums detect edited history;
- a managed disposable database may be reset automatically;
- any unmanaged/non-local database requires an explicit forward migration.

---

## 22. Suggested Implementation Order

For a new project using this architecture:

1. Create the pnpm workspace and the three TypeScript packages.
2. Establish shared lint/typecheck/build scripts and one lockfile.
3. Build the Fastify health endpoint and Vite proxy.
4. Add the local PostgreSQL helper and `pg` pool.
5. Implement checksum-ledger SQL migrations.
6. Add typed configuration parsing and Infisical-wrapped `pnpm dev`.
7. Add the process supervisor and readiness checks.
8. Add local MinIO provisioning and signed upload contracts.
9. Separate logical asset records from object bytes.
10. Add PostgreSQL-backed jobs and worker modes.
11. Add outbox-driven SSE and polling fallback.
12. Add static public-route generation.
13. Add focused storage, migration, route, and browser smokes.
14. Add optional Capacitor/Tauri shells only after browser behavior is stable.

---

## 23. Important Tradeoffs

### Monorepo

**Advantages:** atomic cross-layer changes, one lockfile, shared tooling, easier local orchestration.  
**Costs:** broader CI invalidation and the need to maintain clear package boundaries.

### Raw SQL

**Advantages:** complete PostgreSQL access, transparent performance, explicit transactions.  
**Costs:** more manual result typing and migration discipline.

### MinIO locally

**Advantages:** realistic signed URL/CORS/object-lifecycle testing without external infrastructure.  
**Costs:** one more container and the need to handle browser-versus-container hostnames carefully.

### Infisical-injected development

**Advantages:** no durable local secret file, easy rotation, one environment contract for all children.  
**Costs:** the developer must authenticate before startup, and offline development requires an intentional fallback strategy.

### PostgreSQL job queue

**Advantages:** transactional job creation, fewer infrastructure systems, good observability.  
**Costs:** queue throughput shares database capacity and requires careful indexes/lease logic.

### SSE plus polling

**Advantages:** simple HTTP semantics and broad proxy support.  
**Costs:** server-to-client only, reconnect logic, and outbox retention management.

### Separate public site

**Advantages:** real static pages, smaller public surface, independent optimization.  
**Costs:** duplicated visual configuration and another package to build.

---

## 24. Definition of a Healthy Local Stack

The environment is healthy when:

- `pnpm dev` needs no manually ordered infrastructure commands;
- secrets arrive through an authenticated Infisical session;
- PostgreSQL is ready and all migration checksums match;
- MinIO is ready, the bucket exists, and signed browser upload works;
- the API reports readiness and can complete a representative SQL query;
- required workers are ready for their configured lanes;
- the Vite app is reachable from the host and, when enabled, another LAN device;
- one failure stops the coordinated stack instead of leaving stale processes;
- `pnpm rdev` can recover from an unexpected exit;
- `pnpm -r build`, lint, typecheck, secret scan, and focused smokes pass;
- no server secret is present in browser build output.

This architecture deliberately keeps the infrastructure surface small: pnpm, Node, PostgreSQL, MinIO, Docker, and Infisical form the core. Everything else is a package, process mode, or protocol layered on those foundations.
