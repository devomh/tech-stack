# Preparation Checklist

Use this checklist before beginning a project in this stack.

## 1. Clarify The Workload

- What is the customer outcome: query, transform, model, sketch, or audience?
- Who uses the result: internal team, external customer, automated system, or activation platform?
- What is the expected data volume?
- What lookback window is required?
- What freshness or latency target exists?

## 2. Identify The Execution Path

- Which interface will users touch: PostgreSQL, SparkSQL, Databricks, Snowflake, API, or scheduled job?
- Where does the data live?
- Which compute engine will run the work?
- Is the job CPU-bound, memory-bound, IO-bound, network-bound, or GPU-bound?
- Are there existing platform patterns to follow?
- Does the application need metadata, search, logs, coordination, sessions, or dashboard outputs?

## 3. Prepare Data And Contracts

- Define input tables, schemas, and partitions.
- Define output tables, files, models, sketches, or audiences.
- Document required filters and lookback windows.
- Add data quality checks.
- Confirm access control and customer data handling requirements.
- Identify required metadata records and dashboard aggregates.
- Identify logs or search indexes needed for support and debugging.

## 4. Plan Capacity

- Estimate input size and output size.
- Estimate expected concurrency.
- Estimate interactive session count and queueing behavior.
- Check seasonality and holiday readiness.
- Decide whether autoscaling is sufficient.
- Define retry, backfill, and failure behavior.
- Review cost assumptions.

## 5. Validate And Operate

- Compare sample output with expected results.
- Inspect query plans or Spark stages.
- Monitor runtime, shuffle, memory, and failed tasks.
- Check Splunk logs, searchable metadata, and dashboard freshness where applicable.
- Confirm customer-facing outputs are correct.
- Capture lessons for the next project.

## Readiness Loop

```mermaid
flowchart LR
    req[Clarify requirements]
    data[Map data and contracts]
    compute[Choose compute path]
    capacity[Plan capacity]
    build[Implement workflow]
    validate[Validate output]
    operate[Monitor and improve]

    req --> data
    data --> compute
    compute --> capacity
    capacity --> build
    build --> validate
    validate --> operate
    operate --> req
```

## Quick Study Order

1. SQL fundamentals and query plans.
2. SparkSQL and distributed execution basics.
3. Lakehouse storage, partitioning, and table formats.
4. Databricks and Snowflake operational models.
5. Cloud VM sizing and cost basics.
6. UDFs, ML pipelines, sketches, and audience workflows.
7. Monitoring, capacity planning, and holiday readiness.
