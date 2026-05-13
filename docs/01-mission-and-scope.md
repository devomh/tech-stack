# Mission and Scope

## Mission

Provide reliable SQL and compute interfaces for internal and external customers so they can query, transform, model, and activate data.

The work sits at the intersection of:

- SQL access patterns.
- Distributed compute.
- Customer data transformation.
- Machine learning feature or model workflows.
- Application services around metadata, logs, search, and dashboards.
- AI-assisted query generation over complex schemas.
- Cloud infrastructure readiness.
- Operational capacity planning.

## Primary Users

- Internal analysts and engineers who need repeatable data transformation workflows.
- Data science and ML users who need scalable compute for training or scoring.
- External customers who need controlled access to compute-backed data products.
- Platform operators responsible for cluster capacity, cost, and reliability.
- Application engineers maintaining services that route queries, manage sessions, coordinate configuration, and expose dashboards.
- AI or automation engineers building agents that help users write correct SQL.

## Capabilities To Support

- Query data through PostgreSQL or SparkSQL-style interfaces.
- Transform lake or lakehouse data into project-ready outputs.
- Create user-defined functions for reusable logic.
- Create ML models using Spark libraries or adjacent ML tooling.
- Build data sketches such as KLL sketches for approximate analytics.
- Create audiences from customer data.
- Run large distributed jobs across cloud VMs or GPU-backed infrastructure.
- Store and retrieve metadata needed to understand datasets, schemas, jobs, and users.
- Search logs, query history, metadata, or operational records.
- Coordinate distributed configuration and interactive sessions.
- Build dashboards from aggregate outputs.
- Use AI agents to translate user intent into SQL or analysis workflows.

## Scope Diagram

```mermaid
mindmap
  root((SQL and Compute Platform))
    Interfaces
      PostgreSQL
      SparkSQL
    Data
      Lake
      Customer data
      Lookback windows
    Workloads
      Transformations
      UDFs
      ML models
      Sketches
      Audience creation
    Platforms
      Databricks
      Snowflake
      Azure
      AWS
    Application Services
      Java
      Scala inferred
      Python
      MongoDB metadata
      Splunk logs
      Elasticsearch search
      ZooKeeper coordination
      Dashboards
      AI agents
    Operations
      Cluster capacity
      Seasonality
      Holiday readiness
      Cost control
```

## Definition Of Prepared

You are prepared to tackle projects in this space when you can:

- Explain how SQL requests map to distributed compute jobs.
- Choose between PostgreSQL-style access, SparkSQL, Databricks, Snowflake, and direct compute.
- Estimate how workload shape affects capacity, cost, and latency.
- Reason about data lookback windows and seasonality.
- Identify when CPU VM clusters are enough and when GPU-backed compute is justified.
- Validate outputs for customer-facing transformations, audiences, models, or sketches.
- Trace how application services use metadata, logs, search, coordination, and dashboards around compute workflows.
- Explain how AI-assisted SQL should use schema context, guardrails, validation, and human review.
