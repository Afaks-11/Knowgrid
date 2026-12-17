# KnowGrid

**Enterprise AI Knowledge Platform** A multi-tenant document ingestion, hybrid retrieval, cross-encoder reranking, and grounded Q&A platform built with **NestJS**, **Python (FastAPI)**, **PostgreSQL (`pgvector`)**, **RabbitMQ**, and **Next.js**.

---

## Architecture Overview

- **`apps/web` (Next.js + TypeScript):** Authentication UI, workspace switching, member management, document upload/status tracking, and streaming chat with citations.
- **`apps/api` (NestJS Modular Monolith):** Identity, sessions, multi-tenancy, RBAC, document ACLs, conversation persistence, audit logs, and Prisma migrations (`app` schema).
- **`services/ai-service` (Python FastAPI):** Hybrid retrieval (dense `pgvector` + PostgreSQL FTS + RRF), authoritative permission verification, cross-encoder reranking, and LLM generation.
- **`services/ai-worker` (Python):** Asynchronous RabbitMQ consumer (`aio-pika`) for document extraction, normalization, token-aware chunking, batch embedding, and Alembic migrations (`knowledge` schema).
- **`packages/contracts`:** Versioned JSON event schemas, internal HTTP schemas, and OpenAPI specifications.

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) and [`docs/ADRs/`](./docs/ADRs/) for architectural specifications and decisions.

---

## Prerequisites

- **Node.js:** Pinned in `.nvmrc` (Active LTS)
- **pnpm:** `12.x` (`corepack enable` or standalone install)
- **Python:** Pinned in `.python-version`
- **uv:** Python package and environment manager
- **Docker & Docker Compose:** Local PostgreSQL (`pgvector`), Redis, RabbitMQ, and MinIO

---

## Local Setup (Fresh Clone)

1. **Clone the repository and configure local environment variables:**

   ```bash
   git clone <your-repo-url>
   cd Enterprise-AI-Knowledge-Platform
   cp .env.example .env
   ```

2. **Install Node.js workspace dependencies:**

   ```bash
   pnpm install
   ```

3. **Install Python service dependencies:**

   ```bash
   uv --directory services/ai-service sync
   uv --directory services/ai-worker sync
   ```

4. **Start local infrastructure (configured in Step 2):**

   ```bash
   pnpm infra:up
   ```

5. **Run repository-wide checks:**

   ```bash
   pnpm lint
   pnpm typecheck
   pnpm test
   pnpm build
   ```

---

## Development Commands

| Command               | Description                                                         |
| :-------------------- | :------------------------------------------------------------------ |
| `pnpm dev:api`        | Start NestJS core API in watch mode (`http://localhost:3001`)       |
| `pnpm dev:web`        | Start Next.js frontend dev server (`http://localhost:3000`)         |
| `pnpm dev:ai-service` | Start FastAPI AI service with auto-reload (`http://localhost:8000`) |
| `pnpm dev:ai-worker`  | Start background RabbitMQ ingestion worker                          |
| `pnpm lint`           | Run Biome across TypeScript apps and Ruff across Python services    |
| `pnpm typecheck`      | Run `tsc --noEmit` and strict `mypy` across all services            |
| `pnpm test`           | Run Jest and Pytest test suites across the monorepo                 |
| `pnpm build`          | Build all TypeScript packages and applications                      |

---

## Implementation Roadmap

- [x] **Step 0:** Product scope, architecture baseline, and ADRs (`0001`–`0005`)
- [x] **Step 1:** Polyglot monorepo structure, runtime pinning, Biome/Ruff/Mypy tooling, and CI
- [ ] **Step 2:** Docker Compose infrastructure and service health skeletons
- [ ] **Step 3:** Database schemas (`app` via Prisma, `knowledge` via Alembic)
