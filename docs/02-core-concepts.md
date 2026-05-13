# Core Concepts

## SQL Interfaces

SQL interfaces give users a familiar way to access compute and data. In this stack, the notes point to two important styles:

- PostgreSQL: useful as a relational query interface, integration target, or compatibility layer.
- SparkSQL: useful for SQL over large distributed datasets.

The key skill is understanding when SQL is simply a query language and when it is the front door to a distributed job.

## Distributed Compute

Distributed compute splits a job across many workers. The brief mentions "1 job on 100 VMs" — treat this as an illustration of scale, not a verified standard configuration. See [Open Questions](11-open-questions.md).

Important concerns:

- Partitioning: how data is split across workers.
- Shuffle: when data must move between workers.
- Parallelism: how many tasks can run at once.
- Cluster capacity: how much CPU, memory, disk, network, or GPU is available.
- Optimization: how the engine rewrites work to reduce cost and time.

## Data Lake And Lakehouse

The phrase "lives on the lake" suggests that source data is stored in a lake or lakehouse rather than only in a traditional database.

Prepare to understand:

- File formats such as Parquet, ORC, Avro, CSV, and JSON.
- Table formats such as Delta Lake, Iceberg, or Hudi where applicable.
- Partitioning and compaction.
- Schema evolution.
- Access control and data governance.

## Transform Data

Transformation turns raw or semi-processed data into project-ready datasets.

Common examples:

- Cleaning and standardizing fields.
- Joining customer, event, transaction, or profile data.
- Aggregating metrics across a lookback window.
- Creating features for ML workflows.
- Producing audience segments for activation.

## User-Defined Functions

User-defined functions package custom logic so it can be reused in SQL or distributed jobs.

Prepare to know:

- Where UDFs run: database engine, Spark executor, or platform-specific runtime.
- Performance tradeoffs compared with native SQL functions.
- Serialization and dependency constraints.
- Security and governance rules for customer-facing environments.

## ML Models

The notes mention creating ML models with a Spark library. This likely points to Spark MLlib, especially the DataFrame-based `spark.ml` API used for distributed feature preparation, pipeline construction, model training, tuning, and batch scoring.

Focus areas:

- Feature engineering with SQL or Spark.
- Training and scoring pipelines.
- Model evaluation.
- Batch vs streaming inference.
- CPU vs GPU requirements.

See [Spark ML Capabilities](09-spark-ml-capabilities.md) for a deeper guide to what Spark can and cannot do for model workflows.

## Data Sketches

Sketches are compact probabilistic data structures used for approximate analytics.

KLL sketches are commonly used for approximate quantiles. They are useful when exact calculations are too expensive at scale.

Prepare to explain:

- Why approximate analytics can be acceptable.
- Error bounds and confidence.
- Mergeability across partitions.
- When sketches reduce compute or storage cost.

## Lookback Window

A lookback window defines how far back in time a job reads data. For example, an audience job may need the last 7, 30, 90, or 365 days of behavior.

Lookback windows affect:

- Input data volume.
- Runtime.
- Cluster size.
- Cost.
- Freshness.
- Correctness of customer-facing outputs.

## Query Or Job Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant SQL as SQL Interface
    participant Planner as Query Planner
    participant Cluster as Distributed Cluster
    participant Lake as Data Lake
    participant Output as Result or Data Product

    User->>SQL: Submit SQL, UDF, transform, or ML job
    SQL->>Planner: Parse and optimize request
    Planner->>Cluster: Create distributed execution plan
    Cluster->>Lake: Read data for selected lookback window
    Cluster->>Cluster: Transform, shuffle, aggregate, train, or score
    Cluster->>Output: Write table, audience, model, or sketch
    Output->>User: Return result or expose data product
```
