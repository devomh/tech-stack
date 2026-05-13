# Platforms And Workloads

## Platform Roles

| Platform or Tool | Typical Role | Main Preparation Focus |
| --- | --- | --- |
| PostgreSQL | Relational SQL interface or serving database | Query tuning, indexes, data modeling |
| SparkSQL | SQL over distributed data | Partitions, shuffles, file layout, joins |
| Databricks | Lakehouse and Spark-based workloads | Jobs, clusters, Delta, governance, monitoring |
| Snowflake | Managed cloud data warehouse | Warehouses, scaling, caching, access control |
| Azure | Cloud VM, storage, and managed services | VM sizing, networking, identity, cost |
| AWS | Cloud VM, storage, and managed services | VM sizing, networking, identity, cost |
| GPU compute | Accelerated ML or specialized workloads | Model shape, GPU memory, utilization |
| MongoDB | Metadata store | Schemas, job metadata, dataset metadata, user or session metadata |
| Splunk | Log analysis | Debugging, observability, audit trails, operational readiness |
| Elasticsearch | Search and query index | Searchable metadata, query history, logs, user-facing lookup |
| ZooKeeper | Distributed coordination | Config coordination, leader election, session or cluster coordination |
| Dashboarding layer | Aggregates and monitoring | Business metrics, job health, capacity, freshness |

## Choosing Compute

Use workload shape to choose compute. Do not start from the platform alone.

```mermaid
flowchart TD
    start[Define workload]
    sql{Mostly relational SQL?}
    scale{Large lake data or heavy transforms?}
    ml{ML training or inference?}
    gpu{GPU-accelerated model needed?}
    pg[PostgreSQL or SQL serving layer]
    snow[Snowflake warehouse]
    spark[SparkSQL or Databricks cluster]
    cpu[CPU VM cluster]
    gpuNode[GPU-backed compute]
    ops[Capacity, cost, and readiness review]

    start --> sql
    sql -- Yes --> pg
    sql -- No or not enough --> scale
    scale -- Yes --> spark
    scale -- Warehouse fit --> snow
    scale -- No --> pg
    spark --> ml
    snow --> ops
    pg --> ops
    ml -- Yes --> gpu
    ml -- No --> cpu
    gpu -- Yes --> gpuNode
    gpu -- No --> cpu
    cpu --> ops
    gpuNode --> ops
```

## Workload Categories

### SQL Analytics

Goal: answer questions, produce reports, or serve customer queries.

Prepare around:

- Query plans.
- Join strategy.
- Filtering and pruning.
- Result correctness.
- Access control.

### Batch Transformation

Goal: convert lake data into tables, features, exports, or audiences.

Prepare around:

- Input volume.
- Lookback window.
- Incremental vs full refresh.
- Partitioning.
- Output contracts.

### Audience Creation

Goal: build targetable customer segments.

Prepare around:

- Identity resolution assumptions.
- Inclusion and exclusion rules.
- Freshness requirements.
- Privacy and governance.
- Export or activation requirements.

### ML Workloads

Goal: train, evaluate, or score models.

Prepare around:

- Feature data quality.
- Training volume.
- CPU vs GPU needs.
- Spark MLlib pipeline design.
- Hyperparameter tuning and evaluation.
- Reproducibility.
- Model output validation.
- Batch, streaming, or online serving requirements.

Use [Spark ML Capabilities](09-spark-ml-capabilities.md) when the workload is explicitly tied to the Spark library annotation in the brief.

### Sketches And Approximation

Goal: compute approximate statistics efficiently.

Prepare around:

- Error tolerance.
- Merge behavior.
- Quantiles and distributions.
- Cost savings compared with exact aggregation.

### Interactive Sessions

Goal: support users who submit exploratory or iterative SQL and compute requests.

Prepare around:

- Session concurrency.
- Queueing and admission control.
- Timeout and cancellation behavior.
- Fair sharing across internal and external users.
- Cluster warmup and autoscaling latency.

### Dashboard Aggregates

Goal: publish summarized metrics for business users or operators.

Prepare around:

- Aggregate correctness.
- Refresh cadence.
- Backfill behavior.
- Metric definitions.
- Data freshness indicators.

## Capacity Planning

Cluster capacity is a function of workload shape: data volume per run, concurrency, lookback window, seasonality, latency target, retry and backfill needs, and cost ceiling.

See [Operational Readiness](10-operational-readiness.md) for the full capacity, concurrency, holiday-readiness, and failure-handling guidance.
