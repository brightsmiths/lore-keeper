# Implementation Constraints — lore-keeper

Hard rules that the coder must enforce. These are not preferences — deviating from these requires an explicit architectural decision.

---

## Implementation Language

- **Rust is the mandatory implementation language**
- Use `tokio` as the async runtime
- Use `tracing` + `opentelemetry` for observability
- See [tradeoffs.md](tradeoffs.md) T-07 for the recommended crate ecosystem

---

## Module Boundaries

- Business logic (Query Engine, Ingestion Pipeline, Source Registry, etc.) must **never** import infrastructure implementations directly
- Business logic depends only on **abstractions** (interfaces / abstract base classes / protocols)
- Infrastructure implementations are wired together at the application entry point only (dependency injection at startup)
- The MCP Server is a **routing and protocol layer only** — no business logic, no domain validation beyond input parsing

---

## Type System

- All domain identifiers must use **distinct types** (not bare strings): `AdrId`, `CorpusSourceId`, `ChunkId` must be distinguishable at the type level or wrapped in named types
- `AdrStatus` must be an **enumeration** — never a raw string in business logic
- All domain operations that can fail must return a **result type** or raise a typed exception — not return `None` or `False` on failure
- No use of untyped or `Any`-equivalent types in business logic or interface definitions

---

## Error Handling

- **Expected errors are values, not exceptions**: `AdrNotFound`, `SignatureInvalid`, `InvalidQuery`, etc. are returned as typed results, not raised as exceptions
- **Unexpected errors** (infrastructure failures: database unreachable, Vault down, Ollama timeout) may be raised as exceptions and caught at the service boundary
- Every error type must include enough context for debugging: at minimum the failing identifier, the operation attempted, and the reason
- Errors from infrastructure implementations must be **wrapped** before crossing into business logic — no raw database errors, HTTP errors, or third-party SDK exceptions should surface in business logic

---

## Security Rules (Non-Negotiable)

- **No secret in config files, environment variables, or images**: all credentials come from the secrets manager at runtime. The config file (`lore-keeper.toml`) contains only non-sensitive settings.
- **Token validation on every request, no bypass**: the MCP Server must validate the OIDC token before routing, with no debug mode or internal shortcut that skips auth
- **Signature verification is the first step of ingestion**: there is no code path that indexes a document without passing through the Signature Verifier first
- **Input validation at the MCP boundary**: all tool inputs are validated before passing to business logic; filter enums are checked against known values; query strings are validated (non-empty, length limit)
- **Prompt injection defence**: all content returned from indexed ADRs must be clearly typed as document content in the MCP response schema, not as instructions. Tool descriptions must warn consumers that result text is user-controlled content.

---

## Data Integrity

- **Upsert semantics**: vector store writes are always upserts keyed on `ChunkId`, never blind inserts
- **Transactional ingestion per document**: all chunks for a single ADR are either all committed or none are — no partial indexing
- **Idempotent hydration**: re-running hydration for the same source must not create duplicate chunks
- **`integrityVerified` flag is immutable**: once set at ingest time, it is not recalculated at query time

---

## Performance

| Operation | Target | Measured at |
|---|---|---|
| `search_adrs` end-to-end | p95 ≤ 3 seconds | 1,000 ADR corpus |
| `get_adr` | p95 ≤ 1 second | Any corpus size |
| `list_adrs` | p95 ≤ 1 second | 1,000 ADR corpus |
| `explain_decision` | p95 ≤ 1 second | Any corpus size |
| Single ADR ingestion | p95 ≤ 30 seconds | Excluding hydration |
| Push event to index available | p95 ≤ 5 minutes | End-to-end |

---

## Observability (Mandatory Events)

The following events **must** be logged and metered. Silent failure is not permitted:

| Event | Required |
|---|---|
| Document rejected (any reason) | ✅ Log + metric |
| Signature verification failure | ✅ Log + metric |
| Ingestion success | ✅ Log + metric |
| Authentication rejection | ✅ Log + metric |
| Secrets manager read failure | ✅ Log + metric |
| Source reconciliation outcome | ✅ Log |
| Hydration start and end (success or failure) | ✅ Log + metric |

---

## Testing

- Business logic must have **unit tests** with no infrastructure dependencies (all external systems mocked via test doubles)
- Each abstraction must have **contract tests** that verify any implementation satisfies the interface's expected behaviour
- The Signature Verifier must have tests using real Ed25519 key pairs (not mocked cryptography)
- The ADR Parser must have tests covering: valid ADR, missing required fields, non-standard sections, empty sections
- Integration tests must cover: full ingestion flow (push event → indexed chunk), full query flow (query → ranked results)
- There must be at least one end-to-end test against a real pgvector instance and a real Ollama instance (in CI with Docker Compose)

---

## Deployment

- The service must be deployable from a single `docker compose up` command (no manual pre-steps beyond secrets manager configuration and config file setup)
- Schema migrations run automatically on startup before the service accepts traffic
- The service must not serve requests (readiness check fails) until all infrastructure connections (secrets manager, Postgres, Ollama, event subscriber) are verified
- lore-keeper must handle **SIGTERM** gracefully: drain in-flight requests, flush metrics, close event subscriber connection cleanly. Allow up to 30 seconds for graceful shutdown.
- lore-keeper must handle **SIGHUP** by reloading `lore-keeper.toml` and reconciling source registry changes without restarting

---

## Versioning and Compatibility

- The MCP tool interface must be versioned. Breaking changes to tool schemas require a new tool name or version suffix — existing tool signatures must not change in a backwards-incompatible way without a migration path.
- The vector store schema must be managed by versioned migration scripts. The service must not modify the schema at runtime outside of migrations.
- Embedding model changes require a full corpus re-embedding. This must be an explicit operator action (not automatic), documented as a runbook step.
