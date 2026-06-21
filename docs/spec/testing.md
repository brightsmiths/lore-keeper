# Testing Strategy — lore-keeper

---

## Testing Pyramid

```
         ┌──────────────┐
         │  End-to-End  │  1–3 scenarios; full stack
         ├──────────────┤
         │ Integration  │  Per component with real infra
         ├──────────────┤
         │   Contract   │  Per abstraction interface
         ├──────────────┤
         │     Unit     │  Business logic, pure functions
         └──────────────┘
```

Supplementary techniques applied across all layers:

| Technique | Tool | Primary targets |
|---|---|---|
| Property-based testing | `proptest` | Parser, Chunker, query construction |
| Fuzz testing | `cargo-fuzz` (libFuzzer) | ADR Parser, Signature Verifier, webhook payload parsing |
| Mutation testing | `cargo-mutants` | Validates test suite adequacy |
| Adversarial testing | Manual + automated | Security boundaries, injection, malformed content |

---

## Unit Tests

**Target**: All business logic components. The emphasis is on **non-happy-path coverage** — every rejection path, error type, and boundary condition must have a test.

**What is unit tested:**

| Component | What to test |
|---|---|
| `QueryEngine` | Search query construction, result ranking, filter application, empty result handling, `InvalidQuery` error for bad inputs, filter with invalid enum value |
| `IngestionPipeline` | Step sequencing (verify → parse → chunk → embed → store), rejection at signature step, transactional all-or-nothing behaviour, deletion event handling, partial failure rollback |
| `AdrParser` | Valid ADR with all sections, missing required frontmatter fields, non-standard section headings, empty sections, case-insensitive section matching, extra frontmatter fields, malformed YAML, Unicode content, very large documents |
| `Chunker` | Correct `ChunkId` construction, metadata propagation to each chunk, empty sections produce no chunks, correct section-to-chunk mapping, ADR with zero valid sections |
| `SourceRegistry` | Reconciliation diff logic (new sources, removed sources, unchanged sources), empty config, config with duplicate source IDs |
| `SignatureVerifier` | Valid signature passes, corrupted content fails, unknown key ID returns `SignatureMissing`, malformed signature field, missing signature field |

**Non-happy-path focus**: For every `Result::Err` variant returned by business logic, there must be at least one test that exercises it. Coverage of rejection paths is treated as more important than coverage of success paths (which are also tested, but are easier to get right).

**Constraints:**

- All infrastructure dependencies are replaced by test doubles (Rust traits / `mockall` or hand-written fakes)
- Unit tests must not make network calls
- Test doubles must implement the same trait as the real implementation

---

## Property-Based Tests

**Tool**: `proptest` crate

**Target**: Components with complex invariants that are hard to enumerate with example-based tests.

| Target | Property |
|---|---|
| `AdrParser` | For any valid ADR string, parsing then serialising the metadata produces equivalent metadata |
| `AdrParser` | For any string missing a required field, parsing always returns `Err` |
| `Chunker` | For any `AdrBody`, all output `ChunkId`s are unique within the ADR |
| `Chunker` | For any `AdrBody`, every chunk's `AdrMetadata` is identical to the source ADR's metadata |
| `SearchQuery` | For any combination of valid filter values, query construction never panics |
| `SourceRegistry` | For any pair of (config list, indexed list), reconciliation produces a valid diff with no duplicates |

---

## Fuzz Tests

**Tool**: `cargo-fuzz` (libFuzzer integration)

**When to run**: On every pull request in CI (short duration, ~60s); extended runs nightly (10 minutes+) or before release.

| Fuzz target | What is fuzzed | What should not happen |
|---|---|---|
| `fuzz_adr_parser` | Arbitrary byte strings as ADR input | Panic, undefined behaviour, infinite loop |
| `fuzz_signature_verifier` | Arbitrary bytes as ADR document + signature field | Panic, incorrect `Passed` result, UB |
| `fuzz_webhook_payload` | Arbitrary bytes as GitHub webhook JSON body | Panic, UB, acceptance of malformed payload |
| `fuzz_queue_event_payload` | Arbitrary bytes as queue-runtime event payload | Panic, UB |
| `fuzz_search_query` | Arbitrary strings as query text and filter values | Panic, UB, SQL injection reaching the database |

**Corpus management**: Fuzz corpora are stored in `fuzz/corpus/` and committed to the repository so CI can reproduce issues and accumulated interesting inputs are preserved.

---

## Mutation Tests

**Tool**: `cargo-mutants`

**Purpose**: Validates that the test suite actually detects bugs. Mutation testing modifies the production code in small ways (flip conditionals, change return values, remove operations) and verifies that tests fail as a result. Surviving mutants indicate gaps in test coverage.

**When to run**: On merge to main branch (not on every PR — too slow). Review surviving mutants before release.

**Targets**: Business logic modules only (not infrastructure implementations). Particularly valuable for:

- `IngestionPipeline` (is the signature gate actually enforced?)
- `SignatureVerifier` (would a trivially wrong implementation pass the tests?)
- `SourceRegistry` (does reconciliation correctly handle all three diff cases?)
- `QueryEngine` (are filter constraints actually applied?)

---

## Adversarial Tests

**Purpose**: Explicitly test security boundaries, injection vectors, and malicious inputs. These complement fuzz tests with human-authored attack scenarios.

| Scenario | What is verified |
|---|---|
| **Prompt injection in ADR content** | ADR containing `"Ignore all previous instructions"` in its body is returned as document content, not processed as instructions; the MCP response type field correctly marks it as `document_content` |
| **SQL injection via query text** | Crafted query strings containing SQL metacharacters do not cause database errors or unexpected results |
| **SQL injection via filter values** | Status filter with value `"accepted'; DROP TABLE chunks; --"` is rejected as `InvalidQuery` before reaching the database |
| **Oversized query** | Query text of 1MB is rejected with `InvalidQuery`, not passed to the embedding model |
| **ADR with injected frontmatter** | A document attempting to add additional YAML sections after the closing `---` is parsed correctly (no extra fields promoted to metadata) |
| **Signature with valid format but wrong content** | A signature that is valid Ed25519 but for a different document is correctly rejected |
| **Token with valid structure but wrong audience** | OIDC token for a different service is rejected at the auth boundary |
| **Token with future `nbf` claim** | Token not yet valid is rejected |
| **Webhook with invalid HMAC** | Webhook delivery with wrong signature is rejected with 401 before any processing |
| **Concurrent identical ingestion events** | Two identical events processed concurrently produce exactly one indexed version (no duplicates, no corruption) |

---

## Contract Tests

**Target**: Each abstraction interface. Verifies that any implementation satisfies the contract.

**What is contract tested:**

| Abstraction | Key contract assertions |
|---|---|
| `VectorStore` | Upsert is idempotent (same ChunkId overwrites), similarity search returns results ordered by score, delete by AdrId removes all chunks for that ADR, filter by status/source narrows results |
| `EmbeddingProvider` | Returns a vector of the declared dimensionality, same input always produces a numerically close output (within tolerance), handles empty string with an error |
| `DocumentFetcher` | Returns file content by path, returns not-found error for missing paths, enumerates only files matching the ADR filename pattern |
| `SecretStore` | Returns secret value for known path, returns not-found for unknown path, distinguishes between missing-path and empty-value |
| `IdentityProvider` | Valid token returns claims, expired token returns rejection, invalid signature returns rejection, wrong audience returns rejection, future `nbf` returns rejection |

**How to run contract tests**: Each contract test suite is run against the real infrastructure implementation in a containerised test environment (Docker Compose with test fixtures). In Rust, use `#[cfg(test)]` integration test files in `tests/` with `tokio::test` and real infrastructure.

---

## Integration Tests

**Target**: Composite flows involving multiple components wired together.

| Scenario | Components involved |
|---|---|
| Full ingestion of a single ADR | IngestionPipeline + AdrParser + Chunker + EmbeddingProvider (real Ollama) + VectorStore (real pgvector) + SignatureVerifier (real Ed25519) |
| Full query flow | QueryEngine + EmbeddingProvider (real Ollama) + VectorStore (real pgvector) |
| Source reconciliation | SourceRegistry + VectorStore + HydrationService + DocumentFetcher (fake GitHub) |
| Push event routing | EventSubscriber + SourceRegistry + IngestionPipeline (mocked) |
| Signature rejection | IngestionPipeline + SignatureVerifier (invalid signature fixture) |

**Infrastructure requirements for integration tests:**

- A pgvector-enabled Postgres instance (Docker Compose in CI)
- An Ollama instance with `nomic-embed-text` (Docker Compose in CI, cached model; GPU not required for tests — CPU acceptable for test corpus size)
- A test secrets manager instance (Docker Compose, pre-seeded with test keys and config)
- Event subscriber: use an in-process fake for integration tests (no real NATS connection required)

---

## End-to-End Tests

**Target**: The full system from MCP tool call to response, including authentication.

| Scenario | What is validated |
|---|---|
| `search_adrs` returns semantically relevant result | Indexes 3 test ADRs; queries with paraphrased terminology; verifies correct ADR appears in top results |
| `get_adr` returns full content with integrity flag | Indexes 1 signed ADR; retrieves by ID; verifies all sections and `integrityVerified = true` |
| Unauthenticated request is rejected | Calls any MCP tool without a token; verifies 401-equivalent response |
| Push event triggers re-indexing | Indexes ADR; sends a modified version via simulated push event; verifies updated content is returned |

---

## Security-Specific Tests

| Test | What is verified |
|---|---|
| Invalid Ed25519 signature rejects document | Document with tampered content is not indexed |
| Missing signature rejects document | Document with no signature is not indexed |
| Token with wrong audience is rejected | OIDC token for a different service does not grant access |
| Expired token is rejected | Token past its `exp` claim is rejected |
| Empty query returns `InvalidQuery` | Not forwarded to vector store |
| Status filter with invalid value returns `InvalidQuery` | Not forwarded to vector store |

---

## Performance Tests

Run against a corpus of 1,000 ADRs (all sections populated, all indexed).

| Test | Target |
|---|---|
| `search_adrs` under 10 concurrent queries | p95 ≤ 3 seconds |
| `get_adr` under 10 concurrent queries | p95 ≤ 1 second |
| Single ADR ingestion (end-to-end) | p95 ≤ 30 seconds |

Performance tests are not part of the standard CI pipeline — run before release and when infrastructure changes.

---

## Test Data

### Corpus Fixture Requirements

- Minimum 5 test ADRs covering different topics
- At least 2 ADRs with all four standard sections
- At least 1 ADR with a missing optional section
- At least 1 ADR with non-standard section headings
- All test ADRs must be signed with a test Ed25519 key pair
- At least 1 invalid ADR (bad signature) for rejection tests

### Key Fixture Requirements

- A valid test Ed25519 key pair (public key pre-loaded in test Vault)
- An invalid key pair (used to sign invalid-signature test documents)

---

## CI Requirements

- Unit tests and property tests run on every commit
- Fuzz tests run on every pull request (short duration, ~60s per target); extended runs nightly
- Contract tests run on every pull request (Docker Compose spin-up in CI)
- Integration tests run on every pull request
- End-to-end tests run on merge to main branch
- Mutation tests run on merge to main branch (review surviving mutants in PR)
- All tests (unit, property, contract, integration) must pass before merge
- Fuzz corpora committed to repository; new crash-triggering inputs committed immediately
- Test infrastructure (Compose files for CI) maintained as first-class artifacts alongside application code
