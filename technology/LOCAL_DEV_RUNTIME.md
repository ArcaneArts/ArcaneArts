# Local Development Runtime Blueprint

## Purpose

This document describes a reusable local-development runtime for a pnpm
monorepo containing a browser application, a Node.js API, PostgreSQL,
S3-compatible object storage, and one or more containerized compute workers.

The runtime is intentionally more capable than a collection of shell commands.
One command should:

- inject development secrets from Infisical;
- generate local build metadata;
- provision PostgreSQL and MinIO when required;
- validate and apply database migrations;
- detect stale Docker images from source fingerprints;
- build only the images whose inputs changed;
- start the API, browser application, and workers;
- wait for meaningful readiness rather than mere process existence;
- expose the browser and API to the local network when requested;
- stop the whole process tree coherently; and
- optionally restart the stack after an unexpected exit.

The examples use generic names and placeholder values. They are a design
blueprint, not copy-and-paste production credentials.

## 1. Design goals

A good local runtime should have the following properties.

### 1.1 One obvious entry point

Developers should not need to remember whether PostgreSQL starts before the
API, whether migrations ran, whether an image is stale, or which terminal owns
which process.

The ordinary command is:

```console
pnpm dev
```

The resilient command is:

```console
pnpm rdev
```

The first command starts one development-stack lifecycle. The second supervises
repeated `pnpm dev` lifecycles and restarts after unexpected termination.

### 1.2 Production-shaped dependencies without production coupling

Development should exercise the same contracts used in deployment:

- PostgreSQL, including required extensions;
- an S3-compatible API;
- the same API/worker boundary;
- the same migration files;
- the same media or background-processing binaries; and
- the same environment-variable contracts.

The local runtime should not require access to a hosted database, hosted object
storage, or a production secret.

### 1.3 Determinism over cleverness

Pinned container images, a frozen package lockfile, immutable migration files,
content-based image fingerprints, explicit health checks, and structured
shutdown are more valuable than a startup script that is short but surprising.

### 1.4 Fast steady-state startup

The first run may install packages, pull images, build a worker, and initialize
models. Later runs should reuse:

- the pnpm content-addressable store;
- Docker layers;
- named PostgreSQL and MinIO volumes;
- current source-fingerprinted images; and
- optional model caches.

### 1.5 Fail loudly at the responsible boundary

Examples:

- missing secret-manager authentication fails before any service starts;
- unavailable Docker fails before provisioning;
- migration drift fails before the API accepts traffic;
- an unhealthy worker fails readiness;
- a stale process occupying a port is identified before starting a replacement;
- an invalid S3 CORS policy fails the storage preflight; and
- a child exit tears down siblings rather than leaving a partial stack.

## 2. Process topology

A practical runtime has three orchestration layers.

```mermaid
flowchart TD
    R["pnpm rdev<br/>optional restart supervisor"]
    P["pnpm dev<br/>Infisical injection"]
    D["dev-runtime.mjs<br/>one stack lifecycle"]
    DB["PostgreSQL container"]
    S3["MinIO container"]
    API["Node API<br/>host process or container"]
    WEB["Vite development server"]
    W["Docker compute worker(s)"]

    R --> P
    P --> D
    D --> DB
    D --> S3
    D --> API
    D --> WEB
    D --> W
```

Each layer has a distinct responsibility:

| Layer | Responsibility | Must not do |
| --- | --- | --- |
| `rdev` | Restart a terminated stack and forward stop intent | Provision infrastructure or reinterpret service errors |
| Infisical wrapper | Materialize one environment snapshot for the run | Persist fetched secrets to the repository |
| Development orchestrator | Provision, validate, start, monitor, and stop one stack | Silently restart forever |
| Service processes | Run application behavior | Own sibling lifecycle |

Keeping these layers separate makes failures comprehensible. If secret
injection fails, the development orchestrator never starts. If the
orchestrator exits, the restart supervisor can make a deliberate decision about
whether to retry.

## 3. Recommended repository layout

One possible monorepo layout is:

```text
.
├── apps/
│   ├── web/
│   └── site/
├── services/
│   └── api/
│       ├── migrations/
│       └── src/
├── workers/
│   └── compute/
├── scripts/
│   ├── dev-runtime.mjs
│   └── tools/
│       ├── postgres-dev.mjs
│       ├── worker-dev-runtime.mjs
│       ├── restart-dev.mjs
│       └── generate-build-info.mjs
├── package.json
├── pnpm-lock.yaml
├── pnpm-workspace.yaml
└── .infisical.json
```

The exact directory names do not matter. The important boundaries are:

- migrations have one authoritative location;
- local-infrastructure helpers are executable without starting the full app;
- the restart supervisor does not contain the development orchestrator;
- container build contexts are explicit; and
- all commands are reachable through root pnpm scripts.

## 4. Command contract

A root `package.json` can expose a small public command surface:

```json
{
  "scripts": {
    "dev": "pnpm infisical:dev -- pnpm dev:runtime",
    "dev:runtime": "node scripts/tools/generate-build-info.mjs && node scripts/dev-runtime.mjs",
    "rdev": "node scripts/tools/restart-dev.mjs",
    "dev:rebuild": "DEV_WORKER_BUILD=1 pnpm dev",
    "dev:api-only": "DEV_WORKERS=0 pnpm dev",
    "dev:stop": "node scripts/tools/worker-dev-runtime.mjs stop",
    "db:migrate": "pnpm --dir services/api exec tsx ../../scripts/tools/database-migrate.ts",
    "db:reset": "node scripts/tools/postgres-dev.mjs reset",
    "infisical:dev": "infisical run --silent --env=dev --path=/"
  }
}
```

This command graph matters:

1. `pnpm dev` invokes Infisical.
2. Infisical starts `pnpm dev:runtime` with injected variables.
3. `dev:runtime` generates non-secret build metadata and starts the
   orchestrator.
4. The orchestrator starts infrastructure and application children.
5. `pnpm rdev` invokes `pnpm dev`; it does not duplicate secret injection.

Avoid making `dev:runtime` the documented entry point. It is intentionally
lower level and assumes its environment has already been prepared.

### 4.1 Useful escape hatches

Escape hatches should be explicit and visible in logs:

| Variable or command | Intended use |
| --- | --- |
| `DEV_WORKERS=0` | Frontend/API work that does not require compute jobs |
| `DEV_WORKER_BUILD=1` | Force rebuilding local runtime images |
| `DEV_WORKER_BUILD=0` | Temporarily skip image freshness checks |
| `DEV_SQL_PREFLIGHT=0` | Deliberately skip expensive database smoke checks |
| `DEV_POSTGRES_MANAGED=0` | Use an externally managed development database |
| `DEV_MINIO_MANAGED=0` | Use externally managed S3-compatible storage |
| `RDEV_RESTART_DELAY_MS` | Change recovery delay |
| `RDEV_MAX_RUNS` | Bound restart count in automated tests |

Every bypass should default to the safer path. A log line should say when a
guard is disabled so a developer cannot mistake the reduced stack for a fully
validated one.

## 5. Infisical injection

### 5.1 Put secret injection outside the runtime

The cleanest development flow is:

```console
infisical run --silent --env=dev --path=/ -- pnpm dev:runtime
```

This gives the complete process tree one immutable environment snapshot for
that run. The Node orchestrator, Docker CLI, API, Vite server, and workers all
inherit values from the same parent.

Advantages:

- no generated `.env` file;
- no secrets written to the repository;
- a failed Infisical login stops immediately;
- child processes cannot accidentally fetch different secret revisions;
- rotation takes effect on the next stack restart; and
- tools invoked by the orchestrator see the same values.

### 5.2 Repository binding

A committed, non-secret Infisical project reference may identify the project
used by this repository. Authentication remains user- or machine-specific.

The developer bootstrap is then roughly:

```console
brew install infisical/get-cli/infisical
infisical login
pnpm install
pnpm dev
```

Do not commit universal authentication tokens. Local user authentication,
machine identities, and CI identities are separate concerns.

### 5.3 Classify environment values

Use three categories:

1. **Public build configuration** — values safe to embed in browser bundles,
   normally with a framework-recognized prefix.
2. **Server runtime secrets** — database passwords, provider keys, signing
   secrets, and S3 credentials.
3. **Local infrastructure defaults** — predictable disposable credentials for
   loopback-only PostgreSQL and MinIO.

Local infrastructure defaults do not need to be secret if all of these are
true:

- the service binds to loopback;
- the values are never used outside development;
- the database and bucket contain disposable data; and
- production rejects the same default values.

Hosted-service credentials should remain in Infisical even if they are low
value. This keeps the runtime contract consistent and prevents accidental
promotion into deployment files.

### 5.4 Validate once, redact always

At startup, validate required variables as groups:

```js
function requireVariables(names, source = process.env) {
  const missing = names.filter((name) => !source[name]?.trim())
  if (missing.length) {
    throw new Error(`Missing runtime configuration: ${missing.join(', ')}`)
  }
}
```

Never print secret values. Safe diagnostics include:

- provider name;
- endpoint hostname and port;
- database name;
- bucket name;
- whether a value was present;
- the source environment name; and
- a redacted credential fingerprint if rotation debugging requires it.

Do not forward the entire host environment into a container by default. Build
an allowlisted container environment containing only the worker's contract.

### 5.5 Development uses all required secret classes

When multiple deployment systems use tags or folders, the ordinary local
runtime can still consume the complete Development environment. Local code may
exercise integrations from several categories. A production release command,
by contrast, should select only credentials tagged for its destination.

That distinction keeps `pnpm dev` simple without granting deployment jobs
unnecessary secrets.

## 6. Startup state machine

Treat startup as an ordered state machine, not a set of concurrent guesses.

```mermaid
stateDiagram-v2
    [*] --> ValidateEnvironment
    ValidateEnvironment --> CleanPorts
    CleanPorts --> StopStaleManagedContainers
    StopStaleManagedContainers --> StartPostgres
    StartPostgres --> ApplyMigrations
    ApplyMigrations --> DatabasePreflight
    DatabasePreflight --> CheckImages
    CheckImages --> StartMinIO
    StartMinIO --> StartWorkers
    StartWorkers --> StartAPI
    StartAPI --> StartWeb
    StartWeb --> ReadinessChecks
    ReadinessChecks --> Running
    Running --> CoordinatedShutdown
    CoordinatedShutdown --> [*]
```

Some implementations start the API container and worker together after
infrastructure is ready, or start Vite before the API readiness check completes.
That is fine as long as:

- the browser is told that API requests may not work yet;
- the final stack is not declared ready prematurely; and
- a failed readiness check still stops all children.

### 6.1 Suggested phases

1. **Normalize environment**
   - Choose host/port defaults.
   - Detect whether database and storage targets are local.
   - Derive internal and browser-facing URLs.
2. **Validate tools**
   - Node.js and pnpm versions.
   - Docker availability.
   - Infisical authentication, handled by the outer wrapper.
3. **Clean owned ports and stale runtime containers**
4. **Start and verify PostgreSQL**
5. **Run migrations and database preflight**
6. **Compute Docker source fingerprints**
7. **Build missing or stale images**
8. **Start and provision MinIO**
9. **Start workers and API**
10. **Start Vite**
11. **Wait for service readiness and run a focused route smoke**
12. **Remain attached until a child exits or a signal arrives**

## 7. PostgreSQL provisioning

### 7.1 Use a pinned image

Pin a PostgreSQL image, including required extensions:

```text
pgvector/pgvector:<extension-version>-pg<major-version>
```

Avoid `postgres:latest`. A silent major-version upgrade can make an existing
data volume unreadable or change SQL behavior.

### 7.2 Bind the database to loopback

For ordinary local development:

```console
docker run -d \
  --name example-postgres-dev \
  -e POSTGRES_DB=example_dev \
  -e POSTGRES_USER=example \
  -e POSTGRES_PASSWORD=example \
  -p 127.0.0.1:5434:5432 \
  -v example-postgres-dev-data:/var/lib/postgresql/data \
  pgvector/pgvector:<pinned-tag>
```

The web application and API may be LAN-visible; the database usually should
not be. Workers in Docker can reach host PostgreSQL through the platform's host
gateway name, while host processes use `127.0.0.1`.

### 7.3 Container reconciliation

The helper should reconcile these states:

| Existing state | Action |
| --- | --- |
| No container | Create it |
| Container exists and image matches, stopped | Start it |
| Container exists and image matches, running | Reuse it |
| Container exists with a different pinned image | Replace the container, preserving or deliberately migrating the named volume |
| Docker unavailable | Fail with a direct installation/startup message |

Replacing a container is not the same as deleting its named volume. Preserve
developer data by default.

### 7.4 Readiness is two-stage

A TCP connection proves that Docker published a port, not that PostgreSQL can
accept authenticated SQL.

Wait for both:

1. TCP connect to the configured host and port.
2. `pg_isready` inside the container with the configured user and database.

Use a bounded polling loop, such as 500 ms intervals for up to 60 seconds.
Include the last error in the timeout.

### 7.5 Managed-target detection

Only auto-start or auto-reset PostgreSQL if the resolved target is clearly the
runtime's local database:

- hostname is loopback;
- port matches the dedicated development port;
- database name matches the development database;
- user matches the development user; and
- management has not been disabled explicitly.

Never infer that an arbitrary `DATABASE_URL` is disposable. This guard prevents
a drift-recovery feature from dropping a shared or hosted database.

### 7.6 Reset behavior

Reset should be an explicit helper that:

1. ensures the local container is running;
2. connects to the administrative database;
3. drops the development database with active connections forced closed;
4. recreates it;
5. runs migrations; and
6. optionally seeds known development fixtures.

Stopping the stack must not reset data. Removing a container must not remove
the named volume unless a separate destructive command says so.

## 8. Migration ledger and drift handling

### 8.1 Forward-only migration files

Use ordered immutable files such as:

```text
0001_initial_schema.sql
0002_add_jobs.sql
0003_add_asset_metadata.sql
```

The migration loader should validate:

- identifiers match a strict pattern;
- files sort lexicographically;
- identifiers are unique;
- unsupported legacy syntax is rejected; and
- at least one migration exists when a database is expected.

### 8.2 Store checksums in the database

The migration ledger should record:

- migration identifier;
- description;
- checksum of the effective SQL;
- applied timestamp; and
- execution duration.

Before applying anything, compare the ledger with local files in order.

Fail for three important drift classes:

1. An applied migration has no corresponding local file.
2. Applied and local migration identifiers differ at the same position.
3. The local checksum differs from the checksum that was applied.

These failures are evidence that history was rewritten. Silently accepting
them makes database state unknowable.

### 8.3 Serialize migration runners

Use a database advisory lock held by one dedicated connection:

- poll for the lock with a bounded timeout;
- report when waiting starts;
- run ledger checks while the lock is held;
- apply each migration transactionally;
- insert its ledger row in the same transaction;
- release the lock from the same session; and
- destroy the connection if lock ownership becomes uncertain.

This lets an API, worker, or second development process start concurrently
without racing schema creation.

### 8.4 Local drift recovery

There are two defensible policies:

**Strict policy**

Stop startup and tell the developer to add a new corrective migration or reset
the local database explicitly.

**Disposable-local policy**

If and only if managed-target detection proves the database is the dedicated
local instance, the orchestrator may:

1. recognize a narrow set of ledger-drift errors;
2. print that local data will be recreated;
3. reset only the development database;
4. re-run all migrations; and
5. continue startup.

Do not reset for an arbitrary SQL error. A syntax error, permission failure,
disk failure, or broken constraint is not migration drift.

An opt-out variable should disable automatic drift recovery for developers
who need to preserve local data.

### 8.5 Database preflight

Successful migrations do not prove the application's important query slices
work. A focused startup preflight can verify:

- required extensions exist;
- representative tables and indexes are usable;
- a small write/read/rollback path works;
- repository query projections match expected columns; and
- transaction semantics are intact.

Keep this preflight deterministic and reasonably fast. It is a readiness guard,
not a full integration suite. Provide an explicit bypass for exceptional work,
and log when it is bypassed.

## 9. MinIO provisioning

### 9.1 Why MinIO

MinIO provides a local S3-compatible service for:

- signed uploads and downloads;
- multipart behavior;
- bucket/object metadata;
- CORS;
- public and private objects;
- object deletion; and
- integration testing without hosted storage.

Application code should continue using its S3 client. Only endpoint,
credentials, bucket, and URL-generation configuration differ.

### 9.2 Pin server and client images

Use separately pinned images for:

- the MinIO server; and
- the MinIO client used for provisioning.

The client container makes bucket creation and access-policy configuration
repeatable without requiring a host installation.

### 9.3 Loopback-by-default container

An ordinary local container can publish:

```console
docker run -d --rm \
  --name example-minio-dev \
  -p 127.0.0.1:9000:9000 \
  -p 127.0.0.1:9001:9001 \
  -e MINIO_ROOT_USER=local-access \
  -e MINIO_ROOT_PASSWORD=local-secret-placeholder \
  -e MINIO_API_CORS_ALLOW_ORIGIN=http://localhost:5173,http://127.0.0.1:5173 \
  -v example-minio-dev-data:/data \
  minio/minio:<pinned-tag> \
  server /data --console-address :9001
```

Port 9000 is the S3 API. Port 9001 is the administrative console. Keep the
console loopback-only unless a specific LAN test requires otherwise.

### 9.4 Idempotent provisioning

After liveness succeeds, a short-lived client container should:

1. configure an alias to the local endpoint;
2. create the bucket with an ignore-if-existing option;
3. apply the desired anonymous policy, if public development assets are part of
   the application contract; and
4. exit.

The provisioning step should be safe on every startup.

### 9.5 CORS is process configuration

Browser direct uploads require MinIO to accept the Vite origin. Include every
origin the browser may actually send, usually:

- `http://localhost:<web-port>`;
- `http://127.0.0.1:<web-port>`; and
- the normalized origin from a configured public development URL.

Some MinIO editions expose CORS through immutable process environment rather
than a mutable per-bucket command. When origins change:

1. inspect the running container's configured CORS value;
2. compare it to the desired normalized set;
3. recreate the container if stale; and
4. preserve the named data volume.

Do not assume that “container is running” means browser uploads will work.

### 9.6 Verify CORS

For each expected origin, send an `OPTIONS` request containing:

- `Origin`;
- `Access-Control-Request-Method`; and
- `Access-Control-Request-Headers`.

Require:

- a successful response;
- the expected `Access-Control-Allow-Origin`; and
- the required method in `Access-Control-Allow-Methods`.

This catches a common failure where server-side object operations work but the
browser fails before uploading any bytes.

### 9.7 Storage readiness

Wait for:

```text
GET /minio/health/live
```

Then provision the bucket and verify CORS. For higher confidence, run a small
S3 contract smoke:

1. create a signed upload;
2. upload a tiny fixture from an allowed origin;
3. verify checksum and metadata;
4. read through a signed URL;
5. read publicly if the object class permits it;
6. issue a `HEAD` request; and
7. delete the object.

The smoke should clean up after itself.

### 9.8 Stop versus destroy

The ordinary stop command should remove the disposable MinIO container but
retain its volume. A separate destructive command may remove the volume.

This yields quick restarts while preserving locally uploaded test assets.

## 10. S3 endpoints and LAN testing

Object storage introduces an important distinction between a bind address and
a usable URL.

### 10.1 Never publish `0.0.0.0` as a destination

`0.0.0.0` means “listen on every local interface.” It is not a hostname a
browser or phone should request.

The runtime may bind a service to `0.0.0.0`, but generated URLs must use:

- `localhost` or `127.0.0.1` for same-machine testing;
- a local DNS name; or
- the host machine's LAN address for another device.

### 10.2 Separate internal and public endpoints

An S3 integration often needs two endpoint concepts:

| Endpoint | Consumer | Example role |
| --- | --- | --- |
| Internal endpoint | API or worker | SDK calls from the host or Docker network |
| Browser endpoint | Browser or native device | Presigned upload/download URL |
| Public asset base | Renderer | Stable public URL for public object classes |

If a server signs `http://127.0.0.1:9000/...`, a phone will interpret that as
the phone itself. LAN testing therefore requires signed URLs based on a
browser-reachable host.

A robust configuration can expose:

```text
STORAGE_INTERNAL_ENDPOINT=http://127.0.0.1:9000
STORAGE_PUBLIC_ENDPOINT=http://192.168.1.50:9000
```

or use one LAN-reachable endpoint for both. When using the latter, ensure host
and Docker processes can resolve it consistently.

### 10.3 Minimize LAN exposure

For a LAN test that requires direct browser-to-MinIO traffic:

- publish the S3 API on the LAN interface or `0.0.0.0`;
- keep the administrative console on loopback;
- use disposable local credentials;
- restrict the host firewall to the trusted local network;
- never reuse hosted credentials;
- include the LAN Vite origin in CORS; and
- return to loopback-only defaults after the test if continuous exposure is
  unnecessary.

PostgreSQL normally remains loopback-only even when the S3 API, Vite, and API
are LAN-visible.

## 11. Source fingerprinting

### 11.1 The problem

Tagging every local worker image `:dev` is convenient but does not say whether
the image contains current source. Rebuilding on every startup is correct but
slow. Checking only the current Git commit is also insufficient because:

- a developer may have uncommitted source;
- two commits may change unrelated files;
- ignored build outputs should not trigger rebuilds; and
- a branch switch can return to already-built content.

Use a content fingerprint over the inputs that determine each image.

### 11.2 Choose source inputs per image

An API image might include:

- its Dockerfile and ignore policy;
- root and service package manifests;
- the pnpm lockfile and workspace manifest;
- TypeScript configuration;
- server source;
- migrations;
- runtime entrypoints; and
- build-metadata generation inputs.

A compute image may additionally include:

- worker source;
- Python dependency locks;
- system-package declarations;
- model revision manifests;
- media-processing binaries or installation scripts; and
- source-attestation code.

Do not include:

- `.git` internals;
- `node_modules`;
- caches;
- generated application output;
- local databases and buckets;
- credentials;
- timestamps; or
- unrelated workspace packages.

### 11.3 Include tracked and untracked source

Local builds must reflect uncommitted development. One approach is:

```console
git ls-files --cached --others --exclude-standard -- <source paths...>
```

Sort the resulting paths. For every file, hash:

- normalized relative path;
- executable/permission mode if it affects the image;
- file bytes; and
- an unambiguous separator.

Also hash:

- a fingerprint schema identifier;
- image role; and
- target platform.

Do not use modification times. Content-identical checkouts should produce the
same fingerprint.

### 11.4 Image labels

Pass the expected fingerprint as a Docker build argument and store it in an
image label:

```dockerfile
ARG DEV_SOURCE_FINGERPRINT
LABEL dev.example.source-fingerprint=${DEV_SOURCE_FINGERPRINT}
```

At startup:

1. calculate the expected fingerprint;
2. inspect the image label;
3. build if the image is missing;
4. build if the label is missing or differs; and
5. reuse if it matches.

Log only a short prefix for readability, while retaining the full SHA-256
value in the label.

### 11.5 Build only stale images

Maintain independent build specifications:

```js
const imageSpecs = [
  {
    key: 'api',
    image: 'example-api:dev',
    dockerfile: 'services/api/Dockerfile',
    sourcePaths: sharedApiInputs,
  },
  {
    key: 'worker',
    image: 'example-worker:dev',
    dockerfile: 'workers/compute/Dockerfile',
    sourcePaths: [...sharedApiInputs, 'workers/compute'],
  },
]
```

If only worker source changes, reuse the API image. If only browser source
changes, neither container image should rebuild.

### 11.6 Docker cache structure

Order Dockerfile stages from stable to volatile:

1. pinned base image;
2. system dependencies;
3. package-manager installation;
4. package manifests and lockfile;
5. dependency install;
6. source compilation;
7. build metadata; and
8. final runtime assembly.

Keep commit identity or version stamping in a late isolated stage. Otherwise a
metadata-only change invalidates expensive dependency or compilation layers.

### 11.7 Target platform

The local worker can build for the production-shaped Linux architecture even
on a different host architecture. This catches native-dependency problems
early, but emulation can be expensive.

Include the platform in the source fingerprint. An image built for one platform
must not satisfy freshness for another.

Expose a documented override for developers who intentionally want a native
local image.

## 12. Runtime source attestation

An image label answers “did the local orchestrator build this tag from these
inputs?” A packaged source attestation provides stronger evidence inside the
image.

### 12.1 Attestation contents

A canonical JSON attestation can contain:

- schema version;
- individual critical-file paths, byte sizes, and SHA-256 digests;
- directory-tree file counts, byte sizes, and digests;
- source-input aggregate digest;
- compiled server digest;
- migration-tree digest;
- worker-runtime digest;
- Git SHA and branch when available; and
- a final build-binding digest.

The tree digest should walk entries in sorted order and hash:

- entry kind;
- normalized relative path;
- byte length; and
- content digest.

Ignore interpreter caches and version-control metadata.

### 12.2 Build-context policy

The attestation generator must see every file it promises to attest. Keep
Docker ignore policies synchronized with a reviewed build-context policy.

A validation step can require:

- the live root ignore policy;
- worker-specific ignore policy; and
- attested policy mirror

to match exactly. This prevents a build from silently omitting a supposedly
bound file.

### 12.3 Independent verification

Do not trust a candidate image merely because it contains a self-authored
manifest. Verification should:

1. validate the candidate's internal binding;
2. independently compute expected digests from the checkout;
3. compare every bound digest; and
4. reject any mismatch.

This is especially useful when the same worker image is promoted or cached
across environments.

### 12.4 Missing input behavior

Every declared attestation input must be copied into the Docker stage before
the generator runs. A missing file should fail the build immediately.

Do not convert missing critical inputs into empty hashes. That makes broken
build contexts appear valid.

## 13. Docker worker runtime

### 13.1 Why containerize workers

Workers often depend on:

- Python and native wheels;
- FFmpeg or image libraries;
- document parsers;
- model files;
- architecture-specific locks;
- system fonts; and
- long-running queue consumers.

Containerizing them prevents host dependency drift and makes local behavior
closer to deployment.

### 13.2 Keep authority in the API

Whenever practical, the Node API should own:

- authentication and authorization;
- database access;
- object-storage credentials;
- signed upload/download creation;
- job state transitions; and
- validation of worker results.

A compute worker can receive:

- a bounded job contract;
- staged source bytes or an internal signed URL;
- an output location;
- a private service token; and
- non-sensitive processing configuration.

The worker should not need broad database or bucket credentials merely because
it performs CPU-heavy work.

### 13.3 Private query or compute service

Some features need a synchronous worker endpoint. Bind it inside the container
and publish it only to loopback or a private Docker network.

Protect it with a randomly generated per-run token. The API receives:

- private service URL;
- bearer token;
- timeout; and
- feature-enabled flag.

The browser never receives the token or private endpoint.

### 13.4 Queue lanes

A single worker image may run several bounded lanes:

- media;
- parsing;
- embeddings;
- reporting;
- storage maintenance; or
- other background jobs.

Expose development concurrency and poll intervals as allowlisted environment
variables. Defaults should be low enough for a laptop, often one worker per
heavy lane.

### 13.5 Shared files

When the API and worker exchange temporary files:

- create a named Docker volume;
- initialize ownership with a short-lived container;
- mount it at the same logical path in both runtimes when possible;
- limit staged filenames to generated identifiers;
- validate file size and checksum; and
- remove completed or abandoned files.

Do not use the repository as a scratch volume.

### 13.6 Image assurance modes

Useful runtime commands are:

| Command | Behavior |
| --- | --- |
| `plan` | Print a redacted runtime plan |
| `ensure` | Build missing or source-stale images |
| `build` | Force all relevant image builds |
| `storage-start` | Reconcile MinIO and bucket state |
| `run` | Start API/worker containers and remain attached |
| `stop` | Remove owned runtime containers |

The ordinary `pnpm dev` flow calls `ensure`. A forced rebuild should be
deliberate.

### 13.7 Container exit semantics

The worker runtime remains attached to Docker client processes. If the API or
worker container exits:

1. report which component stopped and its exit code or signal;
2. stop the sibling container;
3. return a non-zero exit code for a failure; and
4. let the top-level orchestrator stop Vite and other children.

Do not leave a healthy-looking browser server attached to a dead API.

## 14. Health, liveness, and readiness

These terms should remain distinct.

### 14.1 Liveness

Liveness answers: “Is this process responsive enough that a supervisor should
not replace it?”

Examples:

- MinIO `/minio/health/live`;
- worker process heartbeat; and
- API `/health/live` that does not require every dependency.

Liveness checks should be cheap and avoid cascading failure.

### 14.2 Readiness

Readiness answers: “Can this component serve the feature contract now?”

API readiness may require:

- server initialized;
- database connection succeeds;
- migration ledger matches the source;
- required routes are registered;
- storage configuration is valid; and
- a synchronous compute dependency is ready.

Worker readiness may require:

- models loaded or verified;
- private HTTP endpoint listening;
- expected source/build fingerprint;
- queue dependencies initialized; and
- an authenticated health response with `ready: true`.

### 14.3 Dependency-aware API status

A structured API status payload can include:

```json
{
  "ok": true,
  "build": {
    "sourceFingerprint": "<redacted-shape>",
    "routeFingerprint": "<redacted-shape>"
  },
  "database": {
    "ok": true
  },
  "runtime": {
    "compute": {
      "ready": true
    }
  },
  "routes": {
    "required": [
      { "method": "GET", "url": "/api/example", "registered": true }
    ]
  }
}
```

The development orchestrator polls this endpoint until:

- `ok` is true;
- the database is ready when configured;
- required compute features are ready when enabled; and
- the build/route fingerprint proves the response came from a fresh API.

### 14.4 Detect stale listeners

A request returning HTTP 200 is not sufficient if an old API process still
owns the port. Build and route fingerprints let the orchestrator detect:

- an API compiled before a new route was added;
- a stale process from another checkout;
- a container with an outdated image; and
- an API-only process when the full worker stack was expected.

### 14.5 Focused startup smoke

After readiness, call one small route smoke that exercises the critical
client/API seam. It should:

- authenticate with a development fixture or use a non-sensitive status route;
- verify required routes exist;
- perform minimal request/response validation; and
- finish quickly.

If it fails, stop the stack. A development server that started but cannot serve
its main route is not ready.

### 14.6 Timeouts

Use different timeouts by dependency:

| Dependency | Typical local timeout |
| --- | --- |
| TCP listener | 30–60 seconds |
| PostgreSQL readiness | 60 seconds |
| MinIO readiness | 60 seconds |
| Vite startup | 30–60 seconds |
| First worker image build/model initialization | Up to 10–15 minutes |
| Warm worker readiness | 1–2 minutes |

Always report the last observed error. “Timed out” alone discards the most
useful evidence.

## 15. LAN binding

### 15.1 Browser and API listeners

To allow other devices on the local network:

```text
WEB_HOST=0.0.0.0
WEB_PORT=5173
SERVER_HOST=0.0.0.0
SERVER_PORT=8787
```

Vite and the API listen on all interfaces. Internal health checks translate
`0.0.0.0` to `127.0.0.1` because the wildcard address is a bind instruction,
not a connection target.

### 15.2 Prefer a same-origin development proxy

The browser application can use relative API URLs:

```text
VITE_API_BASE_URL=/api
```

Vite proxies `/api` and any live-stream paths to the local API. This provides:

- one browser origin;
- less CORS configuration;
- cookies that behave more like a same-origin deployment;
- a URL that works from both the host and a LAN device; and
- no browser dependency on `localhost:8787`.

A generic Vite configuration looks like:

```ts
function connectableHost(host: string): string {
  return host === '0.0.0.0' ? '127.0.0.1' : host
}

export default defineConfig({
  server: {
    host: process.env.WEB_HOST ?? '0.0.0.0',
    port: Number(process.env.WEB_PORT ?? 5173),
    proxy: {
      '/api': {
        target: `http://${connectableHost(process.env.SERVER_HOST ?? '0.0.0.0')}:${process.env.SERVER_PORT ?? 8787}`,
        changeOrigin: true
      }
    }
  }
})
```

### 15.3 Advertise usable URLs

At startup, print:

- loopback web URL;
- detected LAN web URLs;
- loopback API URL;
- whether direct MinIO access is LAN-ready; and
- any firewall caveat.

Do not print `http://0.0.0.0:5173` as the primary URL. It is technically useful
in a listener configuration and confusing in developer instructions.

### 15.4 Mobile and native shells

A phone, simulator, or native shell needs a host it can resolve:

- physical devices: host LAN IP or local DNS;
- Android emulator: its host-gateway alias;
- iOS simulator: often host loopback works, but use the configured public
  development URL consistently;
- Docker containers: `host.docker.internal` or an explicit gateway mapping.

Make the public development URL configurable. Derive:

- authentication callback origins;
- WebAuthn/passkey development origins;
- asset CORS origins;
- deep-link test URLs; and
- signed object URLs

from that explicit value rather than guessing in each subsystem.

### 15.5 HTTP development caveats

LAN development commonly uses HTTP. Review:

- cookies marked `Secure`;
- SameSite policy;
- service worker requirements;
- camera/microphone secure-context restrictions;
- WebAuthn relying-party rules; and
- mixed-content requests.

When a feature requires HTTPS, use a trusted local certificate and local DNS
instead of weakening production security checks.

### 15.6 Port ownership

Before starting Vite and the API:

1. check whether each configured port accepts connections;
2. identify listening process IDs where the platform supports it;
3. stop only listeners the development runtime is authorized to replace;
4. wait for port release;
5. escalate to a forceful stop after a bounded grace period; and
6. fail if the port remains occupied.

Blindly killing any process on a common port can terminate unrelated work.
A safer implementation stores child metadata or restricts cleanup to known
development command lines. If generic listener cleanup is supported, log the
PIDs before sending a signal.

## 16. Process supervision

### 16.1 Spawn process groups

The development orchestrator should spawn each major child in its own process
group on POSIX systems:

```js
const child = spawn(command, args, {
  cwd,
  detached: process.platform !== 'win32',
  env,
  stdio: 'inherit',
})
```

This lets shutdown signal the entire group, including grandchildren started by
Vite, tsx, pnpm, or Docker wrappers.

Windows requires platform-specific handling because negative process-group PIDs
are not available in the same form.

### 16.2 One child exit ends one stack lifecycle

Track every long-running child. When an unexpected child exit occurs:

1. label the component and its code or signal;
2. mark the orchestrator as shutting down;
3. send `SIGTERM` to remaining children in reverse startup order;
4. wait for a bounded grace period;
5. send `SIGKILL` to survivors where supported; and
6. exit with the failing child's non-zero status.

Even an unexpected code-zero exit should normally end the stack. A Vite process
that quietly stopped does not leave a useful development runtime.

### 16.3 Idempotent shutdown

Signals and child exits can race. Use one guard:

```js
let shuttingDown = false

function shutdown(exitCode) {
  if (shuttingDown) return
  shuttingDown = true
  // stop children once
}
```

Handle at least:

- `SIGINT`;
- `SIGTERM`;
- `SIGHUP` on POSIX;
- uncaught exceptions; and
- unhandled rejections if they are not already fatal under the selected Node
  policy.

### 16.4 Graceful then forceful stop

A practical sequence is:

- send `SIGTERM`;
- wait up to five seconds;
- warn with the component name;
- send `SIGKILL`;
- wait briefly for reaping; and
- exit.

The exact grace period can be configurable, but it should never leave the
terminal hanging indefinitely.

### 16.5 Owned containers

Separate two concepts:

- **attached Docker client process** — the child whose logs are in the terminal;
- **actual container** — the runtime resource that may survive a client crash.

On startup, remove stale containers with known development names. On shutdown,
remove or stop owned ephemeral API/worker containers. Retain named data volumes
unless explicitly destroying state.

### 16.6 Log multiplexing

Inherited standard I/O is the simplest reliable option. Every service should
emit a recognizable prefix:

```text
[dev] ...
[web] ...
[api] ...
[db] ...
[minio] ...
[worker] ...
[rdev] ...
```

If a child cannot prefix its own output, the orchestrator may pipe and prefix
lines, but this complicates color, binary output, backpressure, and signal
handling. Prefer service-native structured prefixes.

## 17. `rdev` recovery

### 17.1 Purpose

`rdev` is a tiny outer supervisor for a development stack that can occasionally
exit because:

- Docker restarted;
- a watch process crashed;
- a transient port or filesystem event occurred;
- an external local dependency briefly disappeared; or
- the orchestrator intentionally treats one unhealthy child as fatal.

It is not a substitute for fixing deterministic build failures.

### 17.2 State model

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Running: child spawned
    Starting --> Waiting: spawn error
    Running --> Waiting: child closes unexpectedly
    Waiting --> Starting: delay expires
    Starting --> Stopping: SIGINT/SIGTERM
    Running --> Stopping: SIGINT/SIGTERM
    Waiting --> Stopping: SIGINT/SIGTERM
    Stopping --> [*]
```

### 17.3 Minimal implementation

The essential behavior is:

```js
import { spawn } from 'node:child_process'

const delayMs = readInteger('RDEV_RESTART_DELAY_MS', 5_000)
let child
let timer
let stopping = false

for (const signal of ['SIGINT', 'SIGTERM']) {
  process.on(signal, () => stop(signal))
}

start()

function start() {
  if (stopping) return

  child = spawn(process.platform === 'win32' ? 'pnpm.cmd' : 'pnpm', ['dev'], {
    cwd: process.cwd(),
    env: process.env,
    stdio: 'inherit',
  })

  child.once('close', (code, signal) => {
    child = undefined
    if (stopping) return

    const reason = signal ? `signal ${signal}` : `exit code ${code ?? 'unknown'}`
    console.warn(`[rdev] stack stopped (${reason}); restarting in ${delayMs}ms`)
    timer = setTimeout(start, delayMs)
  })
}

function stop(signal) {
  if (stopping) return
  stopping = true
  if (timer) clearTimeout(timer)
  process.exitCode = signal === 'SIGINT' ? 130 : 143
  if (child && !child.killed) child.kill(signal)
}
```

Production-quality code should also handle spawn errors, validate numeric
configuration, format logs clearly, and support a bounded run count for tests.

### 17.4 Ctrl+C semantics

The critical rule is: user stop intent prevents restart.

When `rdev` receives Ctrl+C:

1. set `stopping = true` before signaling the child;
2. cancel any pending restart timer;
3. forward `SIGINT` to `pnpm dev`;
4. allow the child/orchestrator to clean up;
5. preserve a signal-appropriate exit code; and
6. never schedule another run from the child's close handler.

Without the state flag, Ctrl+C can create a frustrating loop where the stack
immediately returns.

### 17.5 Restart delay and storms

A fixed five-second delay is simple and usually sufficient for a personal
development environment. For larger teams, add rapid-failure protection:

- track startup duration;
- increase delay after repeated exits within a short window;
- cap exponential backoff;
- reset backoff after a stable interval; and
- stop after a configurable maximum failure count.

Example progression: 2 s, 5 s, 10 s, 20 s, capped at 30 s.

Print the next retry time and recent exit reason. Do not spin continuously on a
syntax error or unavailable Docker daemon.

### 17.6 Test hooks

Useful variables include:

```text
RDEV_COMMAND=node
RDEV_ARGS=["scripts/test-fixture.mjs"]
RDEV_RESTART_DELAY_MS=25
RDEV_MAX_RUNS=3
```

This lets a smoke test verify restarts, output streaming, maximum runs, and
signal behavior without booting the full stack.

## 18. Failure behavior

The runtime should make failures actionable:

| Failure | Expected behavior |
| --- | --- |
| Infisical CLI missing | `pnpm dev` fails before runtime startup |
| Infisical login expired | Explain authentication step; start nothing |
| Docker daemon unavailable | Fail infrastructure preflight; `rdev` may retry slowly |
| PostgreSQL image changed | Reconcile container against pinned image |
| PostgreSQL never ready | Timeout with last `pg_isready` output |
| Migration lock busy | Wait with progress, then fail after bounded timeout |
| Migration checksum changed | Strict fail or reset only proven disposable local DB |
| Database preflight fails | Stop before normal development use |
| MinIO CORS stale | Recreate container, preserve volume, reverify |
| MinIO bucket missing | Create it idempotently |
| Docker image missing | Build it |
| Docker source label stale | Rebuild only affected image |
| Docker build fails | Stop startup; preserve build output |
| Worker health unauthorized | Treat as configuration failure |
| Worker model still loading | Continue readiness polling within long startup timeout |
| API status belongs to stale build | Stop stale listener or fail freshness check |
| Vite exits | Stop API and workers; return to `rdev` |
| Docker API container exits | Stop worker and Vite; return to `rdev` |
| Ctrl+C during startup | Cancel startup, stop anything already created, do not restart |
| Ctrl+C during restart delay | Cancel timer and exit |

### 18.1 Avoid recovery loops for deterministic faults

`rdev` cannot distinguish every transient failure from a deterministic one by
exit code alone. The orchestrator should therefore print a stable failure
classification such as:

```text
[dev] startup failed: migration_drift
[dev] startup failed: docker_unavailable
[dev] runtime failed: worker_exited
```

A more advanced supervisor can choose:

- retry for runtime exits;
- back off for external dependency failures; and
- stop for invalid configuration or compile errors.

Start with transparent retries, then add classification if restart loops become
noise.

## 19. Observability

### 19.1 Startup summary

Before starting children, print a redacted plan:

```text
[dev] web: 0.0.0.0:5173
[dev] api: 0.0.0.0:8787
[dev] database: postgres at 127.0.0.1:5434/example_dev (managed)
[dev] storage: S3-compatible at 127.0.0.1:9000 (managed)
[dev] workers: enabled, linux/amd64
[dev] image policy: ensure missing or stale
```

Never include passwords, private tokens, access keys, or full database URLs.

### 19.2 Phase timing

Measure major phases:

- tool validation;
- PostgreSQL readiness;
- migrations;
- database preflight;
- image fingerprint calculation;
- Docker builds;
- MinIO provisioning;
- worker readiness;
- API readiness; and
- final smoke.

This reveals whether a slow startup is Docker emulation, migration work, model
loading, or a health check that is not converging.

### 19.3 Structured health evidence

Keep health endpoints machine-readable. Human logs can summarize them, but
tests and orchestrators should consume stable fields and error codes.

### 19.4 Reproduction information

When an image is stale or a container fails, report:

- image name;
- expected source fingerprint prefix;
- installed fingerprint prefix;
- target platform;
- container name;
- exit code/signal; and
- the command that forces a rebuild.

This is enough to reproduce the local runtime decision without exposing
secrets.

## 20. Security boundaries

Local development is lower risk than production, not risk-free.

### 20.1 Secret rules

- Infisical injects secrets in memory.
- No secret-bearing generated file is required.
- Child/container environments are allowlisted.
- Logs redact values.
- browser-prefixed variables are treated as public.
- default local credentials are rejected in production.
- secret scans run in CI and can run locally.

Remember that environment variables may be visible to same-user process
inspection and Docker metadata. Give each container the smallest useful set.

### 20.2 Network rules

- PostgreSQL binds to loopback by default.
- MinIO console binds to loopback.
- private worker endpoints bind to loopback or an internal network.
- Vite/API may bind to all interfaces for LAN testing.
- MinIO S3 API becomes LAN-visible only when direct-device object transfer
  requires it.
- host firewall rules limit exposure.

### 20.3 Data rules

- local database and bucket data are non-production;
- development seeds use synthetic users and objects;
- destructive reset refuses unknown targets;
- volumes survive ordinary stops;
- a dedicated wipe command removes them deliberately; and
- production backups are never restored into the default local runtime without
  a separate sanitization procedure.

### 20.4 Browser boundary

Never put these in Vite variables:

- S3 secret key;
- database credentials;
- service tokens;
- provider API secrets;
- signing material; or
- Infisical machine credentials.

The browser receives presigned operations or API capabilities, not authority
credentials.

## 21. Testing the runtime

The orchestrator deserves tests like application code.

### 21.1 Unit tests

Test pure helpers for:

- truthy/falsey environment parsing;
- bounded integer parsing;
- managed-target detection;
- wildcard-to-connectable host translation;
- CORS origin normalization;
- source-path ordering;
- fingerprint determinism;
- platform inclusion;
- redaction; and
- exit-reason formatting.

### 21.2 Fixture-based process tests

Use tiny child programs that:

- exit zero immediately;
- exit non-zero;
- wait for a signal;
- ignore `SIGTERM`;
- spawn a grandchild;
- print to stdout/stderr; and
- crash after a delay.

Verify:

- sibling shutdown;
- signal forwarding;
- force-kill escalation;
- output visibility;
- restart delay;
- Ctrl+C cancellation; and
- bounded `RDEV_MAX_RUNS`.

### 21.3 PostgreSQL smoke

In a disposable volume:

1. start from no container;
2. verify readiness;
3. apply migrations;
4. restart and verify idempotency;
5. alter a historical migration in the fixture;
6. verify checksum-drift detection;
7. confirm managed-local recovery behavior;
8. confirm an external-looking URL is never reset; and
9. stop while preserving the volume.

### 21.4 MinIO smoke

Verify:

- first-run bucket creation;
- second-run reuse;
- CORS preflight for each origin;
- container recreation when origins change;
- data preservation across recreation;
- signed upload and read;
- public read where configured;
- metadata and checksum;
- deletion; and
- refusal to expose credentials to browser build configuration.

### 21.5 Fingerprint smoke

Check that:

- identical files produce identical fingerprints;
- timestamps do not matter;
- relevant file bytes change the expected image;
- irrelevant browser-only files do not rebuild the worker;
- untracked relevant source is included;
- ignored files are excluded;
- mode changes are detected when relevant;
- platform changes invalidate the image;
- missing attestation inputs fail; and
- image label matching skips the build.

### 21.6 End-to-end startup smoke

A full smoke can:

1. authenticate Infisical with a test identity or inject a fixture environment;
2. start `pnpm dev` with bounded timeouts;
3. wait for the advertised web URL;
4. call API readiness;
5. upload a tiny object through the browser-compatible flow;
6. enqueue one worker job;
7. verify completion;
8. stop with `SIGINT`;
9. confirm no owned API/worker containers remain; and
10. confirm PostgreSQL/MinIO volumes still exist.

Run this less frequently than unit tests because image builds are expensive.

## 22. Implementation sequence

Build this runtime incrementally.

### Phase 1: one-process orchestration

- Add root `dev` and `dev:runtime` scripts.
- Start API and Vite from one Node orchestrator.
- Track children and implement coordinated shutdown.
- Bind browser/API to configurable hosts.

### Phase 2: local PostgreSQL

- Add pinned container helper and named volume.
- Add two-stage readiness.
- Run forward-only migrations.
- Add migration ledger checksum validation and advisory locking.
- Add explicit reset.

### Phase 3: Infisical

- Bind the repository to a secret-manager project.
- Wrap `dev:runtime` in `infisical run`.
- remove committed runtime secret files;
- validate environment groups; and
- document developer login.

### Phase 4: MinIO

- Start pinned server and client images.
- provision the bucket;
- configure CORS;
- distinguish internal/browser endpoints;
- add S3 contract smoke; and
- preserve the volume on normal stop.

### Phase 5: workers

- Containerize native dependencies.
- Define a minimal worker environment.
- Add a private authenticated health endpoint.
- Add queue lanes and shared staging volume if needed.
- Stop siblings on worker failure.

### Phase 6: source assurance

- Define per-image source paths.
- compute content fingerprints;
- label images;
- rebuild only stale images;
- structure Docker cache layers; and
- add source attestation.

### Phase 7: readiness and recovery

- Add structured API status.
- verify build/route freshness;
- add focused startup smoke;
- implement `rdev`;
- test Ctrl+C and restart behavior; and
- add rapid-failure backoff if needed.

## 23. Operational checklist

### Repository

- [ ] Root `pnpm dev` is the documented entry point.
- [ ] `pnpm dev` performs Infisical injection exactly once.
- [ ] `pnpm rdev` supervises `pnpm dev`.
- [ ] Infrastructure helpers are individually callable.
- [ ] Package and container versions are pinned.

### PostgreSQL

- [ ] Dedicated loopback port and named volume.
- [ ] Container image reconciliation.
- [ ] TCP plus `pg_isready` checks.
- [ ] Ordered immutable migrations with checksums.
- [ ] Advisory lock and per-migration transaction.
- [ ] Managed-target guard before reset.
- [ ] Focused SQL preflight.

### MinIO

- [ ] Dedicated named volume.
- [ ] Idempotent bucket creation.
- [ ] Explicit object access policy.
- [ ] CORS origins normalized and verified.
- [ ] Stale CORS causes container recreation, not volume deletion.
- [ ] Browser-reachable endpoint works for LAN devices.
- [ ] Console remains loopback-only.

### Docker workers

- [ ] Per-image source inputs are explicit.
- [ ] Content fingerprints include untracked relevant source.
- [ ] Image labels record full fingerprints.
- [ ] Only stale images rebuild.
- [ ] Dependency-heavy Docker layers are stable.
- [ ] Worker environment is allowlisted.
- [ ] Private synchronous endpoints use per-run authentication.
- [ ] Container exit stops the complete stack.

### Health and lifecycle

- [ ] Liveness and readiness are separate.
- [ ] API readiness includes database and critical compute state.
- [ ] Fresh build/route fingerprint is verified.
- [ ] Startup timeouts include the last observed error.
- [ ] Child processes are tracked.
- [ ] Shutdown is idempotent.
- [ ] Graceful stop escalates after a bounded period.
- [ ] Ctrl+C never triggers `rdev` restart.

### LAN and security

- [ ] Vite/API listen hosts are configurable.
- [ ] `0.0.0.0` is never advertised as a destination.
- [ ] Relative browser API URLs use Vite proxying.
- [ ] Public development URL is explicit.
- [ ] PostgreSQL and administrative ports remain private.
- [ ] No server secret is exposed through browser-prefixed variables.
- [ ] Logs contain configuration shape, not values.

## 24. Anti-patterns

Avoid these designs:

### “Just run five commands in five terminals”

This loses dependency ordering, consistent environment injection, readiness,
and coordinated shutdown.

### Committed development secrets

Even low-value keys become copied templates for later high-value ones. Use
secret injection and safe local defaults.

### Rebuilding every Docker image on every start

It wastes time and encourages developers to disable the production-shaped
worker entirely. Use content fingerprints.

### Reusing `:dev` without verifying it

The tag says nothing about source freshness.

### Using the current Git SHA as the only fingerprint

It ignores uncommitted work and rebuilds on unrelated commits.

### Auto-resetting any database on migration error

Only narrow ledger-drift errors against a proven disposable target may trigger
automatic recreation.

### Treating open TCP ports as readiness

A port can be open while migrations, model loading, or dependency
initialization is incomplete.

### Publishing loopback presigned URLs to LAN devices

The URL points back to the device, not the development host.

### Binding every dependency to `0.0.0.0`

LAN browser testing does not require LAN-visible PostgreSQL, MinIO console, or
private worker control ports.

### Restarting immediately with no stop-intent state

Ctrl+C becomes an accidental restart command.

### Letting `rdev` hide deterministic failures

A restart supervisor improves availability; it should not make a broken build
scroll forever without a clear failure classification.

## 25. Definition of a healthy local runtime

The runtime is healthy when a new developer can:

1. install Node.js, pnpm, Docker, and the Infisical CLI;
2. authenticate once;
3. run `pnpm dev`;
4. receive a migrated PostgreSQL database and provisioned MinIO bucket;
5. reuse current Docker images or automatically rebuild stale ones;
6. see the API, worker, and browser become meaningfully ready;
7. open the app from the host or a configured LAN device;
8. exercise database, object-storage, and worker-backed features without a
   hosted dependency;
9. stop everything with Ctrl+C without leaving partial runtime containers; and
10. use `pnpm rdev` when they want automatic recovery from unexpected exits.

The deepest principle is that local development is an environment with a
contract, not a pile of conveniences. Once configuration, schema, storage,
container source, health, networking, and process ownership are explicit,
`pnpm dev` becomes both easier to use and much more trustworthy.
