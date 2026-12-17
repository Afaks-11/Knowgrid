# ADR 0002: NestJS and Python Service Responsibilities

- **Status:** Accepted
- **Date:** 2026-12-14
- **Deciders:** Engineering Lead (KnowGrid)
- **Related Documents:** `docs/ARCHITECTURE.md`, `docs/DATABASE.md`, `docs/ADRs/0001-modular-monolith-and-service-boundaries.md`, `docs/ADRs/0003-rabbitmq-for-cross-language-messaging.md`

---

## Context

KnowGrid requires both enterprise SaaS backend capabilities (multi-tenant identity, RBAC, document lifecycle, conversation persistence, audit logging) and applied AI pipelines (multi-format document extraction, token-aware chunking, dense/lexical retrieval, cross-encoder reranking, LLM orchestration, and offline retrieval evaluation).

Using a single language across all layers forces compromises in either application architecture or ML/data tooling. We need an explicit division of responsibilities between TypeScript (NestJS) and Python (FastAPI + Worker) so that business rules, database schemas, and runtime dependencies never blur across boundaries.

## Decision

Split system responsibilities cleanly by domain strength across two primary languages:

1. **TypeScript / NestJS (`apps/api`) — System of Record & Policy Authority**
   - **Identity & Security:** User registration, email verification, password hashing (Argon2id), short-lived JWT access tokens, rotating refresh tokens, and session revocation.
   - **Tenancy & Authorization:** Organizations, personal/team workspaces, invitations, memberships, RBAC, and document-level ACLs. Acts as the single authoritative policy engine.
   - **Core Domain Workflows:** Document upload initiation/validation, private object storage coordination (MinIO/S3), document status tracking, conversation/message history, SSE streaming to clients, usage accounting, and security audit logging.
   - **Data Ownership:** Owns the PostgreSQL `app` schema and manages all migrations exclusively through **Prisma**.
   - **Integration Role:** Publishes domain events to RabbitMQ using the transactional outbox pattern and invokes the Python AI API over authenticated internal HTTP.

2. **Python / FastAPI (`services/ai-service`) — Online Retrieval & Generation Engine**
   - **Hybrid Retrieval:** Query preprocessing, dense vector search (`pgvector`), lexical full-text search (PostgreSQL `tsvector`), and Reciprocal Rank Fusion (RRF).
   - **Security Enforcement:** Queries NestJS authorization policy to filter candidate document IDs _before_ reranking or assembling LLM context.
   - **Reranking & Synthesis:** Cross-encoder reranking (`Qwen3-Reranker-0.6B` / `BGE-Reranker-v2-m3`), context token budgeting, provider-abstracted LLM generation (Ollama / hosted APIs), insufficient-evidence refusal handling, and citation validation.
   - **Evaluation Harness:** Offline benchmark runner computing Recall@K, MRR, nDCG, precision, faithfulness, and citation correctness.

3. **Python Worker (`services/ai-worker`) — Asynchronous Ingestion Pipeline**
   - **Document Processing:** Consumes RabbitMQ ingestion/deletion events (`aio-pika`), downloads raw files from private object storage, extracts text (`PyMuPDF`, `python-docx`, `csv`/Pandas, Markdown/TXT), normalizes content, and performs token-aware chunking.
   - **Vector Indexing:** Generates normalized embeddings in batches (`Qwen3-Embedding-0.6B` / `BGE-M3`) and persists chunks, vectors, and model metadata.
   - **Data Ownership:** Shares the Python domain/infrastructure layer with `ai-service`, owning the PostgreSQL `knowledge` schema exclusively through **SQLAlchemy and Alembic**.

### Responsibility Matrix

| Concern                                  | Owner                                 | Mechanism / Tooling                                |
| :--------------------------------------- | :------------------------------------ | :------------------------------------------------- |
| Auth, Sessions, RBAC, Document ACLs      | NestJS (`apps/api`)                   | Guards, `PermissionsModule`, Prisma (`app` schema) |
| File Upload & Object Storage Lifecycle   | NestJS (`apps/api`)                   | Storage adapter (MinIO/S3), Outbox events          |
| Text Extraction, Chunking, Embedding     | Python Worker (`services/ai-worker`)  | `aio-pika`, PyMuPDF/python-docx, embedding adapter |
| Vector & Lexical Storage Migrations      | Python (`services/ai-service`)        | SQLAlchemy + Alembic (`knowledge` schema)          |
| Hybrid Search, Filtering, Reranking, LLM | Python AI API (`services/ai-service`) | FastAPI, `pgvector`, reranker & LLM adapters       |
| Chat History & Client SSE Streaming      | NestJS (`apps/api`)                   | `ConversationsModule`, internal HTTP stream proxy  |

### Explicit Prohibitions

- **No ML workloads in NestJS:** `apps/api` must never load embedding/reranking models or run heavy document parsing on the Node.js event loop.
- **No auth/tenancy ownership in Python:** Python services must never issue user tokens, manage organization memberships, or trust unverified tenant claims.
- **No shared migration ownership:** Prisma and Alembic must never manage or alter the same PostgreSQL tables.

## Alternatives Considered

### Option A: Pure TypeScript / Node.js Stack

Implement ingestion, embeddings, and reranking in NestJS using Node.js libraries (`pdf-parse`, `Transformers.js`, LangChain.js).

- **Rejected because:** Document extraction quality (especially complex PDFs) and transformer inference/reranking support are significantly less mature in Node.js than in Python, and CPU-bound inference risks blocking the single-threaded event loop.

### Option B: Pure Python Stack (FastAPI for Everything)

Build authentication, multi-tenant RBAC, billing-ready organization models, and AI pipelines entirely in Python.

- **Rejected because:** TypeScript + NestJS provides stronger compile-time contracts, dependency injection structure, and alignment with the project's primary backend engineering goals, while isolating heavy ML dependencies (`torch`, `transformers`) from the core web API container.

## Consequences

### Positive

- **Ecosystem fit:** Each language handles the workloads where its libraries, type systems, and runtime characteristics excel.
- **Dependency & deployment isolation:** Updating PyTorch, tokenizers, or model weights only affects Python images, keeping `apps/api` lightweight and fast to build/deploy.
- **Hardware flexibility:** Python services can be deployed independently onto GPU-enabled compute without altering the NestJS deployment topology.

### Negative and Mitigations

- **Polyglot operational overhead:** Requires maintaining two dependency managers (`pnpm` and `pyproject.toml`), two test suites (`Jest` and `Pytest`), and two ORM migration pipelines.
  - _Mitigation:_ Standardize commands in the root monorepo, automate both stacks in `.github/workflows/ci.yml`, and enforce strict schema boundaries.
- **Cross-service contract drift:** Changes to retrieval payloads or ingestion events can break integration if developed in isolation.
  - _Mitigation:_ Define versioned JSON schemas and OpenAPI contracts in `packages/contracts` and validate them in integration tests.
- **Distributed debugging complexity:** Tracing a user query or document upload spans TypeScript and Python processes.
  - _Mitigation:_ Propagate W3C Trace Context / correlation IDs across NestJS HTTP headers, RabbitMQ message properties, and FastAPI middleware.

## Verification Criteria

- `apps/api` contains zero direct imports of ML/extraction libraries and zero migrations touching `knowledge` tables.
- `services/ai-service` and `services/ai-worker` contain zero user authentication or organization management tables.
- Cross-language integration tests verify internal HTTP retrieval calls and RabbitMQ ingestion round-trips using shared schemas from `packages/contracts`.
