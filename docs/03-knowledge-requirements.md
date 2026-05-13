# Knowledge Requirements

Use this as a quick gap analysis before starting a project.

## SQL And Data Modeling

You should be comfortable with:

- Joins, aggregations, window functions, CTEs, and subqueries.
- Query plans and performance tuning.
- Data modeling for analytics and customer data.
- Time-based filters and lookback windows.
- Data quality checks.

## PostgreSQL

Know enough PostgreSQL to:

- Read and write idiomatic SQL.
- Understand indexes, query plans, and materialized views.
- Work with extensions where relevant.
- Understand when PostgreSQL is the source of truth, a serving layer, or a compatibility interface.

## SparkSQL And Spark

Know enough Spark to:

- Explain drivers, executors, partitions, tasks, and shuffles.
- Write SparkSQL and understand how it maps to distributed execution.
- Use DataFrames when SQL alone is not enough.
- Tune joins, partitioning, caching, and file layout.
- Recognize memory pressure, skew, and slow shuffle stages.

## Databricks

Prepare to understand:

- Clusters and jobs.
- Notebooks and workflows.
- Delta tables if used by the environment.
- Unity Catalog or equivalent governance concepts.
- Job monitoring and runtime selection.

## Snowflake

Prepare to understand:

- Warehouses and scaling.
- SQL execution and result caching.
- External tables or lake integrations where relevant.
- Cost and performance tradeoffs.
- Role-based access control.

## Cloud Compute

The notes mention Azure, AWS, VMs, and GPU-backed workloads.

You should know:

- VM families and basic sizing.
- CPU, memory, disk, network, and GPU bottlenecks.
- Autoscaling behavior and limits.
- Cost drivers.
- Region and data locality constraints.

## Application Stack

The notes mention Java and "scholar." This likely means Java plus Scala, because Scala is common in Spark-oriented data platforms. Confirm the exact language in project context.

You should be able to:

- Read service code that submits, tracks, or manages compute jobs.
- Understand API boundaries between the application layer and Databricks, Snowflake, PostgreSQL, or SparkSQL.
- Follow configuration and session-management flows.
- Recognize where Python is used for AI agents, automation, notebooks, or ML workflows.

## Metadata, Search, Logs, And Coordination

The supporting tools in the notes point to a full platform around the compute engines.

Prepare to understand:

- MongoDB for flexible metadata storage.
- Splunk for application, job, and operational logs.
- Elasticsearch for search over queries, metadata, logs, or indexed records.
- ZooKeeper for distributed coordination and configuration.
- Dashboarding over aggregate outputs and operational metrics.

## Machine Learning

For ML-related projects, prepare to cover:

- Feature engineering.
- Train, validation, and test separation.
- Spark MLlib estimators, transformers, pipelines, evaluators, and tuning.
- Batch scoring.
- Model persistence, registry, and deployment path.
- Model evaluation metrics.
- Model reproducibility.
- When GPU acceleration is useful.

For more detail, use [Spark ML Capabilities](09-spark-ml-capabilities.md).

## Operations

Operational readiness matters because cluster capacity depends on workload shape and seasonality.

Know how to reason about:

- Peak traffic and holiday readiness.
- Backfills and reprocessing.
- Failure handling and retries.
- Observability: logs, metrics, traces, and job history.
- Capacity planning and cost review.
- Interactive-session capacity and concurrency limits.
- Dashboard accuracy and freshness.
