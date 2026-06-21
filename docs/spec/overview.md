# Overview — lore-keeper

## System Context

lore-keeper is a read-mostly service: it ingests documents via an automated pipeline and answers queries from multiple consumer types. It makes no assumptions about the surrounding network topology or cloud provider — it is designed to run in any environment where its dependencies are reachable.

```mermaid
C4Context
    title lore-keeper — System Context

    Person(engineer, "Engineer", "Asks why decisions were made; works in VS Code / Claude Code")
    System_Ext(agents, "Automated Agents", "Pipeline agents querying for decision context")
    System_Ext(vscode, "VS Code / Claude Code", "AI-assisted development session")

    System(lorekeeper, "lore-keeper", "Semantic search and knowledge retrieval over ADR corpus")

    System_Ext(github, "GitHub", "ADR source repositories (docs/design-decisions/)")
    System_Ext(queuekeeper, "queue-keeper", "Optional: receives GitHub webhooks, publishes to event queue")
    System_Ext(oidc, "OIDC Provider", "Identity provider; authenticates all consumers")
    System_Ext(secrets, "Secrets Manager", "Credentials and signing keys (e.g. Vault)")
    System_Ext(ollama, "Ollama", "Self-hosted embedding model (requires GPU/LLM compute access)")

    Rel(engineer, lorekeeper, "Natural language query", "MCP / HTTPS")
    Rel(agents, lorekeeper, "Programmatic query", "MCP / HTTPS")
    Rel(vscode, lorekeeper, "In-session tool call", "MCP / HTTPS")
    Rel(queuekeeper, lorekeeper, "Push event (ADR changed)", "queue-runtime / NATS")
    Rel(lorekeeper, github, "Fetch ADR content + receive webhooks (direct mode)", "GitHub API / HTTP")
    Rel(lorekeeper, oidc, "Validate OIDC token", "OIDC")
    Rel(lorekeeper, secrets, "Read signing keys, credentials", "Secrets API")
    Rel(lorekeeper, ollama, "Embed text", "HTTP")
```

---

## High-Level Design

lore-keeper is structured around three concerns:

### 1. Corpus Management (Ingestion)

Keeps the search index current. Triggered by ADR change events, received either via a queue-keeper event queue (using the `queue-runtime` Rust library) or via direct GitHub webhooks — the mode is configured per deployment. On startup, reconciles the configured corpus source list (from the config file) with the current index state, triggering full hydration for any newly registered sources. Verifies Ed25519 signatures before indexing any content.

**Multi-repo support**: Each registered GitHub repository is a separate `CorpusSource`. lore-keeper natively handles ADRs spread across multiple repositories — there is no limit on the number of registered sources.

### 2. Search and Retrieval (Query)

Answers consumer queries. Converts natural language queries to embeddings (via Ollama), performs similarity search over the vector store, applies metadata filters, and returns ranked results with full attribution. Does not perform LLM synthesis — returns structured content for the consumer to synthesise.

### 3. Consumer Interface (MCP Server)

Exposes all capabilities as MCP tools. Validates OIDC tokens on every request. Routes tool calls to query or ingestion operations. Returns structured, attributed responses.

---

## Key Flows

### Query Flow

```
Consumer
  → MCP Server (validate OIDC token)
  → Query Engine
      → Embedding Provider (embed query text via Ollama)
      → Vector Store (similarity search + metadata filter)
      → Query Engine (rank, deduplicate, format)
  → MCP Server (format MCP response)
  → Consumer
```

### Ingestion Flow — Queue Mode (queue-keeper)

```
queue-keeper (receives GitHub webhook, publishes to queue)
  → queue-runtime subscriber
  → Event Subscriber
      → Source Registry (is this repo registered?)
      → [if yes] Ingestion Pipeline
          → Document Fetcher (fetch changed files from GitHub API)
          → Signature Verifier (verify Ed25519 signature)
          → [if valid] ADR Parser (extract frontmatter + sections)
          → Chunker (split into section-level chunks)
          → Embedding Provider (embed each chunk)
          → Vector Store (upsert chunks)
      → [if no] discard + log
```

### Ingestion Flow — Direct Webhook Mode

```
GitHub (push event webhook)
  → HTTP endpoint on lore-keeper
  → Webhook Validator (verify GitHub HMAC signature)
  → Event Subscriber (same interface as queue mode)
  → [identical pipeline from Source Registry onward]
```

### Startup / Source Registration Flow

```
lore-keeper starts
  → Config File Reader (read corpus source list from lore-keeper.toml)
  → Source Registry
      → Vector Store (query current indexed sources)
      → diff: new sources → Hydration Service
          → Document Fetcher (walk docs/design-decisions/)
          → [for each ADR] → Ingestion Pipeline
      → diff: removed sources → Vector Store (mark/delete indexed ADRs)
```

---

## Corpus Assumptions

Confirmed from user-spec section 8:

- ADRs stored as Markdown in `docs/design-decisions/` within each registered repository
- Filenames: `ADR-NNNN-short-title.md`
- YAML frontmatter present on all ADRs: `id`, `title`, `status`, `date`, `deciders` (minimum)
- Standard body sections: `## Context`, `## Decision`, `## Alternatives Considered`, `## Consequences`
- All ADRs are Ed25519-signed; proposed signature format detailed in [assumptions.md](assumptions.md) item A-03

> ⚠️ These conventions have not been formally confirmed. See [assumptions.md](assumptions.md) items A-01 and A-02.

---

## Deployment Considerations

lore-keeper makes **no assumptions** about the surrounding network infrastructure (reverse proxy, VPN, cloud provider). It exposes standard HTTP endpoints and connects to its dependencies via configurable URLs.

### Ollama / GPU Compute

The embedding component requires Ollama with `nomic-embed-text`. For acceptable performance, Ollama should run on a host with GPU or LLM-optimised compute. This may require a **separate deployment environment** from the rest of the lore-keeper stack. The `EmbeddingProvider` abstraction supports a remote Ollama instance — it does not need to be co-located.

---

## Scale Targets

| Metric | Target |
|---|---|
| Initial corpus | ≤ 1,000 ADRs across all registered repos |
| Interactive query latency | p95 ≤ 3 seconds |
| Agent pipeline query latency | p95 ≤ 5 seconds |
| Ingestion freshness | ≤ 5 minutes from qualifying push event |
| Monthly availability | ≥ 99% |

Scaling behaviour beyond 1,000 ADRs: linear degradation expected in pgvector; migration path to Qdrant documented in [tradeoffs.md](tradeoffs.md).
