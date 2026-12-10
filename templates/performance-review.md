# Performance review: <component, endpoint, or flow>

- **Date:** YYYY-MM-DD
- **Verified against:** <commit SHA or deployment>
- **Environment:** <local / staging / production / load-test>
- **Load profile:** <RPS, concurrency, payload size, duration>

## Targets (SLOs)
| Metric | Target | Current | Status |
|---|---|---|---|
| p50 latency | <ms> | <ms> | ✅ / ⚠️ / ❌ |
| p95 latency | <ms> | <ms> | |
| p99 latency | <ms> | <ms> | |
| Throughput | <RPS> | <RPS> | |
| Error rate | <%> | <%> | |
| CPU utilization | <%> | <%> | |
| Memory | <MB/GB> | <MB/GB> | |

## Bottleneck analysis
**Primary bottleneck:** <component, resource, or code path>
- **Evidence:** <profiling, tracing, metrics — specify tool and run>
- **Root cause:** <algorithmic, lock contention, I/O, GC, cold start, etc.>

**Secondary bottlenecks:**
1. <description> — <evidence>
2. <description> — <evidence>

## Profiling evidence
| Tool | Run ID / Date | Key finding |
|---|---|---|
| <pprof / perf / async-profiler / py-spy> | | |
| <OpenTelemetry / Zipkin / Jaeger> | | |
| <k6 / Locust / wrk> | | |

## Optimization opportunities
| Opportunity | Estimated impact | Effort | Risk | Evidence |
|---|---|---|---|---|
| <caching, batching, indexing, algorithm, config> | <latency/RPS improvement> | <S/M/L> | <low/med/high> | <benchmark, profiling> |

## Regression check
- **Baseline commit:** <SHA>
- **Current commit:** <SHA>
- **Delta:** <+% latency, -% throughput>
- **CI gate:** <pass/fail, threshold>

## Capacity headroom
- **Current utilization:** <% of limit>
- **Projected growth:** <X% per month>
- **Breakpoint:** <RPS at which SLO fails>
- **Scaling trigger:** <metric, threshold, action>

## Recommendations
1. **Immediate (this sprint):** <quick wins with evidence>
2. **Near-term (next quarter):** <architectural changes>
3. **Investigate:** <unknowns needing deeper analysis>

## Verification plan for changes
- [ ] Microbenchmark for <specific function>
- [ ] Load test with production-like profile
- [ ] Canary deployment with metric comparison
- [ ] Rollback criteria defined
