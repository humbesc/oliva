# Oliva project tasks

This is the project-wide v1 task list. Product and implementation contracts are in [HLD.md](./HLD.md) and [LLD.md](./LLD.md); the LLD is authoritative where details differ.

## Existing scaffold

- [x] Establish the Cargo workspace and initial `oliva`, `ui`, `i18n`, and `embed` crates.
- [x] Restrict bundled translations to `en-US` and `es`.
- [x] Make the current app shell and restored Sonora-derived theme API compile together.
- [ ] Align the README's architecture and roadmap with the actual workspace crate names and implementation.

## 1. Dependency validation and project foundation

- [ ] Pin and smoke-test `lbug`: create/open a database, create the schema, run parameterized queries and a transaction, then close and reopen it.
- [ ] Verify the pinned Ladybug FTS and optional vector extensions can be loaded on supported Linux targets.
- [ ] Validate the pinned GPUI revision on target Linux sessions, including rendering and GPU texture lifecycle.
- [ ] Select and validate the MuPDF build/version and required C APIs.
- [ ] Evaluate `biblatex` for parsing and serialization; record the chosen version and supported entry/value behavior.
- [ ] Record dependency pins, license obligations, and required native packages.

## 2. Core engine, protocol, and local storage

- [ ] Add the shared protocol crate with owned request/event DTOs, request IDs, explicit success/error outcomes, and serialization tests.
- [ ] Add the core-engine crate and its dedicated worker thread/runtime; keep database ownership and all writes there.
- [ ] Implement database open/close, schema creation, version tracking, and serial migrations with failure recovery.
- [ ] Implement the v1 Paper, Author, Project, Note, PdfAsset, PdfLocation, and PdfMatchReview entities and relationships from the LLD.
- [ ] Enforce library-wide cite-key uniqueness through the serialized write path.
- [ ] Add bounded, parameterized query operations and tests against the pinned database.
- [ ] Keep GPUI, database, and MuPDF handles out of cross-thread and cross-process DTOs.

## 3. Metadata ingestion and local search

- [ ] Define the `MetadataSource` boundary and implement the bounded OpenAlex client.
- [ ] Add request field selection, cursor/page bounds, rate-limit handling, retry policy, and a TTL cache.
- [ ] Ingest DOI/OpenAlex IDs, paper metadata, authors, references, and known citation edges.
- [ ] Implement exact identifier normalization and duplicate-safe paper/asset handling.
- [ ] Add title/abstract FTS creation, query, stable ordering, and bounded result tests.
- [ ] Implement library/project search and the paper detail/list views.

## 4. Citation graph, layout, and recommendations

- [ ] Implement off-UI-thread graph loading and force-directed layout with stable node coordinates.
- [ ] Add graph DTOs and incremental graph updates to the protocol.
- [ ] Build the GPUI graph canvas with camera pan/zoom, R-tree picking, culling, selection, and click-to-expand.
- [ ] Implement bounded 1–2 hop candidate selection and Phase 1 bibliographic-coupling, co-citation, and PPR signals.
- [ ] Cache recommendation results and invalidate them only when relevant project/read-set/graph data changes.
- [ ] Return a human-readable explanation with each recommendation and build the recommendation/review UI.

## 5. PDF worker, reader, and annotations

- [ ] Add the isolated `pdf-worker` process and length-prefixed Unix-domain-socket protocol.
- [ ] Implement worker startup, request correlation, timeouts, crash detection, restart, and explicit error reporting.
- [ ] Implement PDF open/close, page count/dimensions, TOC, page rasterization, and structured text extraction.
- [ ] Bound worker memory and image payload sizes; validate malformed input and worker restart behavior.
- [ ] Build virtualized PDF pages, zoom/scroll, text selection, and in-document search.
- [ ] Persist highlights and notes with normalized page rectangles; render edits immediately and save asynchronously.
- [ ] Add optional annotation baking only if needed for v1; keep OCR deferred.

## 6. PDF discovery, matching, and watched folders

- [ ] Implement project `watch_dir` and global inbox reconciliation on startup and watcher recovery.
- [ ] Debounce changing files, compute SHA-256, deduplicate identical assets, and retain every file location.
- [ ] Extract embedded metadata, identifiers, and bounded first-page text through `pdf-worker`.
- [ ] Implement the LLD's local matching signals, confidence thresholds, ambiguity margin, and versioned reason codes.
- [ ] Use a bounded OpenAlex fallback when local matching does not produce a reviewable candidate.
- [ ] Build the match-review queue and confirmation/rejection flow without changing reading status.
- [ ] Keep external recognition that sends document text off-device disabled and out of v1.

## 7. BibTeX and portable project export

- [ ] Implement OpenAlex-to-BibTeX mapping, escaping/casing rules, and deterministic serialization.
- [ ] Assign stable, immutable, library-wide cite keys; handle collisions only for newly assigned keys.
- [ ] Support single-entry copy/export and complete project `references.bib`.
- [ ] Generate sorted `manifest.json`, paper/edge JSONL, and Markdown notes in the specified portable format.
- [ ] Write exports with debouncing and atomic temp-file replacement; handle external edits and errors explicitly.
- [ ] Add round-trip, determinism, escaping, collision, and filesystem failure tests.

## 8. Oliva UI and Sonora-derived design system

- [x] Copy the full `sonorahq/sonora/crates/ui` tree at revision `3f841b7d742c256068c2c15706e6fd9721f908e9`, including nested modules, shaders, examples, tests, and fixtures; restore `artwork.rs`.
- [x] Bring the copied production modules, nested `input` and `table` modules, and required assets into the Oliva workspace; the UI crate and app compile.
- [x] Adapt the non-screen Oliva-specific mismatches found in the copied UI: pin kinds/group dragging, generic card badges, scrollbar marker labels, and component translations.
- [x] Exclude only `visualizer.rs`, `level_meter.rs`, and `waves.rs`, plus their dedicated shader assets.
- [x] Retain every other Sonora UI module for Oliva, including components not immediately used by the first screens.
- [x] Remove player-specific playback controls and lyrics scaling, and generalize artwork, table activity, and duration APIs while retaining generic card actions.
- [x] Inventory direct UI module dependencies in [ui-dependencies.md](ui-dependencies.md); validate the copied crate's dependencies by compiling all targets.
- [x] Preserve and adapt the `layout`, `metrics`, and `theme` foundations, including Oliva's metric additions.
- [x] Track Sonora source revisions and license obligations in [CREDITS.md](../CREDITS.md).
- [x] Retain Sonora's `palette` and `deck` implementations with their `artwork` dependency available.
- [x] Integrate the motion foundation required by the theme and selected animated UI components.
- [x] Copy the controls and content components: `arrow_ring`, `badge`, `button`, `card`, `checkbox`, `clipped_text`, `controls`, `dropdown`, `filters`, `form`, `info_card`, `inline_links`, `label`, `menu`, `modal`, `notice`, `option_card`, `otp`, `page_dots`, `panel`, `picker`, `pin`, `plate`, `popover`, `popup`, `qr`, `radio`, `separator`, `split_button`, `switch`, `tabs`, `toast`, `tooltip`, and `vacancy`.
- [x] Copy navigation, input, and interaction modules: `clipboard`, `drag`, `hint`, `input/{element,mod}`, `kbd`, `long_press`, `notch`, `scrubber`, `slots`, `swipe`, and `traffic_light_controls`.
- [x] Copy list, table, and scrolling modules: `hold`, `lazy`, `linger`, `rail`, `runout`, `scrollbar`, `scroller`, `table/{layout,mod}`, and `unfold`.
- [x] Copy motion, layout, and presentation modules: `flight`, `glide`, `ground`, `shield`, `skeleton`, `smooth`, `soft`, `themed`, `time`, and `view`.
- [x] Copy visual modules: `glass`, `lattice`, `response_graph`, `response_sketch`, `shade`, `shader`, `sparkle`, `spinner`, `veil`, and `wallpaper`.
- [x] Copy upstream tests, fixtures, and examples where applicable.
- [x] Adapt copied pin/table tests and verify the full UI unit, accessibility, and doc-test suites; compile examples and all UI targets.
- [ ] Implement the Home/project, library, graph, PDF/notes, recommendations, and settings screens from Oliva's product design.
- [x] Keep current copied-component user-visible strings in Fluent catalogs and complete both `en-US` and `es` translations; add screen-specific strings with their excluded screens.

## 9. Integration, quality, and release

- [ ] Wire app UI, core engine, and PDF worker with non-blocking request/event flows and graceful shutdown.
- [ ] Verify startup, empty-database onboarding, project switching, persistence across restart, and recovery from worker/database errors.
- [ ] Add focused unit/integration tests for database, protocol, matching, graph, PDF, export, and UI-facing state transitions.
- [ ] Run formatting, Clippy, workspace checks, and tests on the supported Linux targets.
- [ ] Document build prerequisites, local data paths, permissions, backup/export behavior, and troubleshooting.
- [ ] Package a runnable Linux build and verify it on the supported display/session types.

## Deferred beyond v1

- [ ] Local embeddings, vector index, and semantic recommendations (Phase 2; app must work without them).
- [ ] Lossless database backup and restore.
- [ ] Local OpenAlex snapshot/Parquet metadata source.
- [ ] OCR for scanned PDFs.
- [ ] Any external PDF-recognition service that sends extracted text off-device.
