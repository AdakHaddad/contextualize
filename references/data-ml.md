# Data, ML, and analytics projects

For data pipelines, ML training/serving, feature stores, experimentation, and analytics.

## Consider

- data lineage: sources, transforms, sinks, freshness, SLAs;
- schema evolution: contracts, backward/forward compatibility, migrations;
- feature engineering: definitions, computation (batch/stream), versioning;
- model lifecycle: training, validation, registration, deployment, monitoring;
- experiment tracking: parameters, metrics, artifacts, reproducibility;
- serving: batch, online, streaming, feature retrieval latency;
- data quality: completeness, correctness, consistency, timeliness;
- governance: PII, retention, access control, audit trails.

## Evidence classes (never conflate)

| Evidence | Establishes | Does not establish |
|---|---|---|
| Source inspection | intended transform logic | data correctness, distribution |
| Unit tests (pytest) | transform logic for test cases | production data coverage |
| Data contracts (Great Expectations, dbt tests) | schema, constraints on sample | full population guarantees |
| Integration tests (Dagster, Airflow) | DAG executes end-to-end | data quality in production |
| Shadow/Canary validation | model parity on live traffic | long-term drift, edge cases |
| A/B experiment results | causal effect on metrics | generalization beyond experiment |
| Monitoring / alerting | detected anomalies | root cause, completeness |
| Data profiling (df.describe, whylogs) | distribution statistics | semantic correctness |

State which class each claim rests on. Never claim model quality from training metrics alone. Never infer production data quality from staging tests.

## Framework-specific notes

- **dbt**: models, tests, snapshots, exposures, contracts, incremental strategies.
- **Dagster/Airflow**: assets, partitions, sensors, backfills, asset checks.
- **MLflow/Weights & Biases**: experiments, runs, models, registry, artifacts.
- **Feature stores (Feast, Tecton)**: feature views, online/offline stores, TTL.
- **Streaming (Flink, Kafka Streams, RisingWave)**: watermarks, windows, state, exactly-once.
