# SparkSQL And Distributed Execution

A 90-minute crash course on writing SparkSQL that respects distributed execution. Built from the template defined in [crash-courses.md](../../crash-courses.md).

- **Audience:** Anyone writing SQL or DataFrame code against large datasets.
- **Prerequisites:** Working SQL knowledge (joins, aggregations, window functions).
- **Source docs:** [02 Core Concepts](../../docs/02-core-concepts.md), [03 Knowledge Requirements](../../docs/03-knowledge-requirements.md), [04 Platforms and Workloads](../../docs/04-platforms-and-workloads.md).
- **Length:** ~90 minutes.

## 1. Framing (5–10 min)

**What this is.** SparkSQL looks like ordinary SQL but compiles to a distributed plan executed across many workers. Writing it well means thinking about how data is split, moved, and combined — not just about what the result should be.

**Where it sits.** SparkSQL is one of the two SQL interfaces in scope (see [02 Core Concepts](../../docs/02-core-concepts.md)). It runs on Spark, usually inside Databricks (see [04 Platforms and Workloads](../../docs/04-platforms-and-workloads.md)), against data on the lake or lakehouse. Outputs feed transforms, audiences, ML features, and dashboard aggregates.

**Non-goals.** This course does not cover Spark Streaming, Spark MLlib (see [course 6](../06-spark-mllib-pipelines/README.md)), cluster sizing in depth (see [course 4](../04-operational-readiness/README.md)), or Snowflake SQL.

## 2. Mental Model (10–15 min)

**Core concepts:**

- **Driver** — the process that holds the query plan and coordinates work.
- **Executor** — a worker process that runs tasks. A cluster has many.
- **Partition** — one chunk of a DataFrame, processed by one task at a time.
- **Shuffle** — moving rows between executors so they can be grouped or joined. The dominant cost in most slow queries.
- **Stage** — a set of tasks that can run without a shuffle. Stage boundaries are shuffle boundaries.

**Join and pruning vocabulary** (extends the core model; needed for the walk-through and failure modes):

- **Broadcast join** — the small side of a join is copied to every executor, avoiding a shuffle.
- **Sort-merge join** — both sides are shuffled and sorted on the join key, then merged. The default when neither side is small.
- **Skew** — uneven partition sizes; one task runs much longer than the others.
- **Predicate pushdown** — filters applied inside the file reader so non-matching row groups are skipped.
- **Partition pruning** — entire partitions are skipped when a filter only references the partition column.

```mermaid
flowchart LR
    sql[SparkSQL query]
    plan[Logical and physical plan]
    stages[Stages separated by shuffles]
    tasks[Tasks, one per partition]
    exec[Executors run tasks in parallel]
    out[Result or written output]

    sql --> plan --> stages --> tasks --> exec --> out
```

**Vocabulary anchor.** By the end, learners should use these terms correctly: partition, shuffle, stage, broadcast join, sort-merge join, skew, predicate pushdown, partition pruning.

## 3. Walk-Through Of A Real Example (20–30 min)

**Workload.** Compute a 30-day customer audience: customers who did event X in the last 30 days, joined with their profile fields.

**End-to-end path:**

1. Read `events` (large, partitioned by event date on the lake) for the last 30 days. *Decision point:* filter by the partition column so unread files are skipped. *Rejected alternative:* filtering on a derived expression of the timestamp, which forces every partition to be read.
2. Filter to event type X. *Decision point:* let the predicate push down into the Parquet reader. *Rejected alternative:* applying the filter after a heavier transform, which prevents pushdown and reads all row groups.
3. Aggregate by customer id to one row per customer. *Decision point:* accept that this is the first shuffle and choose an aggregation that can be partial-aggregated map-side. *Rejected alternative:* using a user-defined aggregator that disables partial aggregation and ships every row through the shuffle.
4. Read `customers` (medium-sized profile table). *Decision point:* broadcast only if the profile table is small and stable in size; otherwise sort-merge. *Rejected alternative:* a blanket broadcast hint, which works today but fails the day the profile table grows past the driver's memory.
5. Join and project the audience output. *Decision point:* write partitioned by a column the consumer will filter on. *Rejected alternative:* partitioning by ingestion date because it's convenient at write time, even though no consumer filters on it.

**What to show in the Spark UI:** the stage list, the shuffle read/write sizes, the slowest task per stage, and the input size to confirm partition pruning worked.

## 4. Hands-On Lab (20–40 min)

**Setup.** A realistic events table and customers table on the team's lake or a teaching copy. Provide a notebook or SQL workspace.

**Task.** Build the 30-day audience from the walk-through. Inspect the Spark UI for the run.

**Steps:**

1. Write the query with a date filter on the partition column.
2. Run it and record total runtime, shuffle write size, and slowest stage.
3. Deliberately rewrite the date filter to use a derived expression (e.g. `year(ts) = ... and month(ts) = ...`) that defeats partition pruning. Run again and compare.
4. Add a broadcast hint on the customer join. Compare the join stage before and after.

**Optional stretch.** Introduce skew by concentrating events on one customer id and observe the long-tail task. Skip if time is short — this content is covered again in the failure-modes section.

**Done state.** Learner can point at the UI and say which stage was the shuffle, which join strategy ran, and whether partition pruning fired.

## 5. Failure Modes And Anti-Patterns (10 min)

> TODO: replace generic examples below with one real team incident per failure mode, with date and Splunk or post-mortem reference. The patterns themselves are correct; grounding them in real history makes the lesson stick.

- **Filter on derived columns.** Symptom: every file is read. Cause: predicate cannot be pushed down or pruned. Fix: filter on the partition column or a column the file format can prune.
- **Accidentally enormous broadcast.** Symptom: driver OOM or executor OOM during join. Cause: a "small" side is actually large or grew over time. Fix: remove the broadcast hint; let Spark choose, or set a size threshold.
- **Skew.** Symptom: one task takes 10× longer than the others. Cause: one key dominates. Fix: salt the key, split the heavy key out, or use a skew-aware join.
- **Too many small files.** Symptom: long task scheduling time, slow listing. Cause: previous writers produced thousands of small files. Fix: compact files; coalesce or repartition before writing.

## 6. Decision Checklist (5 min)

Before merging a SparkSQL change, the learner should be able to answer:

- Which columns do I filter on, and are they partition columns or pushdown-friendly?
- How many shuffles does this query produce, and is each one necessary?
- Are my joins broadcast, sort-merge, or skew-handled?
- What is the output partitioning, and does it match the consumer's access pattern?
- What happens if input volume grows 10×?

## 7. Next Steps (5 min)

**Follow-up resources:**

- Apache Spark SQL Performance Tuning guide.
- The team's internal runbook for slow queries (if one exists — confirm).
- [Course 2 — Lakehouse Storage](../02-lakehouse-storage/README.md) for how file layout determines what SparkSQL can prune.

**Open questions touched by this course** (see [11 Open Questions](../../docs/11-open-questions.md)):

- Lake vs lakehouse and which table format is standardized.
- Whether 100-VM jobs are typical or peak.

**Suggested next-two-weeks project.** Find one slow query in the team's actual workload, identify the dominant stage, and bring its slowest stage's runtime below the cluster's median stage time using one of the techniques covered. If no baseline exists yet, the first step is to capture one.
