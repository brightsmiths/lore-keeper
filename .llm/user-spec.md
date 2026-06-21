# User Requirements Document — lore-keeper

| Field | Value |
|---|---|
| Document ID | OD-REQ-LK-001 |
| Version | 0.1 (draft) |
| Date | 2026-05-29 |
| Author | Patrick Reynolds, OffAxis Dynamics |
| Status | Draft — for architect review |
| Phase | Phase 5 (SpecLink / DesignLink / lore-keeper) |

---

## 1. Purpose

lore-keeper is a semantic search and knowledge retrieval service for OffAxis Dynamics engineering institutional knowledge. It allows humans and automated agents to ask natural language questions about architectural and design decisions and receive accurate, contextualised answers — without requiring the querier to know which document to look in or how the decision was worded.

The core problem it solves: as the decision log grows, new engineers and automated agents cannot efficiently find the rationale behind past decisions, leading to repeated debates, inconsistent implementations, and agents operating without necessary context.

---

## 2. Scope

### 2.1 In scope

- Semantic search over the ADR (Architecture Decision Record) corpus
- Retrieval of individual ADRs by identifier or keyword
- Synthesised natural language explanations of decisions, including their context and consequences
- Three consumer interfaces: autonomous agents (CogWorks pipeline), engineers querying interactively, and VS Code / Claude Code development sessions
- Git-event-driven ingestion pipeline for the ADR corpus
- Content integrity verification on ingested documents

### 2.2 Out of scope (initial release)

- Indexing of non-ADR content (Outline wiki, GitHub issues, Mattermost, code comments) — these are candidates for a future phase
- Authoring or modifying ADRs via lore-keeper
- Structured requirements traceability — that is the responsibility of SpecLink
- Interface registry and cross-domain change tracking — that is the responsibility of DesignLink

---

## 3. Stakeholders

| Stakeholder | Role | Primary interest |
|---|---|---|
| Patrick Reynolds | Founder / principal engineer | Service must fit the existing engineering platform and not require heavy ops overhead |
| CogWorks pipeline agents | Autonomous consumers | Reliable, fast, programmatic access to decision context |
| Future engineers and contractors | Interactive users | Fast answers to "why did we do it this way?" in plain language |
| Software architect (recipient of this document) | Designer | Clear boundaries, integration points, and non-functional requirements |

---

## 4. User Stories

### US-01 — Agent context retrieval

**As a** CogWorks pipeline agent (e.g. Triage Titan, Scope-Sage),
**I want to** query lore-keeper for relevant prior decisions given a task description or topic,
**so that** I can incorporate institutional context into my outputs without hallucinating policy or rationale.

**Acceptance criteria:**

- Agent can submit a natural language query and receive ranked, relevant ADR excerpts with source identifiers
- Response time is low enough to not materially delay the pipeline (see NFR-02)
- Agent can retrieve a specific ADR by its identifier (e.g. `ADR-0042`)
- Results include sufficient metadata (title, status, date, deciders) for the agent to reason about relevance

### US-02 — Engineer interactive query

**As an** engineer,
**I want to** ask a natural language question about why a particular technical decision was made,
**so that** I can understand the constraints and reasoning before making a related decision.

**Acceptance criteria:**

- Engineer receives a synthesised plain-language summary of the relevant decision(s), not just raw document excerpts
- The summary cites which ADRs it is drawing from
- Queries complete within a latency acceptable for interactive use (see NFR-02)
- The engineer can follow up to get the full ADR text

**Example queries:**

- "Why did we choose Authentik over Zitadel?"
- "What constraints drove the CAN FD bus architecture?"
- "What safety requirements govern brake authority?"

### US-03 — VS Code / Claude Code in-session context

**As an** engineer working in VS Code or Claude Code,
**I want** lore-keeper to be available as a tool in my AI-assisted development session,
**so that** the coding agent can automatically pull in relevant decision context when helping me implement something.

**Acceptance criteria:**

- lore-keeper is accessible as an MCP (Model Context Protocol) server from VS Code and Claude Code without additional configuration per-project
- The coding agent can call lore-keeper tools transparently as part of answering an implementation question
- No credentials or tokens need to be manually managed by the engineer in the local dev environment

### US-04 — Decision explanation

**As any** consumer (agent or engineer),
**I want to** request a plain-language explanation of a specific decision, including its context and consequences,
**so that** I can understand not just what was decided but why, and what it implies downstream.

**Acceptance criteria:**

- Given an ADR identifier, lore-keeper returns a structured explanation covering: the problem being solved, the decision made, the alternatives considered, and the stated consequences
- The explanation is synthesised from the ADR content, not just the raw text
- The source ADR is clearly attributed

### US-05 — Corpus browsing

**As an** agent or engineer,
**I want to** list available ADRs, optionally filtered by status or topic area,
**so that** I can discover what decisions exist without knowing what to search for.

**Acceptance criteria:**

- Consumer can retrieve a list of all ADRs with title, status, and date
- Consumer can filter by ADR status (e.g. accepted, superseded, deprecated, proposed)
- Results are paginated for large corpora

### US-06 — Automatic corpus updates

**As an** engineer,
**I want** lore-keeper's index to automatically update when ADRs are created or modified,
**so that** queries always reflect the current state of the decision log without manual re-indexing.

**Acceptance criteria:**

- A push to the relevant repository path triggers re-ingestion of changed ADRs within a defined time window (see NFR-03)
- Deletions or status changes in ADRs are reflected in the index
- Ingestion failures are surfaced as observable events (not silently dropped)

### US-07 — Content integrity

**As a** consumer relying on lore-keeper for decision context,
**I want** to trust that the content returned has not been tampered with since it was authored,
**so that** agents and engineers are not misled by corrupted or injected content.

**Acceptance criteria:**

- lore-keeper verifies Ed25519 signatures on ADR content at ingest time
- ADRs that fail signature verification are not indexed and the failure is logged
- Query responses indicate whether the source document passed integrity verification

---

## 5. Functional Requirements

### FR-01 — MCP server interface

lore-keeper must expose its capabilities as an MCP (Model Context Protocol) server. This is the primary and required interface. The following tools must be available:

| Tool | Purpose |
|---|---|
| `search_adrs` | Semantic search over the ADR corpus given a natural language query |
| `get_adr` | Retrieve a specific ADR by identifier |
| `list_adrs` | Browse available ADRs with optional status/topic filtering |
| `explain_decision` | Return a synthesised explanation of a specific ADR |

### FR-02 — Semantic search quality

Search results must be ranked by semantic relevance to the query. Keyword-only or exact-match search is not sufficient. The system must handle queries that use different terminology than the original ADR (e.g. querying "why did we pick our identity provider" must surface the Authentik decision even if the ADR uses the word "Authentik" rather than "identity provider").

### FR-03 — Metadata preservation

All indexed content must carry structured metadata enabling filtering and attribution: at minimum, ADR identifier, title, status, creation date, last-modified date, and deciders (authors). This metadata must be returned alongside search results.

### FR-04 — Git-event-driven ingestion

Ingestion must be triggered by repository push events, routed via the existing NATS JetStream event bus. The system must not require manual re-indexing steps. Incremental updates (only re-index changed files) are required.

### FR-05 — Ed25519 signature verification

The ingestion pipeline must verify Ed25519 signatures on ADR documents prior to indexing. Unsigned or invalid-signature documents must be rejected and not indexed. This verification step must be logged.

### FR-06 — Authentication and authorisation

Access to lore-keeper must be controlled via Authentik (OIDC). Unauthenticated requests must be rejected. Authorisation policy must be configurable (at minimum: all authenticated OffAxis Dynamics users can read; write/admin operations require elevated role).

### FR-07 — Observability

The service must emit metrics and structured logs compatible with the existing VictoriaMetrics and logging stack. Ingestion events, query events, signature failures, and error conditions must all be observable.

---

## 6. Non-Functional Requirements

### NFR-01 — Data sovereignty

All document content and embeddings must remain within the OffAxis Dynamics Scaleway infrastructure (EU jurisdiction). Use of external embedding APIs is permissible only as an explicit opt-in configuration — the default must be a self-hosted embedding model. No ADR content may be transmitted to a third party without explicit configuration and acknowledgement.

### NFR-02 — Query latency

- Interactive engineer queries: p95 response time ≤ 3 seconds
- Agent pipeline queries (non-interactive): p95 response time ≤ 5 seconds
- These targets assume a corpus of up to 1,000 ADRs; the architect should define scaling behaviour beyond this

### NFR-03 — Ingestion freshness

Following a qualifying push event, updated ADRs must be available in the search index within 5 minutes under normal operating conditions.

### NFR-04 — Availability

lore-keeper is an internal engineering tool, not customer-facing. A target of 99% monthly availability is acceptable. Scheduled maintenance windows are permissible with advance notice.

### NFR-05 — Operational simplicity

OffAxis Dynamics is a small team. The service must be deployable and maintainable without dedicated infrastructure engineering. Preference is strongly towards managed or self-managed services that do not require deep specialist knowledge to operate. Operational complexity is a first-class design constraint.

### NFR-06 — Deployment target

The service must be deployable to the existing Scaleway three-VM topology (Caddy / Authentik / Headscale / Vault / VictoriaMetrics stack). Containerised deployment (Docker Compose or equivalent) is expected.

---

## 7. Integration Constraints

| System | Relationship | Notes |
|---|---|---|
| NATS JetStream | Ingestion trigger source | Push events arrive via NATS; lore-keeper subscribes to relevant subjects |
| GitHub (ADR repos) | Corpus source | ADRs live in `docs/design-decisions/` within relevant repositories; markdown format with YAML frontmatter |
| Authentik | Identity provider | OIDC; lore-keeper is a relying party |
| VictoriaMetrics | Metrics sink | Prometheus-compatible scrape endpoint required |
| Caddy | Reverse proxy / TLS termination | lore-keeper sits behind Caddy; TLS is handled externally |
| Vault | Secrets management | Credentials and signing keys must be sourced from Vault, not environment variables or config files |

---

## 8. ADR Document Conventions (corpus assumptions)

The architect should design the ingestion pipeline against these existing conventions:

- ADRs are stored as Markdown files in `docs/design-decisions/` within the relevant repository
- Filenames follow the pattern `ADR-NNNN-short-title.md`
- YAML frontmatter is present on all ADRs and includes at minimum: `id`, `title`, `status`, `date`, `deciders`
- Standard sections within the ADR body: Context, Decision, Alternatives Considered, Consequences
- ADRs are Ed25519-signed as part of the existing content integrity chain

The architect should confirm these assumptions with the author before finalising the ingestion design.

---

## 9. Open Questions for the Architect

The following decisions are deliberately deferred to the architect. The author has preferences but these should be treated as inputs, not constraints.

1. **Vector store selection.** pgvector (lower operational overhead, reuses existing Postgres) vs. Qdrant (purpose-built, better filtering primitives). What are the architect's recommendations given the operational simplicity constraint (NFR-05) and a corpus of up to ~1,000 ADRs initially?

2. **Embedding model selection.** Local model (e.g. `nomic-embed-text`, `all-MiniLM-L6-v2`) vs. a configurable API backend. What are the quality vs. ops tradeoffs at this scale? Is a local model sufficient for the semantic search quality required by FR-02?

3. **MCP server hosting.** Should the MCP server run as a sidecar to the query engine, or as a separately deployable process? What are the implications for VS Code local development access (US-03) — does the engineer's machine need to reach the server directly, or does the Claude Code MCP integration handle proxying?

4. **Multi-repo ingestion.** ADRs may exist across multiple repositories. What is the recommended architecture for subscribing to push events across the full set of relevant repos without tight coupling?

5. **Chunking strategy.** The standard ADR section structure (Context / Decision / Alternatives / Consequences) suggests section-level chunking rather than fixed-size chunking. The architect should validate this and define the chunking approach.

6. **`explain_decision` implementation.** This tool requires synthesis, not just retrieval — it implies an LLM call to generate a plain-language summary from the raw ADR content. Should this be implemented within lore-keeper itself (adding an LLM dependency), or should lore-keeper return structured content and leave synthesis to the consuming agent?

---

## 10. Appendix — Glossary

| Term | Definition |
|---|---|
| ADR | Architecture Decision Record. A short document capturing a significant engineering or architectural decision, its context, and its consequences. |
| CogWorks | The OffAxis Dynamics AI engineering automation platform. A pipeline of specialised agents that automate engineering workflow tasks. |
| MCP | Model Context Protocol. An open protocol for exposing tools and resources to AI agents and coding assistants. |
| NATS JetStream | The message streaming backbone of the OffAxis Dynamics infrastructure. Used for event-driven service integration. |
| SpecLink | Planned OffAxis service for requirements traceability and safety case management. A separate concern from lore-keeper. |
| DesignLink | Planned OffAxis service for cross-domain interface registry and change management. A separate concern from lore-keeper. |
