# Assumptions — lore-keeper

Assumptions made during architectural design, with the reasoning for accepting or challenging each one.

---

## A-01 — ADR frontmatter fields are stable and sufficient

**Assumed**: All ADRs in all registered repositories have YAML frontmatter with at minimum the fields: `id`, `title`, `status`, `date`, `deciders`.
**Source**: user-spec section 8.
**Challenged because**: "Existing convention" assumptions frequently have exceptions — older ADRs may predate the convention, or different repos may use different field names.
**Resolution**: Accept as a design input. The ADR Parser must handle missing required fields as an error (not a silent default). The ingestion pipeline logs parse failures so they are visible. If a repo has non-conforming ADRs, they will be rejected and visible in the observability stack.
**Impact**: Parser design explicitly handles missing required fields.
**Status**: ⚠️ Requires confirmation before finalising the parser implementation.

---

## A-02 — Standard section headings are consistent across repos

**Assumed**: All ADRs use the four standard section headings: `Context`, `Decision`, `Alternatives Considered`, `Consequences` (case-insensitive variants acceptable).
**Source**: user-spec section 8.
**Challenged because**: Different engineers or different repos may use variant headings (e.g. "Background", "Rationale", "Options Considered").
**Resolution**: Accept as primary design input. The parser handles common variants (see EC-ING-01 in edge-cases.md). Non-matching sections are preserved as a generic `Body` chunk. This degrades chunking quality but does not prevent indexing.
**Status**: ⚠️ Requires confirmation. A sample of ADRs from the actual repositories should be reviewed before finalising the parser's section mapping table.

---

## A-03 — Ed25519 signature format: proposed approach

**Assumed**: All ADRs are signed with Ed25519. The signature is attached as two YAML frontmatter fields:
- `signature`: base64url-encoded Ed25519 signature
- `signing_key_id`: identifier of the key used to sign

The **signed payload** is the canonical UTF-8 byte representation of the ADR body (everything after the closing `---` of the YAML frontmatter block), normalised to LF line endings.

**Rationale for this format**:
- Self-contained: no separate `.sig` files, no out-of-band metadata
- Human-readable: the signature is visible in the ADR itself
- Standard: works with any YAML-aware tool
- Deterministic: the signed payload is unambiguously defined (body only, LF-normalised)
- Git-friendly: the frontmatter fields are part of the committed file

**Source**: Proposed by architect (2026-06-20); to be confirmed by the author.
**Impact**: Defines the Signature Verifier's parsing logic and the signing tool's output format.
**Status**: ⚠️ **Action required**: Confirm or amend this format. If the existing signing toolchain uses a different format, the verifier design must be updated.

---

## A-04 — Event subscription uses the `queue-runtime` Rust library

**Assumed**: In queue-keeper mode, lore-keeper uses the `queue-runtime` Rust library to subscribe to events published by queue-keeper (https://github.com/pvandervelde/queue_keeper). queue-keeper receives GitHub push webhooks and publishes them to an event queue (NATS JetStream). The `queue-runtime` library handles the NATS connection, consumer management, and at-least-once delivery semantics.

**Source**: Confirmed by user (2026-06-20).
**Impact**: The `EventSubscriber` queue-keeper implementation depends on `queue-runtime`. Subject naming conventions are governed by that library's conventions and queue-keeper's configuration.
**Status**: ✅ Accepted. Review `queue-runtime` API and subject schema before implementing `QueueKeeperEventSubscriber`.

---

## A-05 — ADR content integrity chain is compatible with inline verification

**Assumed**: lore-keeper can verify Ed25519 signatures independently, using only the document content and public keys from the secrets manager, without needing to call another service.
**Source**: Architectural requirement for operational simplicity (NFR-05).
**Challenged because**: If the signing chain requires a separate integrity-verification service or a custom verification protocol, lore-keeper cannot perform standalone verification.
**Resolution**: Proceeding with the assumption that self-contained verification is possible, consistent with the proposed format in A-03. If a separate service call is required, a `SignatureVerificationService` abstraction will be needed.
**Status**: ⚠️ Resolve alongside A-03.

---

## A-06 — pgvector is available on the target Postgres instance

**Assumed**: A Postgres instance with the `pgvector` extension is available (either existing or provisioned as part of the lore-keeper stack).
**Source**: Vector store decision (tradeoffs.md T-01).
**Challenged because**: Some managed Postgres services restrict extension installation.
**Resolution**: Accept for design purposes. If an existing Postgres instance cannot support pgvector, lore-keeper deploys its own Postgres container in the Compose stack. The `VectorStore` abstraction is unaffected either way.
**Status**: ✅ Accepted with known fallback. Confirm Postgres version supports pgvector (requires Postgres 13+; well-tested on 15–16).

---

## A-07 — Ollama is available (shared or dedicated)

**Assumed**: An Ollama instance with `nomic-embed-text` is available, either shared with another application or deployed as part of the lore-keeper stack. It may run on a separate GPU host.
**Source**: Embedding model decision (tradeoffs.md T-02).
**Challenged because**: Ollama requires GPU compute for acceptable performance, which may not be available on the same host as lore-keeper.
**Resolution**: Accept for design purposes. Ollama is configured via an endpoint URL; it does not need to be co-located. If no Ollama instance exists, it is included in the lore-keeper Compose stack (noting the GPU compute requirement).
**Status**: ✅ Accepted. Document the GPU requirement clearly for operators.

---

## A-08 — Dynamic source registration is configuration-only (Option B)

**Assumed**: Corpus sources are managed by editing the `lore-keeper.toml` config file and triggering a config reload (SIGHUP or file-change detection). There is no runtime API to add/remove sources.
**Source**: Explicit user confirmation during architectural review (2026-05-29).
**Challenged because**: If engineers need to add sources frequently, a runtime API would reduce friction. The user has confirmed that config-file management is acceptable.
**Resolution**: Accepted as a hard decision. The Source Registry does not expose a mutation API. Config reloads without restart (via SIGHUP or file watch) minimise operational impact when adding new sources.
**Status**: ✅ Accepted by user decision.
