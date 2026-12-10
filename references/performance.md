# Performance and scalability

For latency, throughput, resource utilization, capacity planning, and optimization.

## Consider

- latency: p50, p95, p99, p99.9, tail latency, SLO/SLA;
- throughput: RPS, QPS, TPS, concurrent users, batch size;
- resources: CPU, memory, disk I/O, network, GPU, connections;
- scaling: horizontal, vertical, sharding, partitioning, caching layers;
- bottlenecks: database, lock contention, GC, serialization, cold starts;
- capacity: headroom, breakpoints, auto-scaling triggers, cost curves;
- profiling: continuous, ad-hoc, production-safe, symbolized.

## Evidence classes (never conflate)

| Evidence | Establishes | Does not establish |
|---|---|---|
| Source inspection | algorithmic complexity | constant factors, cache effects |
| Microbenchmarks (Criterion, JMH) | function-level throughput | system-level, contention |
| Load tests (k6, Locust) | system behavior at load | production traffic patterns |
| Profiling (pprof, perf, async-profiler) | where time/memory spent | why it's slow without context |
| Tracing (OpenTelemetry, Zipkin) | end-to-end latency breakdown | root cause without correlation |
| Production metrics | actual SLO adherence | counterfactuals, what-if |
| Capacity models | predicted breakpoints | unmodeled dependencies |
| Chaos/Resilience tests | degradation behavior | steady-state performance |

State which class each claim rests on. Never claim production latency from microbenchmarks. Never infer bottlenecks from CPU% alone without profiling. Always specify load profile (RPS, payload, concurrency) with measurements.

## Performance documentation

- **Performance budget**: per-endpoint or per-flow latency/throughput targets.
- **Capacity plan**: current utilization, headroom, scaling triggers, cost.
- **Optimization log**: change, before/after metrics, evidence class, rollback criteria.
- **Regression threshold**: max acceptable delta for CI performance gates.
