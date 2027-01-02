# High-Level Design: Oliva (Local-First Research Suite)

## 1. Goals & Licensing

* **Primary Goal:** A fast, native, compiled **Linux desktop suite** to read academic PDFs, highlight & take notes, visualize citation graphs of read/unread papers, generate LaTeX-ready BibTeX, and receive explainable reading recommendations—without leaving the app except to download non-open-access PDFs.
* **License:** **GNU AGPLv3** — compatible with **MuPDF (AGPLv3)**, **`ModernRelay/omnigraph-studio` (GPL-3.0)** canvas patterns, and permissive **MIT/Apache-2.0** crates (`sonorahq/gpui`, `lbug`).
* **Core Principle:** Strict **UI thread isolation**. GPUI only renders GPU frames, handles input, and stores lightweight view models. All database queries, OpenAlex HTTP calls, recommendation scoring, layout math, and PDF rasterization execute off the main UI thread.

---

## 2. System Architecture

### Process & Thread Boundaries

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    Main Process (app-ui: sonorahq/gpui)                 │
│  ┌───────────────────────┬──────────────────────┬────────────────────┐  │
│  │  Citation Graph View  │   PDF & Notes View   │  Library & Recs    │  │
│  │  (Camera + R-Tree     │   (Virtualized pages │  (Search, Table,   │  │
│  │   + GPU Canvas)       │    + Highlights)     │   Review Queue)    │  │
│  └───────────┬───────────┴──────────┬───────────┴─────────┬──────────┘  │
│              │     mpsc / async_channel (view-ready DTOs) │             │
│  ┌───────────▼──────────────────────▼─────────────────────▼──────────┐  │
│  │               core-engine (Dedicated OS Thread + Tokio)           │  │
│  │  • lbug (LadybugDB embedded .lbdb: Cypher + HNSW + FTS)           │  │
│  │  • OpenAlex REST client + TTL HTTP cache (volatile frontier)      │  │
│  │  • Cached recommendation scorer (Co-citation, Bib. Coupling, PPR) │  │
│  │  • Force-directed layout engine (pre-computes x,y coordinates)    │  │
│  │  • BibTeX generator & per-project portable folder exporter        │  │
│  │  • Per-project FS watcher (watch_dir + global ~/research/inbox/)  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ Unix Domain Socket (local IPC)
┌────────────────────────────────────▼────────────────────────────────────┐
│                pdf-worker (Isolated Child Process: MuPDF)               │
│  • Renders page bitmaps (fz_pixmap) at requested DPI/zoom               │
│  • Extracts structured text + normalized bounding boxes (fz_stext_page) │
│  • Extracts embedded metadata & page 1–2 text for PDF matching          │
│  • Optional annotation baking (pdf_create_annot) & OCR (Tesseract)      │
│  • Crash-isolated: malformed PDFs never crash the main GPUI process     │
└─────────────────────────────────────────────────────────────────────────┘
```

### Cargo Workspace Layout

```text
oliva/
├── LICENSE                 # GNU AGPLv3
├── CREDITS.md              # Attributions (omnigraph-studio, ElyPDF patterns)
├── Cargo.toml              # [workspace] pinning sonorahq/gpui rev
├── docs/
│   └── HLD.md
└── crates/
    ├── protocol/           # Shared DTOs (WorkerCmd, WorkerEvent, PdfRpc)
    ├── core-engine/        # lbug, OpenAlex trait + cache, recommender, layout,
    │                       #   BibTeX generator, portable exporter, fs watcher
    ├── pdf-worker/         # MuPDF child binary (Unix socket IPC, rasterizer)
    └── app-ui/             # sonorahq/gpui app, graph canvas, PDF/notes split view
```

---

## 3. Data Model (`LadybugDB` / `lbug`)

All structured knowledge lives in a single embedded `.lbdb` file owned exclusively by the `core-engine` worker thread.

The detailed v1 schema and implementation contracts are in [LLD.md](./LLD.md); that document is authoritative where it refines this conceptual model.

```cypher
CREATE NODE TABLE Paper(
  id STRING PRIMARY KEY,           -- OpenAlex ID (e.g. W2741809807)
  cite_key STRING,                 -- Library-wide unique & immutable BibTeX key
  doi STRING,
  arxiv_id STRING,                 -- Canonical arXiv ID when available
  title STRING,
  year INT64,
  abstract STRING,
  venue STRING,                    -- Journal or conference name
  entry_type STRING,               -- BibTeX type; detailed mapping is in LLD.md
  status STRING,                   -- Reading state: 'read' | 'to_read' | 'archived'
  citations_last_checked_at INT64, -- Last forward-citation refresh timestamp
  embedding FLOAT[384]             -- Optional local embedding (derived data)
);

CREATE NODE TABLE Author(
  id STRING PRIMARY KEY,
  name STRING
);

CREATE NODE TABLE Note(
  id STRING PRIMARY KEY,
  page INT64,
  quote STRING,                    -- Exact highlighted text
  rects_json STRING,               -- Normalized [0..1] bounding boxes
  markdown STRING,                 -- User note attached to the highlight
  created_at INT64
);

CREATE NODE TABLE Project(
  id STRING PRIMARY KEY,
  name STRING,
  watch_dir STRING,                -- Optional folder watched for incoming PDFs
  export_dir STRING,               -- Local portable export folder (e.g. ~/thesis-repo/oliva)
  auto_export BOOL,                -- Write on debounced note/paper changes
  last_exported_at INT64
);

CREATE NODE TABLE PdfAsset(
  id STRING PRIMARY KEY,           -- SHA-256 of the PDF bytes
  byte_len INT64,
  page_count INT64
);

CREATE NODE TABLE PdfLocation(
  id STRING PRIMARY KEY,
  path STRING,                     -- In-place absolute path
  project_id STRING,
  availability STRING              -- A missing file does not delete its paper
);

CREATE NODE TABLE PdfMatchReview(
  id STRING PRIMARY KEY,
  status STRING,                   -- Matching workflow, separate from reading state
  top_score DOUBLE,
  reason_code STRING,
  matcher_version STRING,
  remote_candidates_json STRING,   -- Bounded external-provider candidates awaiting review
  created_at INT64,
  resolved_at INT64
);

CREATE REL TABLE CITES(FROM Paper TO Paper);
CREATE REL TABLE WRITTEN_BY(FROM Paper TO Author);
CREATE REL TABLE HAS_NOTE(FROM Paper TO Note);
CREATE REL TABLE IN_PROJECT(FROM Paper TO Project);
CREATE REL TABLE HAS_PDF(FROM Paper TO PdfAsset);
CREATE REL TABLE CONTAINS_ASSET(FROM PdfLocation TO PdfAsset);
CREATE REL TABLE REVIEW_FOR(FROM PdfMatchReview TO PdfAsset);
CREATE REL TABLE PROPOSES_PAPER(FROM PdfMatchReview TO Paper, score DOUBLE, evidence STRING);
```

PDF matching review is a workflow state separate from `Paper.status`, which represents reading state only.

### Metadata Source Boundary & Two-Tier Caching Policy

Define a `MetadataSource` trait in `core-engine` (`fetch_paper`, `fetch_citations`, `search`).

* **Initial implementation:** `OpenAlexApiSource` (future: local Parquet/filtered OpenAlex snapshot implementation without changing UI, graph, or BibTeX logic).
* **Durable Core (persisted in `lbug`):**
  * **Read papers** and their **backward references** (`referenced_works` — papers cited *by* them). These are persisted in the durable graph; an explicit refresh may apply provider corrections.
  * **Known forward citations** discovered so far are also stored as `CITES` edges in `lbug`.
* **Volatile Frontier (TTL HTTP cache):**
  * **Unread candidate metadata** and **forward citation lists** (*papers that cite X*), which grow over time as new work is published.
  * Governed by `citations_last_checked_at` and a configurable cache TTL so `core-engine` only re-queries OpenAlex periodically or on explicit refresh.
* **Traversal Bounds:** Default OpenAlex ingestion caps depth at **1-hop** with bounded pagination per request to avoid rate-limit exhaustion and uncontrolled graph growth.

---

## 4. Core Subsystems

### A. Paper Ingestion, Per-Project `watch_dir` & Matching Confidence Model

1. **Manual ingestion:** User pastes a DOI, OpenAlex ID, or imports a `.bib` file. `core-engine` fetches metadata + `referenced_works`, inserts `Paper` nodes and `CITES` edges into `lbug`, and checks `best_oa_location`.
2. **Open Access vs. Paywalled:** OA PDFs download to `~/research/pdfs/{openalex_id}.pdf`. For paywalled papers, UI offers an **Open DOI in browser** button; dropping the downloaded PDF into `~/research/inbox/` or a project's `watch_dir` triggers automatic matching.
3. **Per-Project Watched Folder (`watch_dir`):**
   * `core-engine` monitors each project's `watch_dir` via `notify` (`inotify` on Linux) and reconciles missed files on startup.
   * **Debounce & dedupe:** Wait for file size to stabilize (\~1 s), compute SHA-256, and reuse an existing `PdfAsset` when the content matches.
   * **In-place storage:** Record each absolute file path as a `PdfLocation` without moving or renaming the user's file; a missing location does not delete its paper or PDF asset.
4. **Tiered PDF-to-Paper Matching Invariant:**
   * Extract signals via `pdf-worker` (`PdfRpc::ExtractMetadata`) ordered by confidence:
     1. Embedded PDF metadata / XMP DOI
     2. First-page header/footer DOI or arXiv ID (excluding reference-like contexts)
     3. Filename identifier / fuzzy title + year + first-author match
   * **Auto-attach and review:** Unique high-confidence exact or fuzzy matches attach automatically. Candidates meeting the review threshold but failing the auto-attach confidence/margin rule create a `PdfMatchReview` and require GPUI confirmation; candidates below the review threshold are ignored. Matching never changes the paper's reading status. *(Exact thresholds and scoring are defined in the LLD.)*
   * **OpenAlex fallback:** If no local candidate reaches the review threshold and a title was extracted, automatically query OpenAlex using title and any available year/first-author name (one request, at most 10 results). The PDF and its text are never sent. Apply the same score and ambiguity rules as local matching: unambiguous high-scoring results may attach automatically, qualifying review candidates need confirmation, and below-threshold results are ignored.
   * **Optional external recognition:** If local matching and OpenAlex produce no candidate at the review threshold, users may explicitly enable a Zotero PDF-recognition fallback. It is disabled by default because it sends extracted page text off-device; returned metadata always requires confirmation. Implement only if Zotero provides a supported endpoint and its terms are verified.

### B. Native GPUI Graph Canvas (`omnigraph-studio` Pattern)

* **World vs. Screen Coordinates:** `core-engine` runs force-directed layout off the UI thread and sends `(x, y)` world coordinates in `GraphNode`.
* **Camera Transform:** `app-ui` holds `Camera { offset: Point<Pixels>, zoom: f32 }`. Pan/zoom transforms coordinates only at paint time (no re-layout; targets 60+ FPS).
* **Picking & Culling:** Maintain a 2D spatial index (`rstar` R-tree) over visible nodes so hover hit-testing stays under 1 ms and off-screen nodes/edges are culled before GPU submission.
* **Incremental Expansion:** Render the project's seed papers and their 1-hop neighborhood first; double-clicking any node expands its `CITES` edges on demand.

### C. PDF Reading & Highlighting (Isolated MuPDF Worker)

* **IPC:** `app-ui` communicates with `pdf-worker` over a **Unix Domain Socket** using length-prefixed binary/msgpack frames (the `ElyPDF` isolation pattern).
* **On open:** `app-ui` sends `PdfRpc::Open { path }`. The worker creates `fz_context` + `fz_document` and returns page count, page dimensions (for virtualized scrollbar height), and TOC (`fz_outline`).
* **On scroll/zoom:** The virtualized GPUI view requests only visible pages (`PdfRpc::RenderPage { page, scale, dpr }`). MuPDF rasterizes to an **RGBA pixmap** (`fz_pixmap`) and streams the buffer back (or uses `memfd`/shared memory). `app-ui` maintains an LRU cache of the last \~10 pages.
* **Text extraction & selection:** On first visibility, `pdf-worker` runs `fz_stext_page` (`PdfRpc::GetPageText { page }`) to return hierarchical blocks, lines, and normalized `[0..1]` bounding boxes. `app-ui` handles drag-to-select and `Ctrl+F` search directly against those cached quads.
* **Highlighting & persistence:** Drag-highlighting renders an immediate overlay in GPUI and sends a debounced `WorkerCmd::SaveHighlight` to `core-engine` to store the `Note` node in `lbug`. Optionally, `PdfRpc::ExportAnnotated` bakes highlights into a standalone PDF via `pdf_create_annot`.
* **Crash & memory isolation:** Cap MuPDF's store limit per worker. If a malformed PDF segfaults inside `libmupdf`, only `pdf-worker` dies—`app-ui` respawns it cleanly without losing graph state or notes.
* **Optional OCR:** Expose `PdfRpc::OcrPage { page }` later via MuPDF/Tesseract for scanned legacy papers without changing the IPC contract.

### D. BibTeX Generation Engine (`core-engine`)

* **Uniqueness & Stability Invariant:**
  * `cite_key` is unique **library-wide** (persisted on `Paper.cite_key`), so using a paper across multiple projects never changes its key.
  * Once assigned, a `cite_key` is **immutable** on re-export unless the user explicitly renames it; collisions only append suffixes (`a`, `b`, `c`, …) to newly ingested papers.
* **Entry mapping & escaping:** Map OpenAlex types (`article`, `inproceedings`, `book`, `phdthesis`, `misc`) and escape LaTeX characters/acronyms. *(Detailed OpenAlex author-name parsing, `venue` $\rightarrow$ `journal`/`booktitle` mapping, page ranges, months, and `eprint` formatting belong in the LLD.)*
* **Export modes:** Copy a single `@article{...}` / `\cite{key}` from any node, or write a full per-project `references.bib`.

### E. Portable Export vs. Future Full Backup

Instead of embedding Git/SSH credentials inside the app, each `Project` writes to a configured local directory (e.g., `~/thesis-repo/oliva/`) via **debounced atomic writes** (write temp file $\rightarrow$ rename).

* **Portable Export (v1 — Git/Obsidian/LaTeX-friendly, NOT a lossless DB restore):**

  ```text
  <configured_project_folder>/     # e.g., ~/thesis-repo/oliva/
  ├── references.bib               # Auto-generated BibTeX for project papers
  ├── manifest.json                # Schema version, project metadata, last export time
  ├── graph/                       # Diff-friendly summary snapshot (not lossless)
  │   ├── papers.jsonl             # Sorted by OpenAlex ID
  │   └── edges.jsonl              # CITES relationships
  └── notes/
      └── <paper_name>.md          # YAML frontmatter + highlighted quotes + notes
  ```
* **Full Backup & Restore (Planned Future Milestone):**
  * Separate local snapshot command (copying `.lbdb` or writing a complete versioned graph dump including `Author`, `Project` configs, `Note.rects_json`, and all edges). Derived data (`embedding`) is recomputed on restore.

#### Note File Format (`notes/<paper_name>.md`)

```markdown
---
cite_key: kazemi2020representation
openalex_id: W3012345678
doi: 10.5555/3455716.3455786
year: 2020
status: read
---

# Representation Learning for Dynamic Graphs: A Survey

## Highlights & Notes

### Page 4
> "Dynamic graphs can be represented either as discrete-time snapshots or continuous-time event streams."

Key distinction for the storage layer—CTDGs avoid snapshot quantization overhead.
```

---

## 5. Worker Communication Protocol (`protocol`)

```rust
#[derive(Debug)]
pub enum WorkerCmd {
    LoadGraph { project_id: Option<String>, center_id: Option<String> },
    IngestPaper { project_id: String, doi_or_id: String },
    RefreshForwardCitations { paper_id: String },
    SetProjectWatchDir { project_id: String, path: Option<String> },
    SaveHighlight {
        paper_id: String,
        page: usize,
        quote: String,
        rects_json: String,
        markdown: String,
    },
    ComputeRecommendations { project_id: String, limit: usize, force_refresh: bool },
    ExportProject { project_id: String },
}

#[derive(Debug, Clone)]
pub enum WorkerEvent {
    GraphLoaded { nodes: Vec<GraphNode>, edges: Vec<GraphEdge> },
    PaperIngested { project_id: String, paper: PaperSummary },
    PdfAutoDetected { project_id: String, file_path: String },
    PaperNeedsReview { project_id: String, file_path: String, candidates: Vec<PaperSummary> },
    HighlightSaved { paper_id: String, note_id: String },
    RecommendationsReady { items: Vec<RecommendedPaper> }, // includes score + explanation
    ProjectExported { project_id: String, path: String },
    Error { context: String, message: String },
}
```

---

## 6. Recommendation Engine (`core-engine`)

* **Caching & Invalidation:** Recommendation scores and Personalized PageRank (PPR) results are **cached per project** and recomputed only when the `read` set, project membership, or local graph topology changes—never on UI pan/zoom/selection.
* **Explainability:** Each returned `RecommendedPaper` includes a numeric score and human-readable rationale (e.g., *"Cited by 4 papers you read"* or *"High PPR centrality in your Thesis subgraph"*).
* **Signals:**
  1. **Bibliographic Coupling & Co-citation:** Rank unread 1-hop neighbors via Cypher aggregation in `lbug`.
  2. **Personalized PageRank (PPR):** Run on the local 1–2 hop subgraph seeded at `read` papers.
  3. **Semantic Similarity (Phase 2):** Run a lightweight embedding model locally and query `lbug`'s HNSW vector index over title/abstract embeddings to surface recent preprints lacking citation edges. Paper text and search queries are never sent to an embedding service; after model installation, inference works offline.

*(Damping factor $\alpha$, iteration caps, and signal blending weights belong in the LLD.)*

---

## 7. Build & Implementation Milestones

* **Phase 1 — Core Engine & Storage:** Scaffold the Cargo workspace (`oliva`), `lbug` schema, `OpenAlexApiSource` + TTL cache, and cached recommendation Cypher queries.
* **Phase 2 — Graph Canvas & Worker Loop:** Stand up `sonorahq/gpui`, wire the `mpsc`/`async_channel` worker loop, and implement the pan/zoom + R-tree canvas with click-to-expand.
* **Phase 3 — Isolated MuPDF Worker:** Implement `pdf-worker` over Unix domain sockets, virtualized page scrolling, `fz_stext_page` selection, `ExtractMetadata`, and persistent highlights in `lbug`.
* **Phase 4 — BibTeX, Export & Polish:** Add immutable library-wide BibTeX generation, atomic per-project portable export, `watch_dir` + `inbox/` watchers with `needs_review` queue, `lbug` FTS search, and `sonorahq/gpui` blur/edge-mask polish.
* **Future — Full Lossless Backup & Self-Hosting:** Versioned full-DB snapshot/restore and local OpenAlex Parquet `MetadataSource`.