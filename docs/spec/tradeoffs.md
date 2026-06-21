# Architectural Tradeoffs — lore-keeper

Answers to the six open questions from user-spec section 9, plus the implementation language decision.

---

## T-01 — Vector Store: pgvector vs. Qdrant

**Decision: pgvector (default), with a documented migration path to Qdrant**

### Analysis

| Criterion | pgvector | Qdrant |
|---|---|---|
| Operational overhead | Low — reuses existing Postgres instance | Medium — new service to deploy and maintain |
| Filtering capability | Standard SQL; adequate for status + source filters | Purpose-built payload filtering; more expressive |
| Performance at 1,000 ADRs | More than sufficient | Overkill; no measurable benefit |
| Performance at 10,000+ ADRs | Requires HNSW index tuning; manageable | Better native scaling |
| Data sovereignty | Inherits Postgres security model | Requires separate access control |
| Schema migration | Standard Postgres migrations | Qdrant collection versioning |

### Rationale

NFR-05 (operational simplicity) is a first-class constraint for a small team. At a corpus of ~1,000 ADRs (each producing ~4 chunks), the total vector count is ~4,000 records. pgvector with an HNSW index handles millions of vectors efficiently. There is no performance justification for Qdrant at this scale.

The `VectorStore` abstraction isolates all vector store interactions; migration to Qdrant is a single implementation swap. This migration path should be documented in an ADR if the corpus grows beyond ~10,000 ADRs or query latency degrades.

### Migration Trigger

If p95 query latency exceeds 3 seconds and profiling shows vector search as the bottleneck, migrate to Qdrant. Document the decision in an ADR at that time.

---

## T-02 — Embedding Model: Local vs. API

**Decision: self-hosted `nomic-embed-text` via Ollama as default; OpenAI-compatible API as opt-in override**

### Analysis

| Model | Dimensions | Quality | Ops burden | Data sovereignty |
|---|---|---|---|---|
| `nomic-embed-text` (local) | 768 | Good; strong multilingual and technical text | Ollama deployment on Scaleway VM | ✅ All data stays on-premises |
| `all-MiniLM-L6-v2` (local) | 384 | Adequate; lighter weight | Same as above | ✅ |
| OpenAI `text-embedding-3-small` (API) | 1536 | Excellent | API dependency; per-token cost | ❌ Data leaves infrastructure |

### Rationale

NFR-01 (data sovereignty) mandates that the default must be self-hosted. `nomic-embed-text` provides a good balance of quality and operational simplicity when run via Ollama — the same Ollama deployment likely already exists for CogWorks agents.

The `EmbeddingProvider` abstraction allows an `OpenAICompatibleEmbeddingProvider` to be swapped in via configuration for use cases where quality is critical and the user has explicitly opted in to external transmission. This must be an explicit configuration change with a clear acknowledgement (not a silent default).

**Important constraint**: query embeddings and document embeddings must use the same model. Changing the model requires re-embedding the entire corpus.

**GPU compute note**: `nomic-embed-text` via Ollama performs significantly faster on GPU. For interactive query latency targets (p95 ≤ 3s), GPU compute is recommended. If only CPU is available, `all-MiniLM-L6-v2` is a lighter alternative (faster on CPU, 384-dim, lower quality). Because of this requirement, lore-keeper may need to be deployed in an environment separate from the rest of the application stack, or use a remote Ollama endpoint on a GPU host. See [operations.md](operations.md).

---

## T-03 — MCP Server Hosting: Single process, no network topology assumptions

**Decision: single process, colocated with the query engine; consumer access via standard HTTPS with no specific network topology requirements**

### Analysis

Running the MCP server and query engine as a single deployable process:

- Reduces operational complexity (one container, one service definition)
- Eliminates network hop between MCP layer and business logic
- Simplifies observability (one log stream, one metrics endpoint)

For VS Code / Claude Code access:

- The MCP server exposes a standard HTTPS endpoint
- VS Code and Claude Code both support remote MCP servers over HTTPS
- How consumers reach lore-keeper (VPN, public endpoint, corporate network) is the operator's responsibility
- No local sidecar or special network configuration is required from lore-keeper itself

### VS Code Configuration Example

```json
{
  "mcp.servers": {
    "lore-keeper": {
      "url": "https://lore-keeper.yourdomain.example/mcp",
      "auth": "oidc"
    }
  }
}
```

---

## T-04 — Multi-Repo Ingestion: Dual Event Subscription Strategy

**Decision: two supported modes — queue-keeper (via `queue-runtime` Rust library) and direct GitHub webhooks; mode is configured per deployment**

### Problem

ADRs exist across multiple repositories, added dynamically. The system needs a way to receive push events from all registered repos without tight coupling.

### Option A — Queue-keeper mode (recommended for most deployments)

- [queue-keeper](https://github.com/pvandervelde/queue_keeper) receives GitHub push webhooks and publishes them to an event queue (NATS JetStream)
- lore-keeper uses the `queue-runtime` Rust library to subscribe to the queue
- **Pros**: at-least-once delivery with replay; decouples lore-keeper from GitHub network connectivity; queue-keeper handles webhook authentication centrally
- **Cons**: requires running queue-keeper and NATS; adds operational components

### Option B — Direct GitHub webhook mode

- GitHub sends push webhooks directly to lore-keeper's HTTP endpoint
- lore-keeper validates the `X-Hub-Signature-256` HMAC header
- **Pros**: no additional services required; simpler deployment for small teams
- **Cons**: lore-keeper must be publicly reachable from GitHub; no replay on missed events

### Event Routing (both modes)

- The event payload includes the repository identifier
- The Event Subscriber maps the repo identifier to a `CorpusSourceId` via the Source Registry
- Events from unregistered repos are silently discarded

### Config Reload

When `lore-keeper.toml` is updated with new sources, lore-keeper reconciles on SIGHUP or file change detection. No service restart is required.

---

## T-05 — Chunking Strategy: Section-Level vs. Fixed-Size

**Decision: section-level chunking (Context / Decision / Alternatives Considered / Consequences)**

### Rationale

ADRs have a well-defined, semantically meaningful section structure. Fixed-size chunking would:

- Split a single decision's rationale across multiple chunks, diluting relevance
- Create chunks with no natural semantic boundary
- Require overlap tuning that doesn't apply here

Section-level chunking:

- Preserves semantic coherence: each chunk answers one aspect of the decision
- Enables targeted retrieval: a query about "what were the alternatives considered" surfaces the Alternatives section specifically
- Makes `ChunkId` deterministic and human-readable
- Produces a predictable, manageable number of chunks per ADR (2–4)

### Edge Cases

- ADRs with non-standard section names: the parser maps common variants (e.g. "Alternatives" → `AlternativesConsidered`); unknown sections are preserved as a single additional chunk with the raw section heading as the name
- ADRs with very long sections (e.g. extensive alternatives list): section-level chunks may exceed typical embedding model context windows. Mitigation: the embedding model (`nomic-embed-text`) supports up to 8192 tokens, sufficient for all practical ADR section lengths. If a section exceeds this, it is truncated with a warning log.

---

## T-06 — `explain_decision` Implementation: Synthesis vs. Structured Return

**Decision: lore-keeper returns structured content; synthesis is the consuming agent's responsibility**

### Options Evaluated

| Option | Approach | Pros | Cons |
|---|---|---|---|
| A — Internal LLM synthesis | lore-keeper calls an LLM to generate prose | Consumer gets ready-to-use prose | Adds LLM dependency; synthesis quality varies; latency increases; harder to test |
| B — Structured return | lore-keeper returns parsed ADR fields; consumer synthesises | No LLM dependency; deterministic; fast; testable | Consumer must do synthesis work |

### Rationale

The primary consumers of `explain_decision` are AI agents (CogWorks pipeline) that have their own LLM capabilities. They can synthesise prose from structured content more reliably than a fixed internal prompt. For interactive engineer use, the structured fields are themselves readable and informative.

Adding an LLM call inside lore-keeper would:

- Add latency on every `explain_decision` call
- Create a non-deterministic output that is hard to test
- Require managing an LLM endpoint (separate from the embedding model)
- Introduce prompt injection risk (see [security.md](security.md))

The `AdrExplanation` type returns the four section texts in named fields. This is sufficient for any consuming agent to construct a natural language explanation.

---

## T-07 — Implementation Language

**Decision: Rust (mandatory)**

### Rationale

- Type safety and memory safety reduce a class of security vulnerabilities relevant to a content ingestion pipeline
- Strong async ecosystem (`tokio`) handles concurrent embedding and event processing
- `mcp-rs` SDK available for MCP server implementation
- Excellent Ollama client libraries available in Rust
- `sqlx` for type-safe Postgres/pgvector queries
- `queue-runtime` library is a Rust library (required for queue-keeper integration)
- Fast binary with low memory footprint suitable for small-team infrastructure

### Ecosystem Choices (for interface designer)

| Concern | Crate |
|---|---|
| Async runtime | `tokio` |
| MCP server | `mcp-rs` or equivalent |
| HTTP server/client | `axum` + `reqwest` |
| Database | `sqlx` |
| OIDC validation | `jsonwebtoken` + `reqwest` (JWKS fetch) |
| Event queue | `queue-runtime` (queue-keeper mode) |
| Ed25519 | `ed25519-dalek` |
| Config file parsing | `toml` + `serde` |
| Observability | `tracing` + `opentelemetry` + `prometheus` |
