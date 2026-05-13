# Open Questions And Things To Confirm

The brief is shorthand. Several interpretations in this documentation are reasonable but not verified. Confirm these before treating any of them as a requirement.

Each item lists the original note, the working interpretation used in the docs, and what to ask.

## Language And Application Stack

- **Note:** "java, scholar"
- **Interpretation:** Java and Scala. Scala is common in Spark-oriented platforms.
- **Confirm:** Is the application written in Java + Scala, Java + Kotlin, or Java only? Where does Python sit in the application layer versus only in agents and notebooks?

## Distributed Coordination Phrase

- **Note:** "distributed conquer for num of sessions and interactive"
- **Interpretation:** Distributed concurrency control for interactive session counts.
- **Confirm:** Is "conquer" a transcription of "concurrency," "consensus," "compute," or something else? Which service enforces it — ZooKeeper, the application layer, the compute platform, or a custom service?

## ML Library

- **Note:** "Create ML models (SPARK LIBRARY)"
- **Interpretation:** Spark MLlib, specifically the DataFrame-based `spark.ml` API.
- **Confirm:** Is the team using Spark MLlib directly, Databricks ML, MLflow pipelines, or a wrapper library? Are Python ML libraries (scikit-learn, XGBoost, PyTorch) also in scope?

## Sketches

- **Note:** "Create data / kll sketches"
- **Interpretation:** KLL sketches for approximate quantiles, likely via Apache DataSketches or a similar library.
- **Confirm:** Which sketch library is standardized? Are other sketch types in use (HyperLogLog, Theta, t-digest)? What error tolerance is acceptable for customer-facing outputs?

## Data Storage Layer

- **Note:** "Lives on the lake"
- **Interpretation:** Source data is in a data lake or lakehouse.
- **Confirm:** Lake (object storage with files) or lakehouse (table format like Delta, Iceberg, or Hudi)? Which file and table formats are standardized? Where is the catalog?

## Dashboard Aggregation

- **Note:** "aggregates on dashboarding"
- **Interpretation:** Pre-computed aggregate tables feed dashboards.
- **Confirm:** Are aggregates materialized upstream and read by the dashboard tool, or computed inside the dashboard tool itself? Which dashboard tool is in use?

## Compute Choice Phrasing

- **Note:** "Azure vs GPU based on type of workload"
- **Interpretation:** The choice is between standard Azure VMs (CPU) and GPU-backed compute, based on workload type.
- **Confirm:** Is the comparison Azure CPU vs Azure GPU, or Azure VMs vs a separate GPU platform? Is AWS GPU also in scope, or is GPU only on one cloud?

## Scale Illustration

- **Note:** "1 job on 100 VMs"
- **Interpretation:** An illustrative example of distributed compute scale, not a verified standard configuration.
- **Confirm:** Is 100 VMs typical, a peak, or hypothetical? What is the actual range per job class?

## Primary Cloud

- **Note:** "VM on azure/ AWS – running on the cloud"
- **Interpretation:** Workloads can run on either cloud.
- **Confirm:** Is one cloud the primary platform with the other secondary, or is multi-cloud a real requirement? Does data residency drive the choice?

## Agent Framework

- **Note:** "They are making agents, writing SQL is not easy... using NLP, python"
- **Interpretation:** Custom Python agents that translate natural language to SQL using schema metadata.
- **Confirm:** Which agent framework (custom, LangChain, LlamaIndex, internal)? Which model provider? Where does the metadata come from at request time? Who reviews generated SQL before execution?

## Customer Data Scope

- **Note:** "Distributed computer, ML, customer data"
- **Interpretation:** Customer data is a first-class input to compute and ML workloads.
- **Confirm:** What regulatory scope applies (GDPR, CCPA, HIPAA, sectoral)? Are there explicit data classification tiers? What residency or retention rules exist?

## Audience Targets

- **Note:** "Create audiences"
- **Interpretation:** Build customer segments for activation.
- **Confirm:** What downstream systems consume audiences (ad platforms, CRM, email, internal)? What identity resolution applies? What freshness do consumers need?

## Lookback Windows

- **Note:** "Lookback window"
- **Interpretation:** Time range over which workloads read historical data.
- **Confirm:** Are there standard windows (7, 30, 90, 365 days)? Who approves longer windows? How is lookback enforced for AI-generated SQL?

## Search Index Contents

- **Note:** "query: elastic search"
- **Interpretation:** Elasticsearch indexes searchable metadata, query history, or operational records.
- **Confirm:** What exactly is indexed? Is Elasticsearch a source of truth or a denormalized copy of MongoDB and Splunk content?

## ZooKeeper Scope

- **Note:** "zookeeper for coordinating configs"
- **Interpretation:** Configuration coordination, possibly leader election or service discovery.
- **Confirm:** What exactly does ZooKeeper coordinate? Is there a plan to migrate to another coordination service?

## How To Use This List

- Before starting implementation, walk through this list with a teammate or stakeholder.
- For each item, record the answer in your project notes or update the relevant document and remove the entry here.
- Treat any remaining open question as a risk to flag explicitly in your design.
