# Architecture — lore-keeper

## Clean Architecture Layers

lore-keeper follows a strict dependency rule: business logic depends only on abstractions; infrastructure depends on business logic.

```
┌─────────────────────────────────────────────────────────┐
│  CONSUMER INTERFACE                                       │
│  MCP Server — protocol layer, auth, routing              │
├─────────────────────────────────────────────────────────┤
│  BUSINESS LOGIC                                           │
│  Query Engine, Ingestion Pipeline, Source Registry,      │
│  Hydration Service, ADR Parser, Chunker, Signature        │
│  Verifier, Event Subscriber                              │
├─────────────────────────────────────────────────────────┤
│  ABSTRACTIONS (Interfaces / Traits)                       │
│  VectorStore, EmbeddingProvider, DocumentFetcher,         │
│  EventBus, SecretStore, IdentityProvider,                │
│  ObservabilityEmitter                                    │
├─────────────────────────────────────────────────────────┤
│  INFRASTRUCTURE (Implementations)                         │
│  PgVectorStore, OllamaEmbeddingProvider,                 │
│  GitHubDocumentFetcher,                                  │
│  QueueKeeperEventSubscriber,                             │
│  GitHubWebhookEventSubscriber,                           │
│  VaultSecretStore, OidcIdentityProvider                  │
└─────────────────────────────────────────────────────────┘
```

**Dependency rule**: arrows point inward only. Business logic never imports infrastructure.

---

## Module Boundaries

The interface designer should organize code into modules aligned with **business concerns**, not architectural layers. Suggested grouping by domain activity:

| Domain Activity | Contains |
|---|---|
| `search` | QueryEngine, SearchQuery, SearchResult, SearchResponse |
| `config` | ConfigFileReader, config reload (SIGHUP/file watch) |
| `ingestion` | IngestionPipeline, AdrParser, Chunker, SignatureVerifier, IngestionEvent |
| `documents` | AdrBody, AdrMetadata, AdrSection, AdrStatus, Chunk, Embedding |
| `mcp` | MCP Server, tool definitions, request/response adapters |
| `infrastructure` | All infrastructure implementations (one sub-module per external system) |

> Note: these are business domain groupings, not file path prescriptions. The interface designer decides the physical file structure using language conventions.

---

## What Crosses Each Boundary

### Consumer Interface → Business Logic

- Inbound: validated auth claims + raw tool parameters
- Outbound: structured result objects (`SearchResponse`, `RetrievedAdr`, `AdrExplanation`, paginated ADR list)
- The MCP server **never** passes raw HTTP request objects into business logic

### Business Logic → Abstractions

- Business logic calls abstraction methods with domain types only
- No framework types, no HTTP response objects, no database cursors cross this boundary

### Abstractions → Infrastructure

- Infrastructure returns domain types or primitives (e.g. `Chunk`, `AdrBody`, `SignatureVerification`)
- Infrastructure never returns raw database rows, raw HTTP responses, or third-party SDK types to business logic

---

## Data Model

### Vector Store Schema (logical)

Each stored record represents one `Chunk`:

| Field | Type | Notes |
|---|---|---|
| `chunk_id` | string | Primary key; `{AdrId}:{SectionName}` |
| `adr_id` | string | Parent ADR identifier |
| `corpus_source_id` | string | Which repo this came from |
| `section_name` | string | Context / Decision / AlternativesConsidered / Consequences |
| `text` | string | Raw section text |
| `embedding` | vector | Dense vector; dimensionality depends on model |
| `title` | string | From ADR metadata |
| `status` | string | From ADR metadata |
| `date` | date | From ADR metadata |
| `deciders` | string[] | From ADR metadata |
| `integrity_verified` | bool | Whether Ed25519 verification passed at ingest time |
| `ingested_at` | timestamp | When this chunk was last indexed |

### Source Registry State (logical)

Stored in Vault (read-only for lore-keeper):

```
corpus_sources:
  - id: "owner/repo-name"
    url: "https://github.com/owner/repo-name"
    adr_path: "docs/design-decisions"
    nats_subject_prefix: "github.push.owner.repo-name"
```

### Source Registry State (logical)

Stored in `lore-keeper.toml` (non-secret config file):

```toml
[[corpus.sources]]
id = "owner/repo-name"
url = "https://github.com/owner/repo-name"
adr_path = "docs/design-decisions"
nats_subject_prefix = "github.push.owner.repo-name"  # queue-keeper mode only
```

lore-keeper tracks hydration state separately (derived from the vector store itself — implementation detail for the interface designer).

---

## Authentication Flow

```mermaid
sequenceDiagram
    participant Consumer
    participant MCPServer
    participant OIDCProvider

    Consumer->>MCPServer: MCP request + Bearer token
    MCPServer->>OIDCProvider: JWKS validate token
    OIDCProvider-->>MCPServer: Claims (sub, roles, email)
    MCPServer->>MCPServer: Check required role for tool
    MCPServer->>QueryEngine: Validated request
    QueryEngine-->>MCPServer: Result
    MCPServer-->>Consumer: MCP response
```

- Token validation happens at the MCP Server layer on every request
- Roles are checked per-tool (all authenticated users can call read tools; admin role required for any future write operations)
- The MCP Server does not cache auth decisions
- Any reverse proxy (TLS termination etc.) is the operator's responsibility and is not modelled here

---

## Ingestion Sequence (Push Event)

Shown for queue-keeper mode; webhook mode is identical from `EventSubscriber` onward.

```mermaid
sequenceDiagram
    participant EventSource
    participant EventSubscriber
    participant SourceRegistry
    participant IngestionPipeline
    participant SignatureVerifier
    participant AdrParser
    participant Chunker
    participant EmbeddingProvider
    participant VectorStore
    participant ObservabilityEmitter

    EventSource->>EventSubscriber: Push event (repo, changed files)
    EventSubscriber->>SourceRegistry: Is repo registered?
    alt Not registered
        SourceRegistry-->>EventSubscriber: No
        EventSubscriber->>ObservabilityEmitter: Log discard (debug)
    else Registered
        SourceRegistry-->>EventSubscriber: Yes, CorpusSource
        EventSubscriber->>IngestionPipeline: IngestionEvent
        loop For each changed file
            IngestionPipeline->>SignatureVerifier: Verify document
            alt Signature invalid
                SignatureVerifier-->>IngestionPipeline: Failed
                IngestionPipeline->>ObservabilityEmitter: Log rejection + metric
            else Signature valid
                SignatureVerifier-->>IngestionPipeline: Passed
                IngestionPipeline->>AdrParser: Parse document
                AdrParser-->>IngestionPipeline: AdrBody
                IngestionPipeline->>Chunker: Chunk AdrBody
                Chunker-->>IngestionPipeline: []Chunk
                loop For each Chunk
                    IngestionPipeline->>EmbeddingProvider: Embed chunk text
                    EmbeddingProvider-->>IngestionPipeline: Embedding
                end
                IngestionPipeline->>VectorStore: Upsert chunks
                IngestionPipeline->>ObservabilityEmitter: Log success + metric
            end
        end
        EventSubscriber->>EventSource: Acknowledge message
    end
```

---

## Startup / Reconciliation Sequence

```mermaid
sequenceDiagram
    participant LoreKeeper
    participant ConfigFileReader
    participant SourceRegistry
    participant VectorStore
    participant HydrationService

    LoreKeeper->>ConfigFileReader: Read lore-keeper.toml
    ConfigFileReader-->>LoreKeeper: []CorpusSource config
    LoreKeeper->>VectorStore: Query indexed source IDs
    VectorStore-->>LoreKeeper: []currently indexed CorpusSourceId
    LoreKeeper->>SourceRegistry: Reconcile (config vs index)
    SourceRegistry->>SourceRegistry: Diff: new sources, removed sources
    loop For each new source
        SourceRegistry->>HydrationService: Hydrate(CorpusSource)
        Note over HydrationService: Walks docs/design-decisions/, submits each ADR to IngestionPipeline
    end
    loop For each removed source
        SourceRegistry->>VectorStore: Delete all chunks for CorpusSourceId
    end
```

---

## MCP Tools — Interface Summary

| Tool | Input | Output | Auth |
|---|---|---|---|
| `search_adrs` | query text, optional status filter, optional source filter, pagination | `SearchResponse` (ranked `SearchResult` list) | Any authenticated user |
| `get_adr` | `AdrId` | `RetrievedAdr` | Any authenticated user |
| `list_adrs` | optional status filter, optional source filter, pagination | Paginated list of `AdrMetadata` | Any authenticated user |
| `explain_decision` | `AdrId` | `AdrExplanation` (structured fields, not prose) | Any authenticated user |

All tools return the `integrityVerified` flag on content sourced from indexed documents.
