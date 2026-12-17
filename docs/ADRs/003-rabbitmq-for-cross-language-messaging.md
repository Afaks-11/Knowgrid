# ADR 0003: RabbitMQ for Cross-Language Messaging

- **Status:** Accepted
- **Date:** 2026-12-14
- **Deciders:** Engineering Lead (KnowGrid)
- **Related Documents:** `docs/ARCHITECTURE.md`, `docs/ADRs/0001-modular-monolith-and-service-boundaries.md`, `docs/ADRs/0002-nestjs-and-python-responsibilities.md`, `docs/ADRs/0006-event-contracts-and-outbox.md` (planned in Step 7)

---

## Context

KnowGrid decouples user-facing API requests in NestJS (`apps/api`) from heavy background document processing in Python (`services/ai-worker`). When a user uploads, reprocesses, or deletes a document or when permissions change, the system must reliably propagate work across a TypeScript-to-Python boundary without blocking HTTP requests.

This messaging layer must meet five operational requirements:

1. **Language-agnostic interoperability:** NestJS (Node.js/TypeScript) and Python workers must both produce and consume events cleanly using open protocol standards.
2. **At-least-once durable delivery:** Document ingestion and deletion events must survive worker crashes, restarts, or transient broker outages without silent loss.
3. **Granular failure control:** Transient errors (e.g., temporary DB or object storage timeouts) require bounded retries, while permanent failures (e.g., corrupted files or schema violations) must route directly to a Dead-Letter Queue (DLQ) without infinite retry loops.
4. **Backpressure protection:** Local and production workers have bounded CPU and RAM (especially during batch embedding); the broker must not flood consumers with unbounded in-flight jobs.
5. **Minimal operational footprint:** Must run cleanly inside local Docker Compose alongside PostgreSQL, Redis, and MinIO on a 16 GB RAM development machine.

## Decision

Adopt **RabbitMQ** (targeting the supported **4.4.x** release series) using AMQP 0-9-1 as the asynchronous message broker between NestJS and Python services:

- **Client Libraries:** Use `amqplib` in NestJS (`apps/api`) and `aio-pika` in Python (`services/ai-worker`).
- **Role Separation with Redis:** Redis remains dedicated to caching, rate limiting, and short-lived coordination. Do **not** run BullMQ and Celery together for cross-language queues.
- **Versioned Contracts:** Define JSON event envelopes and versioned payload schemas (e.g., `document.ingestion.requested.v1`, `document.ingestion.completed.v1`, `document.ingestion.failed.v1`, `document.deletion.requested.v1`) in `packages/contracts`.
- **Claim-Check Payloads:** Messages carry metadata and private object storage keys—never raw document bytes—keeping message sizes small and broker memory predictable.

### Mandatory Reliability Controls

| Control                       | Implementation Rule                                                                                                                                                                                                  |
| :---------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Transactional Outbox**      | NestJS writes business state and an outbox row in the same PostgreSQL transaction; an outbox publisher dispatches events to RabbitMQ.                                                                                |
| **Publisher Confirms**        | Enable broker confirmations on publish channels (`ConfirmChannel` in `amqplib`; `publisher_confirms=True` in `aio-pika`) so outbox records are marked published only after broker persistence.                       |
| **Durable Topology**          | Declare durable exchanges and queues (preferring quorum queues where appropriate in RabbitMQ 4.x) and publish persistent messages (`delivery_mode=2`).                                                               |
| **Manual Acknowledgements**   | Consumers disable auto-ack and call `ack` only after database writes complete or a durable failure status is recorded.                                                                                               |
| **Backpressure (`prefetch`)** | Configure a low per-consumer `prefetch_count` (starting at 1–5 for heavy ingestion jobs) to prevent memory exhaustion during embedding batches.                                                                      |
| **Retries & Dead-Lettering**  | Route transient failures through bounded retry queues with exponential backoff and jitter; route exhausted or non-retryable messages to a Dead-Letter Exchange/Queue (DLX/DLQ) for inspection and controlled replay. |
| **Idempotency**               | Every event includes a stable `event_id` and `idempotency_key`; workers verify idempotency before writing chunks so redeliveries never duplicate vectors.                                                            |
| **Trace Propagation**         | Propagate `correlation_id` and OpenTelemetry trace context in AMQP message headers across NestJS and Python.                                                                                                         |

## Alternatives Considered

### Option A: BullMQ (Redis-Backed Queue)

Reuse Redis with BullMQ for background jobs.

- **Rejected because:** BullMQ is Node.js-specific and encodes internal job state in Redis data structures that Python cannot consume natively as Celery tasks. Bridging the two would require custom Redis polling or maintaining two separate queue frameworks for the same workflow.

### Option B: Celery (Python Task Queue)

Use Celery with Redis or RabbitMQ as the broker and trigger tasks from NestJS.

- **Rejected because:** Celery's protocol and task registry are tightly coupled to Python execution semantics. Invoking Celery tasks from TypeScript requires fragile manual task-envelope formatting and couples NestJS to Python module paths rather than explicit, versioned domain events.

### Option C: Apache Kafka / Redpanda

Use a distributed event streaming log for document events.

- **Rejected because:** KnowGrid's MVP needs task/work-queue routing, per-message acknowledgements, and straightforward dead-lettering rather than high-throughput log compaction or stream replay across dozens of consumer groups. Kafka adds heavier local memory overhead and operational complexity without solving a current bottleneck.

### Option D: Synchronous Internal HTTP for Ingestion

Have NestJS call FastAPI directly to extract and embed uploaded documents.

- **Rejected because:** Large documents can take seconds to minutes to parse and embed on CPU. Synchronous calls would risk HTTP timeouts, block client uploads, and drop work if the AI service restarts mid-request.

## Consequences

### Positive

- **True polyglot decoupling:** NestJS and Python communicate strictly through AMQP exchanges and versioned JSON schemas in `packages/contracts`.
- **Built-in failure primitives:** Native routing keys, dead-letter exchanges, TTL-based retry queues, manual acks, and prefetch limits handle common distributed failure modes cleanly.
- **Independent scaling:** Additional `ai-worker` containers can be attached to the same queue without changing NestJS publishing logic.
- **Observable backlog:** Queue depth, unacknowledged message counts, consumer utilization, and DLQ rates are directly exposed for Prometheus/Grafana monitoring.

### Negative and Mitigations

- **Additional infrastructure component:** Adds RabbitMQ alongside PostgreSQL, Redis, and MinIO.
  - _Mitigation:_ Manage topology declaratively via `infra/rabbitmq/definitions.json` and container health checks in `infra/docker-compose.yml`.
- **At-least-once delivery causes duplicate events on crashes:** If a worker finishes indexing and crashes right before sending `ack`, RabbitMQ redelivers the message.
  - _Mitigation:_ Enforce idempotent upsert/generation tracking in the `knowledge` schema keyed by document version and ingestion generation.
- **Outbox latency and maintenance:** Polling or dispatching from an outbox table adds slight publish latency and table growth.
  - _Mitigation:_ Keep polling intervals tight for MVP, index pending outbox rows, and schedule periodic cleanup of published rows.

## Verification Criteria

- Declarative RabbitMQ configuration starts cleanly via Docker Compose with healthy status checks.
- Cross-language integration tests verify NestJS publishes `document.ingestion.requested.v1` and Python consumes, validates, and acknowledges it.
- Failure-injection tests verify: (1) duplicate delivery does not create duplicate chunks, (2) worker crash before `ack` triggers safe redelivery, (3) invalid payloads route to the DLQ without infinite retries, and (4) outbox rows recover after a simulated broker outage.
