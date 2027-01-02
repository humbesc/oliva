# Low-Level Design

Status: initial implementation contract for v1. UI layout and visual interaction details remain open for the UI design work. Values called out as validation gates must be tested against the pinned dependency versions before implementation relies on them. External sources were checked on 2026-12-29.

This document refines [HLD.md](./HLD.md). It records concrete defaults for matching, persistence, IPC, recommendations, and export. The application owns these policies; library defaults are not treated as product behavior. Where the detailed schema below differs from the conceptual HLD schema, this LLD is authoritative for v1.

## 1. Dependency Evidence and Validation Gates

The following projects are the implementation references named by the HLD:

| Project | Use in Oliva | Design consequence |
| --- | --- | --- |
| [`lbug`](https://github.com/LadybugDB/ladybug-rust) / [Ladybug docs](https://docs.ladybugdb.com/) | Embedded graph database | The Rust crate is the database access path. Pin a tested version and compile a small open/create/transaction/query/close spike before settling on APIs. Its current docs.rs latest build is failing, so use the crate examples and matching upstream docs as well as published API docs. |
| [`biblatex`](https://github.com/typst/biblatex) | BibTeX import and serialization | Evaluate as the primary parser/writer: typed entry/person handling, BibTeX serialization, and chunk-aware normal/verbatim/math values. Oliva still owns cite-key policy and OpenAlex-to-entry mapping. |
| [`sonorahq/gpui`](https://github.com/sonorahq/gpui) | Native UI framework and layer effects | Pin an exact revision. Treat the fork's layer filters and examples as optional presentation features, not core graph or PDF dependencies. |
| [`ModernRelay/omnigraph-studio`](https://github.com/ModernRelay/omnigraph-studio) | GPUI graph-canvas patterns | Reuse patterns, not code by assumption. Confirm code-level license obligations before copying or adapting implementation. |
| [ElyOffice](https://github.com/ELY-Open-Source/ElyOffice) | MuPDF worker-process precedent | Use its process boundary as a reference; Oliva's protocol and worker lifecycle are specified here and are not assumed wire-compatible. |
| [MuPDF C API](https://mupdf.readthedocs.io/en/1.28.6/reference/c/fitz/api-overview.html) | PDF rendering, text extraction, annotations | `fz_context` is not thread-safe. A worker process owns its context and serializes operations using it. |
| [Ladybug FTS](https://docs.ladybugdb.com/extensions/full-text-search/) | Paper title/abstract search | FTS is an extension with explicit create/query calls; it is not an implicit index. |
| [Ladybug vector extension](https://docs.ladybugdb.com/extensions/vector/) | Optional semantic retrieval | HNSW is an extension for node-table float-array properties. Phase 2 only; the app must work without it. |
| [`all-MiniLM-L6-v2`](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) | Local text embeddings | Candidate compact model matching the existing 384-dimensional schema; run inference on-device and pin the exact model revision and artifact hashes before release. |
| [OpenAlex API](https://openalex.org/rest-api) | Bibliographic metadata and citation data | Use selected response fields, bounded cursor paging, a polite request rate, and response rate-limit headers. |
| [`notify`](https://docs.rs/notify/latest/notify/) | Linux filesystem events | Events are hints, not a durable change log. Reconcile by scanning on startup and after watcher errors/overflow. |
| [`rstar`](https://docs.rs/rstar/latest/rstar/struct.RTree.html) | Canvas spatial index | Bulk-load on initial graph creation; incrementally insert/remove on graph deltas. |
| [Tesseract](https://tesseract-ocr.github.io/tessdoc/) | Optional OCR | OCR is deferred. If added, it is invoked from the isolated PDF worker and requires separately installed traineddata. |
| [`rmp-serde`](https://docs.rs/rmp-serde/latest/rmp_serde/) | IPC control-message encoding | MessagePack encodes control messages only; image bytes are a bounded raw payload, not a large serialized array. |
| [Tokio `spawn_blocking`](https://docs.rs/tokio/latest/tokio/task/fn.spawn_blocking.html) | Bounded blocking operations | Do not put CPU-heavy or non-cancellable graph layout work on the async executor thread. Bound concurrent blocking work. |

### Required dependency spikes

Before Phase 1 is considered complete:

1. Pin `lbug`, open a fresh database, create the schema, execute a parameterized query, commit a transaction, close and reopen the file, and test the exact Rust result/value types used by Oliva.
2. Confirm from the pinned Ladybug release that the FTS and vector extensions are available for the Linux target and determine how the Rust binding installs/loads them.
3. Benchmark the pinned local embedding model on CPU for install size, inference latency, and retrieval quality on representative Oliva papers before enabling semantic search by default.
4. Build and run the pinned GPUI fork on the target Linux session type(s), including texture upload and destruction for page images.
5. Build MuPDF from the chosen source/package and verify the required stable C APIs against its pinned version.

If a spike fails, update this design before introducing a fallback or changing dependency boundaries.

## 2. Ownership and Execution Model

* `app-ui` owns transient interaction state only: camera, selection, open document, scroll position, visible page requests, and rendered textures.
* `core-engine` is the sole owner of the `.lbdb` handle and all graph writes. A single command queue serializes transactions and enforces library-wide cite-key uniqueness.
* Network requests, database queries, filesystem reconciliation, BibTeX generation, and graph calculations never run on the GPUI event/render thread.
* Tokio drives asynchronous I/O. CPU-bound layout and recommendation calculations use a bounded blocking executor (or a dedicated compute pool), not a long-running future on a single-thread runtime.
* `pdf-worker` owns the MuPDF context and document handles. Requests that touch a context/document are serialized in that process.
* Work crossing process/thread boundaries uses owned DTOs. No database, GPUI, or MuPDF pointers cross a boundary.
* Every command has a request ID and ends in one explicit success or error event. Errors are reported with operation context; no “empty success” fallback is allowed.

## 3. Schema, Migration, and Query Contracts

### 3.1 Schema conventions

* IDs are canonical OpenAlex short IDs (`W…`, `A…`) when supplied by OpenAlex; local entity IDs are UUIDv7 strings. DOI values are stored lower-case without a `https://doi.org/` prefix.
* Node-table primary keys provide identity. Ladybug documents an automatically created primary-key hash index; do not assume arbitrary secondary uniqueness constraints exist.
* `Paper.status` is reading state only: `to_read`, `read`, or `archived`. `recommended` is derived, and PDF matching review is represented separately.
* `cite_key` uniqueness is an application invariant enforced by the single serialized write path and verified before every assignment or rename.
* Optional data is nullable. Empty strings are not used to mean “unknown.”
* `schema_version` lives in a singleton `OlivaMeta` node. Migrations run serially before the database is exposed to the rest of the application. A failed migration stops startup and preserves the original database for recovery.

### 3.2 v1 logical tables

The following extends the HLD schema where needed to preserve one paper's reading state separately from PDF attachment state, support identical files at multiple paths, and make notes ordered/restorable.

```cypher
CREATE NODE TABLE OlivaMeta(
  id STRING PRIMARY KEY,
  schema_version INT64,
  app_version STRING
);

CREATE NODE TABLE Paper(
  id STRING PRIMARY KEY,
  cite_key STRING,
  doi STRING,
  arxiv_id STRING,
  title STRING,
  year INT64,
  abstract STRING,
  venue STRING,
  entry_type STRING,
  status STRING,
  metadata_updated_at INT64,
  citations_last_checked_at INT64,
  embedding FLOAT[384]
);

CREATE NODE TABLE Author(
  id STRING PRIMARY KEY,
  name STRING,
  cite_name STRING,
  is_corporate BOOL
);

CREATE NODE TABLE Project(
  id STRING PRIMARY KEY,
  name STRING,
  watch_dir STRING,
  export_dir STRING,
  auto_export BOOL,
  last_exported_at INT64,
  recommendation_generation INT64,
  recommendation_computed_generation INT64
);

CREATE NODE TABLE Note(
  id STRING PRIMARY KEY,
  page INT64,
  ordinal INT64,
  quote STRING,
  rects_json STRING,
  markdown STRING,
  created_at INT64,
  updated_at INT64
);

CREATE NODE TABLE PdfAsset(
  id STRING PRIMARY KEY,
  sha256 STRING,
  byte_len INT64,
  page_count INT64,
  extracted_doi STRING,
  extracted_arxiv_id STRING
);

CREATE NODE TABLE PdfLocation(
  id STRING PRIMARY KEY,
  path STRING,
  project_id STRING,
  observed_size INT64,
  observed_mtime INT64,
  availability STRING
);

CREATE NODE TABLE PdfMatchReview(
  id STRING PRIMARY KEY,
  status STRING,
  top_score DOUBLE,
  reason_code STRING,
  matcher_version STRING,
  remote_candidates_json STRING,
  created_at INT64,
  resolved_at INT64
);

CREATE REL TABLE CITES(FROM Paper TO Paper);
CREATE REL TABLE WRITTEN_BY(FROM Paper TO Author, position INT64);
CREATE REL TABLE HAS_NOTE(FROM Paper TO Note);
CREATE REL TABLE IN_PROJECT(FROM Paper TO Project);
CREATE REL TABLE HAS_PDF(FROM Paper TO PdfAsset);
CREATE REL TABLE CONTAINS_ASSET(FROM PdfLocation TO PdfAsset);
CREATE REL TABLE REVIEW_FOR(FROM PdfMatchReview TO PdfAsset);
CREATE REL TABLE PROPOSES_PAPER(FROM PdfMatchReview TO Paper, score DOUBLE, evidence STRING);
```

`CITES` means “source paper cites target paper.” A stored edge records known metadata, not whether the target is read. Citation provenance is represented by the source query/cache record, not by duplicating citation edges.

`PdfAsset.id` is the lowercase SHA-256 digest. `PdfLocation.id` is a stable hash of the normalized absolute path. One asset may have many locations and may be attached to more than one paper; duplicate bytes never merge paper identities. A location becoming unavailable does not delete its paper, asset, notes, or graph edges.

For a greenfield migration the DDL above is authoritative. The exact DDL and transaction API must pass the dependency spike; if Ladybug does not support the declared relationship properties or property types as written, revise the schema rather than silently dropping fields.

### 3.3 Indexes

Primary-key indexes are created by the table DDL. FTS is created after installing/loading the extension, in a separate call as required by Ladybug:

```cypher
CALL CREATE_FTS_INDEX(
  'Paper',
  'paper_title_abstract',
  ['title', 'abstract'],
  stemmer := 'english'
);
```

FTS queries use Ladybug's BM25-backed `QUERY_FTS_INDEX` and always return bounded results, ordered by score descending and paper ID ascending for tie stability. The title and abstract are indexed together; DOI and cite-key lookup use exact ID/property scans until a tested secondary-index API is established.

Optional semantic search:

```cypher
CALL CREATE_VECTOR_INDEX(
  'Paper',
  'paper_embedding',
  'embedding',
  metric := 'cosine'
);
```

### 3.3.1 Local embedding contract (Phase 2)

Semantic search is local inference, not a hosted API:

* The default model candidate is `sentence-transformers/all-MiniLM-L6-v2`, which emits 384-dimensional vectors and matches `Paper.embedding`. It has about 22.7M parameters and is intended for sentence/short-paragraph similarity. Pin a specific revision and verify the model license and artifact hashes before shipping or downloading it.
* Inference runs on CPU in `core-engine` (or its bounded compute pool), never on the GPUI thread. No title, abstract, highlight, or search query is sent to a remote embedding service. OpenAlex metadata retrieval remains a separate, explicit network feature.
* Store model artifacts under `$XDG_DATA_HOME/oliva/models/<model-id>/<revision>/` (default `~/.local/share/oliva/models/...`). Install/download the pinned artifact only when the user enables semantic search; validate its hashes before loading. Once installed, embedding and search work offline.
* Persist `embedding_model_id`, `embedding_model_revision`, and `embedding_model_hash` in `OlivaMeta`. Changing any of these invalidates paper embeddings and rebuilds the HNSW index. Missing model files or the vector extension disable semantic search with a visible status; lexical and graph recommendations remain available.
* Build a paper representation from title plus abstract. Tokenize with the pinned model tokenizer; cap the title at 32 word pieces and split the abstract into 192-word-piece chunks with 32-word-piece overlap. Prepend the title to each chunk so the combined input stays within the model's 256-word-piece limit. Mean the resulting chunk vectors, then L2-normalize the final 384-vector. A paper with no abstract is embedded from its title; papers without a usable title have no vector.
* Encode a user's search query locally with the same tokenizer/model and L2 normalization. Use cosine distance in HNSW. Model/tokenizer/revision changes require a full re-embed; never compare vectors from different model revisions.

FTS/vector extension availability is a startup capability check, not a reason to prevent ordinary library use.

### 3.4 Parameterized query templates

All user values are bound parameters. Table/index names are static application constants and never interpolated from user input.

Load project papers and their direct citations:

```cypher
MATCH (p:Paper)-[:IN_PROJECT]->(project:Project {id: $project_id})
OPTIONAL MATCH (p)-[:CITES]->(cited:Paper)
RETURN DISTINCT p, cited
ORDER BY p.id, cited.id
LIMIT $row_limit;
```

Load a one-hop neighborhood around a center paper, restricted to project members plus direct neighbors:

```cypher
MATCH (center:Paper {id: $center_id})
OPTIONAL MATCH (center)-[:CITES]->(out:Paper)
OPTIONAL MATCH (inbound:Paper)-[:CITES]->(center)
RETURN DISTINCT center, out, inbound
ORDER BY center.id, out.id, inbound.id
LIMIT $row_limit;
```

Two-hop expansion uses the same directed traversal for a second hop, deduplicates with `DISTINCT`, excludes the center from the result, and applies a hard row limit before converting results to view DTOs.

Project-scoped candidates:

```cypher
MATCH (p:Paper)-[:IN_PROJECT]->(:Project {id: $project_id})
WHERE p.status <> 'read' AND p.status <> 'archived'
RETURN p
ORDER BY p.year DESC, p.id
LIMIT $limit;
```

Bibliographic coupling count for candidates that cite papers in the project's read set:

```cypher
MATCH (candidate:Paper)-[:IN_PROJECT]->(:Project {id: $project_id})
WHERE candidate.status = 'to_read'
MATCH (candidate)-[:CITES]->(read:Paper)-[:IN_PROJECT]->(:Project {id: $project_id})
WHERE read.status = 'read'
RETURN candidate.id AS paper_id, count(DISTINCT read.id) AS coupling
ORDER BY coupling DESC, paper_id
LIMIT $limit;
```

Co-citation count for candidates and read papers cited together by the same read project papers:

```cypher
MATCH (source:Paper)-[:IN_PROJECT]->(:Project {id: $project_id})
WHERE source.status = 'read'
MATCH (source)-[:CITES]->(candidate:Paper)
MATCH (source)-[:CITES]->(read:Paper)
WHERE read.status = 'read' AND candidate.id <> read.id
RETURN candidate.id AS paper_id, count(DISTINCT source.id) AS co_citation
ORDER BY co_citation DESC, paper_id
LIMIT $limit;
```

These are query-shape contracts, not proof of syntax compatibility with a particular `lbug` release. Query tests against the pinned engine are a Phase 1 gate.

## 4. PDF Matching and Watched Folders

### 4.1 File observation and deduplication

* Each configured directory is watched non-recursively by default; recursion is an explicit project setting. The global inbox is also non-recursive.
* On startup, enumerate configured directories and reconcile every regular `.pdf` file. A watcher event only queues a path for inspection; correctness comes from reconciliation.
* Wait 1 second after the last event for a path, then sample `(size, mtime)` twice at least 250 ms apart. Both samples must match before opening and hashing the file. If the file is locked, unreadable, or changes during hashing, retry after 1, 2, and 4 seconds, then emit a visible failure for that path.
* `notify` errors, inotify queue overflow, watcher restart, and directory replacement trigger a full reconciliation scan. Deleted/moved-away paths are marked unavailable; a move into a watched directory is treated as a new path and deduplicated by SHA-256.
* Never move or rename a user-owned file. A content hash reuses `PdfAsset`; a new path creates/updates `PdfLocation`.
* Only regular files under explicitly configured directories are considered. Symlinks are not followed. Paths are normalized and checked to remain under the configured root.

### 4.2 Identifier normalization and extraction

* DOI normalization removes a leading `doi:`, `https://doi.org/`, or `http://dx.doi.org/`, trims whitespace and surrounding punctuation, percent-decodes once, and lowercases the result. DOI candidates must match `10.<4-9 digits>/<non-whitespace suffix>`; the normalized value is then compared exactly.
* arXiv normalization strips `arXiv:` and URL prefixes, removes version suffixes (`vN`), and compares the canonical ID exactly.
* OpenAlex IDs are canonicalized to their short form and compared exactly.
* PDF Info and XMP identifiers are extracted by MuPDF. First-page text and, if needed, page two are parsed for DOI/arXiv identifiers. Text after a detected `References`, `Bibliography`, or `Works Cited` heading is excluded. A DOI occurrence whose preceding 64 characters end in a citation lead-in (`see`, `cf.`, `e.g.`, `et al.`) is excluded from body-text evidence.
* An identifier found only in a reference-list entry is never treated as the document's own identity. Metadata/filename evidence is not subject to this reference-section filter.
* Filename matching recognizes delimited exact tokens for DOI, OpenAlex, or arXiv IDs. It does not infer an ID from an arbitrary numeric filename.

### 4.3 Confidence and decision rules

Matching starts against `Paper` records already stored in local `lbug`; this step makes no network request. OpenAlex is queried only if the decision flow below reaches the fallback step.

Evidence scores:

| Evidence | Score |
| --- | ---: |
| Exact normalized DOI in PDF Info/XMP | 100 |
| Exact DOI or arXiv ID in non-reference first-two-page text | 98 |
| Exact DOI, OpenAlex ID, or arXiv ID as a filename token | 96 |
| Fuzzy title/year/first-author evidence | `70 × title_similarity + 15 × year_match + 15 × first_author_match` |

`title_similarity` is token-set Jaccard over lowercase Unicode-normalized title tokens after punctuation removal; it is in `[0,1]`. Fuzzy scoring is considered only when title similarity is at least `0.80`. `year_match` is `1` only for an exact year match; `first_author_match` is `1` only when normalized family-name tokens match.

Fuzzy-match policy, used for both local and OpenAlex candidates:

| Policy | Rule |
| --- | --- |
| `FUZZY_REVIEW_THRESHOLD` | `70` |
| `FUZZY_AUTO_ATTACH_THRESHOLD` | `85` |
| `AUTO_ATTACH_MARGIN` | `10` points |
| Auto-attach | Top candidate meets the auto-attach threshold and leads the next candidate meeting the review threshold by at least the margin. If there is no runner-up meeting the review threshold, the margin requirement is satisfied. |
| Ask for review | At least one candidate meets the review threshold, but the auto-attach conditions are not met. |
| Ignore | No candidate meets the review threshold; do not surface a suggestion. |

Decision flow, in order:

Every automatic attachment or user-confirmed attachment creates `HAS_PDF`. If the `PdfLocation` belongs to a project, also ensure the paper is linked to that project with `IN_PROJECT`. Attachment never changes `Paper.status`.

1. **Resolve exact local identifiers.** If exact signals conflict (for example, XMP points to paper A while page text points to paper B), or an exact signal matches multiple local papers, set `needs_review` and stop. If exact signals consistently identify one local paper, attach it, record `auto_attached`, and stop. If no exact signal identifies a local paper, continue.
2. **Score local fuzzy candidates.** Apply the fuzzy-match policy. If it says auto-attach, attach the paper and record `auto_attached`. If it says ask for review, create `needs_review` and stop. If it says ignore, continue to step 3.
3. **Search OpenAlex.** If local matching produced no suggestion and a title was extracted, send the title and any available year/first-author name in one OpenAlex request, capped at 10 results. Do not send the PDF, page text, DOI, highlights, or notes. Use OpenAlex `relevance_score` only to order results within that query; it is not match confidence. Score returned candidates with Oliva's fuzzy formula and apply the same fuzzy-match policy. For auto-attach, upsert the remote `Paper`, apply the attachment invariant, and record `auto_attached`. For review, store bounded metadata snapshots in `remote_candidates_json`; do not insert remote candidates as `Paper` nodes yet. If no title was extracted, skip the request.
4. **Optional Zotero recognition fallback.** If OpenAlex succeeds but produces no candidate meeting the review threshold, or is skipped because no title is available, try Zotero recognition only when the user has explicitly enabled the external-recognition option and page text was extracted. Send only the first pages' extracted text required by the supported service; never send the PDF bytes. Disclose that text leaves the device before enabling the option. Treat returned metadata as suggestions requiring user confirmation; do not auto-attach based solely on Zotero's opaque recognition result. Store reviewed candidates in `remote_candidates_json` with a provider label. Implement this fallback only after verifying a supported endpoint, its request/response contract, and its terms; do not reverse-engineer a private endpoint. If OpenAlex fails, surface `lookup_failed` and do not silently chain another external service.
5. **Resolve review and terminal states.** On user confirmation, upsert the remote `Paper` if needed, apply the attachment invariant, and record `confirmed`. Manual rejection records `rejected` and suppresses that `(asset, paper)` suggestion until the asset hash or paper identifiers change. If local and remote providers produce no candidate meeting the review threshold, record `no_match`. If an external request fails after retries, record `lookup_failed`, surface the error, and preserve the PDF for retry.

`PdfMatchReview.status` is one of `needs_review`, `auto_attached`, `no_match`, `lookup_failed`, `confirmed`, or `rejected`; it must not change `Paper.status`. Each matching attempt gets a new review ID and records the matcher version so changed rules can be distinguished from a user's prior rejection.

### 4.4 Zotero workflow reference and integration boundary

Zotero's [PDF workflow](https://www.zotero.org/support/retrieve_pdf_metadata) is a useful UX precedent: a successful lookup creates a parent bibliographic item and attaches the PDF; an unsuccessful lookup leaves the PDF standalone, and users can create a parent item later using an identifier or manual entry. Oliva follows the safe part of this flow: `no_match` preserves the `PdfAsset` and `PdfLocation` without a `HAS_PDF` edge, and the user can later ingest a paper by DOI/OpenAlex ID or BibTeX and attach the file.

Zotero documents that its automatic PDF-recognition service sends the first few pages of PDF text to its web service. Reserve it as an optional fallback, disabled by default, for users who enable external recognition after local/OpenAlex matching fails. Show a disclosure before enabling it. Its result is a review suggestion, not an automatic attachment. The supported endpoint and terms must be validated before implementation; until then, Oliva uses local extraction and the metadata-only OpenAlex fallback.

Use BibTeX/BibLaTeX file import and export as the supported Zotero interchange path. Do not write directly to Zotero's local SQLite database; Zotero documents [direct access](https://www.zotero.org/support/dev/client_coding/direct_sqlite_database_access) as read-only. A future online Zotero-library integration would be an optional feature using its [Web API](https://www.zotero.org/support/dev/web_api/v3/basics); accessing private libraries requires a user API key, so it is not a dependency of the local-first core. Zotero's [application source](https://github.com/zotero/zotero/blob/main/COPYING) is AGPLv3, compatible with Oliva's stated license, but its JavaScript client and remote recognition service are not drop-in Rust components.

## 5. OpenAlex Requests and Cache

### 5.1 Request construction and bounds

* Canonical cache key: SHA-256 of uppercase HTTP method + canonical path + sorted, percent-encoded query parameters excluding credentials. Cache entries never include an API key or email address.
* Request only fields used by the app (`id`, `doi`, `title`, `publication_year`, `publication_date`, `type`, `authorships`, `primary_location`, `biblio`, `referenced_works`, `abstract_inverted_index`, OA location fields, and `relevance_score` for searches).
* Use `per-page=100` and cursor paging. A single user-triggered search is capped at 5 pages/500 results. Graph ingestion is one hop; citation/reference IDs beyond the cap remain unhydrated frontier items and may be fetched on demand.
* Store the normalized API response and fetched time; cache writes use temp-file plus rename. HTTP 304 refreshes the cache timestamp without replacing the body.

### 5.2 Cache locations and TTL

* Durable canonical paper metadata, backward-reference edges, and known citation edges live in `lbug`.
* HTTP response cache lives under `$XDG_CACHE_HOME/oliva/openalex/v1/` (default `~/.cache/oliva/openalex/v1/`), partitioned by the first two hex characters of the cache key and named `<sha256>.json`.
* Unread/frontier metadata TTL: 7 days. Forward-citation listing TTL: 30 days. Search result TTL: 24 hours. A user-requested refresh bypasses freshness once, but still respects rate limits.
* `citations_last_checked_at` is updated only after a successful, fully consumed bounded citation refresh. Partial pagination does not make the frontier appear fresh.
* Read-paper metadata/reference lists are not discarded when their HTTP TTL expires. Explicit refresh may update corrected metadata or edges; deletes/corrections from the provider are applied only when a successful complete response establishes them.

### 5.3 Rate limiting and retry

* Use one in-flight OpenAlex request at a time and a minimum 100 ms inter-request delay. Treat this as a conservative client limit, not a claim about the service's guaranteed quota.
* Observe `Retry-After` and published rate-limit headers when present. On `429`, use `Retry-After`, otherwise exponential backoff from 1 second capped at 60 seconds. On `5xx` and connect/read timeouts, retry at most 3 times with full jitter and the same cap.
* Do not automatically retry other `4xx` responses. A `401`/`403`, malformed payload, exhausted retry, or exhausted pagination is surfaced with endpoint context and leaves the prior cache/database data intact.
* Cancel queued requests when their initiating project/view is gone; finish or explicitly cancel the in-flight request before mutating shared cache state.

## 6. BibTeX Generation

### 6.1 Cite-key stability

Generated key format is `<author><year><titleword>`, ASCII lowercase, with all separators removed.

1. Pick the first author in OpenAlex authorship order. For a person, use an explicit `Family, Given` family portion if available; otherwise use the final name token plus immediately preceding lowercase particles from `de`, `del`, `della`, `der`, `di`, `du`, `van`, `von`, `la`, `le`, `da`, `dos`, `bin`, or `al`. For a corporate author, use its complete normalized name as the author component. If author data is unavailable, use `anon`.
2. Normalize with Unicode NFKD, remove combining marks, lowercase, and keep ASCII letters/digits only. Apply explicit transliterations `æ→ae`, `œ→oe`, `ø→o`, `ł→l`, `đ→d`, `ð→d`, `þ→th`, and `ß→ss`; drop remaining non-ASCII code points.
3. The title component is the first normalized token not in this fixed stop-word set: `a an and as at by for from in into nor of on or over per the to with via`. If there is no token, use `work`.
4. The year is the four-digit publication year or `nd`.
5. The first assigned key is persisted and immutable across exports. A library-wide collision appends alphabetic suffixes `a` through `z`, then `aa`, `ab`, and so on, to the newly assigned paper's base key. Existing keys never change. User rename is explicit and runs the same uniqueness check.
6. Imported BibTeX keys are retained when unique; a collision is reported for user resolution and is not silently renamed.

### 6.2 OpenAlex-to-BibTeX mapping

| OpenAlex classification | BibTeX entry | Venue/fields |
| --- | --- | --- |
| `article`, `review`, `editorial`, `letter` | `@article` | `journal` from primary source display name when source type is journal |
| `proceedings-article` | `@inproceedings` | `booktitle` from proceedings/conference source |
| `book-chapter` | `@incollection` | `booktitle` from the book/source; publisher when available |
| `book` | `@book` | Publisher when available |
| `dissertation` | `@phdthesis` only when degree is identified as doctoral; otherwise `@thesis` | School/publisher only when known |
| `preprint` or unknown type | `@misc` | Do not guess journal/booktitle |

Only emit a field when its source value is present. Authors preserve OpenAlex authorship order and are joined with `and`; corporate names are wrapped in an extra brace group. `biblio.volume`, `issue`, `first_page`, and `last_page` map to `volume`, `number`, and `pages`; a page range is joined with `--` after trimming. A full `publication_date` maps to the three-letter BibTeX `month`; year-only records omit month. DOI is emitted without URL prefix; URL prefers the DOI URL, then the OpenAlex landing-page URL.

Emit `eprint`, `archivePrefix = {arXiv}`, and `primaryClass` only when an arXiv identifier and category are actually available. Do not infer an arXiv category from title or venue.

### 6.3 Escaping and casing

* Generated OpenAlex values are treated as plain Unicode text, not trusted LaTeX. Escape `\`, `&`, `%`, `$`, `#`, `_`, `{`, `}`, `~`, and `^` with standard text-mode LaTeX representations.
* For titles, wrap the complete escaped title in an additional brace group (`title = {{...}}`) to preserve mixed-case acronyms without a brittle acronym detector.
* Imported BibTeX values are parsed separately. Existing balanced brace groups, recognized control sequences, and `$...$` math segments are preserved; plain text outside those spans is escaped. Unbalanced braces or unterminated math/control sequences are reported as an import error, not rewritten approximately.
* Never concatenate raw author/title values into a BibTeX entry. All fields pass through the field-type-specific formatter and a parser round-trip test.

### 6.4 BibTeX library choice

Use [`biblatex`](https://crates.io/crates/biblatex) (current researched release `0.12.0`, MIT OR Apache-2.0) as the first library to validate for BibTeX parsing and output. It provides `Bibliography::parse`, typed entry/person accessors, and `Entry`/`Bibliography::to_bibtex_string`; its `Chunk` model distinguishes normal text, protected/verbatim text, and math. Construct entries from Oliva's already-normalized fields and use the library's serializer instead of hand-building entry syntax.

The library does not replace Oliva's deterministic cite-key assignment, OpenAlex type/venue mapping, or field-selection policy. Before adoption, test exact output and parse-round-trip behavior for LaTeX special characters, nested braces, mixed-case title protection, math chunks, corporate authors, and arXiv fields. Keep the escaping rules above only where the crate's typed chunk/writer behavior does not provide the required invariant.

[`bibtex-parser`](https://crates.io/crates/bibtex-parser) (`0.4.0`, MIT OR Apache-2.0) is an alternative if retaining source comments, formatting, diagnostics, and low-churn edits to imported `.bib` files becomes important. It is a newer, less-established option; Oliva's v1 import/export does not require source-preserving edits, so prefer validating `biblatex` first. The Better BibTeX Rust parser is specialized for parsing and currently requires Rust 1.99; it is not the first choice for Oliva's generator.

## 7. Recommendation Engine and Graph Layout

### 7.1 Candidate set and scores

Candidate set is the union of: unread project members in the 1-hop citation frontier of read project papers, unread works citing those read papers when available, and unread papers reached by PPR in the bounded 2-hop project subgraph. Exclude `read` and `archived` papers. Semantic candidates are Phase 2 only.

PPR uses row-normalized outgoing citation edges, restart probability `0.15` (propagation damping `0.85`), at most 50 iterations, and convergence when L1 delta is below `1e-6`. Dangling-node probability is returned to the restart distribution over the project's read papers. Scores use the graph bounded to two hops and a stable paper-ID tie break.

Each signal is normalized to `[0,1]` by min-max scaling among the current candidate set; if all values are equal, that signal is zero. For v1:

```text
score = 0.30 * bibliographic_coupling
      + 0.25 * co_citation
      + 0.45 * ppr
```

If a signal is unavailable for the entire candidate set, remove its weight and renormalize the remaining weights to sum to one. Phase 2 adds vector similarity at weight `0.15`, scaling the three existing weights proportionally to `0.85`; it must not silently change the Phase 1 ranking.

Each result includes `score`, `rank`, and structured explanation reasons:

```rust
struct RecommendationReason {
    code: String,       // "bibliographic_coupling", "co_citation", "ppr", "semantic"
    contribution: f32, // normalized signal contribution
    related_paper_ids: Vec<String>,
    display_text: String,
}
```

The UI displays the deterministic text associated with each reason code and count, e.g. “Shares references with 4 papers you have read.” Do not generate free-form/LLM explanations.

### 7.2 Cache invalidation

Each project has a monotonically increasing `recommendation_generation`. Increment it in the same transaction as:

* a project member's read status changes;
* a paper is added to or removed from a project;
* a `CITES` edge is inserted or removed where either endpoint belongs to the project's bounded graph;
* an explicit recommendation refresh is requested;
* the recommendation algorithm/model version changes.

Do not invalidate for camera, selection, note, PDF, or title-only changes unless changed metadata alters candidate eligibility. A computed result records the generation and algorithm version. If the generation changes during computation, discard the result and schedule one recomputation; do not publish stale results as fresh.

### 7.3 Layout

Initial layout uses deterministic Fruchterman–Reingold with a seed derived from sorted paper IDs:

* 100 iterations, area `A = 1`, ideal distance `k = sqrt(A / max(node_count, 1))`;
* pairwise repulsion `k² / max(distance, 0.01)`;
* edge attraction `distance² / k`;
* gravity toward the origin `0.01 × distance`;
* initial temperature `0.1 × k`, multiplied by `0.95` per iteration, with displacement capped by temperature.

On neighborhood expansion, existing nodes are pinned at their last published coordinates. Place new nodes on a deterministic ring around the expanded center, then run 50 iterations moving only new nodes; release pins only on an explicit “re-layout” action. Normalize output by subtracting the graph bounding-box center; do not rescale node-to-node distances. Send coordinates as `f32` world units and a layout generation so the UI can ignore stale results.

These constants are v1 starting values and require a visual benchmark on representative graphs; changing them does not change graph data.

## 8. PDF Worker Protocol and Recovery

### 8.1 Transport

* Parent creates a private Unix stream socket under `$XDG_RUNTIME_DIR/oliva/` (fallback: a newly created mode-0700 directory under the user's runtime/temp directory). Socket and directory are mode 0600/0700. The child connects; the parent removes only the socket it created after child exit.
* Control frames are `u32` little-endian byte length followed by one MessagePack-encoded `ProtocolMessage`. Maximum control frame is 1 MiB. Protocol messages include `protocol_version`, `request_id: u64`, and a tagged body.
* A render response has a bounded control frame containing pixel dimensions, stride, `RGBA8_PREMULTIPLIED`, and `payload_len`, followed by exactly `payload_len` raw bytes. Maximum dimension is 8192 per axis and maximum payload is 256 MiB. The receiver checks multiplication overflow, dimensions, stride, and payload limit before allocation.
* v1 serializes document operations and replies on one connection; request IDs reject stale responses and pair errors with requests. The UI may coalesce queued render requests for the same page/scale. A `Cancel { request_id }` cancels queued work; an active render checks a MuPDF cookie between operations where supported. No promise is made that a C-library call can be interrupted mid-call.
* A short read, invalid length, unsupported protocol version, invalid payload size, or malformed MessagePack closes the connection and is surfaced as a worker protocol error.
* Raw socket transfer is the v1 choice. Measure copy cost before considering `memfd`/SCM_RIGHTS; shared memory is not part of the initial protocol.

### 8.2 RPC shape

```rust
enum PdfRequest {
    Open { request_id: u64, path: String },
    RenderPage { request_id: u64, page: u32, scale: f32, dpr: f32 },
    GetPageText { request_id: u64, page: u32 },
    ExtractMetadata { request_id: u64, max_pages: u8 },
    ExportAnnotated { request_id: u64, output_path: String, annotations: Vec<PdfAnnotation> },
    OcrPage { request_id: u64, page: u32, language: String },
    Cancel { request_id: u64 },
    Close { request_id: u64 },
}

struct PdfAnnotation {
    page: u32,
    rects: Vec<NormalizedRect>,
    contents: String,
}

struct NormalizedRect { x0: f32, y0: f32, x1: f32, y1: f32 }
```

`Open` returns page count, page dimensions, and outline entries. `GetPageText` returns blocks, lines, and characters in reading order; each character has Unicode text and a four-corner page-local normalized quad. Coordinates are normalized against the unrotated page bounds; the response also carries page rotation so the UI applies the same transform used for rendering. `ExtractMetadata` returns Info/XMP fields plus text snippets from pages 1–2, with source locations for identifier matching. `OcrPage` is unsupported in v1 and returns a typed `Unsupported` response.

MuPDF resource store cap is 256 MiB per worker. Each request is validated for page range, finite positive scale, maximum dimensions, and maximum output size before allocation. The worker serially owns one `fz_context`; it does not share a context between threads.

### 8.3 Restart state machine

```text
Stopped -> Starting -> Ready -> DocumentOpen
                    \-> Failed
Ready/DocumentOpen --EOF or child exit--> Backoff -> Starting
Backoff --3 restarts within 60 s--> Failed
```

On worker loss, mark outstanding requests failed, close the old stream, wait for child exit, remove the owned socket, and respawn after 250 ms, 1 s, then 4 s. Reopen the active document and restore the last UI-owned page and scroll offset after `Open` succeeds. Keep notes/graph state in `core-engine`; do not replay writes based only on an unacknowledged worker response. After three exits in 60 seconds, stop automatic restart and show an explicit Retry action. If reopening the same PDF crashes repeatedly, keep the app alive and leave the document closed until the user chooses another file or retries.

## 9. GPUI Graph and PDF View State

### 9.1 Graph camera, picking, and culling

Camera transform:

```text
screen = world * zoom + offset
world  = (screen - offset) / zoom
```

For cursor-anchored zoom from `old_zoom` to `new_zoom`, with cursor position `c`:

```text
world_at_cursor = (c - offset) / old_zoom
new_offset = c - world_at_cursor * new_zoom
```

Clamp zoom to `[0.15, 4.0]`. Pan changes only `offset`; zoom never triggers graph layout.

The R-tree stores node world-space bounds. Bulk-load on initial graph receipt; apply inserts/removals for graph deltas. Query the transformed viewport expanded by 10% on each side. Edges are culled by their world-space bounding boxes. Camera changes do not rebuild the R-tree.

Pointer priority is node, then edge, then empty canvas. A node hit wins over an overlapping edge; edge hit uses a fixed screen-space tolerance converted to world units by dividing by zoom. Dragging a node is a layout pin action; dragging empty canvas pans. Double-clicking a node requests its next bounded neighborhood. GPUI event handling must preserve the distinction between click, drag, and double-click.

### 9.2 PDF selection and resource limits

Text selection is computed against normalized character quads returned by `GetPageText`. Convert pointer positions through the inverse page transform, select intersecting character quads, then emit text in block/line/character reading order. Persist one note per selection gesture, with grouped normalized rects and page-local coordinates. Empty text selections are not persisted.

Debounce `SaveHighlight` for 300 ms after the last selection/note edit. Debounce `ExportProject` for 500 ms after a relevant data mutation. Both timers are cancellable; explicit save/export bypasses the timer.

The page cache is LRU with both a 10-page ceiling and a 256 MiB estimated RGBA budget. Currently visible pages are pinned; evict least-recently-used non-visible pages until under both limits. Replacing/evicting a page drops its GPUI texture handle on the UI thread. A page whose render completes after document close or scale change is discarded by document/request generation.

## 10. Portable Export and Backup Boundary

### 10.1 Paths, ordering, and serialization

* Note names are `<cite_key>--<title-slug>.md`. Slugs use NFKD, lowercase ASCII transliteration, hyphens for runs of non-alphanumerics, and a maximum of 64 characters. Empty slugs become `paper`. If a path collision remains, append the first 8 hex characters of the SHA-256 of the canonical paper ID.
* `papers.jsonl` sorts by canonical paper ID. `edges.jsonl` sorts by `(edge_type, from_id, to_id)`. Each JSON object has a fixed field order and UTF-8 encoding; timestamps use UTC RFC 3339. New optional fields are omitted when absent.
* YAML frontmatter fields are fixed and ordered: `schema_version`, `cite_key`, `openalex_id`, `doi`, `year`, `status`. Strings are quoted/escaped by a YAML serializer, never hand-interpolated.
* Export paths are created beneath the configured root. Reject paths escaping the root, do not follow symlinks for generated targets, and never overwrite files outside the app-owned manifest.

### 10.2 Atomicity and external edits

Each file is written to a unique temporary file in the same directory, flushed, `fsync`ed, and atomically renamed; then the containing directory is `fsync`ed. The export manifest is written last and includes export schema version, project ID, timestamp, and SHA-256 of each generated file. Multi-file export is not one filesystem transaction; the manifest is the completion marker.

v1 uses **one-way generated exports**. If a previously generated file's current hash differs from the last manifest hash, automatic export does not overwrite it; it reports an export conflict and leaves the file unchanged. An explicit “overwrite generated export” action may replace it after confirmation. Editing a generated Markdown file does not update the database. This is documented in the exported manifest and UI.

### 10.3 Future backup/restore

Portable project export is not a database backup. A future lossless format must be versioned and include `Paper`, `Author`, `Project`, `Note` including `rects_json`, `PdfAsset`, `PdfLocation`, all relationship tables and properties, cite-key assignments, reading/matching state, and migration metadata. It must document path handling and whether PDF bytes are included. Embeddings and recommendation caches are derived and may be recomputed. No restore behavior is promised by v1.

## 11. Verification Gates

* **Matching fixtures:** Metadata DOI, page DOI/arXiv, reference-only DOI, citation-marker DOI, filename ID, preprint/journal duplicates, conflicting identifiers, fuzzy scores around both thresholds, 10-point candidate margins and ties, and exact copied/renamed-file hashes.
* **Watcher fixtures:** Startup scan, partial write, stable file, rename/move, deletion, inaccessible file, duplicate hash across projects, and simulated watcher overflow/error.
* **BibTeX fixtures:** diacritics/transliteration, particles in surnames, corporate author, missing author/year/title, library-wide collisions, apostrophes, special LaTeX characters, mixed-case acronyms, math/commands in imported entries, and malformed braces.
* **Database tests:** Migration from each prior schema version, reopen after commit, idempotent ingestion, no duplicate edges, parameter binding, FTS extension missing/present, and optional vector extension missing/present.
* **OpenAlex tests:** cache hit/expiration/304, partial pagination, rate limit headers, 429/5xx retry cap, malformed response, and cancellation.
* **Recommendation tests:** deterministic ranking, no-read-paper project, dangling nodes, tied/all-equal signals, each invalidation trigger, and no invalidation on camera/UI changes.
* **Local embedding tests:** 384-dimensional normalized deterministic output, short and chunked long abstracts, model-version invalidation, absent-model behavior, and no network dependency during inference.
* **IPC tests:** partial header/body reads, oversized lengths, invalid protocol version, cancellation, worker exit during render, three-crash stop, payload dimension overflow, and document reopen/scroll restoration.
* **Export tests:** stable ordering, same-title slug collisions, interrupted export before manifest, atomic replacement, symlink/path escape, modified managed file conflict, and explicit overwrite.
