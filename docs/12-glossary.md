# Glossary

Short definitions for the tools and terms that appear across the brief and this documentation. Use this as a quick reference, not a substitute for vendor documentation.

## Platforms And Engines

- **PostgreSQL** — Open-source relational database. In this stack, likely a SQL interface, integration target, or compatibility surface.
- **SparkSQL** — SQL dialect that runs on Apache Spark. Lets users query distributed datasets with familiar SQL.
- **Apache Spark** — Distributed compute engine for batch and streaming workloads. Driver coordinates work across executors.
- **Databricks** — Managed lakehouse platform built on Spark. Provides clusters, notebooks, jobs, Delta Lake, MLflow, and governance.
- **Snowflake** — Managed cloud data warehouse. Uses virtual warehouses for compute and separates storage from compute.
- **Azure / AWS** — Cloud providers. Provide VMs, object storage, managed services, identity, and networking.

## Storage And Data

- **Data lake** — Object storage holding raw or semi-processed files (Parquet, ORC, Avro, JSON, CSV) without a strict schema layer.
- **Lakehouse** — A lake with a transactional table format on top (Delta, Iceberg, Hudi) that provides schema, ACID, and time travel.
- **Delta Lake / Apache Iceberg / Apache Hudi** — Open table formats that add transactions, schema evolution, and metadata to file-based storage.
- **Parquet / ORC / Avro** — Columnar or row-based file formats common in lake storage.
- **Lookback window** — Time range a job reads, for example the last 30 or 90 days of customer behavior.

## Distributed Compute Terms

- **Driver** — Process that coordinates a Spark application.
- **Executor** — Worker process that runs tasks for a Spark application.
- **Partition** — Logical chunk of data assigned to one task.
- **Shuffle** — Movement of data between executors, usually expensive.
- **Skew** — Uneven data distribution that creates one or more slow tasks.
- **UDF (user-defined function)** — Custom function callable from SQL or DataFrames.

## ML Terms

- **MLlib / `spark.ml`** — Spark's distributed machine learning library, DataFrame-based API.
- **Transformer** — Component that converts one DataFrame into another.
- **Estimator** — Component that learns from data and produces a model.
- **Pipeline** — Ordered sequence of transformers and estimators.
- **Evaluator** — Component that computes a quality metric for a model.
- **Cross-validation** — Tuning strategy that splits data into folds to test parameter combinations.
- **Batch scoring** — Applying a trained model to a large dataset in one job.
- **Online serving** — Applying a model behind a low-latency API.
- **MLflow** — Model registry and tracking system commonly used with Databricks.

## Sketches And Approximation

- **Sketch** — Compact probabilistic data structure that produces approximate answers.
- **KLL sketch** — Sketch for approximate quantiles with provable error bounds.
- **HyperLogLog** — Sketch for approximate distinct counts.
- **Theta sketch** — Sketch for set operations like union and intersection.

## Customer Data And Activation

- **Audience** — A customer segment built from rules or model output, often exported to activation systems.
- **Identity resolution** — Process of mapping records to the same underlying customer.
- **Activation** — Sending an audience or signal to a downstream system (ad platform, CRM, email).

## Application And Operations Tools

- **MongoDB** — Document database. In this stack, likely a flexible metadata store.
- **Splunk** — Log analytics platform used for debugging and operational visibility.
- **Elasticsearch** — Distributed search engine, often used for query history, metadata search, or log search.
- **ZooKeeper** — Distributed coordination service used for configuration, leader election, and service discovery.

## AI And Agents

- **AI SQL agent** — System that translates natural language questions into SQL using schema metadata, examples, and guardrails.
- **Guardrails** — Checks applied to AI-generated outputs before execution (syntax, permissions, cost, sampling).
- **Grounding** — Providing the agent with authoritative context (schema, examples) so generated SQL matches reality.

## Operations Terms

- **Holiday readiness** — Preparation for peak traffic windows.
- **Backfill** — Recomputing historical data after a fix or new requirement.
- **Admission control** — Deciding which requests to accept when capacity is constrained.
- **Autoscaling** — Adjusting cluster or warehouse size based on load.
- **Freshness SLO** — Service-level objective for how recent the data behind an output must be.
