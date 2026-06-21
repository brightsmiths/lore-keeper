# lore-keeper — Architecture Specification

| Field | Value |
|---|---|
| Version | 0.2 |
| Date | 2026-06-20 |
| Status | Draft — ready for interface designer |
| Source requirement | `.llm/user-spec.md` (OD-REQ-LK-001 v0.1) |

---

## What This Is

This folder contains the architectural specification for **lore-keeper** — a semantic search and knowledge retrieval service for engineering institutional knowledge (Architecture Decision Records).

Each file is self-contained and independently reviewable. Start here, then follow the links.

---

## Spec Files

| File | Purpose |
|---|---|
| [overview.md](overview.md) | System context, high-level design, key flows |
| [vocabulary.md](vocabulary.md) | Domain concepts with precise definitions |
| [responsibilities.md](responsibilities.md) | Component responsibilities (RDD-style: knows / does / collaborates) |
| [architecture.md](architecture.md) | Clean architecture layers, boundaries, data flow |
| [assertions.md](assertions.md) | Testable behavioral specifications (Given/When/Then) |
| [constraints.md](constraints.md) | Hard implementation rules the coder must enforce |
| [tradeoffs.md](tradeoffs.md) | Architectural decisions: vector store, embedding, MCP hosting, etc. |
| [security.md](security.md) | Threat model, authentication flow, integrity verification |
| [operations.md](operations.md) | Deployment topology, observability, ingestion pipeline |
| [edge-cases.md](edge-cases.md) | Non-standard flows and failure modes |
| [assumptions.md](assumptions.md) | Challenged assumptions and their resolutions |
| [testing.md](testing.md) | Testing strategy per layer |

---

## System in One Paragraph

lore-keeper ingests Architecture Decision Records from multiple GitHub repositories, stores them as section-level semantic embeddings in a vector database, and exposes them via an MCP (Model Context Protocol) server. Consumers — autonomous agents, engineers, and AI coding assistants — query it with natural language and receive ranked, attributed, integrity-verified results. The corpus is updated automatically when ADRs change, via either a queue-keeper event queue (using the `queue-runtime` Rust library) or direct GitHub webhooks. The set of watched repositories is defined in a config file (`lore-keeper.toml`) and reconciled on startup. Credentials and signing keys are sourced from a secrets manager at runtime.

---

## Key Architectural Decisions (Summary)

1. **Vector store: pgvector** — Reuses Postgres; sufficient for a corpus up to ~1,000 ADRs. See [tradeoffs.md](tradeoffs.md).
2. **Embedding: self-hosted `nomic-embed-text`** — Data sovereignty; configurable API backend as opt-in override. **Requires GPU/LLM compute access** — may need a separate deployment host.
3. **Chunking: section-level** — Each ADR section (Context / Decision / Alternatives / Consequences) is a separate chunk, all carrying full ADR metadata.
4. **`explain_decision` returns structured content** — lore-keeper does not synthesise; it returns parsed structured fields. The consuming agent does synthesis.
5. **MCP server: colocated with query engine** — Single process; consumers access via standard HTTPS with no specific network topology requirements.
6. **Corpus source registry: config file** — `lore-keeper.toml` lists corpus sources; lore-keeper reconciles on startup and on SIGHUP/file change. Vault stores secrets only.
7. **Event subscription: dual mode** — Queue-keeper (`queue-runtime` library) or direct GitHub webhooks; configured per deployment.
8. **Multi-repo: via CorpusSource** — Each registered repository is a `CorpusSource`; multiple repos handled natively.
9. **Implementation language: Rust** — Mandatory. Type safety, `tokio` async, `queue-runtime` integration.
10. **Authentication: generic OIDC** — Any standards-compliant OIDC provider; no provider-specific code.

---

## Workflow to Interface Designer

This spec defines **what** and **why**. The interface designer's job is to translate this into **how** and **where**:

1. Read [vocabulary.md](vocabulary.md) — these are the type names to use
2. Read [responsibilities.md](responsibilities.md) — these are the interfaces/traits to define
3. Read [architecture.md](architecture.md) — these are the module/package boundaries
4. Read [constraints.md](constraints.md) — these are the non-negotiable rules
5. Read [assertions.md](assertions.md) — these drive what error types are needed

The interface designer should organise code using **business domain names** (not architectural layer names). File structure should follow Rust crate conventions.

---

## Open Items

- ADR frontmatter conventions assumed from user-spec section 8 — confirmation required before finalising the parser implementation. See [assumptions.md](assumptions.md) items A-01, A-02.
- Ed25519 signature attachment format — a proposed approach is documented in [assumptions.md](assumptions.md) item A-03; confirm before implementing Signature Verifier.
