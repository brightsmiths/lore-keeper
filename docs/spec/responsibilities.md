# Component Responsibilities — lore-keeper

CRC-style responsibilities for each component. These map directly to the interfaces the interface designer will define.

---

## MCP Server

**Responsibilities:**

- Knows: MCP tool definitions, request/response schemas, which operations require which auth roles
- Does: receives MCP tool calls, validates OIDC tokens, routes to query engine or corpus management, formats MCP responses

**Collaborators:**

- `IdentityProvider` — validates bearer tokens on every request
- `QueryEngine` — handles `search_adrs`, `get_adr`, `list_adrs`, `explain_decision`

**Rules:**

- Every request must carry a valid OIDC token; unauthenticated requests are rejected before routing
- Does not perform any business logic itself; it is a pure routing and protocol layer
- Response format must include attribution (source ADR identifiers) on all results

---

## Query Engine

**Responsibilities:**

- Knows: how to translate a natural language query into a search operation, how to rank and deduplicate results, what constitutes a valid query
- Does: orchestrates the query flow — embeds query, searches vector store, applies filters, ranks results, assembles response objects

**Collaborators:**

- `EmbeddingProvider` — converts query text to a vector
- `VectorStore` — performs similarity search and metadata filtering

**Rules:**

- Business logic lives here; the Query Engine is the only component that knows the shape of a `SearchQuery` and `SearchResponse`
- Does not call external HTTP services directly; delegates through abstractions
- Must return `integrityVerified` flag on every result; this flag comes from stored chunk metadata, not from re-verifying at query time

---

## Ingestion Pipeline

**Responsibilities:**

- Knows: the sequence of steps to process an ADR document (verify → parse → chunk → embed → store), rejection criteria
- Does: coordinates the end-to-end processing of a single ADR document or deletion event; is the authoritative place where a document enters or leaves the index

**Collaborators:**

- `SignatureVerifier` — must be the first step; rejection at this stage prevents further processing
- `AdrParser` — extracts structured content
- `Chunker` — splits into indexable units
- `EmbeddingProvider` — embeds each chunk
- `VectorStore` — persists or removes chunks
- `ObservabilityEmitter` — logs ingestion outcome (success or rejection with reason)

**Rules:**

- A document that fails signature verification is never passed to the parser; this is a hard gate, not a soft warning
- Deletion events must remove all chunks for the deleted ADR from the vector store
- Each step's failure is handled explicitly; partial ingestion (some chunks indexed, others not) is not permitted — the document is either fully indexed or not at all

---

## Source Registry

**Responsibilities:**

- Knows: the current set of registered `CorpusSource` entries (loaded from `lore-keeper.toml`), which sources have been fully hydrated
- Does: loads configuration from the config file on startup; reconciles the configured source list against the current index state; triggers hydration for new sources; signals removal of deregistered sources to the Ingestion Pipeline; reloads on SIGHUP or file change detection

**Collaborators:**

- `ConfigFileReader` — reads the corpus source list from `lore-keeper.toml`
- `VectorStore` — queries which sources are currently indexed (for reconciliation diff)
- `HydrationService` — triggered for new sources
- `IngestionPipeline` — notified when a source is deregistered (to clean up its ADRs)

**Rules:**

- Source registration is configuration-driven only; there is no runtime API to add/remove sources
- The config file is the single source of truth; the index state is derived, not authoritative
- If the config file is missing or unparseable at startup, lore-keeper must fail to start

---

## Hydration Service

**Responsibilities:**

- Knows: how to walk a registered repository's `docs/design-decisions/` path and enumerate all ADR files
- Does: fetches all ADR files from a newly registered `CorpusSource` and submits each to the Ingestion Pipeline

**Collaborators:**

- `DocumentFetcher` — retrieves file contents from GitHub
- `IngestionPipeline` — processes each fetched document

**Rules:**

- Hydration is idempotent: if a chunk already exists in the vector store with the same `ChunkId`, it is overwritten (upserted), not duplicated
- Hydration failure for individual ADRs does not abort hydration of remaining ADRs; each failure is logged and counted
- A `HydrationFailure` event is emitted if the total failure count exceeds a configurable threshold

---

## Event Subscriber

**Responsibilities:**

- Knows: which event subscription mode is active (queue-keeper or direct GitHub webhook); how to map an incoming event payload to a `CorpusSourceId`
- Does: receives ADR change events from the configured source; extracts changed file paths and change types; routes to Ingestion Pipeline if the source is registered

**Two implementations:**

**`QueueKeeperEventSubscriber`**: Uses the `queue-runtime` Rust library to subscribe to events published by queue-keeper. queue-keeper receives GitHub push webhooks and publishes them to the event queue (NATS JetStream). Leverages queue-runtime's at-least-once delivery and consumer replay semantics.

**`GitHubWebhookEventSubscriber`**: Listens on a configurable HTTP endpoint for direct GitHub webhook deliveries. Validates the `X-Hub-Signature-256` HMAC header before processing (secret sourced from secrets manager). Acknowledges the HTTP request immediately; processes asynchronously.

**Collaborators:**

- `SourceRegistry` — checks whether the event's repository is a registered source
- `IngestionPipeline` — delivers the `IngestionEvent`

**Rules:**

- Events from unregistered sources are discarded with a debug-level log entry (not an error)
- Event consumption is acknowledged to the queue only after the Ingestion Pipeline has accepted the event (queue mode)
- In webhook mode, HMAC validation failure results in HTTP 401 before any event processing
- Both implementations produce identical `IngestionEvent` types; the rest of the pipeline is mode-agnostic

---

## Signature Verifier

**Responsibilities:**

- Knows: the Ed25519 public keys for the ADR signing chain (loaded from Vault)
- Does: verifies the Ed25519 signature attached to an ADR document; returns a `SignatureVerification` result

**Collaborators:**

- `SecretStore` — reads public signing keys

**Rules:**

- If a signing key for the document's declared `signing_key_id` is not found in the secrets manager, the result is `SignatureMissing`, not `Passed`
- Keys are cached in memory for a configurable TTL; the secrets manager is not called on every document
- The verifier has no knowledge of what happens downstream; it only returns pass/fail

---

## ADR Parser

**Responsibilities:**

- Knows: the ADR markdown conventions (YAML frontmatter structure, standard section headings)
- Does: parses a Markdown ADR document into an `AdrBody` (metadata + sections)

**Collaborators:**

- None (pure function: string in, `AdrBody` out)

**Rules:**

- If required frontmatter fields are missing (`id`, `title`, `status`, `date`, `deciders`), the parser returns an error — not a partial result
- Unrecognised frontmatter fields are preserved but not promoted to the `AdrMetadata` type
- Section names are matched case-insensitively; the canonical names defined in vocabulary.md are used in the output regardless of how they appear in the source document

---

## Chunker

**Responsibilities:**

- Knows: the section-level chunking strategy; how to assign `ChunkId` values
- Does: takes an `AdrBody` and produces a list of `Chunk` objects, one per section

**Collaborators:**

- None (pure function: `AdrBody` in, `[]Chunk` out)

**Rules:**

- Each `Chunk` carries the full `AdrMetadata` of its parent ADR — metadata is not stored separately from chunks
- Sections that are absent from an ADR do not produce a `Chunk` (no empty chunks)
- `ChunkId` is deterministic: `{AdrId}:{SectionName}` — same document always produces the same IDs (enables idempotent upsert)

---

## Embedding Provider (Abstraction)

**Responsibilities:**

- Knows: nothing about ADRs; operates purely on text strings
- Does: converts a text string into a dense vector (embedding)

**Implementations:**

- `OllamaEmbeddingProvider` — calls a self-hosted Ollama instance running `nomic-embed-text`; default
- `OpenAICompatibleEmbeddingProvider` — calls any OpenAI-compatible API endpoint; opt-in via configuration

**Rules:**

- The abstraction takes text in and returns a vector out; it has no knowledge of chunks or ADRs
- Both query embeddings and document chunk embeddings use the same provider and model; mixing models is not permitted
- Model name and endpoint are configuration; the abstraction does not hard-code them

---

## Vector Store (Abstraction)

**Responsibilities:**

- Knows: stored chunks with their embeddings and metadata
- Does: similarity search given a query vector + filters; upsert chunks; delete chunks by `AdrId` or `ChunkId`

**Implementations:**

- `PgVectorStore` — uses PostgreSQL with pgvector extension; default

**Rules:**

- Search must support filtering by `AdrStatus` and `CorpusSourceId`
- Upsert is identified by `ChunkId` (idempotent; same ID overwrites)
- Delete by `AdrId` removes all chunks for that ADR

---

## Document Fetcher (Abstraction)

**Responsibilities:**

- Knows: how to retrieve file contents from a remote repository given a path
- Does: fetches individual file content by path + commit SHA; enumerates all ADR files in a directory path

**Implementations:**

- `GitHubDocumentFetcher` — uses GitHub API; authenticates via a token sourced from the secrets manager

**Rules:**

- Credentials are never embedded in configuration; always sourced from the secrets manager at runtime
- The fetcher returns raw file bytes; it has no knowledge of ADR format

---

## Secret Store (Abstraction)

**Responsibilities:**

- Knows: nothing — it is a pure pass-through to an external secrets manager
- Does: retrieves secret values by path/key

**Implementations:**

- `VaultSecretStore` — HashiCorp Vault (or any Vault-compatible API)
- Other implementations may be provided for different secrets managers

---

## Identity Provider (Abstraction)

**Responsibilities:**

- Knows: nothing about lore-keeper's domain
- Does: validates an OIDC bearer token and returns the claims (subject, roles, email)

**Implementations:**

- `OidcIdentityProvider` — validates against the configured OIDC provider's JWKS endpoint; provider-agnostic (any standards-compliant OIDC provider)

---

## Observability Emitter (Abstraction)

**Responsibilities:**

- Knows: the set of observable events (ingestion, query, signature failure, error)
- Does: emits structured log entries and Prometheus-compatible metrics

**Implementations:**

- Structured logger (JSON format) + Prometheus metrics endpoint
