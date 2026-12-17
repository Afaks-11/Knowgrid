# KnowGrid Technical Architecture

- **Version:** 1.0
- **Last Updated:** 2026-12-15
- **Status:** Working Baseline (governed by `docs/ADRs/`)
- **Target Release:** 28 February 2027

---

## 1. Architectural Overview

KnowGrid is a multi-tenant enterprise AI knowledge platform built on a **hybrid architecture**: a NestJS modular monolith for core SaaS business logic, an independently deployable Python FastAPI service for online retrieval and generation, and an independently scalable Python worker for asynchronous document ingestion.

This topology avoids premature microservices fragmentation while isolating CPU- and memory-intensive ML workloads from user-facing API traffic.

### System Context & Component Topology

```mermaid
flowchart TB
    Client["Next.js Frontend (apps/web)"]
    NestAPI["NestJS Core API (apps/api)<br/>Auth, Tenancy, RBAC, Docs, Chat, Audit"]
    PyAPI["Python AI API (services/ai-service)<br/>Hybrid Retrieval, Authz Filter, Rerank, LLM"]
    RMQ[("RabbitMQ<br/>Durable Exchanges & Queues")]
    PyWorker["Python AI Worker (services/ai-worker)<br/>Extract, Normalize, Chunk, Embed, Index"]
    PG[("PostgreSQL + pgvector<br/>app schema (Prisma) | knowledge schema (Alembic)")]
    Redis[("Redis<br/>Cache & Rate Limiting")]
    Storage[("MinIO / S3<br/>Private Object Storage")]
    LLM["LLM Provider Adapter<br/>(Ollama / Hosted API)"]
    Obs["Observability Stack<br/>OpenTelemetry, Prometheus, Grafana"]

    Client -->|"HTTPS / REST / SSE"| NestAPI
    NestAPI -->|"Authenticated Internal HTTP"| PyAPI
    NestAPI -->|"AMQP Events (Outbox + Confirms)"| RMQ
    RMQ -->|"AMQP Consume (Manual Ack + Prefetch)"| PyWorker
    PyWorker -->|"AMQP Status Events"| RMQ
    RMQ -->|"AMQP Status Consume"| NestAPI

    PyAPI -->|"Authoritative Permission Check"| NestAPI
    PyAPI -->|"LLM Completion / Stream"| LLM

    NestAPI --> PG
    NestAPI --> Redis
    NestAPI --> Storage

    PyAPI --> PG
    PyWorker --> PG
    PyWorker --> Storage

    NestAPI -.->|"Logs / Traces / Metrics"| Obs
    PyAPI -.->|"Logs / Traces / Metrics"| Obs
    PyWorker -.->|"Logs / Traces / Metrics"| Obs
```

---

## 2. Service Boundaries & Ownership

Each deployable unit has strict domain and data ownership boundaries.

| Component                                  | Technology                | Authoritative Ownership                                                                                                                                                                                           | Explicitly Prohibited                                                                                                         |
| :----------------------------------------- | :------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **Frontend (`apps/web`)**                  | Next.js + TypeScript      | Auth UI, workspace switching, member management, document upload/status UI, streaming chat with citations.                                                                                                        | Direct access to private object storage URLs, direct calls to Python services, or client-side authorization decisions.        |
| **Core API (`apps/api`)**                  | NestJS + TypeScript       | Identity, sessions, organizations, memberships, RBAC, document ACLs, workspaces, document business metadata, conversations, audit logs, usage tracking, and the `app` PostgreSQL schema (Prisma).                 | Loading embedding/reranking models, running heavy document extraction, or migrating `knowledge` tables.                       |
| **Online AI API (`services/ai-service`)**  | Python + FastAPI          | Query preprocessing, hybrid retrieval (dense + lexical + RRF), candidate permission filtering, cross-encoder reranking, context budgeting, LLM provider abstraction, citation validation, and offline evaluation. | Issuing user auth tokens, managing organization memberships, exposing public endpoints, or trusting unverified tenant claims. |
| **Async AI Worker (`services/ai-worker`)** | Python                    | Asynchronous document extraction, normalization, token-aware chunking, batch embedding, vector indexing, deletion cleanup, and the `knowledge` PostgreSQL schema (SQLAlchemy + Alembic).                          | Handling browser-facing auth or mutating core business authorization state directly.                                          |
| **PostgreSQL + `pgvector`**                | PostgreSQL                | Durable transactional relational state, full-text search indexes (`tsvector`), and dense vector storage (HNSW).                                                                                                   | Serving as the sole authorization boundary without application-level policy enforcement.                                      |
| **RabbitMQ**                               | RabbitMQ (AMQP)           | Durable cross-language event delivery, routing, bounded retry queues, and dead-letter queues.                                                                                                                     | Long-term business state storage or authorization source of truth.                                                            |
| **Redis**                                  | Redis                     | Short-lived caching, rate limiting, and transient coordination state.                                                                                                                                             | Cross-language durable job queuing (no BullMQ + Celery hybrid queues).                                                        |
| **Object Storage**                         | MinIO (local) / S3 (prod) | Private storage of original uploaded documents and derived artifacts.                                                                                                                                             | Public bucket access or unauthenticated direct download URLs.                                                                 |

### Internal NestJS Module Structure (`apps/api`)

Core domains are isolated into NestJS modules with explicit exports rather than scattered cross-table queries:

- **Identity & Access:** `auth`, `users`, `organizations`, `memberships`, `permissions`
- **Knowledge Workspace:** `workspaces`, `knowledge-bases`, `documents`
- **Interaction & Governance:** `conversations`, `messages`, `audit`, `usage`
- **Infrastructure Adapters:** `database` (Prisma), `messaging` (RabbitMQ + Outbox), `storage` (MinIO/S3), `cache` (Redis), `ai-client` (Internal HTTP)

---

## 3. Communication Patterns & Contracts

All cross-service contracts are versioned and stored in `packages/contracts/` (`events/`, `schemas/`, `openapi/`).

### 3.1 Client to Core API (`apps/web` <-> `apps/api`)

- **Protocol:** HTTPS REST for mutations/queries; Server-Sent Events (SSE) for streamed chat responses.
- **Security:** Short-lived JWT access tokens, rotating revocable refresh tokens, DTO validation, and rate limiting.

### 3.2 Synchronous Internal HTTP (`apps/api` <-> `services/ai-service`)

- **Use Cases:** Online question-answering, retrieval execution, and authoritative permission verification callbacks.
- **Controls:**
  - Authenticated service-to-service credentials / signed service identity over a private network.
  - Explicit per-hop timeouts, bounded payload sizes, and structured error contracts.
  - W3C Trace Context and `X-Correlation-Id` propagation on every request.
  - Support for client disconnect and stream cancellation propagation.

### 3.3 Asynchronous AMQP Messaging (`apps/api` <-> RabbitMQ <-> `services/ai-worker`)

- **Use Cases:** Document ingestion (`document.ingestion.requested.v1`), completion/failure callbacks (`document.ingestion.completed.v1`, `document.ingestion.failed.v1`), document deletion (`document.deletion.requested.v1`), and permission invalidation events.
- **Clients:** `amqplib` (TypeScript) and `aio-pika` (Python).
- **Claim-Check Pattern:** Event payloads carry tenant/workspace/document IDs, version metadata, and object storage keys—never raw binary file contents.

---

## 4. Core End-to-End Workflows

### 4.1 Asynchronous Document Ingestion

1. Client initiates upload through NestJS (`apps/api`).
2. NestJS authenticates the user, verifies workspace/knowledge-base write permissions, and validates file metadata (type allowlist, size limits).
3. NestJS stores the validated file in private object storage (MinIO/S3) under a safe generated object key after MIME/signature checks.
4. Inside a **single PostgreSQL transaction**, NestJS persists the `Document` metadata record (`pending`) and inserts a `document.ingestion.requested.v1` record into the outbox table.
5. The NestJS outbox publisher reads pending events and publishes them to RabbitMQ with **publisher confirms** enabled.
6. The Python worker (`services/ai-worker`) consumes the event (`manual ack`, low `prefetch_count`) and checks the event `idempotency_key` / ingestion generation.
7. The worker downloads the original object from MinIO/S3, extracts text (`PyMuPDF`, `python-docx`, `csv`/Pandas, TXT/MD), normalizes content, and performs token-aware chunking with source page/section metadata.
8. The worker generates normalized dense embeddings in controlled batches and persists `DocumentIndex`, `DocumentChunk`, vector embeddings, and `tsvector` data into the PostgreSQL `knowledge` schema.
9. The worker publishes `document.ingestion.completed.v1` (or `document.ingestion.failed.v1` for terminal failures) and acknowledges the RabbitMQ message only after durable persistence.
10. NestJS consumes the status event and updates the user-facing document state (`ready` or actionable `failed`).

### 4.2 Permission-Aware Question Answering (RAG)

```mermaid
sequenceDiagram
    participant U as Frontend (Next.js)
    participant N as NestJS API
    participant P as Python AI API
    participant DB as PostgreSQL (knowledge)
    participant L as LLM Provider

    U->>N: POST /conversations/:id/messages (SSE)
    N->>N: Authenticate user & authorize workspace/conversation
    N->>P: Internal HTTP /query (signed scoped context + correlation ID)
    P->>DB: Parallel Dense (pgvector) + Lexical (PostgreSQL FTS)
    DB-->>P: Top 20–50 candidates per path
    P->>P: Reciprocal Rank Fusion (RRF)
    P->>N: Verify candidate document IDs against policy
    N-->>P: Authorized document ID subset
    P->>P: Drop unauthorized chunks (Hard Security Invariant)
    P->>P: Cross-Encoder Rerank -> Top 5–8 chunks within token budget
    P->>L: Generate grounded answer + citations (stream)
    L-->>P: Streamed tokens & structured source references
    P->>P: Validate citations & insufficient-evidence checks
    P-->>N: Stream grounded answer & validated citations
    N->>N: Persist conversation messages & usage metadata
    N-->>U: SSE stream (tokens + authorized citation references)
```

> **Hard Security Invariant:** Unauthorized document text must **never** enter the reranker context or LLM prompt. Permission filtering happens against NestJS authoritative policy before context construction—not merely as a UI citation filter.

### 4.3 Document Deletion & Index Cleanup

1. NestJS authenticates and authorizes the deletion request and records an `AuditEvent`.
2. NestJS marks the document unavailable immediately in the `app` schema and writes a `document.deletion.requested.v1` outbox event.
3. Subsequent retrieval permission checks immediately exclude the document ID even before async cleanup completes.
4. The Python worker consumes the deletion event, removes or tombstones associated `DocumentChunk` and `DocumentIndex` records in `knowledge`, and coordinates object removal according to retention policy.

---

## 5. Data Architecture & Schema Ownership

KnowGrid uses a **single PostgreSQL instance** initially, partitioned cleanly by schema ownership so two ORMs never collide.

| PostgreSQL Schema | Owning Service                      | Migration Tool       | Core Entities                                                                                                                                                                                                             |
| :---------------- | :---------------------------------- | :------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`app`**         | NestJS (`apps/api`)                 | Prisma               | `User`, `Session`, `Organization`, `OrganizationMembership`, `Workspace`, `WorkspaceMembership`, `KnowledgeBase`, `Document`, `DocumentPermission`, `Conversation`, `Message`, `OutboxEvent`, `AuditEvent`, `UsageRecord` |
| **`knowledge`**   | Python (`ai-service` / `ai-worker`) | SQLAlchemy + Alembic | `DocumentIndex`, `DocumentChunk` (text, page/section, token count, `tsvector`, `vector(1024)`), `IndexGeneration`, ingestion idempotency/tombstone records                                                                |

### Key Database Design Rules

- **Strict Migration Isolation:** Prisma never touches `knowledge`; Alembic never touches `app`.
- **Composite Tenant Indexes:** Queries and indexes consistently lead with or include `tenant_id` / `workspace_id`, `status`, and `created_at`.
- **Vector Indexing (`pgvector`):** Embeddings start at **1024 dimensions** (validated strictly before writes). HNSW indexes are applied after benchmarking build time, RAM consumption, recall, and latency.
- **Lexical Baseline:** PostgreSQL Full-Text Search (`tsvector` + GIN index + `ts_rank_cd`) provides the initial lexical path. This is explicitly documented as PostgreSQL FTS—not BM25—with ParadeDB `pg_search` deferred for post-baseline evaluation.
- **Index Generation Versioning:** Every indexed batch records `model_name`, `model_revision`, `dimension`, `normalization_settings`, and `preprocessing_version`, enabling safe parallel re-indexing when embedding models change.
- **Defense-in-Depth Isolation:** Service-layer tenant scoping is primary, reinforced with PostgreSQL Row-Level Security (RLS) verified under connection pooling.

---

## 6. AI Ingestion, Retrieval & Evaluation Design

### 6.1 Ingestion Pipeline

- **Extractors:** `PyMuPDF` (PDF), `python-docx` (DOCX), Python stdlib (TXT/Markdown), `csv`/Pandas (CSV). OCR is excluded from the initial MVP unless explicitly scoped.
- **Chunking Baseline:** Token-aware chunking starting at **500–800 tokens** with **50–100 tokens overlap**, preserving `document_id`, `tenant_id`, `workspace_id`, page/section references, chunk order, character offsets, and `index_generation_id`.

### 6.2 Model Adapter Strategy

All AI models sit behind provider-neutral interfaces (`embeddings/base.py`, `rerankers/base.py`, `llm/base.py`) so models or compute hosts can swap without rewriting business logic:

- **Embeddings:** Primary `Qwen3-Embedding-0.6B`; benchmark alternative `BAAI/bge-m3`.
- **Reranking:** Primary `Qwen3-Reranker-0.6B`; benchmark alternative `BAAI/bge-reranker-v2-m3`.
- **LLM Generation:** Provider abstraction supporting local **Ollama** for development and configurable hosted providers for stronger demonstrations, with explicit timeout, retry, token-budget, and refusal ("insufficient evidence") handling.
- **Hardware Constraint Management:** Local development runs on 16 GB RAM and a mobile Intel i5 CPU alongside Docker Compose. Small configurable batch sizes, bounded worker concurrency, and CPU-compatible runtime optimizations prevent OOM failures while keeping GPU deployment seamless via the adapter layer.

### 6.3 Evaluation Architecture

An offline evaluation runner (`services/ai-service/app/pipelines/evaluation/`) benchmarks configurations against a curated **100–200 question** dataset (`evaluation/datasets/`) spanning single-hop, multi-hop, ambiguous, unanswerable, and access-control scenarios.

- **Metrics Tracked:** `Recall@5`, `Recall@10`, `MRR@10`, `nDCG@10`, `Precision@K`, answer faithfulness, manually reviewed citation correctness, and per-stage latency.
- **Initial Release Targets:** >= 80% `Recall@10`, >= 90% citation correctness on reviewed samples, and zero cross-tenant authorization failures.

---

## 7. Distributed Systems Safeguards

| Safeguard                | Mechanism                                                                                                                                                                   |
| :----------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Atomicity**            | Transactional Outbox in NestJS commits business state and pending events in one PostgreSQL transaction.                                                                     |
| **Delivery Guarantee**   | At-least-once delivery via RabbitMQ durable queues, persistent messages, publisher confirms, and manual consumer acknowledgements.                                          |
| **Idempotency**          | Stable `event_id` and `idempotency_key` prevent redelivered messages from producing duplicate chunks or corrupted index state.                                              |
| **Failure Handling**     | Transient errors use bounded exponential backoff with jitter; permanent validation/parsing errors route immediately to a Dead-Letter Queue (DLQ) for inspection and replay. |
| **Backpressure**         | Low worker `prefetch_count`, configurable embedding batch sizes, and bounded DB connection pools protect CPU, RAM, and PostgreSQL stability.                                |
| **Timeouts & Isolation** | Explicit timeouts on internal HTTP, model inference, object storage, and database calls prevent cascading hangs.                                                            |

---

## 8. Security & Privacy Architecture

- **Authentication:** Argon2id password hashing; short-lived JWT access tokens; rotating, revocable refresh tokens with replay/reuse detection.
- **Authorization:** Centralized policy evaluation (`PermissionsModule`) combining RBAC and resource-level ACLs across organizations, workspaces, knowledge bases, documents, and conversations. Never trust browser-supplied tenant claims.
- **Upload Security:** Strict extension/MIME/magic-signature validation, bounded file sizes, sanitized generated object keys, private storage buckets, and optional malware scanning hooks.
- **AI & Prompt Security:** Retrieved chunks are delimited and treated strictly as untrusted data to mitigate prompt injection and data exfiltration. Unauthorized text is never sent to any LLM provider.
- **Audit & Logging Hygiene:** Security-relevant events (membership, role, permission changes, deletions) are persisted in `AuditEvent`. Application logs never record raw document text, passwords, tokens, or secrets.

---

## 9. Observability & Deployment Topology

### Observability

- **Distributed Tracing:** OpenTelemetry SDK instrumentation across NestJS, RabbitMQ headers, FastAPI, and Python workers propagating end-to-end traces.
- **Metrics & Dashboards:** Prometheus scraping and Grafana dashboards tracking API latency (p50/p95/p99), error rates, RabbitMQ queue depth, DLQ rates, ingestion throughput, retrieval/reranking/generation durations, and LLM usage metadata.
- **Structured Logging:** JSON logs enriched with `correlation_id`, `trace_id`, `tenant_id` (hashed/ID only), and `service` metadata.

### Repository & Deployment

- **Monorepo Structure:** Unified repository (`apps/web`, `apps/api`, `services/ai-service`, `services/ai-worker`, `packages/contracts`, `infra`, `docs`, `evaluation`) with independent Dockerfiles per deployable service.
- **Local Development:** Single-command startup via `infra/docker-compose.yml` with named volumes, health checks, and fail-fast environment validation.
- **Scaling Model:** `apps/api`, `services/ai-service`, and `services/ai-worker` build into independent container images and scale horizontally based on independent bottlenecks (API QPS vs. retrieval concurrency vs. ingestion backlog).

---

## 10. Related Architecture Decision Records (ADRs)

- [ADR 0001: Modular Monolith and Service Boundaries](./ADRs/0001-modular-monolith-and-service-boundaries.md)
- [ADR 0002: NestJS and Python Service Responsibilities](./ADRs/0002-nestjs-and-python-responsibilities.md)
- [ADR 0003: RabbitMQ for Cross-Language Messaging](./ADRs/0003-rabbitmq-for-cross-language-messaging.md)
- [ADR 0004: PostgreSQL and pgvector for Unified Storage](./ADRs/0004-postgresql-and-pgvector.md)
- [ADR 0005: Open-Weight Embedding and Reranking Models](./ADRs/0005-open-weight-embedding-and-reranking-models.md)
- _Planned (Step 7):_ `0006-event-contracts-and-outbox.md`
- _Planned (Step 9):_ `0007-embedding-model-selection.md`
