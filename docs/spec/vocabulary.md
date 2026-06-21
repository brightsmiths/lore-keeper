# Domain Vocabulary — lore-keeper

This file establishes the authoritative terminology for lore-keeper. All code, interfaces, and documentation must use these names. The interface designer will translate these into types.

---

## Core Document Concepts

### ADR (Architecture Decision Record)

A single Markdown document capturing a significant engineering or architectural decision. The primary unit of content in the corpus.

- Identified by: `AdrId` — a string in the form `ADR-NNNN` (e.g. `ADR-0042`)
- Contains: structured metadata (frontmatter) + body sections
- Lifecycle states: `proposed`, `accepted`, `superseded`, `deprecated`, `rejected`
- Storage location: `docs/design-decisions/ADR-NNNN-short-title.md` within a registered repository

### AdrMetadata

The structured header information extracted from an ADR's YAML frontmatter.

- Contains: `id` (AdrId), `title` (string), `status` (AdrStatus), `date` (ISO 8601 date), `deciders` (list of strings)
- May contain additional fields; minimum required fields are the five above

### AdrStatus

An enumeration of the lifecycle states of an ADR: `Proposed`, `Accepted`, `Superseded`, `Deprecated`, `Rejected`.

### AdrSection

One named section of an ADR body.

- Name: one of `Context`, `Decision`, `AlternativesConsidered`, `Consequences`
- Contains: the raw Markdown text of that section

### AdrBody

The full parsed content of an ADR.

- Contains: `AdrMetadata` + ordered list of `AdrSection`

### AdrExplanation

A structured breakdown of an ADR suitable for returning to a consumer as a `explain_decision` response. This is **not** synthesised prose — it is the parsed structured fields of the ADR, assembled into a structured return value.

- Contains: `AdrMetadata`, `context` (text), `decision` (text), `alternativesConsidered` (text), `consequences` (text), `integrityVerified` (bool)

---

## Corpus and Source Concepts

### CorpusSource

A registered GitHub repository that lore-keeper watches for ADRs.

- Identified by: `CorpusSourceId` — a stable identifier (e.g. `owner/repo-name`)
- Contains: repository URL, the path within the repo (`docs/design-decisions/` by convention), and (in queue-keeper mode) the configured NATS subject prefix for push events from that repo
- Lifecycle: active or deregistered
- Source of truth: `lore-keeper.toml` config file

### SourceRegistry

The component responsible for knowing the current set of registered `CorpusSource` entries. Loaded from `lore-keeper.toml` on startup and reconciled on SIGHUP or file change detection.

### CorpusHydration

The process of performing an initial full-scan ingestion of all ADRs in a newly registered `CorpusSource`. Triggered once when a source is first seen (i.e. it appears in the config file but has no indexed content). Not a recurring operation — subsequent updates come from push events.

---

## Ingestion Concepts

### IngestionEvent

A signal that one or more ADR files in a registered corpus source have changed (created, modified, or deleted). Originates from a GitHub push event, delivered either via queue-keeper (using the `queue-runtime` library) or directly as a GitHub webhook.

- Contains: `CorpusSourceId`, list of changed file paths, change type (added / modified / deleted), commit SHA

### SignatureVerification

The result of validating the Ed25519 signature on an ADR document.

- Outcome: `Passed` or `Failed`
- On failure: includes the reason and the document identifier
- Effect: failed documents are not indexed; failure is logged and observable

### Chunk

A section-level fragment of an ADR, stored as the unit of indexing in the vector store.

- Identified by: `ChunkId` — composed from `AdrId` + `AdrSection` name (e.g. `ADR-0042:Decision`)
- Contains: the section text, the full `AdrMetadata` of the parent ADR, and the section name
- Rationale: section-level chunking preserves the semantic coherence of each part of the decision; a query about "what was decided" should not surface the Consequences section

### Embedding

A fixed-length dense vector representation of a `Chunk`'s text, produced by the embedding model.

- Dimensionality: determined by the configured embedding model (e.g. 768 for `nomic-embed-text`)
- Used for: similarity search in the vector store

---

## Query Concepts

### SearchQuery

The input to a semantic search operation.

- Contains: natural language query text, optional `AdrStatus` filter, optional `CorpusSourceId` filter, pagination parameters (limit, offset)

### SearchResult

A single ranked result from a semantic search.

- Contains: `ChunkId`, `AdrMetadata`, section name, excerpt text, similarity score, `integrityVerified` flag

### SearchResponse

The full response to a `SearchQuery`.

- Contains: ordered list of `SearchResult`, total count, query latency

### RetrievedAdr

The full content of a specific ADR returned by `get_adr`.

- Contains: `AdrBody`, `integrityVerified` flag, `CorpusSourceId`

---

## Error Concepts

### AdrNotFound

The requested `AdrId` does not exist in the index.

### SourceNotRegistered

A push event arrived for a repository that is not in the current `CorpusSource` list. The event is discarded.

### SignatureInvalid

An ADR failed Ed25519 signature verification. The document is not indexed.

### SignatureMissing

An ADR has no signature attached. Treated as a verification failure.

### IntegrityUnverified

An ADR is in the index but was ingested before signature verification was introduced, or its signing key is no longer available. Surfaced as a flag on results; not an error that blocks queries.

### InvalidQuery

The query input is malformed (e.g. empty query text, invalid filter value).

### EmbeddingFailure

The embedding provider could not produce a vector (model unavailable, timeout). Surfaces as a service-level error, not returned to the consumer as an application error.

### HydrationFailure

Initial hydration of a corpus source failed (e.g. GitHub access error, all ADRs failed signature verification). Logged and observable; the source remains registered for retry on next startup.
