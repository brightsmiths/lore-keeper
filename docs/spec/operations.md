# Operations — lore-keeper

---

## Deployment Topology

lore-keeper is a containerised application that connects to its dependencies over configurable network endpoints. The diagram below shows a representative deployment; actual topology depends on the operator's environment.

lore-keeper exposes standard HTTP and (optionally) HTTPS endpoints. TLS termination, reverse proxying, and VPN setup are the operator's responsibility and are not part of this specification.

**Important**: The Ollama embedding service requires GPU or LLM-optimised compute for acceptable performance. This may necessitate a **separate deployment host** from the rest of the lore-keeper stack. lore-keeper connects to Ollama via a configurable remote HTTP endpoint — co-location is not required.

```
┌──────────────────────────────────────────────────────────────┐
│  Application host (any cloud or on-premises VM)              │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │          lore-keeper                                   │  │
│  │  ┌─────────────────────────────┐                      │  │
│  │  │  MCP Server + Query Engine  │                      │  │
│  │  │  Ingestion Pipeline         │                      │  │
│  │  │  Source Registry             │                      │  │
│  │  └─────────────────────────────┘                      │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────┐   ┌──────────────────────────┐  │
│  │  PostgreSQL + pgvector │   │  Reverse proxy (optional) │  │
│  └────────────────────────┘   └──────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  GPU / LLM compute host (may be separate)                    │
│  Ollama (nomic-embed-text) — accessed via HTTP endpoint      │
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  External services (operator-provided)                       │
│  NATS + queue-keeper  │  Secrets manager  │  OIDC provider  │
└──────────────────────────────────────────────────────────────┘
```

---

## Docker Compose Structure

lore-keeper is deployed as a Docker Compose stack. The following services are part of the lore-keeper stack:

| Service | Image | Notes |
|---|---|---|
| `lore-keeper` | Custom Rust build | The main service; exposes HTTP |
| `postgres` | `pgvector/pgvector:pg16` | May reuse an existing Postgres instance instead of a separate container |
| `ollama` | `ollama/ollama` | May run on a separate GPU host; lore-keeper connects via configured endpoint URL |

External services (NATS/queue-keeper, secrets manager, OIDC provider) are operator-provided and not part of this Compose stack.

### Deployment Considerations

- No secrets in Compose file or environment variables; all sourced from the secrets manager at startup
- The secrets manager authentication token/credentials are injected at container start by the deployment process, not baked into the image
- Ollama may run on a separate host; configure its endpoint in `lore-keeper.toml`

---

## Configuration

Configuration is split between a **config file** (non-sensitive settings) and a **secrets manager** (credentials and keys).

### Config File — `lore-keeper.toml`

Mounted into the container. lore-keeper reloads this file on SIGHUP or when it detects a file change. Contains no secrets.

```toml
[server]
port = 8080

[corpus]
adr_path = "docs/design-decisions"

[[corpus.sources]]
id = "owner/repo-name"
url = "https://github.com/owner/repo-name"
nats_subject_prefix = "github.push.owner.repo-name"  # queue-keeper mode only

[ingestion]
mode = "queue-keeper"  # or "webhook"

[ingestion.queue_keeper]
endpoint = "nats://nats.internal:4222"  # credentials in secrets manager

[ingestion.webhook]
path = "/webhook/github"  # HMAC secret in secrets manager

[embedding]
endpoint = "http://ollama.host:11434"
model = "nomic-embed-text"
# allow_external_embedding = false  # must be explicitly true to use external API

[oidc]
issuer = "https://auth.example.com"
client_id = "lore-keeper"
jwks_uri = "https://auth.example.com/.well-known/jwks.json"
# client_secret in secrets manager

[observability]
metrics_path = "/metrics"
otlp_endpoint = "http://otel-collector:4317"  # optional; omit to disable traces
```

### Secrets Manager Paths (proposed)

Secrets are sourced from the configured secrets manager (e.g. HashiCorp Vault) at startup. No secrets appear in the config file, environment variables, or container images.

| Path | Content |
|---|---|
| `secret/lore-keeper/github-token` | GitHub API token for DocumentFetcher |
| `secret/lore-keeper/signing-keys/{key-id}` | Ed25519 public keys for signature verification |
| `secret/lore-keeper/oidc-client-secret` | OIDC client secret |
| `secret/lore-keeper/postgres` | Database password or full connection string |
| `secret/lore-keeper/nats-credentials` | NATS credentials (queue-keeper mode) |
| `secret/lore-keeper/webhook-secret` | GitHub webhook HMAC secret (direct webhook mode) |

---

## Observability

lore-keeper follows open standards for observability. It does not assume a specific backend — operators connect their preferred tools.

### Metrics

lore-keeper exposes a **Prometheus-compatible `/metrics` scrape endpoint**. Operators connect their preferred metrics backend (Prometheus, VictoriaMetrics, Grafana Agent, etc.).

| Metric | Type | Description |
|---|---|---|
| `lorekeeper_query_duration_seconds` | Histogram | End-to-end query latency (labeled by tool) |
| `lorekeeper_query_total` | Counter | Total query requests (labeled by tool, status) |
| `lorekeeper_ingestion_total` | Counter | Documents processed (labeled by outcome: success, rejected, error) |
| `lorekeeper_ingestion_duration_seconds` | Histogram | Per-document ingestion latency |
| `lorekeeper_signature_failed_total` | Counter | Signature verification failures |
| `lorekeeper_auth_rejected_total` | Counter | Authentication rejections |
| `lorekeeper_hydration_total` | Counter | Hydration runs (labeled by source, outcome) |
| `lorekeeper_corpus_size` | Gauge | Total indexed chunks |
| `lorekeeper_embedding_duration_seconds` | Histogram | Embedding provider call latency |
| `lorekeeper_secrets_read_total` | Counter | Secrets manager reads (labeled by outcome) |

### Distributed Tracing

lore-keeper emits **OpenTelemetry traces** via OTLP. The OTLP exporter endpoint is configured in `lore-keeper.toml`. Trace context is propagated across query, ingestion, and hydration operations. Omitting the OTLP endpoint disables tracing.

### Structured Logs

All log entries are **JSON-structured** following the OpenTelemetry log data model. Operators pipe these to their preferred log aggregation system (Loki, Elastic, OpenSearch, etc.).

Required fields on every entry:

```json
{
  "timestamp": "2026-06-20T10:00:00Z",
  "severity": "INFO|WARN|ERROR|DEBUG",
  "service.name": "lore-keeper",
  "service.version": "...",
  "body": "...",
  "trace_id": "...",
  "span_id": "..."
}
```

Additional attributes per event type:

| Event | Additional attributes |
|---|---|
| Ingestion success | `adr_id`, `corpus_source_id`, `chunks_indexed` |
| Ingestion rejection | `adr_id`, `corpus_source_id`, `reason` |
| Query | `tool`, `query_length`, `result_count`, `latency_ms` |
| Signature failure | `adr_id`, `key_id`, `reason` |
| Source reconciliation | `new_sources`, `removed_sources`, `unchanged_sources` |

### Alerting (Recommended Thresholds)

Operators should configure alerts based on the Prometheus metrics above. Suggested thresholds:

| Condition | Severity |
|---|---|
| p95 query latency > 3s for 5 minutes | Warning |
| `lorekeeper_signature_failed_total` rate > 0 for 10 minutes | Error |
| Secrets manager read failures > 3 in 1 minute | Critical |
| Event subscriber disconnected for > 2 minutes | Error |
| Hydration failure for a source | Warning |

---

## Ingestion Pipeline Operations

### Normal Operation

- Push event arrives → Event Subscriber → IngestionPipeline → 2–4 chunks updated in pgvector
- Expected end-to-end time for a single ADR update: < 30 seconds under normal conditions
- p95 ingestion freshness ≤ 5 minutes (NFR-03) allows for NATS delivery latency + embedding time

### Backpressure

- If the Ollama embedding service is overloaded (e.g. during large hydration), ingestion events are held in the queue-runtime consumer (not lost)
- The queue-runtime consumer must limit concurrent in-flight ingestion jobs (configurable `max_in_flight`)
- Hydration processes ADRs sequentially or with bounded concurrency (configurable) to avoid overwhelming Ollama

### Corpus Hydration Duration Estimate

- 1,000 ADRs × 4 chunks × ~100ms embedding time per chunk = ~7 minutes for full corpus hydration
- This is a one-time operation per source registration; acceptable
- Hydration runs in the background; lore-keeper serves queries during hydration (with partial results for newly registered sources)

---

## Database Operations

### Schema Migrations

- Schema changes must be applied via versioned migration scripts (Rust: `sqlx` migrations or equivalent)
- Migrations run on startup before the service begins serving requests
- Backwards-compatible migrations only (no destructive schema changes without a deprecation period)

### pgvector Index

- Use HNSW index on the embedding column for ANN (Approximate Nearest Neighbour) search
- Index parameters: `m=16, ef_construction=64` (tunable; these are reasonable defaults for < 100,000 vectors)
- Index creation is part of the migration scripts; the service does not create it at runtime

---

## Backup and Recovery

- Postgres data (embeddings + metadata) is recoverable from the ADR corpus itself — re-running hydration after a database loss will rebuild the index
- No separate backup strategy is required for the vector store beyond standard Postgres backup practices
- Secrets manager data (signing keys, credentials) must be backed up per the operator's secrets manager backup policy

---

## Health Checks

lore-keeper must expose:

| Endpoint | Purpose |
|---|---|
| `GET /health/live` | Liveness — returns 200 if the process is running |
| `GET /health/ready` | Readiness — returns 200 only if secrets manager, Postgres, Ollama, and event subscriber connections are healthy |

Any upstream reverse proxy or load balancer should use the readiness endpoint to gate traffic during startup and after errors.
