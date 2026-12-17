# ADR 0001: Modular Monolith and Service Boundaries 

- **Status:** Accepted
- **Date:** 2026-12-14
- **Deciders:** Engineering Lead (KnowGrid)
- **Related Documents:** `docs/ARCHITECTURE.md`, `docs/PRD.md`, `docs/ADRs/0002-nestjs-and-python-responsibilities.md`

## Context 

KnowGrid is a multi-tenant enterprise AI knowledge platform supporting authentication, organization RBAC, workspaces, document lifecycle management, asynchronous ingestion, hybrid retrieval, cross-encoder reranking, and streaming chat.

The architecture must satisfy four competing constraints:

1. **Strict transactional consistency and security:** User identity, tenant memberships, document permissions, and audit logs require ACID transactions and a single authoritative policy layer.
2. **Resource-isolated AI workloads:** Document parsing, batch embedding (`Quen3-Embedding-0.6B`), amd reranking (`Qwen3-Reranker-0.6B`) are CPU and memory intensive especially under local development constraints (16GB RAM) and must not degrade core API responsiveness.
3. **Polygot ecosystem alignment:** Typescript/NestJs best serves the core Saas backend and career objective, while Python's data and ML ecosystem is materially stringer for extraction, embeddings and retrieval evaluation.
4. **Solo delivery velocity:** The MVP targets a strict release timeline (28 February 2027 at 35+ hours/week) without compromising testing, security, or observability.

## Decision 

1. **Core Application API (`apps/api` — NestJS Modular Monolith):** Houses all core business domains (`auth`, `users`, `organizations`, `memberships`, `workspaces`, `knowledge-bases`, `documents`, `conversations`, `messages`, `permissions`, `audit`, `usage`) in one deployable process with strict internal module boundaries.
2. **Online AI Service (`services/ai-service` — Python FastAPI):** Independently deployable internal API responsible for hybrid retrieval, permission-filtered candidate assembly, cross-encoder reranking, and LLM generation. Invoked synchronously by NestJS over authenticated internal HTTP.
3. **Asynchronous AI Worker (`services/ai-worker` — Python):** Independently scalable background worker consuming durable RabbitMQ events for document extraction, normalization, chunking, batch embedding, and vector indexing.

### Boundary Rules 

| Component                                   | Authoritative Ownership                                                                                                          | Explicitly Prohibited                                                                                  |
| :------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| **NestJS API (`apps/api`)**                 | Identity, tenancy, RBAC/ACLs, workspace/document metadata, conversations, audit logs, and the PostgreSQL `app` schema (Prisma).  | Running embedding/reranking models or duplicating vector indexing logic.                               |
| **Python AI API (`services/ai-service`)**   | Retrieval orchestration, model adapters, reranking, LLM generation, and querying the PostgreSQL `knowledge` schema (SQLAlchemy). | Managing user sessions, owning organization memberships, or exposing public unauthenticated endpoints. |
| **Python AI Worker (`services/ai-worker`)** | Asynchronous ingestion jobs, chunking, embedding generation, and writing to the `knowledge` schema (Alembic).                    | Handling browser-facing auth or mutating core business authorization state directly.                   |

**Security invariant:** NestJS remains the sole authority for tenant and document permissions. The Python AI service must verify candidate document IDs against NestJS authorization policy before assembling LLM context.

## ALternatives Considered 

### Option A: Fine-Grained Microservices 

Split `auth`, `organizations`, `documents`, `conversations`, and `audit` into independently deployed services with separate databases.

- **Rejected because:** Introduces distributed transactions, network failure modes, schema duplication, and high DevOps overhead with zero organizational benefit for a single developer. Risk of missing MVP security and evaluation gates is too high.

### Option B: Pure Single-Process Monolith (All Node.js or All Python)

Run web APIs, document parsing, and ML inference inside a single runtime and process.

- **Rejected because:**
  - _All Node.js:_ Weaker tooling for PDF/DOCX extraction and self-hosted transformer inference; heavy compute would block the Node event loop.
  - _All Python:_ Fails to isolate long-running ingestion spikes from user-facing API latency unless separated into workers anyway, and weakens the TypeScript/NestJS backend engineering scope.

## Consequences 

### Positive 

- **ACID consistency:** Cross-module business operations (e.g., creating a document record and writing an outbox event, or revoking membership and auditing it) execute inside a single PostgreSQL transaction.
- **Independent AI scaling and backpressure:** Worker concurrency and embedding batch sizes can be throttled or moved to a GPU host without redeploying or slowing down the NestJS API.
- **Low operational friction:** Three focused services are straightforward to run via Docker Compose, instrument with OpenTelemetry, and debug end-to-end.
- **Clean extraction path:** Because NestJS modules encapsulate their own services and controllers, any domain (e.g., `conversations` or `audit`) can be extracted into a standalone service later if traffic requires it.

### Negative and Mitidations 

- **Cross-language integration overhead:** Maintaining TypeScript and Python contracts adds coordination effort.
  - _Mitigation:_ Store versioned JSON schemas and OpenAPI specs in `packages/contracts` and enforce contract tests in CI.
- **Eventual consistency between business state and search index:** Document uploads and deletions propagate asynchronously from `app` to `knowledge`.
  - _Mitigation:_ Use the transactional outbox pattern, idempotent consumers, bounded retries, dead-letter queues, and explicit document status states (`pending`, `processing`, `ready`, `failed`, `deleting`).
- **Risk of boundary erosion inside the monolith:** Modules in NestJS can accidentally import each other's internals or share database queries recklessly.
  - _Mitigation:_ Enforce NestJS module exports, keep authorization centralized in `PermissionsModule`, and separate Prisma (`app`) from Alembic (`knowledge`) migrations strictly.

## Verification Criteria

- Architecture diagram and service ownership matrix are documented in `docs/ARCHITECTURE.md`.
- CI verifies that `apps/api`, `services/ai-service`, and `services/ai-worker` build and test independently.
- Integration tests confirm unauthorized requests cannot reach `services/ai-service` directly and unauthorized chunks are excluded prior to LLM generation.
