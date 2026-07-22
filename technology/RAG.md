# Portable RAG, Ingestion, and Retrieval Architecture

This document describes a production-oriented retrieval-augmented generation (RAG) implementation in project-neutral terms. It intentionally explains only the technical architecture: source ingestion, document parsing, canonicalization, chunking, embeddings, vector storage, hybrid retrieval, evidence selection, citations, rebuilds, and runtime controls. It does not describe the original product, its users, or its domain.

## 1. System snapshot

The implementation uses:

- PostgreSQL as the durable system of record.
- `pgvector` for text and image vectors.
- PostgreSQL full-text search for lexical retrieval.
- A Node.js API/query service for authentication, authorization, orchestration, database access, and object-storage access.
- A separate always-on Node.js compute-worker process that owns ingestion jobs and calls a local Python bridge.
- Python 3.12 for Docling, Tesseract OCR, PyTorch, Transformers, and image processing.
- Docling for layout-aware parsing of PDFs, office documents, spreadsheets, and images.
- Tesseract CLI for local OCR.
- `nomic-ai/nomic-embed-text-v1.5` for document and query text embeddings.
- `nomic-ai/nomic-embed-vision-v1.5` for image embeddings in an aligned vector space.
- Object storage for original binaries and retained parser artifacts.
- Content-addressed identifiers and immutable profile versions so results can be reproduced and safely rebuilt.

There is no hosted vector database and no external document-processing service in the active path. Parsing and embedding happen locally inside the compute-worker environment. Model files and parser artifacts are prefetched into the worker image so production jobs do not download models at runtime.

The current compute dependency pins include:

| Component | Version |
|---|---:|
| `docling-slim` | 2.111.0 |
| `docling-core` | 2.86.0 |
| `docling-ibm-models` | 3.13.3 |
| `docling-parse` | 7.8.0 |
| `transformers` | 4.57.6 |
| CPU-only PyTorch | 2.13.0 |
| CPU-only TorchVision | 0.28.0 |
| Pillow | 12.3.0 |

The local PostgreSQL development runtime currently uses `pgvector/pgvector:0.8.1-pg16`. The schema itself relies on standard PostgreSQL features plus the vector extension rather than coupling retrieval logic to that container tag.

## 2. High-level flow

```text
source created or changed
        |
        v
projection intent + desired generation
        |
        v
durable ingestion job
        |
        +--> render native structured content, or
        +--> verify bytes -> parse with native parser or Docling
                            |
                            v
                 canonical document tree
                            |
                            v
              persist nodes and retained artifacts
                            |
                            v
                structure-aware token chunking
                            |
                            v
             text embeddings + optional image embeddings
                            |
                            v
                atomically activate source revision

query text
        |
        v
query embedding
        |
        v
authorized exact pgvector search + PostgreSQL lexical search
        |
        v
reciprocal-rank fusion
        |
        v
re-authorize candidates + absolute semantic evidence policy
        |
        v
diversified, source-coherent evidence with durable citations
```

## 3. Architectural invariants

The design is built around several invariants.

### 3.1 Authorization is not similarity

Vector similarity never grants access. The query service first resolves an authorized scope. The SQL retrieval query materializes only routes that are currently active and authorized, and the selected rows are authorized again in a transaction before they can become evidence.

### 3.2 Logical sources are separate from reusable content

Two logical sources may contain byte-identical or semantically identical content. They may reuse the same canonical parse, chunk set, and embeddings, but each retains its own source revision, authorization route, display metadata, and citation locator.

Candidate identity is therefore:

```text
(logical source revision, canonical chunk)
```

It is deliberately not just the chunk ID.

### 3.3 Profiles are immutable identities

Parser, chunker, tokenizer, embedding, ranking, and evidence-policy behavior is represented by immutable, versioned profiles. A profile is identified by more than a model name or vector dimension. Its identity includes exact model revisions, tokenizer, adapter version, dimensions, distance metric, normalization, accepted modalities, and a configuration hash.

Changing behavior means installing a new profile version and performing a controlled rebuild/cutover. Existing vectors are never silently reinterpreted under a new profile.

### 3.4 Activation is atomic

A source remains on its last complete active revision while a replacement revision is being parsed, chunked, and embedded. The source pointer moves only after the new revision has all required chunks, vectors, citation mappings, and edges. Queries never see a half-built revision.

### 3.5 Evidence admission is separate from ranking

Hybrid retrieval ranking produces candidates. It does not prove relevance. After ranking, a versioned evidence policy applies absolute modality-specific cosine-distance ceilings. Lexical rank can improve ordering but cannot admit a candidate on its own.

## 4. Relational data model

The schema separates logical identity, immutable processing results, and operational state.

### 4.1 Source and revision

- `knowledge_source`: mutable logical source identity, scope, lifecycle, desired generation, active generation, and active revision pointer.
- `knowledge_source_revision`: immutable projection of one source generation. It snapshots source metadata, content identity, processing profiles, citation routing context, and state.
- `knowledge_source_edge`: immutable relationships from one source revision to another, used when a structured source composes or refers to other indexed sources.

A source update increments `desired_generation`. Jobs for older generations become stale rather than being allowed to overwrite the newer intent.

### 4.2 Canonical content

- `knowledge_content`: reusable canonical content identity, keyed by stable hashes of the normalized document.
- `knowledge_node`: immutable hierarchical nodes belonging to canonical content.
- `knowledge_chunk_set`: chunks produced from one canonical content record under one immutable chunker profile.
- `knowledge_chunk`: immutable chunk text, contextualized text, token count, semantic hashes, node boundaries, locator summary, and full-text search vector.
- `knowledge_source_chunk`: maps a source revision to a reusable chunk and stores source-specific order, role, route, citation anchor, locator, and image-embedding target.

The source-to-chunk mapping is what allows content reuse without permission reuse.

### 4.3 Embeddings

- `knowledge_embedding`: one text or image vector for a chunk under an exact embedding-profile version and exact embedding-input hash.
- Embeddings are unique by chunk, profile, modality, and input hash.
- Database triggers verify vector dimensions, active profile state, accepted modality, input hashes, and chunk eligibility.
- Input-hash indexes permit adoption of an already-computed embedding when identical canonical input appears elsewhere.

### 4.4 Jobs and artifacts

- `knowledge_projection_intent`: durable statement that a logical source should reach a particular generation and profile set.
- `knowledge_ingestion_job`: queued/claimed/retrying/terminal pipeline state.
- `knowledge_ingestion_attempt`: immutable attempt evidence and bounded usage metrics.
- Parser artifact handoff tables: durable registration and transfer state for staged parser output.
- Artifact tombstones: deferred cleanup records for objects that cannot be deleted synchronously or safely.

### 4.5 Query evidence

- Query operation record: request identity, scope hash, model/profile/policy bindings, counts, timings, and terminal state.
- Candidate-evidence record: immutable row for every authorized candidate, including ranks, distances, disposition, and fingerprints.
- Citation record: immutable citation for selected evidence, bound to the exact source revision and chunk.

Persisting all candidate dispositions makes it possible to explain why a result was selected, rejected, deduplicated, or merely ranked below the final limit.

## 5. Source admission and projection

The ingestion system accepts two broad source families:

1. Native structured records, rendered directly into the canonical document contract.
2. Blob-backed files, verified and then sent to a selected parser adapter.

The live parser adapters include:

- A native structured renderer for already-relational content.
- A lightweight local text parser for CSV, HTML, Markdown, and plain text.
- A local Docling compute adapter for PDF, DOCX, PPTX, XLSX, CSV, HTML, Markdown, plain text, BMP, JPEG, PNG, TIFF, and WebP.

The parser registry describes accepted source classes, extensions, MIME types, magic signatures, capabilities, maximum bytes, resource class, priority, adapter identity, and implementation version.

Selection uses verified characteristics rather than filename alone:

- source class must match;
- byte size must be within both policy and adapter limits;
- requested capabilities must be supported;
- MIME type, magic bytes, or extension must provide format evidence;
- external processing is denied unless an adapter, source, and policy all explicitly allow it;
- a retry is pinned to the same adapter identity, version, input fingerprint, and selection fingerprint.

The current upload/parser admission ceiling is 50,000,000 bytes. There is no explicit page-count limit. Legacy `.doc`, `.xls`, and `.ppt` files are not supported. Encrypted PDFs are rejected before Docling conversion.

## 6. PDF and document parsing

### 6.1 Docling configuration

For PDFs and supported layout-rich formats, the worker uses Docling locally with:

- OCR enabled.
- Table-structure recognition enabled.
- Page-image generation enabled.
- Picture-image generation enabled.
- Table-image generation enabled.
- Remote services disabled.
- External plugins disabled.
- CPU execution.
- Tesseract CLI OCR when available.
- Explicit normalized OCR language hints, falling back to English.

The memory-bounded production defaults are:

- 2 CPU threads.
- OCR batch size 1.
- Layout batch size 1.
- Table batch size 1.
- Internal queue size 2.
- Document timeout 1,800 seconds.

These settings trade throughput for predictable peak memory while retaining layout, OCR, tables, figures, page renders, and bounding boxes.

### 6.2 Parse output

Docling output is converted into an intermediate, versioned JSON document containing:

- verified source byte size and SHA-256;
- normalized source language and media metadata;
- ordered hierarchical nodes;
- node kind and text;
- parent-child relationships;
- stable parser item references for extracted pictures;
- structured table rows and headers;
- captions where present;
- page, slide, or sheet locators;
- normalized page bounding boxes when the source geometry is trustworthy.

The worker also exports retained artifacts:

- canonical parse JSON;
- rendered pages;
- extracted figures;
- table exports.

Artifacts are first written to request-local staging. The Node worker validates their paths, sizes, hashes, manifest, locators, and one-to-one relationships before transferring them to object storage. The handoff is registered durably before commit so a crash can be recovered without losing ownership of uncommitted objects.

### 6.3 PDF locators

PDF nodes use one-based page numbers. When Docling provides valid provenance geometry, bounding boxes are normalized with page width and height retained. Coordinate origins are converted consistently, including bottom-left to top-left conversion.

The locator is kept with both the canonical node and the source-specific chunk mapping. A citation can therefore open the exact source revision at the relevant page and optionally highlight the normalized region.

### 6.4 Office and spreadsheet locators

- Presentation content uses slide numbers. Unreliable shape geometry is intentionally omitted rather than fabricating highlights.
- Spreadsheet content uses sheet names and, when safely derivable, cell ranges and row/column bounds.
- Tables preserve stable width, headers, row order, and optional captions.

### 6.5 OCR and visual content

OCR is attempted for image/PDF inputs under the Docling pipeline. The worker records whether surviving layout cells provide confirmed OCR evidence. Visual artifacts are not forced into fake prose. A purely visual image may have a small canonical evidence marker for chunk identity while remaining ineligible for text embedding; its retained image can still receive a vision embedding.

## 7. Canonical document contract

All parsers converge on one deterministic tree. Supported canonical node kinds are:

- document;
- section;
- heading;
- paragraph;
- caption;
- list and list item;
- table;
- image;
- code;
- formula;
- field;
- method.

Nodes have stable order, optional parent, normalized text, optional structured payload, optional parser-item identity, and optional locator. The canonicalizer validates:

- bounded depth and payload size;
- parents precede children;
- stable non-zero table width;
- non-empty list payloads;
- useful textual semantics for image payloads;
- valid locators and geometry;
- well-formed Unicode;
- deterministic semantic and canonical SHA-256 hashes.

The canonical hash includes structure and citation-relevant metadata. The semantic hash captures normalized meaning used for reusable identities. Keeping both avoids conflating byte/layout identity with semantic reuse.

## 8. Chunking strategy

The chunker is structure-first, not fixed-character or naive recursive splitting.

### 8.1 Current profile

The active profile uses:

| Setting | Value |
|---|---:|
| Target chunk size | 768 model input tokens |
| Forced-split overlap | 64 content tokens |
| Maximum prepended context | 192 model input tokens |
| Maximum repeated table header | 128 model input tokens |
| Chunker input ceiling | 4,096 model input tokens |
| Underlying model ceiling | 8,192 model input tokens |
| Document title in context | Yes |
| Split policy | Structure first; overlap only for forced splits |

The 4,096-token chunk-profile ceiling is intentionally stricter than the embedding model's 8,192-token ceiling.

### 8.2 Exact tokenizer

Chunk sizing uses the exact tokenizer from the pinned text embedding model, not a character estimate and not a different tokenizer library. Token counting, truncation, and splitting are delegated through the compute bridge.

The tokenizer returns character ranges and UTF-8 byte offsets. The Node side validates that each segment is an exact slice of the source string. This prevents decode/re-encode drift, dropped whitespace, replacement characters, and offset corruption.

The document embedding prefix contributes a fixed six-token overhead. Counts include that overhead when enforcing model-input limits.

### 8.3 Structural units

The canonical tree is traversed in stable order while maintaining the active heading path.

- Headings are isolated as semantic units and update the heading path.
- Code blocks are isolated.
- Image nodes are isolated.
- Tables are split by rows, not arbitrary text offsets.
- Adjacent ordinary semantic units may be packed only when they share the same heading path and remain within the target.
- An oversized semantic unit is split by exact model tokens.
- Overlap is introduced only for those forced splits.

This avoids repeating text across normal paragraph boundaries and prevents chunks from crossing unrelated sections merely to reach a target size.

### 8.4 Contextualization

Embedding input can prepend:

```text
document title
top heading > nested heading > current heading

chunk body
```

The context is truncated to its own 192-token budget. The chunk body remains the authoritative source text; contextualization is separately stored and hashed.

### 8.5 Tables

Tables receive special treatment:

1. Preserve the optional caption.
2. Preserve a bounded header row.
3. Add data rows until the target would be exceeded.
4. Repeat caption/header context on subsequent row chunks.
5. Record the exact row range in the locator.
6. If one row alone is oversized, force-split that row with model-token overlap.

This provides useful retrieval for individual rows without losing column meaning.

### 8.6 Chunk identity

Stable chunk identities include:

- canonical document identity;
- chunker-profile identity;
- serializer version;
- semantic text hash;
- ordinal;
- node boundary identities;
- forced-split part identity;
- citation locator summary.

Chunk creation verifies that every emitted chunk is non-empty, within bounds, and still references the correct canonical source bytes.

## 9. Embedding system

### 9.1 Models and revisions

Text embeddings:

```text
model: nomic-ai/nomic-embed-text-v1.5
revision: e9b6763023c676ca8431644204f50c2b100d9aab
dimensions: 768
distance: cosine
normalization: L2
```

Image embeddings:

```text
model: nomic-ai/nomic-embed-vision-v1.5
revision: e3a725bce72db07ca4adb1d83da08903f3ee02f8
dimensions: 768
distance: cosine
normalization: L2
```

Pinned remote model code:

```text
model code: nomic-ai/nomic-bert-2048
revision: 7710840340a098cfb869c4f65e87cf2b1b70caca
```

The paired Nomic text and vision models produce aligned 768-dimensional vectors, allowing textual queries to rank textual chunks and visual chunks in the same retrieval pipeline. Text and image similarity distributions are still ranked and thresholded as separate modalities.

### 9.2 Text task prefixes

- Stored document chunks use `search_document: `.
- User queries use `search_query: `.
- Truncation is rejected rather than silently applied.

The worker performs a preflight tokenization pass and rejects any embedding input over the model ceiling. It verifies that preflight counts match the actual padded model dispatch.

### 9.3 Text pooling

The text model produces token embeddings. The worker:

1. expands the attention mask;
2. computes an attention-masked mean over token embeddings;
3. applies layer normalization;
4. L2-normalizes the result;
5. validates vector count, dimension, and finite values.

### 9.4 Image pooling

Images are fully decoded, checked against a pixel-count safety limit, converted to RGB, processed by the pinned vision processor, and passed to the vision model. The worker uses the first output token (CLS-style representation) and L2-normalizes it.

The default decoded-image ceiling is 100,000,000 pixels, protecting against decompression bombs.

### 9.5 Batching and caching

- Text embeddings are processed in batches of up to 32.
- Image embeddings are processed in batches of up to 8.
- Before computation, the stage store checks for ready embeddings with the same profile, modality, and input hash.
- Existing vectors are adopted rather than recomputed.
- Concurrent inserts are resolved idempotently by unique identities and readiness checks.

## 10. Vector and lexical storage

Vectors are stored in a PostgreSQL `vector` column. A trigger checks the dimension against the immutable embedding profile, so the column itself can support future profile dimensions without changing the base table type.

The current retrieval implementation uses exact pgvector cosine-distance search with the `<=>` operator. It intentionally has no HNSW or IVFFlat index yet. Normal relational indexes reduce the authorized candidate domain first. Approximate-nearest-neighbor indexing is deferred until corpus size makes exact search too slow and recall can be measured safely.

Each text-eligible chunk also has a generated PostgreSQL `tsvector` based on:

```sql
to_tsvector('simple', contextualized_text)
```

with a GIN index for lexical retrieval. The `simple` configuration avoids language stemming assumptions across mixed-language content.

## 11. Query and hybrid retrieval

### 11.1 Query preparation

The API/query service:

1. validates the request and scope;
2. rate-limits the operation;
3. resolves the accessible logical-source scope in a repeatable-read transaction;
4. binds the active embedding profile and evidence policy;
5. asks the private compute worker for a query embedding;
6. runs permission-filtered hybrid retrieval.

The API service does not load embedding models. Query embedding is injected through a private worker client. Tests can substitute a deterministic embedder without coupling retrieval to a particular SDK.

### 11.2 Authorized route materialization

The retrieval SQL begins with a materialized `eligible_route` relation. It includes only:

- explicitly retrievable source classes;
- current active revisions whose active generation equals desired generation;
- non-archived logical sources;
- supported citation-locator schemas and kinds;
- rows inside the resolved workspace/tenant/account scope;
- records whose underlying application object is still active;
- records allowed by the caller's current folder grants or other explicit access relationships.

Similarity search is therefore performed over already-authorized source routes. Shared canonical content does not cross an authorization boundary.

### 11.3 Semantic candidates

For each authorized source-revision/chunk pair:

- text-vector cosine distance is calculated when a ready text vector exists;
- image-vector cosine distance is calculated when a ready image vector exists and the source mapping identifies an intrinsic visual target;
- text and image candidates are ranked independently;
- a dual-modality chunk receives only its best semantic rank contribution;
- both raw modality distances are retained for later evidence admission.

The image candidate stage currently requires cosine similarity of at least 0.07, equivalent to distance at most 0.93. This is a candidate-volume floor, not the final evidence policy.

### 11.4 Lexical candidates

The lexical query has two forms:

1. Strict: `websearch_to_tsquery('simple', query)`.
2. Fallback: OR together normalized query lexemes of at least three characters.

The lexical score is:

```text
2 * strict cover-density rank + fallback cover-density rank
```

The fallback path excludes visual-only chunks.

### 11.5 Candidate pool

The retriever calculates the internal per-channel candidate limit as:

```text
clamp(requested retrieval limit * 8, 40, 200)
```

The higher-level query path currently requests:

- a retrieval pool of 25 candidates;
- no more than 6 candidates per logical source in that pool;
- final evidence top-K of 10;
- no more than 3 selected chunks per logical source.

Because 25 multiplied by 8 is 200, the semantic and lexical candidate channels can each consider up to 200 ranked authorized rows before fusion and the outer pool limit are applied.

### 11.6 Reciprocal-rank fusion

Semantic and lexical rankings are fused using reciprocal-rank fusion (RRF) with `k = 60`.

For each candidate:

```text
semantic contribution = 1 / (60 + semantic rank), if present
lexical contribution  = 1 / (60 + lexical rank), if present
fused score           = average of the contributions that are present
```

Missing channels are not treated as zero and divided by two. This prevents a strong semantic-only or lexical-only result from being mechanically halved. Final ties use immutable source revision, chunk, and source identities for deterministic ordering.

RRF is used only to order candidates. It is not an evidence threshold.

## 12. Evidence selection

After retrieval, the API service opens another repeatable-read transaction and:

1. resolves the caller's current scope again;
2. re-authorizes every retrieved source-revision/chunk pair;
3. reloads the active embedding profile and evidence policy;
4. rejects the operation if the policy/profile changed during retrieval;
5. applies the absolute evidence policy;
6. persists every candidate disposition and the selected citations.

### 12.1 Current distance ceilings

The default evidence policy uses:

- maximum text cosine distance: `0.75`;
- maximum image cosine distance: `1.00`.

These values are immutable policy data bound to the ranking version and exact embedding-profile selection generation. They should be tuned using representative corpus measurements, not silently edited in code.

### 12.2 Admission rules

- A normal textual citation requires an eligible text-vector distance within the text ceiling.
- An intrinsic visual citation requires an eligible image-vector distance within the image ceiling.
- Lexical evidence can improve rank but cannot independently admit evidence.
- Exact canonical citation duplicates inside the same source revision are collapsed, retaining the highest-ranked occurrence.

Every candidate receives one disposition:

- selected;
- above policy threshold;
- canonical duplicate;
- eligible but not selected;
- missing required semantic evidence.

### 12.3 Diversification and prompt ordering

Selection is two-pass:

1. Give each source its highest-ranked eligible citation before allowing siblings from that source.
2. Fill remaining slots in retrieval order while enforcing the per-source cap.

Admission order remains query-relevance order. Prompt assembly is then made source-coherent:

- source groups retain the order in which each source first won a slot;
- chunks inside a source are reordered by immutable source structure;
- deterministic IDs break ties.

This gives the downstream model coherent local context without sacrificing cross-source diversification.

## 13. Citation design

A citation is not just a label attached after generation. It is a durable record linking:

- query operation;
- source revision;
- chunk;
- source-specific citation route;
- locator schema and locator payload;
- prompt ordinal;
- selection ordinal;
- candidate and decision fingerprints.

Depending on source format, locators can represent:

- document page and normalized bounding box;
- slide number;
- sheet and cell/row/column range;
- table and row range;
- structured hierarchy location;
- image or note anchor.

The prompt source is bounded, hashed, and stored with its authorization key. Before final response persistence, the system verifies that authorization keys and policy/profile fences remain current. This protects against permission changes or profile cutovers during a long query.

## 14. Ingestion pipeline and reliability

The durable stage sequence is:

```text
render or parse -> chunk -> embed -> activate -> cleanup
```

Deletion uses a profile-free activate/cleanup path rather than reparsing.

### 14.1 Claims and leases

- Workers claim jobs with a default 300-second lease.
- A heartbeat normally runs at roughly one third of the lease duration.
- A control-plane response can cancel the job, declare it stale, or report a lost lease.
- Stage work receives an abort signal when ownership is lost.
- Before durable commits, stages recheck claim ownership and source generation.

### 14.2 Retries

The default retry schedule is exponential:

```text
base delay: 5 seconds
maximum delay: 15 minutes
```

Errors are classified as retry, terminal failure, or cancellation. Examples:

- transient worker/transport/database conflict: retry;
- unsupported format, encrypted input, deterministic resource ceiling, malformed canonical output: terminal failure;
- source superseded, source deleted, operator cancellation, runtime disabled: cancellation or stale completion.

Expired claims are recovered before new work is claimed. Attempt evidence retains bounded measurements even if the control plane supersedes a stage after expensive local work has already occurred.

### 14.3 Idempotency

Each stage can safely be retried:

- parse selection and parse input are fingerprinted;
- canonical content is content-addressed;
- parse artifacts have a durable handoff manifest;
- chunk sets are unique by canonical content and chunker profile;
- embeddings are unique by chunk, profile, modality, and input hash;
- activation checks generation and exact revision identity;
- concurrent adoption is accepted when the durable result is identical.

### 14.4 Superseding edits

If source generation N+1 is requested while generation N is processing:

- the older job is marked stale or receives a cancellation request;
- its expensive local process is aborted when practical;
- commit fences prevent generation N from becoming active;
- generation N+1 proceeds independently;
- the last complete active generation remains queryable until N+1 activates.

## 15. Compute-worker isolation and resource controls

The Python bridge receives staged local files or embedding payloads and returns structured JSON. It does not own authentication, database credentials, object-storage credentials, job state, or authorization.

The child-process environment is an allowlist containing only parser/model/runtime controls and filesystem/runtime variables. This prevents accidental credential inheritance, although it is explicitly not an OS-level sandbox.

Default resource controls include:

- parser/request timeout: 1,800 seconds;
- staged output ceiling: 268,435,456 bytes;
- minimum free-disk reserve: 536,870,912 bytes;
- process-tree RSS ceiling: 3,221,225,472 bytes;
- watchdog poll interval: 1 second;
- parser process-group termination on timeout or resource breach;
- 100,000,000 decoded-image pixel ceiling;
- request-local input and output roots.

Before Docling starts, the bridge releases resident text/vision embedding runtimes so parser models do not stack on top of idle embedding weights. After parsing, the bridge can rotate its generation to compact memory and start the next request from a clean Python process.

The production container:

- targets Linux AMD64;
- runs as an unprivileged user;
- uses `tini` as PID 1;
- contains pinned Python dependencies;
- contains prefetched Docling and Nomic artifacts;
- operates Transformers/Hugging Face in offline mode at runtime.

## 16. Rebuild and profile cutover

The system treats parser/chunker/embedding evolution as data migration, not an in-place edit.

A rebuild run records:

- target parser profiles;
- target chunker profile;
- target embedding profile;
- source inventory and per-item state;
- events and failures;
- the cutover decision.

A profile cutover should occur only after the replacement corpus is complete and compatible with the query runtime. Selection records have generations, so queries can bind to an exact embedding-profile generation and evidence-policy generation. Old revisions and vectors can be retired after the cutover without changing historical query evidence.

This supports:

- re-embedding without reparsing when canonical content is reusable;
- rechunking from the canonical tree under a new chunker profile;
- reparsing when parser semantics change;
- rollback by moving the selected profile generation, rather than rewriting vectors.

## 17. What is intentionally not done

- No hosted vector database.
- No cloud document parser in the active path.
- No runtime model downloads.
- No filename-only parser trust.
- No naive fixed-character chunking.
- No overlap between ordinary structural chunks.
- No silent embedding truncation.
- No permission inference from shared content or vector similarity.
- No lexical-only evidence admission.
- No partial revision activation.
- No approximate vector index yet.
- No destructive mutation of immutable chunks, vectors, candidate evidence, or citations.

## 18. Tradeoffs and tuning points

### Exact vector search

Exact pgvector search is simple and recall-safe but will eventually become the dominant query cost. Add HNSW or IVFFlat only after measuring corpus size, latency, filter selectivity, and recall on representative queries. Authorization filters and profile filters must remain correct under any ANN plan.

### Chunk size

The 768-token target favors section/table coherence over very fine-grained retrieval. If answer quality shows chunks are too broad, install a new chunker profile and compare retrieval using a rebuild rather than editing the profile in place.

### OCR throughput

One-page batches and two CPU threads limit peak memory but reduce throughput. Scale worker replicas before increasing per-process concurrency unless memory headroom is demonstrated with large OCR-heavy documents.

### Evidence thresholds

The text ceiling of 0.75 and image ceiling of 1.00 are policy defaults, not universal truths. Track distance distributions for selected, rejected, and user-judged results. Threshold changes should produce a new immutable policy version.

### Multilingual lexical search

The PostgreSQL `simple` dictionary is predictable for mixed languages but does not stem. Semantic retrieval handles much of the multilingual burden. Language-specific lexical indexes could be introduced later if corpus metadata and query language detection are reliable.

### Visual retrieval

Aligned image embeddings allow text-to-image retrieval, but the wide image evidence ceiling should be calibrated with real visual queries. Keep modality-specific rank and raw distance visible so image behavior can be tuned without disturbing text retrieval.

## 19. Portable implementation checklist

To reproduce this architecture in another project:

1. Install PostgreSQL and `pgvector`.
2. Model logical sources separately from immutable revisions and reusable canonical content.
3. Define a deterministic canonical document tree with citation locators.
4. Add native projectors for relational sources.
5. Add a parser adapter registry and a local Docling adapter for blob-backed documents.
6. Verify source bytes, format evidence, byte ceilings, and encrypted-document policy before parsing.
7. Persist large retained artifacts in object storage with a durable handoff protocol.
8. Implement structure-aware chunks using the exact embedding-model tokenizer.
9. Version parser, chunker, tokenizer, embedding, ranking, and evidence profiles.
10. Pin model weights and remote model code by immutable revision.
11. Prefetch models into the compute image and run offline in production.
12. Store text and image vectors with modality and input hashes.
13. Build PostgreSQL full-text search over contextualized chunk text.
14. Resolve authorization before vector search and re-authorize before evidence selection.
15. Fuse semantic and lexical ranks with versioned RRF.
16. Apply a separate absolute semantic-distance evidence policy.
17. Diversify final evidence by logical source, then order siblings by source structure.
18. Persist candidate dispositions and exact citations for auditability.
19. Use durable jobs, leases, heartbeats, retries, generation fences, and atomic activation.
20. Add rebuild and profile-cutover records before changing model or chunking behavior.
21. Add process-tree time, memory, disk, output-size, and image-decompression controls.
22. Benchmark exact retrieval before adding ANN indexes.

## 20. Recommended validation suite

A portable test suite should cover:

- deterministic canonical hashes and node IDs;
- PDF page and bounding-box locators;
- slide and sheet locators;
- table row splitting and repeated headers;
- tokenizer byte-preserving forced splits;
- chunk token ceilings and overlap bounds;
- embedding model/revision/configuration mismatch rejection;
- vector dimensions and normalization;
- text and image batch idempotency;
- content and embedding adoption for duplicate bytes;
- authorization isolation when content is shared;
- active-revision and generation fences;
- exact pgvector distance ordering;
- strict and fallback lexical scoring;
- RRF behavior for semantic-only, lexical-only, and dual-channel candidates;
- modality-specific evidence thresholds;
- canonical citation deduplication;
- source diversification and source-coherent prompt order;
- permission removal during a running query;
- policy/profile cutover during a running query;
- parser timeout, memory ceiling, disk reserve, and output ceiling;
- worker death, lost leases, stale claims, and retry recovery;
- atomic activation and rollback;
- artifact handoff recovery and deferred garbage collection;
- rebuild/cutover and rollback between profile generations.

The essential principle is that parsing, chunking, embedding, authorization, ranking, evidence admission, and citation are separate, versioned boundaries. That separation makes the system reproducible, permission-safe, observable, and replaceable one layer at a time.
