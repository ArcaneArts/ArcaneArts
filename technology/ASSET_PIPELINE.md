# Asset Pipeline Blueprint

This document specifies a reusable asset subsystem for a PostgreSQL-backed application using S3-compatible object storage in production and MinIO in local development. It covers signed browser uploads, immutable byte sealing, logical asset metadata, media processing, derivatives, external media imports, authorization-aware delivery, durable cleanup, and garbage collection.

The blueprint is product-neutral. Example table names, limits, object keys, endpoints, and media profiles are starting points rather than application-specific requirements.

## 1. What the Pipeline Owns

The asset pipeline owns the complete physical lifecycle of user and system media:

- reserving storage before upload;
- issuing tightly constrained direct-upload capabilities;
- receiving bytes into a temporary staging namespace;
- verifying the object independently of the browser;
- sealing verified bytes into a server-owned immutable namespace;
- recording physical and logical identity in PostgreSQL;
- deduplicating identical verified blobs;
- generating image, audio, and video derivatives;
- returning private signed reads or public CDN URLs according to policy;
- tracking every current reference;
- expiring abandoned uploads;
- and deleting unreferenced objects through durable tombstones.

Business resources should store asset IDs, never raw object-store URLs. Object paths are infrastructure identity and remain behind the asset API.

## 2. Architectural Overview

```text
browser or native client
        |
        | 1. request upload intent
        v
application API ---------------------> PostgreSQL
        |                               - quota reservation
        | 2. signed POST/PUT             - immutable intent
        v
S3 staging object
        |
        | 3. completion request
        v
application API
        |
        | 4. HEAD + stream/hash + copy
        v
server-owned verified object
        |
        | 5. transactional adoption
        v
blob + logical asset + jobs ----------> media workers
        |                                  |
        |                                  | 6. Sharp / FFmpeg
        |                                  v
        |                              derivatives
        v
authorized read contract
        |
        +--> short-lived signed URL for private bytes
        |
        +--> stable CDN URL for explicitly public derivatives
```

Deletion follows a separate path:

```text
reference removed
      |
      v
age + reference + job checks
      |
      v
durable object tombstone in PostgreSQL
      |
      v
physical DELETE, retrying if needed
      |
      v
database row deletion only after storage deletion is confirmed
```

## 3. Design Principles

### 3.1 Object storage is not the source of truth

PostgreSQL owns identity, lifecycle, authorization, provenance, expected bytes, processing state, and deletion intent. Object storage owns opaque byte sequences at server-selected keys.

### 3.2 Uploaded bytes are untrusted until sealed

A successful browser upload means only that an object may exist in staging. It does not create a usable asset. The server must verify size, content type, checksum, ownership of the key, and current authorization before finalization.

### 3.3 Physical bytes and logical assets are different

One immutable blob can back several logical assets. Copies, imports, and reuse should create new logical records without duplicating bytes when policy permits.

### 3.4 Logical IDs outlive URLs

Clients retain stable asset IDs. Read URLs are projections that can expire, change host, move between providers, or switch from private to CDN delivery.

### 3.5 State moves forward

Upload intents, blobs, processing jobs, variants, and cleanup tombstones use monotonic state machines. Terminal evidence is immutable.

### 3.6 Deletion must be more conservative than creation

Creating an extra object wastes storage. Deleting a referenced object destroys evidence. Garbage collection should block on uncertainty.

### 3.7 Local development exercises the production contract

MinIO should use the same signed upload, signed read, CORS, metadata, checksum, and delete paths used by the production S3-compatible provider.

## 4. Core Terminology

| Term | Meaning |
|---|---|
| Upload intent | Immutable authorization and expectation for one future upload |
| Staging object | Client-writable temporary object |
| Sealing | Server verification and copy into a non-client-writable immutable key |
| Blob | Content-addressed physical byte identity |
| Asset | Logical application-owned media record referencing a blob |
| Variant | A processed representation belonging to a logical asset |
| Media job | Durable work item that produces metadata or a variant |
| Read policy | Private signed delivery or deliberately public CDN delivery |
| Asset link | Normalized reference from a business record to an asset |
| Tombstone | Durable request to delete one physical object |
| GC run | Auditable scan and cleanup execution |

## 5. Storage Provider Contract

Implement one internal interface for production S3 and local MinIO:

```ts
type ObjectIdentity = {
  provider: string
  bucket: string
  key: string
}

type ObjectMetadata = ObjectIdentity & {
  contentType: string
  byteSize: number
  eTag?: string
  checksumSha256?: string
  lastModified?: string
}

interface ObjectStorage {
  createSignedUpload(input: SignedUploadInput): Promise<SignedUploadContract>
  createSignedRead(input: ObjectIdentity): Promise<SignedReadContract>
  head(input: ObjectIdentity): Promise<ObjectMetadata>
  read(input: ObjectIdentity): Promise<ReadableStream>
  copy(input: { source: ObjectIdentity; destination: ObjectIdentity; metadata: ObjectMetadata }): Promise<void>
  put(input: ObjectIdentity & { bytes: Uint8Array; contentType: string; checksumSha256: string }): Promise<void>
  delete(input: ObjectIdentity): Promise<{ deleted: boolean; missing: boolean }>
}
```

Provider-specific SDK types should not escape this adapter.

### 5.1 Configuration

A minimal configuration surface:

```dotenv
STORAGE_PROVIDER=s3
STORAGE_BUCKET=example-assets
STORAGE_REGION=us-east-1
STORAGE_ENDPOINT=https://s3.example.invalid
STORAGE_CDN=https://cdn.example.invalid
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=
STORAGE_UPLOAD_URL_TTL_SECONDS=600
```

Do not expose storage credentials to the browser. The browser receives only signed per-object capabilities.

### 5.2 Object-key rules

Object keys must:

- be generated by the server;
- be relative paths, never URLs;
- reject query strings, fragments, traversal, control characters, and empty segments;
- use opaque IDs rather than user filenames;
- separate staging, verified, variants, and system exports;
- avoid embedding tenant names, email addresses, or other sensitive metadata.

Example layout:

```text
assets/
├── staging/v2/ASSET_ID/original.ext
├── verified/ASSET_ID/RANDOM_KEY/original.ext
├── canonical/RANDOM_KEY/canonical.webp
└── variants/RANDOM_KEY/PROFILE.ext
```

The random verified segment prevents a client that saw its staging key from predicting the final immutable key.

### 5.3 Bucket policy

Recommended default:

- deny anonymous listing;
- deny anonymous reads of originals;
- permit public reads only for a designated public prefix or objects explicitly uploaded with public policy;
- restrict server credentials to the required bucket and operations;
- configure lifecycle rules only for prefixes whose database lifecycle agrees.

Do not make an entire mixed-sensitivity bucket public merely to serve thumbnails.

## 6. Local MinIO Parity

The development command should automatically:

1. start MinIO in Docker with a persistent development volume;
2. bind the S3 API and optional console to loopback or a deliberately selected LAN interface;
3. create the development bucket idempotently;
4. configure the intended anonymous-read policy;
5. configure browser CORS before the web application starts;
6. poll the MinIO health endpoint;
7. probe signed upload, metadata, signed read, public read, and delete;
8. stop or reuse the container predictably.

Example container environment:

```dotenv
MINIO_ROOT_USER=local-access-key
MINIO_ROOT_PASSWORD=local-secret-key
MINIO_API_CORS_ALLOW_ORIGIN=http://localhost:5173,http://127.0.0.1:5173
```

For community MinIO releases where CORS is process configuration rather than a mutable bucket setting, recreate the container when allowed origins change.

The development endpoint and CDN may be the same MinIO base URL. Production can separate the authenticated S3 endpoint from the public CDN.

### 6.1 Required local smoke

The startup probe should:

- request a signed POST or PUT;
- perform browser-style CORS preflight;
- upload known bytes;
- verify size and checksum through server-side metadata/read;
- obtain a signed read and compare bytes;
- test a public URL when public delivery is enabled;
- test `HEAD`;
- delete the object;
- confirm the delete result.

This catches endpoint path, virtual-host/path-style, CORS, signing-region, and bucket-policy drift before a developer reaches the UI.

## 7. PostgreSQL Model

The schema should separate upload coordination, immutable bytes, logical use, processing, references, and cleanup.

### 7.1 Immutable blob

```sql
CREATE TABLE asset_blob (
  id                  text PRIMARY KEY,
  checksum_sha256     char(64) NOT NULL UNIQUE,
  storage_provider    text NOT NULL,
  storage_bucket      text,
  storage_path        text NOT NULL,
  content_type        text NOT NULL,
  byte_size           bigint NOT NULL CHECK (byte_size > 0),
  verification_state  text NOT NULL CHECK (
    verification_state IN ('pending', 'verified', 'rejected')
  ),
  verification_failure_code text,
  created_by_account_id text NOT NULL,
  created_at          timestamptz NOT NULL DEFAULT clock_timestamp(),
  verified_at         timestamptz,
  last_referenced_at  timestamptz NOT NULL DEFAULT clock_timestamp(),
  UNIQUE NULLS NOT DISTINCT (storage_provider, storage_bucket, storage_path)
);
```

Blob byte identity is immutable after insertion:

- checksum;
- provider, bucket, and path;
- content type;
- byte size;
- creator;
- creation time.

Only a pending blob may become verified or rejected. A verified blob cannot revert.

### 7.2 Upload intent

```sql
CREATE TABLE asset_upload_intent (
  id                       text PRIMARY KEY,
  reserved_asset_id        text NOT NULL UNIQUE,
  actor_account_id         text NOT NULL,
  owner_account_id         text NOT NULL,
  idempotency_key          text NOT NULL,
  target_scope             jsonb NOT NULL,
  kind                     text NOT NULL,
  original_filename        text NOT NULL,
  metadata                 jsonb NOT NULL DEFAULT '{}',
  expected_content_type    text NOT NULL,
  expected_byte_size       bigint NOT NULL,
  expected_checksum_sha256 char(64),
  storage_provider         text NOT NULL,
  storage_bucket           text,
  storage_path             text NOT NULL,
  verified_storage_path    text,
  state                    text NOT NULL CHECK (
    state IN ('pending', 'verifying', 'completed', 'rejected', 'expired')
  ),
  adopted_blob_id          text REFERENCES asset_blob(id),
  completion_claim_hash    char(64),
  completion_claimed_at    timestamptz,
  completion_claim_expires_at timestamptz,
  completion_attempt_count bigint NOT NULL DEFAULT 0,
  rejection_code           text,
  cleanup_required         boolean NOT NULL DEFAULT false,
  cleanup_completed_at     timestamptz,
  expires_at               timestamptz NOT NULL,
  created_at               timestamptz NOT NULL DEFAULT clock_timestamp(),
  updated_at               timestamptz NOT NULL DEFAULT clock_timestamp(),
  completed_at             timestamptz,
  UNIQUE (actor_account_id, idempotency_key),
  UNIQUE NULLS NOT DISTINCT (storage_provider, storage_bucket, storage_path)
);
```

In a normalized application, replace `target_scope` with explicit nullable foreign keys for the resources uploads may attach to. Keep the immutable target in the intent so completion cannot redirect the asset elsewhere.

### 7.3 Logical asset

```sql
CREATE TABLE asset (
  id                   text PRIMARY KEY,
  blob_id              text NOT NULL REFERENCES asset_blob(id) ON DELETE RESTRICT,
  owner_account_id     text NOT NULL,
  container_id         text NOT NULL,
  copied_from_asset_id text REFERENCES asset(id) ON DELETE SET NULL,
  provenance_kind      text NOT NULL CHECK (
    provenance_kind IN ('upload', 'copy', 'import', 'generated')
  ),
  kind                 text NOT NULL,
  original_filename    text NOT NULL,
  processing_state     text NOT NULL,
  failure_reason       text,
  status               text NOT NULL,
  archived_at          timestamptz,
  archived_by_id       text,
  metadata             jsonb NOT NULL DEFAULT '{}',
  created_at           timestamptz NOT NULL DEFAULT now(),
  updated_at           timestamptz NOT NULL DEFAULT now()
);
```

The logical asset carries ownership, placement, provenance, application purpose, and lifecycle. It never makes a pending or rejected blob usable.

### 7.4 Variant

```sql
CREATE TABLE asset_variant (
  id                text PRIMARY KEY,
  asset_id          text NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
  name              text NOT NULL,
  content_type      text NOT NULL,
  byte_size         bigint NOT NULL DEFAULT 0,
  checksum_sha256   char(64),
  width             bigint,
  height            bigint,
  duration_ms       bigint,
  storage_provider  text NOT NULL,
  storage_bucket    text,
  storage_path      text NOT NULL,
  processing_state  text NOT NULL,
  failure_reason    text,
  metadata          jsonb NOT NULL DEFAULT '{}',
  created_at        timestamptz NOT NULL DEFAULT now(),
  updated_at        timestamptz NOT NULL DEFAULT now(),
  UNIQUE (asset_id, name)
);
```

A ready variant requires nonzero bytes and a checksum. Its physical identity becomes immutable once ready.

### 7.5 Media job

```sql
CREATE TABLE media_job (
  id                      text PRIMARY KEY,
  asset_id                text NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
  target                  text NOT NULL,
  job_type                text NOT NULL,
  variant_name            text,
  state                   text NOT NULL,
  progress                integer NOT NULL DEFAULT 0,
  message                 text,
  failure_reason          text,
  attempt_count           integer NOT NULL DEFAULT 0,
  max_attempts            integer NOT NULL,
  next_attempt_at         timestamptz,
  worker_id               text,
  worker_claim_id         text,
  worker_claimed_at       timestamptz,
  worker_claim_expires_at timestamptz,
  created_at              timestamptz NOT NULL DEFAULT now(),
  updated_at              timestamptz NOT NULL DEFAULT now(),
  completed_at            timestamptz
);
```

Index `(state, next_attempt_at)` and `(state, worker_claim_expires_at)` for worker claims and lease recovery.

### 7.6 Normalized references

```sql
CREATE TABLE asset_link (
  id                text PRIMARY KEY,
  asset_id          text NOT NULL REFERENCES asset(id) ON DELETE CASCADE,
  source_kind       text NOT NULL,
  source_record_id  text NOT NULL,
  relationship_kind text NOT NULL,
  label             text,
  detail            jsonb NOT NULL DEFAULT '{}',
  created_at        timestamptz NOT NULL DEFAULT now(),
  UNIQUE (asset_id, source_kind, source_record_id, relationship_kind)
);
```

Use normalized links for fast reference inspection and UI explanations. They do not replace direct foreign keys or a conservative source-of-truth scan during deletion.

### 7.7 Durable deletion tombstone

```sql
CREATE TABLE asset_object_tombstone (
  id                text PRIMARY KEY,
  object_kind       text NOT NULL CHECK (
    object_kind IN ('blob', 'variant', 'staging')
  ),
  source_resource_id text NOT NULL,
  asset_blob_id     text,
  storage_provider  text NOT NULL,
  storage_bucket    text,
  storage_path      text NOT NULL,
  state             text NOT NULL CHECK (
    state IN ('pending', 'retrying', 'deleted')
  ),
  attempt_count     integer NOT NULL DEFAULT 0,
  run_after         timestamptz NOT NULL DEFAULT clock_timestamp(),
  last_error_code   text,
  last_error_message text,
  created_at        timestamptz NOT NULL DEFAULT clock_timestamp(),
  updated_at        timestamptz NOT NULL DEFAULT clock_timestamp(),
  completed_at      timestamptz,
  UNIQUE NULLS NOT DISTINCT (storage_provider, storage_bucket, storage_path)
);
```

The tombstone is written before the physical delete. Database triggers should prevent deleting a blob row until its tombstone is terminal.

### 7.8 GC run audit

Record trigger, dry-run/delete mode, age threshold, counts, reclaimed bytes, failures, and a redacted summary. Scheduled runs should have a unique date key so multiple application replicas cannot execute the same daily run.

## 8. Storage Quota Reservation

Reserve the declared byte size before issuing a signed upload. A reservation should identify:

- tenant or workspace;
- container or folder;
- actor;
- reserved logical asset ID;
- expected bytes;
- target resource;
- expiry;
- source upload intent.

The reservation prevents concurrent uploads from each independently seeing free quota and collectively exceeding it.

On successful finalization, adopt the reservation into actual usage. On rejection, expiry, or failed local write, release it. A sweeper must reclaim abandoned expired reservations.

Derivatives need quota policy too. Common choices:

- originals count against user quota, derivatives count against a system allowance;
- both count, but planned derivative bytes are reserved conservatively;
- derivatives are recomputable and tracked separately from billable storage.

Whichever policy is chosen must be visible in accounting and enforced before background workers write.

## 9. Upload Intent API

Example:

```http
POST /api/assets/upload-intents
Authorization: Bearer USER_TOKEN
Content-Type: application/json

{
  "idempotencyKey": "CLIENT_GENERATED_KEY",
  "kind": "image",
  "filename": "photo.jpg",
  "contentType": "image/jpeg",
  "expectedByteSize": 2481934,
  "checksumSha256": "OPTIONAL_LOWERCASE_HEX",
  "target": {
    "kind": "document",
    "id": "document:OPAQUE_ID"
  },
  "purpose": "document-attachment"
}
```

Response:

```json
{
  "asset": {
    "id": "asset:RESERVED_ID",
    "processingState": "uploading"
  },
  "upload": {
    "provider": "s3",
    "method": "POST",
    "url": "SIGNED_ACTION_URL",
    "fields": {
      "key": "assets/staging/v2/RESERVED_ID/original.jpg",
      "Content-Type": "image/jpeg",
      "policy": "BASE64_POLICY",
      "x-amz-signature": "SIGNATURE"
    },
    "headers": {},
    "expectedByteSize": 2481934,
    "maxBytes": 50000000,
    "expiresAt": "2030-01-02T03:14:05.000Z"
  }
}
```

The provisional asset summary is a UI convenience. The logical `asset` database row should not exist until verified completion.

### 9.1 Authorization at intent creation

Before signing:

- authenticate the actor;
- authorize write access to the exact target;
- validate tenant/container ownership;
- validate that the target accepts the requested asset kind;
- validate subscription or feature policy;
- reserve quota;
- normalize filename;
- validate declared MIME type and byte size;
- generate the reserved asset ID and staging key.

Intent creation should not load an entire dashboard or unrelated aggregate. Return only the focused asset/upload contract.

### 9.2 Idempotency

Uniquely constrain `(actor_account_id, idempotency_key)`.

If the same key is repeated:

- return the existing intent only when every immutable request field matches;
- return conflict when target, size, type, filename, kind, or checksum differs.

This allows mobile retry without permitting an idempotency key to retarget bytes.

### 9.3 Intent immutability

After insertion, prevent changes to:

- actor and owner;
- target identity;
- reserved asset ID;
- idempotency key;
- expected media identity;
- storage provider/bucket/key;
- expiry and creation time;
- application metadata and purpose.

Only lifecycle, claim, adoption, rejection, and cleanup fields may advance under constrained transitions.

## 10. Signed Direct Uploads

Support either presigned PUT or presigned POST. Browser applications often benefit from POST policies because exact byte-length constraints can be encoded in the policy.

### 10.1 Presigned POST

Policy conditions should include:

- exact bucket;
- exact server-generated key;
- exact normalized `Content-Type`;
- exact or bounded content length;
- signing algorithm, credential, and date;
- optional SHA-256 metadata;
- optional ACL only when explicitly intended.

Append every signed field to `FormData` before appending the file.

```ts
const form = new FormData()
for (const [name, value] of Object.entries(contract.fields)) {
  form.append(name, value)
}
form.append('file', file)
await fetch(contract.url, { method: 'POST', body: form })
```

Do not manually set the multipart `Content-Type` header; the browser must add the boundary.

### 10.2 Presigned PUT

Sign headers that the client must send:

- `Content-Length`;
- `Content-Type`;
- optional checksum metadata;
- optional ACL.

The client uploads the raw file body and must reproduce signed headers exactly.

### 10.3 Capability boundaries

A signed upload URL is a bearer capability. Keep it:

- short lived;
- restricted to one key;
- restricted to one method;
- restricted to expected type and size;
- absent from persistent client state and logs;
- unavailable after completion.

Never issue a browser upload capability for the verified destination.

### 10.4 CORS

The bucket must allow browser origins and methods used by the contract:

- `POST` and/or `PUT`;
- `GET` and `HEAD` if the browser reads storage directly;
- required signed headers;
- exposed `ETag` or checksum headers when needed.

Avoid wildcard origins with credentialed browser requests. Generate a precise development origin list and a precise production list.

## 11. Client Upload Flow

The client performs:

1. Validate obvious file type and size for immediate feedback.
2. Generate an idempotency key.
3. Request an upload intent.
4. Mark the UI as reserved/uploading.
5. Build the exact signed request.
6. Upload directly to object storage.
7. Call the completion endpoint.
8. Replace provisional UI state with the finalized focused asset.
9. Subscribe to or poll processing status.

Do not calculate a client checksum unless the workflow benefits from the extra CPU and latency. The server must hash bytes during sealing regardless. If a client checksum is provided, treat it as an additional assertion, not proof.

### 11.1 Upload progress

`fetch` does not universally expose upload progress. Use `XMLHttpRequest`, a native bridge, or a streaming client when progress is necessary. Progress is presentation state and must not advance server lifecycle.

### 11.2 Network retry

Retry rules:

- intent request: safe with same idempotency key;
- object upload: safe while intent is active, although the object may be replaced in staging;
- completion: idempotent and returns the completed asset when already finalized;
- processing status: safe to poll;
- never create a new intent automatically after a completion conflict without telling the user.

### 11.3 Optional server relay

A server relay can rescue browsers blocked by local CORS, extensions, or incompatible networks:

```http
PUT /api/assets/asset%3ARESERVED_ID/upload-content
Authorization: Bearer USER_TOKEN
Content-Type: application/octet-stream
```

The relay must:

- authenticate before reading the body;
- set a strict route body limit;
- load the existing intent;
- validate actor, target, size, and expiry;
- write only to the intent's staging key;
- call the same completion path.

It is a compatibility fallback, not the default. Direct uploads keep application servers out of the byte path.

## 12. Completion Claims

Completion performs storage I/O and hashing outside a single database transaction, so it needs a lease.

State transition:

```text
pending
   |
   | atomic claim
   v
verifying -- lease heartbeat --> verifying
   |
   +--> completed
   +--> rejected
   +--> expired
```

The claim operation:

- locks the intent;
- checks actor and current target permission;
- verifies intent has not expired;
- creates a random claim token;
- stores only its SHA-256 hash;
- sets a bounded claim expiry;
- increments attempt count.

Another worker may reclaim only after the lease expires. An unexpired claim cannot be stolen.

The raw claim token remains in memory and is required for final transaction updates.

## 13. Asset Sealing

Sealing turns client-controlled staging bytes into server-controlled immutable bytes.

### 13.1 Verification sequence

1. Reload and authorize the intent.
2. Acquire the completion claim.
3. Validate the staging key belongs to the reserved asset namespace.
4. `HEAD` the staging object.
5. Compare bucket, key, byte size, and normalized content type.
6. Read the entire object through the server.
7. Enforce a streaming upper bound even if metadata lied.
8. Calculate SHA-256 from actual bytes.
9. Compare optional client checksum and object metadata checksum.
10. Optionally inspect magic bytes and decode media headers.
11. Copy or write bytes to a random server-owned verified key.
12. `HEAD` and hash the destination.
13. Require destination bytes, checksum, and type to match.
14. Transactionally adopt/reuse the blob, create the logical asset, enqueue jobs, adopt quota, and complete the intent.
15. Queue the staging object for cleanup.

### 13.2 Why a server-owned destination matters

If the uploaded staging object itself became canonical, a still-valid signed request or provider inconsistency could allow replacement after verification. Copying into an unpredictable key that was never exposed to the client creates a clear immutability boundary.

### 13.3 Copy versus re-upload

An S3 server-side copy is efficient, but checksum semantics vary:

- multipart ETags are not SHA-256;
- some providers do not preserve user metadata by default;
- a copy success response does not prove expected bytes;
- encryption settings may change ETag behavior.

Always calculate a cryptographic hash from streamed bytes and verify the destination. For bounded files, a server read plus signed PUT of verified bytes is simpler to reason about.

### 13.4 MIME verification

The declared MIME type drives upload policy but is untrusted. At completion:

- normalize aliases such as `image/jpg` to `image/jpeg`;
- inspect magic bytes for supported formats;
- attempt metadata decode with the real processor;
- reject type/content mismatch;
- never pass arbitrary user content to a browser under an unsafe active content type.

For generic files, consider storing the declared type and a separately detected type.

### 13.5 Failure classification

Use stable machine codes:

- `object_missing`;
- `metadata_mismatch`;
- `size_mismatch`;
- `checksum_mismatch`;
- `mime_mismatch`;
- `unsupported_media`;
- `sealing_copy_failed`;
- `sealed_verification_failed`;
- `claim_lost`;
- `permission_changed`;
- `quota_changed`.

Redact signed URLs, local paths, object keys, and credentials from user-visible messages.

## 14. Atomic Adoption and Deduplication

The unique blob checksum is the serialization point for identical bytes.

Inside the final transaction:

1. Lock the completion intent using its claim hash.
2. Attempt to insert a verified blob by SHA-256.
3. On checksum conflict, load the existing blob.
4. Require it is verified, has the same size/type, and has no deletion tombstone.
5. Refresh `last_referenced_at`.
6. Create a new logical asset pointing to the selected blob.
7. Create planned variant rows and media jobs.
8. Adopt quota reservation.
9. Mark the intent completed with the adopted blob.

When an existing blob is reused, the newly sealed duplicate object is not canonical. Queue it as staging cleanup.

The checksum policy assumes SHA-256 collisions are outside the operating threat model, while still comparing byte size and content type to detect inconsistent records.

## 15. External Media Imports

External image or media search should be discovery only. Once selected, the media becomes a normal owned asset.

Recommended browser flow:

1. The authenticated API searches an external provider using a server-held API key.
2. The API returns normalized result metadata:
   - provider result ID;
   - thumbnail/preview URL;
   - permitted download URL;
   - creator attribution;
   - license label and source page;
   - dimensions and media type when available.
3. The browser displays remote previews only in the picker.
4. On selection, the browser downloads the chosen URL after validating HTTPS and allowed host policy.
5. It validates a nonempty supported Blob.
6. It constructs a local `File`.
7. It uploads through the normal signed intent/sealing pipeline.
8. The final asset stores import provenance and attribution.

The application must not save the provider URL as the content URL. Remote URLs can expire, change, track users, or disappear.

### 15.1 Server-side import alternative

For providers without browser CORS, add a server import job instead of weakening browser security:

- validate provider and result ID, not an arbitrary URL;
- resolve the download URL server-side;
- block private, loopback, link-local, metadata-service, and non-HTTPS destinations;
- cap redirects, response bytes, duration, and decompressed image pixels;
- stream into the same staging/sealing contract;
- preserve license evidence.

This is an SSRF-sensitive feature and deserves its own allowlist and network policy.

### 15.2 Attribution

Snapshot at import time:

- provider;
- provider asset ID;
- creator name and identifier;
- source page;
- license name or version;
- imported timestamp;
- original dimensions;
- original remote content type.

Attribution metadata should survive provider removal and logical copying.

## 16. Processing Architecture

Finalization should create planned rows, not process heavy media in the request.

```text
verified asset
    |
    +--> metadata-extraction job
    |
    +--> canonical-image job
    |
    +--> variant:thumbnail job
    |
    +--> variant:preview job
    |
    +--> variant:poster job
    |
    +--> variant:waveform job
    |
    +--> variant:playback-transcode job
```

The API returns as soon as durable job state is committed. A worker is kicked opportunistically, while a normal polling loop guarantees eventual pickup.

### 16.1 Deterministic processing identity

Every variant records:

- profile name;
- processor name and version;
- source blob checksum;
- target MIME type;
- transform configuration;
- worker mode/version;
- output checksum and bytes;
- output dimensions or duration;
- completion time.

Changing a transform should create a new processor/profile version or a new content generation. Do not silently reinterpret an existing ready derivative.

### 16.2 Planned rows

Create variant rows before processing with:

- stable variant ID;
- server-generated destination key;
- expected output type;
- `pending` state;
- zero bytes and no checksum;
- metadata describing the intended processor.

Workers may write only to the planned identity. This prevents a compromised or buggy job payload from choosing arbitrary object keys.

## 17. Worker Claims and Lease Fencing

Workers claim jobs atomically with `FOR UPDATE SKIP LOCKED` or a single update-returning query.

A claim contains:

- worker ID;
- random claim ID;
- claimed time;
- lease expiry;
- attempt count;
- maximum attempts.

While processing:

- heartbeat the claim;
- update bounded progress and a safe message;
- stop immediately when claim ownership is lost;
- finalize only when the claim ID still matches;
- classify retryable and terminal failures;
- use exponential backoff with jitter;
- move expired processing claims back to retryable state.

Never let an old worker commit output after a newer worker reclaimed the job. The claim ID is a fencing token.

### 17.1 Finalizing a derivative

Successful finalization should:

1. verify the job claim;
2. verify the output key matches the planned variant;
3. write bytes or confirm a previously written retry output;
4. hash the actual stored output;
5. update variant bytes/checksum/metadata/state;
6. mark the job ready;
7. update the parent asset's aggregate processing state.

If database finalization fails after storage write, a retry should converge on the same planned key or queue the unadopted object for tombstone cleanup.

## 18. Image Processing

A useful image pipeline has two layers:

1. a canonical normalized image for consistent downstream use;
2. named presentation variants.

### 18.1 Canonical image

Example profile:

- decode with Sharp/libvips;
- ignore animation unless the product explicitly supports it;
- apply EXIF orientation;
- fit inside 2048×2048;
- never enlarge;
- encode WebP at quality 75;
- calculate width, height, and aspect ratio;
- generate a ThumbHash from processed bytes;
- store source and output metadata.

Canonical output should use a random immutable key and its own checksum.

### 18.2 Presentation variants

Example profiles:

| Name | Bounds | Purpose |
|---|---:|---|
| `thumbnail` | 320×320 inside | lists and grids |
| `preview` | 960×720 inside | editor/player preview |
| `full` | original copy or canonical | full display/download |

Output rules may preserve JPEG/WebP and rasterize other supported types to PNG. Every variant should record target dimensions and encoding settings.

### 18.3 Placeholder hash

Generate a compact ThumbHash or similar placeholder from a small RGBA raster of the canonical image. Store it in metadata so the UI can render an immediate aspect-correct placeholder without fetching a derivative.

### 18.4 Image safety

Protect workers against decompression bombs:

- maximum compressed bytes;
- maximum decoded pixels;
- maximum dimensions and frame count;
- bounded memory/concurrency;
- no SVG or active content unless sanitized by a dedicated pipeline;
- timeout and output-byte limits;
- updated native image libraries.

If animated images are accepted but only the first frame is processed, communicate that behavior clearly.

## 19. Video Processing

Keep the original verified video private by default and create playback-safe derivatives.

Useful variants:

- `poster`: first or selected frame, scaled to a bounded PNG/JPEG/WebP;
- `video-preview-mp4`: browser-compatible MP4;
- optional HLS/DASH package for large or adaptive playback;
- metadata: duration, width, height, rotation, video/audio codecs, bitrate.

Example poster command:

```bash
ffmpeg -hide_banner -loglevel error -i INPUT -frames:v 1 -vf "scale=w=640:h=-2:force_original_aspect_ratio=decrease" -f image2pipe -vcodec png pipe:1
```

Example transcode policy should explicitly set:

- video codec and profile;
- audio codec;
- maximum resolution;
- bitrate or CRF;
- frame-rate policy;
- pixel format;
- fast-start or fragmented MP4 behavior;
- metadata stripping policy.

Do not use stream copy as a universal compatibility transcode. It is valid only when the source codec/container already meets the target contract.

### 19.1 Video resource controls

- constrain input duration and bytes;
- restrict FFmpeg protocols;
- disable network access in workers;
- use temporary files under a job-specific root;
- enforce CPU, memory, disk, and wall-clock budgets;
- delete temporary files unconditionally;
- cap output bytes;
- validate output with ffprobe before adoption.

## 20. Audio Processing

Useful variants:

- `audio-preview-m4a`: mono or stereo AAC in MP4/M4A;
- `waveform`: bounded JSON peak data;
- metadata: duration, channels, sample rate, codec, bitrate.

Example preview profile:

```bash
ffmpeg -hide_banner -loglevel error -i INPUT -vn -ac 1 -ar 44100 -c:a aac -b:a 96k -movflags frag_keyframe+empty_moov -f mp4 pipe:1
```

### 20.1 Waveform generation

Decode to bounded mono PCM, bucket samples, and retain normalized peak amplitude per bucket:

```json
{
  "representation": "waveform-peaks-json",
  "durationSeconds": 42.5,
  "sampleRate": 8000,
  "peaks": [0.02, 0.13, 0.41, 0.19],
  "waveform": {
    "bucketCount": 48,
    "channelCount": 1,
    "sampleCount": 340000,
    "source": "decoded-pcm"
  }
}
```

Use a fixed maximum bucket count so waveform JSON remains small. If decode fails, fail the derivative rather than presenting arbitrary byte envelopes as meaningful audio amplitude.

## 21. Generic Files

Not every asset needs media derivatives. Generic files still use:

- signed staging upload;
- server-side hashing and sealing;
- immutable blob;
- logical asset and authorization;
- malware or content scanning when required;
- optional parsing/indexing jobs;
- private signed reads;
- reference-aware GC.

Keep original filenames as display metadata only. Serve downloads with a safe `Content-Disposition` and normalized filename. Store object keys independently.

## 22. Processing State Projection

Keep raw job state normalized, then project a focused asset summary:

```ts
type AssetSummary = {
  id: string
  kind: 'image' | 'audio' | 'video' | 'file'
  processingState: 'uploading' | 'processing' | 'ready' | 'failed'
  failureReason?: string
  preferredVariantName?: string
  variants: Array<{
    name: string
    state: 'pending' | 'processing' | 'ready' | 'failed'
    contentType: string
    width?: number
    height?: number
    durationMs?: number
  }>
  jobs: Array<{
    id: string
    state: string
    progress: number
    message?: string
  }>
}
```

The client may poll a focused endpoint for requested asset IDs or consume an authenticated SSE/WebSocket stream. Avoid returning an entire workspace snapshot after every upload or derivative update.

## 23. Private and Public Delivery

Read policy is an application decision independent of storage provider.

```ts
type AssetReadPolicy = 'private' | 'public-cdn'
```

### 23.1 Private assets

Private is the default for:

- originals;
- user responses and evidence;
- documents;
- reports and exports;
- identity or consent material;
- private workspace content;
- any derivative whose parent purpose is sensitive.

Read flow:

1. Client asks the API for a read URL.
2. API authorizes access to the logical asset and target context.
3. API selects a ready variant.
4. API returns a short-lived signed GET URL.
5. Client caches the contract only until expiry.

Do not treat possession of an asset ID as authorization.

### 23.2 Public CDN assets

Public delivery is appropriate only for intentionally public media, such as:

- public site imagery;
- public catalog art;
- explicitly public avatars/logos;
- safe preview derivatives of public content.

Public policy should be explicit in metadata or a normalized column. Avoid inferring public visibility merely because a derivative is called `thumbnail`.

### 23.3 Parent-sensitive inheritance

A variant normally inherits parent sensitivity. A policy function may allow a CDN-safe derivative only when both are true:

- the parent business resource is public;
- the variant role is approved for public delivery.

### 23.4 Read contract

```json
{
  "assetId": "asset:OPAQUE_ID",
  "variantName": "preview",
  "readPolicy": "private",
  "urlKind": "signed",
  "url": "SHORT_LIVED_URL",
  "contentType": "image/webp",
  "expiresAt": "2030-01-02T03:14:05.000Z",
  "headers": {}
}
```

Local development can return a tokenized API content URL. The logical client contract remains the same.

### 23.5 URL caching

Cache signed read URLs by:

- asset ID;
- variant;
- checksum or revision;
- authorization subject/context.

Expire before the provider deadline. Never persist signed URLs in business records, reports, offline manifests, or logs.

## 24. Copies, Imports, and Generated Assets

A logical copy should:

- authorize source read and destination write;
- lock/reference the verified blob;
- reject blobs already queued for deletion;
- create a new logical asset;
- snapshot source provenance;
- create destination-specific links;
- reuse existing derivatives only if derivative policy is blob-safe and authorization does not leak;
- otherwise enqueue destination derivatives.

Deep-copy operations must remap logical asset IDs in structured content. They should not copy upload intents, media jobs, GC tombstones, or historical failure state.

Generated assets use the same blob/asset/variant model with `provenance_kind='generated'` and server-owned creation evidence.

## 25. Archiving Versus Deletion

Archiving is a logical product action. It may:

- hide the asset from normal lists;
- preserve historical reports;
- detach active authoring references;
- record actor and time.

It must not synchronously delete bytes. GC decides when the asset and underlying blob are truly unreferenced and old enough.

Restoring an archived logical asset is safe only while its blob has not been tombstoned. Once physical deletion is queued, create a new upload/import instead of resurrecting the old identity.

## 26. Reference Tracking

Garbage collection needs both fast normalized evidence and a conservative final guard.

### 26.1 Normalized links

Maintain `asset_link` whenever a source record changes:

- direct image columns;
- JSON block/media configuration;
- response attachments;
- form submissions;
- report snapshots;
- exported package manifests;
- documents and notes;
- profile or organization images;
- import jobs;
- public catalog records.

Each link should explain the relationship for diagnostics:

```json
{
  "sourceKind": "page",
  "sourceRecordId": "page:OPAQUE_ID",
  "relationshipKind": "background",
  "label": "Page background"
}
```

Use application transactions, database triggers, or an outbox-driven projection. Provide a rebuild command that scans source tables and repairs all links.

### 26.2 Direct foreign keys

Count direct junctions and foreign keys separately during GC. Foreign-key behavior such as `SET NULL` or `CASCADE` can otherwise hide a still-meaningful reference.

### 26.3 JSON source-of-truth scan

If any asset IDs remain inside JSON, run a final conservative text/JSON scan while holding locks that prevent concurrent writes to those source tables.

Normalized links are an optimization and explanation layer. A stale projection must never make deletion unsafe.

### 26.4 Immutable evidence

Reports, submitted forms, audit evidence, or signed exports may intentionally retain assets after active content removes them. Reference policy should distinguish:

- active product reference;
- historical evidence reference;
- generated/recomputable reference;
- transient processing reference.

Deleting an active authoring resource must not cascade through immutable evidence.

## 27. Garbage Collection Eligibility

An asset is eligible only when every check succeeds:

1. Logical status permits deletion.
2. Asset and variants are older than the minimum age.
3. Normalized reference count is zero.
4. Direct foreign-key/junction reference count is zero.
5. Conservative raw reference scan is zero.
6. No active upload, media, parse, indexing, export, or native transfer job exists.
7. Parent processing state is terminal.
8. Storage provider and object metadata are valid.
9. No concurrent transaction changed the asset after selection.
10. The blob has no other logical, catalog, parse, or upload-intent owner.

Block rather than guess when storage configuration is missing.

### 27.1 Age window

Use a configurable grace period, such as 24 hours or several days. It protects against:

- eventual reference projection;
- abandoned-but-resumable editing;
- transactions racing with the scanner;
- delayed worker finalization;
- operator mistakes.

Use the latest update among asset, variants, and relevant jobs, not only asset creation time.

### 27.2 Dry run

Provide an administrator dry-run endpoint or command returning:

- inspected assets;
- eligibility;
- blocking reason;
- reference count;
- object/variant count;
- estimated bytes;
- hashed/redacted storage identity;
- aggregate reclaim estimate.

Never include signed URLs, raw object keys, bucket names, or user-sensitive metadata in broad GC summaries.

## 28. Tombstone-First Deletion

Physical deletion is not transactional with PostgreSQL. Use a durable two-phase process.

### Phase A: stage

In a transaction:

1. Lock the logical asset, blob, and variants.
2. Re-run final reference and job checks.
3. Acquire advisory locks for shared blob/parser identities if required.
4. Insert one tombstone per physical object.
5. Prevent any new reference to tombstoned blobs.
6. Commit.

### Phase B: delete and reconcile

For each tombstone:

1. Claim pending/retrying tombstone.
2. Call object-store delete.
3. Treat missing as successful convergence.
4. On success/missing, mark tombstone deleted.
5. Remove the variant or blob row only after its physical tombstone is terminal.
6. On failure, increment attempts, record bounded redacted error, and schedule retry.

Database triggers should reject:

- deleting a blob without a completed blob tombstone;
- attaching a new asset to a tombstoned blob;
- replacing ready variant physical identity;
- using one physical key for conflicting object kinds;
- moving a tombstone backward from deleted.

### 28.1 Why missing is success

The desired state is absence. If the provider says the object is missing, cleanup has converged. Record `missing` separately for operational visibility but do not retry forever.

### 28.2 Shared blobs

Delete a blob object only after:

- every logical asset reference is gone;
- no parse/index/catalog record retains it;
- no active upload intent can adopt it;
- no other protected system table references it.

Logical assets may be deleted independently while the shared blob remains.

## 29. Stale Upload Cleanup

Upload intents expire according to the database clock.

A sweeper:

1. marks old pending intents expired;
2. recovers or expires stale verification claims;
3. discovers owned staging and provisional verified keys;
4. confirms no finalized logical asset references them;
5. creates staging tombstones;
6. deletes objects through the normal tombstone worker;
7. releases quota reservations;
8. marks cleanup complete;
9. later prunes terminal intent records according to retention policy.

Rejecting an upload for metadata mismatch should also queue its staging object. Never delete directly inside the request and forget the failure when storage is unavailable.

## 30. Scheduled GC

Run bounded batches on a schedule and allow manual dry-run/delete actions.

Recommended controls:

- one run per date or schedule key;
- `SKIP LOCKED` candidate selection;
- maximum candidates per run;
- configurable minimum age;
- provider readiness check;
- retry old tombstones before scanning new assets;
- stage orphan blob tombstones;
- record audit summary;
- schedule the next run even after failure.

In a multi-replica deployment, use a unique database key, advisory lock, or scheduler lease so only one replica owns a scheduled run.

## 31. API Surface

A compact resource-oriented API:

```text
POST /api/assets/upload-intents
POST /api/assets/:assetId/upload-complete
PUT  /api/assets/:assetId/upload-content

GET  /api/assets/:assetId
GET  /api/assets/:assetId/read-url
GET  /api/assets/:assetId/variants/:variant/read-url
POST /api/assets/status

POST /api/assets/:assetId/archive
POST /api/assets/:assetId/restore

POST /api/admin/assets/gc/scan
POST /api/admin/assets/gc/run
POST /api/admin/assets/uploads/cleanup
POST /api/admin/media-jobs/:jobId/retry

POST /api/media-sources/:provider/search
GET  /api/media-sources/:provider/status
```

Domain-specific endpoints may wrap intent creation for files, forms, profiles, or evidence, but all should call the same underlying intent/sealing implementation.

### 31.1 Focused mutation responses

Upload completion, retry, archive, and processing actions should return only affected assets and their variants/jobs. Avoid coupling media mutations to a global application bootstrap response.

## 32. Authorization Model

Authorize at every boundary:

### Intent creation

- actor can write target;
- target belongs to selected tenant/container;
- asset kind is supported by that field/resource;
- quota/capability allows upload.

### Completion

- intent belongs to actor or an explicitly authorized transfer agent;
- target still exists;
- current permission is rechecked;
- intent has not expired;
- reserved identity has not changed.

### Read

- user can view the logical asset's business context;
- evidence-specific subject access is checked;
- selected variant belongs to the asset;
- archived/historical access follows domain policy.

### Copy/import

- source read;
- destination write;
- licensing/feature capability;
- provenance visibility;
- no reuse of a blob already queued for deletion.

### Administration

- GC and broad stale cleanup are admin-only;
- diagnostics redact physical identities;
- manual derivative retry requires appropriate operational permission.

Signed URLs never replace application authorization. They are emitted only after authorization and expire quickly.

## 33. Security Boundaries

### 33.1 Untrusted input

Treat as untrusted:

- filename;
- MIME type;
- size;
- checksum;
- EXIF/metadata;
- media container;
- provider search results;
- upload success status;
- ETag;
- any client-selected target ID.

### 33.2 Object-store credentials

Server credentials should:

- be loaded through a secret manager;
- be scoped to one bucket and required actions;
- never enter client bundles;
- be rotated independently of asset records;
- be omitted from errors and structured logs.

### 33.3 Processing isolation

Media processors consume hostile files. Run them:

- without object-store or database credentials where possible;
- with staged bounded input/output directories;
- as an unprivileged user;
- without network access;
- with memory, CPU, disk, process, and timeout limits;
- on patched dependencies.

The Node service can stage inputs and validate outputs while a separate process/container owns native codecs.

### 33.4 Cache poisoning and content confusion

- Include checksum/revision in read URL cache keys.
- Serve explicit safe content types.
- Set `X-Content-Type-Options: nosniff` when proxying.
- Use attachment disposition for generic files.
- Never allow user filename to control object key or response headers unsafely.
- Separate public and private cache policies.

### 33.5 SSRF

Never accept an arbitrary URL for server import. Use registered provider adapters or strict egress validation with DNS/IP rechecking after redirects.

## 34. Observability

Useful metrics:

- upload intents created/completed/rejected/expired;
- direct upload versus relay usage;
- upload verification latency;
- seal bytes and hashing throughput;
- deduplication rate;
- processing queue depth by type/state;
- claim expiry and retry rate;
- derivative duration and failure code;
- bytes by tenant, kind, original, and derivative;
- signed read contracts issued;
- public/private read mix;
- GC scanned/eligible/blocked/deleted;
- tombstone retry age;
- reclaimed bytes;
- stale reservations and intents.

Logs should carry:

- request/job/run ID;
- asset ID;
- intent ID;
- variant profile;
- state transition;
- provider label;
- bounded error code;
- durations and byte counts.

Do not log signed URLs, object keys, bucket names in broad logs, filenames for sensitive uploads, or credentials.

### 34.1 Health/readiness

Storage readiness should probe:

- configuration completeness;
- endpoint reachability;
- bucket access;
- signed upload/read behavior;
- optional CDN access.

Worker readiness should report processor availability, versions, queue connectivity, and storage write capability without exposing secrets.

## 35. Failure Semantics

| Failure | Outcome |
|---|---|
| Intent authorization fails | no intent, no reservation |
| Storage upload fails | intent remains retryable until expiry |
| Completion object missing | reject or allow retry based on policy |
| Metadata mismatch | reject, tombstone staging, release reservation |
| Seal copy/hash fails | keep/recover claim, tombstone partial destination |
| DB adoption fails | no logical asset; retry or clean sealed candidate |
| Worker claim expires | another worker may retry; old worker fenced |
| Derivative write succeeds but DB update fails | retry converges on planned key |
| Public CDN unavailable | private signed read may remain available if policy permits |
| GC storage delete fails | tombstone retries; database identity remains |
| GC sees uncertain reference | block deletion |

Terminal errors should have stable codes. Human messages can evolve without breaking clients or analytics.

## 36. Validation Strategy

### 36.1 Schema invariants

Test:

- blob physical identity immutability;
- only pending-to-terminal verification;
- intent request immutability;
- monotonic intent state;
- unexpired claim cannot be stolen;
- completion requires matching verified blob and logical asset;
- ready variants require bytes/checksum;
- tombstoned blobs cannot gain references;
- blob deletion requires terminal tombstone;
- tombstones cannot move backward.

### 36.2 Signed upload tests

Against real MinIO:

- POST and/or PUT happy path;
- exact size condition;
- wrong type;
- wrong key;
- wrong checksum metadata;
- expired signature;
- browser preflight for every allowed origin;
- signed read;
- public read where applicable;
- delete and missing delete.

### 36.3 Completion tests

- idempotent repeat;
- concurrent completion claim;
- claim expiry/reclaim;
- missing object;
- wrong bytes;
- wrong type;
- client checksum mismatch;
- destination copy mismatch;
- duplicate checksum convergence;
- permission removed between intent and completion;
- reservation adoption/release;
- cleanup of duplicate sealed candidate.

### 36.4 Processing tests

- image orientation and dimensions;
- canonical WebP and placeholder hash;
- thumbnail/preview/full profile;
- corrupted and oversized images;
- audio waveform and preview;
- video poster and compatible transcode;
- unsupported codec;
- processor timeout/output limit;
- worker lease loss;
- retry backoff;
- deterministic target enforcement;
- ready output checksum and metadata.

### 36.5 Read-policy tests

- unauthorized private read denied;
- authorized signed read expires;
- public derivative uses CDN only when parent is public;
- sensitive originals never become public through variant naming;
- cached signed URL invalidates on checksum/revision;
- local tokenized content follows the same authorization contract.

### 36.6 External import tests

- provider search key stays server-side;
- only approved HTTPS download URLs;
- empty/wrong MIME rejected;
- selected bytes use normal upload path;
- attribution persists;
- hotlink URL is absent from final content fields;
- SSRF defenses for server import.

### 36.7 Garbage collection tests

- referenced asset blocked by every reference family;
- stale normalized links do not cause unsafe delete;
- active jobs block;
- fresh variants block;
- dry-run changes nothing;
- shared blob survives one logical delete;
- tombstone survives provider outage;
- missing object converges;
- raced reference blocks final transaction;
- orphan blob cleanup;
- stale intent cleanup;
- multi-replica scheduled run deduplication.

## 37. Implementation Order

1. Storage adapter and MinIO parity.
2. Blob, asset, intent, and reservation tables.
3. Signed upload and completion/sealing.
4. Private signed reads.
5. Image canonicalization and variants.
6. Media jobs with claims/leases.
7. Audio/video derivatives.
8. Explicit public/CDN policy.
9. Normalized reference projection and rebuild.
10. Tombstones and dry-run GC.
11. Scheduled deletion and stale-intent cleanup.
12. External source adapters.
13. Operational dashboards and backfills.

Do not begin with garbage collection before references and tombstones are trustworthy.

## 38. Bootstrap Checklist

### Storage

- [ ] Create private S3-compatible bucket.
- [ ] Configure endpoint, region, and scoped server credentials.
- [ ] Configure exact browser CORS.
- [ ] Create a deliberate public/CDN policy.
- [ ] Confirm staging and verified prefixes.
- [ ] Add MinIO startup and parity smoke.

### Database

- [ ] Add blob, intent, asset, variant, job, link, reservation, tombstone, and GC run tables.
- [ ] Add uniqueness and lifecycle constraints.
- [ ] Add immutable identity triggers.
- [ ] Add worker and GC indexes.
- [ ] Add forward migration and wipe/reset ordering.

### API

- [ ] Add focused intent, completion, relay, status, and read endpoints.
- [ ] Add exact target authorization.
- [ ] Add idempotency.
- [ ] Add safe error codes/redaction.
- [ ] Add admin dry-run and retry surfaces.

### Processing

- [ ] Pin Sharp/libvips and FFmpeg versions.
- [ ] Add deterministic profiles.
- [ ] Add worker claims and fencing.
- [ ] Add resource budgets.
- [ ] Validate stored output before ready state.

### Lifecycle

- [ ] Normalize all asset references.
- [ ] Add reference rebuild/audit.
- [ ] Add tombstone worker.
- [ ] Add stale intent and reservation cleanup.
- [ ] Add dry-run before scheduled delete.

## 39. Common Anti-Patterns

### Storing object URLs in business records

URLs expire and infrastructure changes. Store stable asset IDs.

### Trusting a successful browser upload

The browser and staging namespace are untrusted. Verify and seal.

### Letting clients choose object keys

This enables collision, overwrites, information leakage, and policy bypass.

### Making originals public for convenience

Public buckets erase application authorization. Publish only deliberate safe representations.

### Processing media in the completion request

It creates long, fragile requests and unclear retry behavior. Commit jobs and process asynchronously.

### Updating ready derivatives in place

It breaks cache and evidence identity. Use versioned processors and immutable outputs.

### Treating ETag as SHA-256

Multipart and provider behavior make ETags unsuitable as universal content hashes.

### Deleting database rows before objects

A storage outage then creates unreachable leaks without durable retry evidence. Tombstone first.

### Deleting objects before final reference checks

Candidate scans race with new references. Lock and recheck in the staging transaction.

### Depending only on a reference projection

Projection bugs become data loss. Keep a conservative final source scan until all references are hard foreign keys.

### Hotlinking selected provider media

Links disappear and leak provider behavior into the product. Import selected bytes into owned storage.

### Using local filesystem uploads as the only development path

This skips signing, CORS, metadata, and provider behavior. Run MinIO locally.

## 40. Definition of a Healthy Asset

A healthy ready asset has:

- one stable logical asset ID;
- one verified immutable blob;
- checksum, bytes, and MIME derived from actual stored content;
- current ownership and authorization context;
- declared provenance;
- no active upload intent claim;
- adopted quota;
- terminal original upload job;
- required derivatives either ready or explicitly failed;
- safe read policy;
- current normalized references;
- no pending deletion tombstone for its blob;
- enough metadata for clients to choose a representation without guessing.

A healthy asset pipeline can answer, with database evidence:

- who was allowed to create this asset;
- what exact bytes were verified;
- where those immutable bytes live;
- whether identical bytes were reused;
- which business records currently reference it;
- which derivatives were produced and by what processor;
- who may read each representation;
- why it is or is not eligible for deletion;
- and whether physical cleanup has actually completed.

That evidence boundary is the difference between a file-upload feature and a durable asset system.
