# Tech Stack Preparation Outline

This documentation set turns the notes in [brief.md](brief.md) into a quick preparation guide for projects involving SQL interfaces, distributed compute, customer data, machine learning, and cloud data platforms.

The brief is shorthand. Several terms are interpreted rather than verified — see [Open Questions](docs/11-open-questions.md) before relying on any specific reading.

## Mission

Provide SQL and compute interfaces for internal and external customers who need to query, transform, model, and activate data that lives in a lake or lakehouse environment.

## Document Map

| # | Document | Purpose |
| --- | --- | --- |
| 01 | [Mission and Scope](docs/01-mission-and-scope.md) | Problem space, users, capabilities, and definition of prepared |
| 02 | [Core Concepts](docs/02-core-concepts.md) | SQL engines, distributed compute, UDFs, ML, sketches, lookback windows |
| 03 | [Knowledge Requirements](docs/03-knowledge-requirements.md) | Quick gap analysis across the stack |
| 04 | [Platforms and Workloads](docs/04-platforms-and-workloads.md) | Engine roles and how to choose compute by workload shape |
| 05 | [Preparation Checklist](docs/05-preparation-checklist.md) | Per-project readiness loop |
| 06 | [Application Architecture](docs/06-application-architecture.md) | Metadata, logs, search, coordination, sessions, dashboards |
| 07 | [AI-Assisted SQL and Agents](docs/07-ai-assisted-sql-and-agents.md) | Agent workflow, context, guardrails, evaluation |
| 08 | [Deep-Dive Study Priorities](docs/08-deep-dive-study-priorities.md) | Cloud, distributed computing, networking |
| 09 | [Spark ML Capabilities](docs/09-spark-ml-capabilities.md) | Where Spark MLlib fits in ML projects |
| 10 | [Operational Readiness](docs/10-operational-readiness.md) | Capacity, seasonality, concurrency, failure handling |
| 11 | [Open Questions](docs/11-open-questions.md) | Ambiguities to confirm before implementation |
| 12 | [Glossary](docs/12-glossary.md) | Short definitions of tools and terms |

## Customer Path

```mermaid
flowchart LR
    customers[Internal and External Customers]
    ai[AI SQL Agents]
    interfaces[SQL and Compute Interfaces]
    engines[PostgreSQL, SparkSQL]
    platforms[Databricks, Snowflake]
    lake[(Data Lake or Lakehouse)]
    outputs[Tables, audiences, models, sketches, dashboards]

    customers --> ai
    customers --> interfaces
    ai --> interfaces
    interfaces --> engines
    engines --> platforms
    platforms --> lake
    platforms --> outputs
    outputs --> customers
```

## Supporting Services

```mermaid
flowchart LR
    app[Application Services: Java, <br> Scala, Python]
    sql[SQL and Compute Interfaces]
    meta[(MongoDB Metadata)]
    logs[(Splunk Logs)]
    search[(Elasticsearch Search)]
    coord[(ZooKeeper Coordination)]
    ops[Operational Readiness]

    app --> sql
    app --> meta
    app --> logs
    app --> search
    app --> coord
    ops --> app
    ops --> sql
```

## Fast Preparation Path

1. Read [Mission and Scope](docs/01-mission-and-scope.md) for target outcomes.
2. Skim [Core Concepts](docs/02-core-concepts.md) and the [Glossary](docs/12-glossary.md) for vocabulary.
3. Use [Knowledge Requirements](docs/03-knowledge-requirements.md) to identify your gaps.
4. Study [Platforms and Workloads](docs/04-platforms-and-workloads.md) for engine choice.
5. Walk through [Open Questions](docs/11-open-questions.md) with a stakeholder.
6. Run [Preparation Checklist](docs/05-preparation-checklist.md) before implementation.
7. Read the topical docs (06, 07, 09) that apply to your specific project.
8. Use [Operational Readiness](docs/10-operational-readiness.md) before any customer-facing launch.
9. Use [Deep-Dive Study Priorities](docs/08-deep-dive-study-priorities.md) to focus longer-term study.

## Key Questions Answered

- **What is the mission?** See [01](docs/01-mission-and-scope.md).
- **What systems and tools are involved?** See [04](docs/04-platforms-and-workloads.md), [06](docs/06-application-architecture.md), [12](docs/12-glossary.md).
- **What concepts must I understand?** See [02](docs/02-core-concepts.md), [03](docs/03-knowledge-requirements.md).
- **What workflows should I expect?** See [05](docs/05-preparation-checklist.md), [07](docs/07-ai-assisted-sql-and-agents.md), [09](docs/09-spark-ml-capabilities.md).
- **What operational risks matter?** See [10](docs/10-operational-readiness.md).
- **What should I study first?** See [08](docs/08-deep-dive-study-priorities.md).
- **What should I ask before starting?** See [11](docs/11-open-questions.md).
