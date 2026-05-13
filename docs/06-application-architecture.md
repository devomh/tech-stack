# Application Architecture

The additional notes describe more than compute engines. They point to an application platform that wraps SQL, distributed compute, metadata, logs, search, coordination, sessions, and dashboards.

## Interpreting The Notes

Some notes appear to be shorthand or rough transcription:

- "Metadata: Mongodb" means MongoDB is likely used to store flexible metadata about datasets, schemas, jobs, users, sessions, or configuration.
- "logs: splunk" means Splunk is likely used for operational logs, debugging, auditing, and readiness checks.
- "query: elastic search" means Elasticsearch is likely used for search over metadata, query history, logs, indexed customer records, or application objects.
- "zookeeper for coordinating configs" means ZooKeeper likely coordinates distributed configuration or runtime state.
- "distributed conquer for num of sessions and interactive" likely means distributed concurrency or control for interactive session counts.
- "java, scholar" likely means Java and Scala. Scala is common around Spark applications, but confirm this before assuming it in implementation.

## Platform Layers

```mermaid
flowchart TB
    users[Users and Customers]
    ai[AI SQL Agents]
    app[Application Services: Java, Scala, Python]
    sql[SQL and Compute Interfaces]
    metadata[(MongoDB Metadata)]
    logs[(Splunk Logs)]
    search[(Elasticsearch Search)]
    coord[(ZooKeeper Coordination)]
    engines[PostgreSQL, SparkSQL]
    compute[Databricks and Snowflake Compute]
    lake[(Data Lake or Lakehouse)]
    dashboards[Dashboard Aggregates]

    users --> app
    users --> ai
    ai --> app
    app --> sql
    app --> metadata
    app --> logs
    app --> search
    app --> coord
    sql --> engines
    engines --> compute
    compute --> lake
    compute --> dashboards
    lake --> compute
    dashboards --> users
    logs --> app
    metadata --> ai
    search --> ai
```

## MongoDB For Metadata

MongoDB is a document database. In this context, it is probably used where the platform needs flexible records whose shape may vary by dataset, customer, job, or workflow.

Prepare to understand:

- Dataset and table metadata.
- Schema descriptions and field definitions.
- Job definitions and run history.
- User, tenant, or customer configuration.
- Session state or interactive query metadata.
- Versioning and lifecycle rules for metadata.

For AI-assisted SQL, metadata is especially important because agents need schema context, field descriptions, joins, filters, and business definitions before generating SQL.

## Splunk For Logs

Splunk is likely the place to inspect what happened when a job, query, session, or application request fails.

Prepare to use logs for:

- Debugging failed jobs or slow queries.
- Correlating application requests with compute jobs.
- Tracking user or customer impact.
- Reviewing holiday readiness and traffic spikes.
- Auditing access or behavior when required.

## Elasticsearch For Search

Elasticsearch is useful when the platform needs fast lookup across text-heavy or indexed records.

Possible indexed data:

- Query history.
- Dataset names, fields, and schema descriptions.
- Operational events.
- Logs copied or summarized from other systems.
- Customer-facing searchable entities.

The practical skill is knowing what source of truth backs each search result. Search indexes can lag or contain denormalized copies, so important workflows should still know where authoritative data lives.

## ZooKeeper For Coordination

ZooKeeper is often used for distributed coordination. If it is in the stack, prepare to understand what it coordinates and what failure mode it protects against.

Possible responsibilities:

- Shared configuration.
- Leader election.
- Service discovery.
- Locks or coordination for distributed workers.
- Session ownership or coordination.

Avoid treating ZooKeeper as a general data store. It is usually a coordination service, not the place for high-volume application data.

## Interactive Sessions And Concurrency

The note about session count and interactive behavior points to an operational problem: multiple users may submit interactive workloads at the same time.

Key questions:

- How many simultaneous sessions are supported?
- Are sessions isolated by customer, user, team, or workload class?
- What happens when capacity is exhausted?
- Are requests queued, rejected, throttled, or routed to a different cluster?
- How are idle sessions cleaned up?
- How are long-running queries cancelled?

## Dashboard Aggregates

The phrase "aggregates on dashboarding" most likely means pre-computed aggregate tables feed dashboards, but it could also mean aggregation happens inside the dashboard tool. See [Open Questions](11-open-questions.md) to confirm which reading applies.

Prepare to define:

- Metric definitions.
- Refresh cadence.
- Freshness indicators.
- Backfill behavior.
- Source tables and aggregate tables.
- Ownership and escalation path when numbers look wrong.

## Request Flow

```mermaid
sequenceDiagram
    participant User
    participant App as Application Service
    participant Meta as MongoDB Metadata
    participant Coord as ZooKeeper
    participant Compute as Databricks or Snowflake
    participant Logs as Splunk
    participant Search as Elasticsearch
    participant Dash as Dashboard

    User->>App: Submit interactive query or workflow
    App->>Meta: Load schema, config, and job metadata
    App->>Coord: Check coordination, routing, or session state
    App->>Compute: Submit SQL or compute job
    Compute-->>App: Return job status and result location
    App->>Logs: Emit request, job, and error logs
    App->>Search: Index searchable metadata or history
    Compute->>Dash: Publish aggregate outputs when needed
    App-->>User: Return result, status, or dashboard link
```

