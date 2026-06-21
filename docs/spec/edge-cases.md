# Edge Cases — lore-keeper

Non-standard flows and failure modes that the implementation must handle explicitly.

---

## Ingestion Edge Cases

### EC-ING-01 — ADR with no standard sections

**Scenario**: An ADR exists with a valid frontmatter but body text that does not match any of the four standard section headings.
**Handling**: The ADR parser captures the full body as a single chunk with section name `Body`. The ADR is indexed; a warning is logged. This allows non-conforming ADRs to be searchable while making the non-conformance visible.

### EC-ING-02 — ADR section exceeds embedding model context window

**Scenario**: The `AlternativesConsidered` section of an ADR is extremely long (e.g. extensive comparison tables).
**Handling**: The section text is truncated to the model's maximum context window (8192 tokens for `nomic-embed-text`) before embedding. A warning is logged with the ADR ID, section name, and the number of tokens truncated. The full text is still stored in the vector store; only the embedding is based on the truncated text.

### EC-ING-03 — Push event references a file that no longer exists

**Scenario**: A push event indicates a file was deleted, but when the Document Fetcher tries to confirm, the file is already gone.
**Handling**: A deletion event is treated as a normal deletion — all chunks for that ADR ID are removed. The Document Fetcher returning "not found" on a deletion event is expected behaviour, not an error.

### EC-ING-04 — Push event references a non-ADR file

**Scenario**: A push event includes changes to `docs/design-decisions/README.md` or a file not matching the `ADR-NNNN-*.md` pattern.
**Handling**: The Ingestion Pipeline applies a filename pattern check before processing. Non-ADR files are silently skipped with a debug log.

### EC-ING-05 — Duplicate ingestion of the same ADR

**Scenario**: A push event triggers ingestion of `ADR-0042` while a hydration run is already indexing it.
**Handling**: Upsert semantics in the vector store (keyed on `ChunkId`) ensure the last writer wins. This is safe because both are ingesting the same document. Race condition between hydration and push event on the same ADR is acceptable — the final state is consistent.

### EC-ING-06 — ADR identifier in frontmatter does not match filename

**Scenario**: The file is named `ADR-0042-foo.md` but the frontmatter `id` field says `ADR-0043`.
**Handling**: The frontmatter `id` field is canonical. The filename is used only for initial file discovery (pattern matching). A warning is logged noting the mismatch. The ADR is indexed under the frontmatter ID.

### EC-ING-07 — ADR with valid frontmatter but entirely empty sections

**Scenario**: A section heading exists but has no text below it (e.g. `## Decision\n\n## Consequences`).
**Handling**: Empty sections do not produce chunks (per Chunker rule in responsibilities.md). The ADR is indexed with only its non-empty sections. A debug log records which sections were skipped.

---

## Source Registry Edge Cases

### EC-SRC-01 — Repository renamed on GitHub

**Scenario**: A corpus source `owner/old-repo` is renamed to `owner/new-repo` on GitHub.
**Handling**: The old `CorpusSourceId` in the config file becomes invalid (GitHub will redirect, but the queue-keeper event subject or webhook delivery will reflect the new name). Resolution requires:

1. Engineer updates `lore-keeper.toml`: removes `owner/old-repo`, adds `owner/new-repo`
2. lore-keeper reloads config (SIGHUP or file change detection)
3. On reconciliation: lore-keeper deregisters `owner/old-repo` (deletes its chunks), registers `owner/new-repo` (triggers hydration)
4. There is a brief period where the old content is removed before the new content is re-indexed. This is acceptable given the 5-minute freshness SLA.

### EC-SRC-02 — GitHub access token revoked mid-hydration

**Scenario**: The GitHub API token in the secrets manager is rotated while a hydration run is in progress.
**Handling**: The Document Fetcher returns an authentication error. The hydration run logs a `HydrationFailure` event and stops. On the next config reload or restart, reconciliation detects that the source was not fully hydrated and re-triggers hydration (with the new token available from the secrets manager).

### EC-SRC-03 — Config file corpus source list is empty

**Scenario**: `lore-keeper.toml` exists but has no `[[corpus.sources]]` entries (all sources removed).
**Handling**: Source Registry reconciles by removing all currently indexed content. lore-keeper remains running and operational (queries return empty results). This is treated as a valid configuration, not an error. A warning is logged.

### EC-SRC-04 — Config file is missing or unreadable at startup

**Scenario**: `lore-keeper.toml` is missing or cannot be parsed.
**Handling**: lore-keeper fails to start with a clear error message identifying the missing or invalid config file. The distinction between "file not found", "file unreadable", and "file invalid TOML" should be explicit in the error.

### EC-SRC-05 — A new source's `docs/design-decisions/` directory does not exist

**Scenario**: A repository is registered in Vault but has no ADRs yet (or uses a different path).
**Handling**: Hydration completes with zero documents indexed. A warning is logged noting the empty directory. This is not a failure — the source is registered and will receive push events when ADRs are added.

---

## Query Edge Cases

### EC-QRY-01 — Query returns zero results

**Scenario**: A valid query finds no semantically similar chunks.
**Handling**: Returns an empty `SearchResponse` with `totalCount = 0`. Not an error.

### EC-QRY-02 — Embedding service unavailable during query

**Scenario**: Ollama is down when a `search_adrs` call arrives.
**Handling**: Returns a service error to the consumer (500-equivalent in MCP terms). The error is logged and metered. The query is not retried automatically — the consumer is responsible for retry logic.

### EC-QRY-03 — Query during corpus hydration

**Scenario**: A `search_adrs` query arrives while a large hydration run is still in progress.
**Handling**: Queries run against whatever is currently in the vector store. Partial results are returned with no special flag (the hydration is a background operation). This is expected and acceptable — the freshness SLA allows for this window.

### EC-QRY-04 — `get_adr` for an ADR whose chunks were partially deleted

**Scenario**: A deletion event removed some but not all chunks for an ADR (e.g. due to a crashed ingestion run).
**Handling**: `get_adr` assembles the ADR from whatever chunks are present. Missing sections are absent in the response. A warning is logged. This is a transient state that should self-correct on the next push event or restart.

---

## Signature Verification Edge Cases

### EC-SIG-01 — Signing key TTL expires during a batch ingestion

**Scenario**: The signing key cache TTL expires while processing a large hydration batch.
**Handling**: The next key lookup refreshes the cache from the secrets manager. This is transparent to the ingestion pipeline; the only effect is a secrets manager API call on the first document after TTL expiry.

### EC-SIG-02 — Secrets manager returns a malformed key

**Scenario**: A key in the secrets manager is corrupted or in an unexpected format.
**Handling**: The signature verifier logs an error and returns `Failed` for any document that references that key ID. Other key IDs are unaffected. An error metric is incremented.

### EC-SIG-03 — ADR has a valid signature but the content was re-encoded (e.g. line endings)

**Scenario**: A CI pipeline normalises line endings (CRLF → LF) after signing, causing the signature to fail.
**Handling**: The signature verifier rejects the document. This is the correct behaviour — the content has changed from what was signed. The resolution is to fix the CI pipeline, not to relax verification. The failure is logged with sufficient detail for diagnosis.

---

## Event Subscriber Edge Cases

### EC-EVT-01 — queue-keeper connection lost during ingestion (queue mode)

**Scenario**: lore-keeper loses its queue-runtime/NATS connection while an ingestion event is in flight.
**Handling**: queue-runtime’s at-least-once delivery means the event will be redelivered on reconnect. The ingestion pipeline’s upsert semantics ensure reprocessing the same event is safe (idempotent).

### EC-EVT-02 — queue-keeper unavailable at startup (queue mode)

**Scenario**: The NATS / queue-keeper service is not reachable when lore-keeper starts.
**Handling**: lore-keeper logs an error and retries the connection with exponential backoff. The service does not mark itself as ready (health check returns not-ready for ingestion) until the event subscriber is connected. MCP query serving can begin without the event subscriber; the readiness check should differentiate between query-ready and ingestion-ready states.

### EC-EVT-03 — Push event payload is malformed

**Scenario**: An event arrives with a payload that does not match the expected schema (either queue mode or webhook mode).
**Handling**: The Event Subscriber logs a warning with the raw payload (truncated to avoid log bloat), increments an error metric, and acknowledges/consumes the message (to avoid infinite redelivery). The malformed event is not processed.

### EC-EVT-04 — Invalid GitHub webhook HMAC signature (webhook mode)

**Scenario**: A webhook delivery arrives with an invalid or missing `X-Hub-Signature-256` header.
**Handling**: The request is rejected with HTTP 401 before any routing occurs. The rejection is logged and metered. This protects against forged webhook deliveries.
