# ADR 0005: Open-Weight Embedding and Reranking Models Behind Swappable Adapters

- **Status:** Accepted
- **Date:** 2026-12-14
- **Deciders:** Engineering Lead (KnowGrid)
- **Related Documents:** `docs/ARCHITECTURE.md`, `docs/DATABASE.md`, `docs/ADRs/0004-postgresql-and-pgvector.md`, `docs/ADRs/0007-embedding-model-selection.md` (planned in Step 9)

---

## Context

KnowGrid's retrieval pipeline depends on two specialized neural stages:

1. **Dense Embedding Generation:** Converts document chunks during asynchronous ingestion and user queries at search time into fixed-dimension vectors stored in `pgvector`.
2. **Cross-Encoder Reranking:** Rescores candidate passages retrieved via hybrid search (dense + PostgreSQL full-text search fused with RRF) after authoritative permission filtering, selecting the highest-relevance context for LLM generation.

This design must balance four constraints:

- **Cost Predictability:** Avoid recurring per-token or per-request hosted API charges during heavy local development, ingestion experiments, and evaluation loops. ("Free" refers strictly to zero hosted API fees; compute, memory, electricity, and self-hosting infrastructure remain real costs.)
- **Data Privacy:** Keep private tenant document chunks out of third-party embedding/reranking endpoints by default.
- **Local Hardware Limits:** The development workstation has 16 GB RAM and an older mobile Intel Core i5 CPU running alongside Docker Compose (PostgreSQL, Redis, RabbitMQ, MinIO, NestJS, and FastAPI). Inference cannot assume abundant GPU VRAM or unbounded batch sizes.
- **Replaceability:** Model quality and licensing terms evolve rapidly; KnowGrid must never hardcode a single embedding or reranking model into application logic.

## Decision

Adopt **self-hosted open-weight embedding and reranking models** accessed exclusively through provider-neutral Python adapter interfaces (`services/ai-service/app/infrastructure/embeddings/base.py` and `rerankers/base.py`):

### 1. Model Selection and Benchmark Pairs

| Stage         | Primary Candidate      | Benchmark Alternative     | Implementation Notes                                                                                                                                                                                                                      |
| :------------ | :--------------------- | :------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Embedding** | `Qwen3-Embedding-0.6B` | `BAAI/bge-m3`             | Begin with `Qwen3-Embedding-0.6B` and benchmark Recall@10, latency, and RAM usage against `BGE-M3` on KnowGrid's curated dataset. Verify exact model card, licence (Apache 2.0 listed on Qwen card), and revision hash before deployment. |
| **Reranking** | `Qwen3-Reranker-0.6B`  | `BAAI/bge-reranker-v2-m3` | Begin with `Qwen3-Reranker-0.6B` and compare MRR@10, nDCG@10, and per-query latency against `BGE-Reranker-v2-m3`. Verify exact licence and inference requirements.                                                                        |

### 2. Vector, Pipeline, and Metadata Rules

- **Dimension Discipline:** Start with **1024 dimensions** (if supported by the pinned model revision) and validate dimension equality strictly across model metadata, PostgreSQL `vector` columns, and HNSW index definitions. Reject dimension mismatches immediately.
- **Index Generation Versioning:** Persist `model_name`, `model_revision`, `dimension`, `normalization_settings`, and `preprocessing_version` with every embedding generation so future model swaps trigger clean parallel re-indexing without corrupting live vectors.
- **Candidate Funnel:** Retrieve **20–50 candidates** per retrieval path initially, fuse via RRF, enforce NestJS permission filtering, rerank authorized candidates, and pass **5–8 top chunks** to LLM generation—treating these numbers as starting baselines to tune via Step 14 evaluation metrics.
- **Strict Role Separation:** Never use an embedding model for chat generation unless explicitly engineered for generation.

### 3. Hardware and Adapter Safeguards

- **Adapter Abstraction:** Isolate inference behind `EmbeddingProvider` and `RerankerProvider` interfaces registered via `model_registry.py` so local CPU execution can transition seamlessly to a dedicated GPU host or external inference server without modifying public APIs.
- **CPU Backpressure:** Use small configurable batch sizes, bounded worker concurrency (`prefetch_count`), and supported quantization/runtime optimizations so model inference does not exhaust the 16 GB RAM host.

## Alternatives Considered

### Option A: Hosted Embedding & Reranking APIs (e.g., OpenAI, Cohere)

Call commercial third-party APIs for every document chunk and query.

- **Rejected because:** Incurs recurring per-request billing during repeated ingestion/chunking/evaluation benchmarks, introduces external network latency and rate-limit dependencies into the primary path, and sends private enterprise document text outside the local boundary. Hosted adapters remain possible later via the same interface if needed.

### Option B: Bi-Encoder Retrieval Only (No Cross-Encoder Reranking)

Skip reranking and pass top RRF hybrid results directly to the LLM.

- **Rejected because:** Bi-encoders compress passages into single vectors independently of the query, missing fine-grained token interactions. Adding a cross-encoder reranker on the top authorized candidates materially improves top-5/top-8 precision and reduces LLM context noise and hallucination risk.

### Option C: Larger Self-Hosted Models (4B–8B Parameter Class)

Run larger embedding and reranking variants locally for maximum baseline accuracy.

- **Rejected because:** Models in the 4B–8B parameter range exceed comfortable memory and latency budgets on a 16 GB RAM CPU-only development laptop when combined with PostgreSQL, RabbitMQ, Redis, MinIO, and application containers. The `0.6B` class provides a practical starting point with a clear upgrade path via the adapter layer.

## Consequences

### Positive

- **Zero per-request API cost:** Unlimited local ingestion, chunking ablations, and evaluation runs without billing friction.
- **Data sovereignty:** Raw document chunks remain entirely within KnowGrid's self-hosted boundary during embedding and reranking.
- **Evidence-driven upgrades:** Swappable adapters and versioned index generations make A/B benchmarking (`Qwen3` vs. `BGE`) repeatable and documented (culminating in ADR 0007).
- **Deployment portability:** Moving inference from local CPU to a remote GPU container requires configuration changes, not application rewrites.

### Negative and Mitigations

- **CPU latency and RAM pressure on local hardware:** Running both models concurrently with Docker infrastructure can cause slow ingestion or OOM crashes.
  - _Mitigation:_ Enforce small embedding/reranking batches, cap worker concurrency, benchmark quantized CPU inference, and load models lazily or isolate heavy worker tests when needed.
- **Re-indexing cost on model switches:** Changing embedding models invalidates vector compatibility across existing chunks.
  - _Mitigation:_ Track `IndexGeneration` metadata in the `knowledge` schema and support dual-generation or background re-embedding workflows.
- **Licensing and revision drift:** Model weights on public hubs can update or carry specific commercial terms.
  - _Mitigation:_ Pin exact model revisions in configuration and verify licences before portfolio release.

## Verification Criteria

- Unit tests validate embedding dimension enforcement, vector normalization, and batching behavior in `services/ai-service/tests/embeddings/`.
- Benchmark scripts measure ingestion throughput, peak RAM, Recall@10, MRR@10, nDCG@10, and reranking latency for `Qwen3-Embedding-0.6B` / `Qwen3-Reranker-0.6B` (and `BGE` alternatives if hardware permits).
- Security tests confirm only permission-verified chunks reach the reranker and LLM context builder.
- Empirical benchmark results are captured in `docs/ADRs/0007-embedding-model-selection.md` during Step 9.
