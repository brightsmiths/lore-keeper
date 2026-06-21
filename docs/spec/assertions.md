# Behavioral Assertions — lore-keeper

Testable specifications. Each assertion drives test coverage and defines error types needed in the interface.

---

## search_adrs

### SA-01 — Semantic query returns ranked results

- Given: a corpus with indexed ADRs and a valid authenticated consumer
- When: `search_adrs` is called with a natural language query
- Then: returns an ordered list of `SearchResult` with similarity scores, highest first
- And: each result includes `AdrMetadata`, section name, excerpt, and `integrityVerified` flag

### SA-02 — Query using different terminology surfaces relevant ADR

- Given: an ADR about "Authentik" is indexed, using the word "Authentik" but not "identity provider"
- When: `search_adrs` is called with query "why did we pick our identity provider"
- Then: the Authentik ADR appears in the top results
- This validates that semantic search (not keyword matching) is in use

### SA-03 — Status filter narrows results

- Given: a corpus with ADRs of status `Accepted` and `Superseded`
- When: `search_adrs` is called with `status = Accepted`
- Then: only results from `Accepted` ADRs are returned

### SA-04 — Source filter narrows results

- Given: a corpus with ADRs from multiple registered `CorpusSource` entries
- When: `search_adrs` is called with a `corpusSourceId` filter
- Then: only results from that source are returned

### SA-05 — Empty query is rejected

- Given: a valid authenticated consumer
- When: `search_adrs` is called with an empty query string
- Then: returns `InvalidQuery` error
- And: no vector store query is made

### SA-06 — Unauthenticated request is rejected

- Given: a request with no bearer token
- When: any MCP tool is called
- Then: returns an authentication error before any business logic runs

### SA-07 — Pagination is respected

- Given: a corpus with 50 matching chunks
- When: `search_adrs` is called with limit=10, offset=0
- Then: returns exactly 10 results and a total count of 50

---

## get_adr

### GA-01 — Known ADR is returned with full content

- Given: `ADR-0042` is indexed
- When: `get_adr` is called with `adrId = "ADR-0042"`
- Then: returns a `RetrievedAdr` containing the full `AdrBody` and `integrityVerified = true`

### GA-02 — Unknown ADR returns not-found error

- Given: `ADR-9999` is not indexed
- When: `get_adr` is called with `adrId = "ADR-9999"`
- Then: returns `AdrNotFound` error

### GA-03 — ADR identifier is case-normalised

- Given: `ADR-0042` is indexed
- When: `get_adr` is called with `adrId = "adr-0042"` (lowercase)
- Then: returns the ADR (not `AdrNotFound`)

---

## list_adrs

### LA-01 — Returns all ADRs when no filter

- Given: a corpus with 15 indexed ADRs across multiple statuses
- When: `list_adrs` is called with no filter
- Then: returns a paginated list containing all 15, each with `AdrMetadata`

### LA-02 — Status filter returns matching subset

- Given: 10 `Accepted` ADRs and 5 `Superseded` ADRs
- When: `list_adrs` is called with `status = Superseded`
- Then: returns exactly 5 results

### LA-03 — Pagination works correctly

- Given: 25 ADRs
- When: `list_adrs` is called with limit=10, offset=10
- Then: returns ADRs 11–20 and reports total=25

---

## explain_decision

### ED-01 — Returns structured explanation for known ADR

- Given: `ADR-0042` is indexed with all four standard sections
- When: `explain_decision` is called with `adrId = "ADR-0042"`
- Then: returns an `AdrExplanation` with populated `context`, `decision`, `alternativesConsidered`, `consequences`, and `integrityVerified` fields

### ED-02 — Explanation is structured content, not generated prose

- Given: `ADR-0042` is indexed
- When: `explain_decision` is called
- Then: the returned text fields contain the parsed section text from the ADR, not a model-generated summary
- Note: synthesis is the consuming agent's responsibility

### ED-03 — Missing sections are absent, not empty strings

- Given: an ADR with no `AlternativesConsidered` section
- When: `explain_decision` is called
- Then: `alternativesConsidered` is absent/null in the response, not an empty string

### ED-04 — Unknown ADR returns not-found error

- When: `explain_decision` is called with an unknown `AdrId`
- Then: returns `AdrNotFound` error

---

## Ingestion Pipeline

### IP-01 — Valid ADR is fully indexed

- Given: a valid ADR with a passing Ed25519 signature, all four sections, valid frontmatter
- When: it is submitted to the ingestion pipeline
- Then: four chunks are created in the vector store, each with the ADR's metadata and `integrityVerified = true`

### IP-02 — Invalid signature rejects document

- Given: an ADR with a failing Ed25519 signature
- When: it is submitted to the ingestion pipeline
- Then: no chunks are created or updated in the vector store
- And: a `SignatureInvalid` event is logged with the document identifier
- And: a rejection metric is incremented

### IP-03 — Missing signature rejects document

- Given: an ADR with no signature attached
- When: it is submitted to the ingestion pipeline
- Then: no chunks are created in the vector store
- And: a `SignatureMissing` rejection is logged

### IP-04 — Modified ADR overwrites previous chunks

- Given: `ADR-0042` is already indexed with its current content
- When: a modified version of `ADR-0042` passes ingestion
- Then: all chunks for `ADR-0042` are replaced with the new content
- And: no duplicate chunks exist for `ADR-0042`

### IP-05 — Deleted ADR removes all its chunks

- Given: `ADR-0042` is indexed
- When: a deletion event is received for `ADR-0042`
- Then: all chunks with `adr_id = "ADR-0042"` are removed from the vector store

### IP-06 — Malformed frontmatter rejects document

- Given: an ADR with a missing required frontmatter field (e.g. `status` is absent)
- When: it is submitted to the ingestion pipeline
- Then: no chunks are created
- And: a parse error is logged

### IP-07 — Ingestion is transactional per document

- Given: an ADR that produces 4 chunks where embedding of the 3rd chunk fails
- When: the ingestion pipeline processes this ADR
- Then: none of the 4 chunks are persisted (all-or-nothing per document)

---

## Source Registry

### SR-01 — New source triggers hydration on startup

- Given: Vault config contains `repo-X` which has no indexed content
- When: lore-keeper starts
- Then: hydration is triggered for `repo-X`
- And: all ADRs in `repo-X/docs/design-decisions/` are submitted to the ingestion pipeline

### SR-02 — Already-hydrated source is not re-hydrated on startup

- Given: `repo-X` is in Vault config and already has indexed content
- When: lore-keeper restarts
- Then: hydration is not triggered for `repo-X`
- And: the index is not cleared or rebuilt

### SR-03 — Removed source triggers cleanup

- Given: `repo-X` is currently indexed
- When: `repo-X` is removed from the Vault config and lore-keeper restarts (or receives a config-change signal)
- Then: all chunks with `corpus_source_id = "repo-X"` are removed from the vector store

### SR-04 — Vault unavailable at startup halts startup

- Given: Vault is unreachable
- When: lore-keeper starts
- Then: lore-keeper fails to start and logs a fatal error
- And: does not serve any MCP requests with a stale or empty source list

### SR-05 — Push event from unregistered repo is discarded

- Given: a push event arrives for a repo not in the Vault config
- When: the Event Subscriber processes it
- Then: it is discarded with a debug-level log entry
- And: no ingestion work is triggered

---

## Signature Verifier

### SV-01 — Valid signature passes

- Given: a document with a valid Ed25519 signature and the corresponding public key in Vault
- When: verification is called
- Then: returns `Passed`

### SV-02 — Corrupted document fails

- Given: a document whose content has been altered after signing
- When: verification is called
- Then: returns `Failed` with reason

### SV-03 — Unknown signing key fails

- Given: a document signed with a key that is not in Vault
- When: verification is called
- Then: returns `Failed` with reason indicating unknown key identifier
