# API and backend services

For REST, GraphQL, gRPC, tRPC, WebSockets, and event-driven services.

## Consider

- API design: resource modeling, versioning, pagination, filtering, errors;
- authentication: JWT, OAuth2, OIDC, mTLS, API keys, session management;
- authorization: RBAC, ABAC, scopes, resource-level permissions;
- observability: structured logging, metrics (RED/USE), tracing (W3C, OpenTelemetry);
- reliability: retries, timeouts, circuit breakers, bulkheads, idempotency;
- data: serialization (JSON, Protobuf, Avro), schema registry, evolution;
- deployment: containers, serverless, service mesh, canary, blue-green;
- scaling: stateless, sharding, caching (Redis, CDN), queueing.

## Evidence classes (never conflate)

| Evidence | Establishes | Does not establish |
|---|---|---|
| Source inspection | intended handler logic | runtime behavior under load |
| Contract tests (Pact, Schemathesis) | provider/consumer compatibility | performance, availability |
| Unit tests | isolated business logic | integration, network, infra |
| Integration tests (Testcontainers) | DB, cache, message broker wiring | production scale, chaos |
| Load tests (k6, Locust, wrk) | throughput, latency at target RPS | correctness, data integrity |
| Chaos engineering | failure mode behavior | all failure combinations |
| Production telemetry | actual SLOs, error rates, latency | why (without tracing) |
| Formal spec (OpenAPI, Protobuf) | interface shape | implementation correctness |

State which class each claim rests on. Never claim reliability from unit tests alone. Never infer production latency from local benchmarks.

## Protocol-specific notes

- **REST**: HATEOAS, problem details (RFC 7807), conditional requests, cache headers.
- **GraphQL**: schema stitching, federation, complexity limiting, persisted queries, dataloader.
- **gRPC**: protobuf, unary/streaming, interceptors, health checking, reflection.
- **tRPC**: type-safe RPC, procedures, middleware, batching, React Query integration.
- **WebSockets**: connection lifecycle, backpressure, reconnection, message ordering.
- **Async/Events**: Kafka, RabbitMQ, NATS — at-least-once, exactly-once, ordering, DLQ.
