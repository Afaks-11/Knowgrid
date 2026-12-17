# ADR 0004: PostgreSQL and pgvector for Unified Relational, Lexical, and Vector Storage

- **Status:** Accepted
- **Date:** 2026-12-14
- **Deciders:** Engineering Lead (KnowGrid)
- **Related Documents:** `docs/DATABASE.md`, `docs/ARCHITECTURE.md`, `docs/SECURITY.md`, `docs/ADRs/0002-nestjs-and-python-responsibilities.md`, `docs/ADRs/0005-open-weight-embedding-and-reranking-models.md`

---

## Context

KnowGrid manages two closely coupled categories of persistent data:

1. **Transactional Application Data:** Users, sessions, organizations, memberships, workspaces, knowledge bases, document metadata, conversations, messages, permissions, outbox events, and audit logs.
2. **Knowledge Retrieval Data:** Document indexes, chunk text, structural metadata (page, section, chunk order, token count), lexical search vectors, dense vector embeddings (initially 1024 dimensions), and index generation metadata.

In a multi-tenant AI platform, retrieval queries must strictly respect tenant, workspace, and document-level access boundaries while supporting hybrid search (dense vector similarity + lexical keyword matching) and maintaining consistency when documents are updated or deleted. Meanwhile, local development runs on a 16 GB RAM machine alongside NestJS, FastAPI, Python workers, RabbitMQ, Redis, and MinIO.

We need a storage architecture that preserves relational integrity and strict tenant isolation without introducing fragile dual-write synchronization across separate database engines.

## Decision

Use a **single PostgreSQL instance** with the **`pgvector`** extension enabled as the unified backing store for transactional state, lexical full-text search, and dense vector similarity search, governed by strict schema and migration boundaries:

### 1. Schema Ownership and Migration Boundaries

- **`app` schema (NestJS + Prisma):** Owns all identity, tenancy, RBAC/ACL, document business metadata, conversation, outbox, and audit tables. Managed exclusively via Prisma migrations.
- **`knowledge` schema (Python + SQLAlchemy + Alembic):** Owns `DocumentIndex`, `DocumentChunk`, `IndexGeneration`, and ingestion/retrieval metadata tables. Managed exclusively via Alembic migrations.
- **Strict Non-Overlap Rule:** Prisma and Alembic must never create, alter, or migrate the same table. Cross-schema references use validated identifiers and explicit application/contract boundaries rather than cross-ORM migration coupling.

### 2. Retrieval and Indexing Design

- **Dense Vector Search (`pgvector`):** Store normalized embeddings (starting at 1024 dimensions for `Qwen3-Embedding-0.6B`) alongside model name, revision, dimension, and preprocessing version metadata. Use **HNSW** indexes after benchmarking index build time, memory overhead, recall, and query latency.
- **Lexical Search Baseline (PostgreSQL FTS):** Use native `tsvector` columns, GIN indexes, and `ts_rank_cd` for initial lexical retrieval, fused with dense results via Reciprocal Rank Fusion (RRF). Explicitly document this as PostgreSQL FTS—not BM25—and defer evaluating ParadeDB `pg_search` until the baseline is measured.
- **Composite Tenant Filtering:** Include `tenant_id` and `workspace_id` in scoped access paths and composite indexes so metadata pre-filtering and post-filtering remain fast and isolated.

### 3. Defense-in-Depth Isolation and Lifecycle

- **Tenant Isolation:** Enforce tenant and resource authorization in service queries as the primary control, reinforced with **PostgreSQL Row-Level Security (RLS)** policies tested against connection-pooling behavior.
- **Deletion and Re-Indexing:** Support clean document deletion via tombstones/hard-delete cleanup workflows and track `IndexGeneration` records so embedding model upgrades can build parallel generations without corrupting active search indexes.

## Alternatives Considered

### Option A: Dedicated Vector Database (Qdrant, Milvus, Weaviate, or Pinecone) alongside PostgreSQL

Store relational data in PostgreSQL and push embeddings and chunk payloads into a standalone vector engine.

- **Rejected because:**
  - Introduces dual-write consistency hazards when documents are deleted, reprocessed, or have permissions revoked.
  - Adds another stateful container (or external SaaS dependency) to Docker Compose, CI, backups, and OpenTelemetry instrumentation.
  - At portfolio/MVP scale (tens to hundreds of thousands of chunks), `pgvector` with HNSW delivers sub-50ms filtered similarity queries without extra infrastructure.

### Option B: Separate PostgreSQL Instances for App and Knowledge Data

Deploy two distinct PostgreSQL databases from day one—one for NestJS and one for Python.

- **Rejected because:** Doubles database container memory footprint on the local development machine, complicates backup/restore procedures, and prevents running unified read-only diagnostic or audit queries when troubleshooting ingestion state. Schema-level separation inside one instance achieves clean ownership while preserving the option to split databases later if load demands it.

### Option C: Immediate Adoption of ParadeDB (`pg_search`) for BM25

Install custom Rust-based PostgreSQL extensions for true BM25 ranking in the initial MVP setup.

- **Rejected because:** Custom extensions add Docker build complexity and extension-compatibility risk early in development. Native PostgreSQL FTS (`tsvector`) works out of the box on standard `pgvector` images and establishes a clean baseline to benchmark against later.

## Consequences

### Positive

- **Zero cross-engine sync drift:** Relational metadata, lexical `tsvector` fields, and `pgvector` embeddings live in one transactional engine, simplifying deletion cleanup and consistency guarantees.
- **Lower operational and RAM overhead:** Running one PostgreSQL container instead of PostgreSQL + a separate vector store keeps local Docker Compose lightweight and predictable.
- **Rich hybrid queries:** Tenant/workspace predicates, status checks, full-text search, and vector similarity operate within a single database ecosystem and connection-pooling strategy.
- **Clear extraction seam:** Keeping `app` and `knowledge` in separate schemas with separate migration tools allows `knowledge` to be moved to a dedicated PostgreSQL instance in the future with minimal code changes.

### Negative and Mitigations

- **Migration collision risk:** Two ORMs targeting one database could conflict if configured carelessly.
  - _Mitigation:_ Configure Prisma and Alembic to target their respective PostgreSQL schemas (`app` vs. `knowledge`) explicitly and verify empty-volume startup in CI.
- **Resource contention between OLTP and vector indexing:** Bulk embedding inserts or HNSW index builds can compete with user API queries for CPU and I/O.
  - _Mitigation:_ Configure separate connection pool limits for NestJS, FastAPI, and Python workers, batch vector writes, and cap worker ingestion concurrency.
- **HNSW memory usage and dimension lock-in:** HNSW indexes consume significant RAM and require fixed vector dimensions.
  - _Mitigation:_ Validate embedding dimensions before insertion, version index generations per model revision, and benchmark HNSW parameters (`m`, `ef_construction`) against the 16 GB RAM budget.

## Verification Criteria

- Empty Docker volumes initialize PostgreSQL with `pgvector` enabled and apply both Prisma (`app`) and Alembic (`knowledge`) migrations cleanly with zero overlapping tables.
- Dimension mismatch tests confirm the repository rejects vectors that do not match the configured index dimension.
- Security tests verify cross-tenant queries and RLS policies prevent accessing another tenant's chunks or documents.
- Benchmark scripts record HNSW index build time, memory footprint, and Recall@10/latency metrics on the evaluation dataset.
