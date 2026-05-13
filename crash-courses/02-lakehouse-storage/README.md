# Lakehouse Storage

A 100-minute crash course on designing tables on the lake or lakehouse so they stay fast, correct, and operable. Built from the template defined in [crash-courses.md](../../crash-courses.md).

- **Audience:** Anyone designing tables, transforms, or ML features.
- **Prerequisites:** SQL fundamentals; familiarity with file-based data.
- **Source docs:** [02 Core Concepts](../../docs/02-core-concepts.md), [12 Glossary](../../docs/12-glossary.md), [11 Open Questions](../../docs/11-open-questions.md).
- **Length:** ~100 minutes.

## 1. Framing (5–10 min)

**What this is.** Storage layout decides whether a query touches gigabytes or terabytes, whether two concurrent writers can coexist, and whether a schema change breaks consumers. Lakehouse design is the set of choices that make those answers predictable.

**Where it sits.** Almost every workload in scope reads from or writes to the lake — SparkSQL transforms, audiences, ML features, dashboard aggregates, and the inputs an AI SQL agent reasons over. See [02 Core Concepts](../../docs/02-core-concepts.md) and the high-level diagram in the [README](../../README.md).

**Non-goals.** This course does not cover query tuning (see [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md)), governance and access control in depth, or specific vendor catalogs beyond a working definition. Whether the team uses Delta, Iceberg, or Hudi is an [open question](../../docs/11-open-questions.md); examples use Delta because the brief points to Databricks.

## 2. Mental Model (10–15 min)

**Core concepts:**

- **File format** — how a single file lays out rows on disk. Parquet (columnar, with row groups and per-column statistics) is the default for analytics; ORC and Avro are alternatives.
- **Table format** — a metadata layer over files that turns a directory of Parquet into a transactional table. Delta, Iceberg, and Hudi all provide ACID writes, schema evolution, and time travel.
- **Partitioning** — directory-level split of data by one or more columns. A reader filtering on a partition column can skip entire directories.
- **Catalog** — registry that maps a table name to its storage location and schema. Unity Catalog, Hive Metastore, and AWS Glue are common examples.
- **Snapshot** — a point-in-time view of a table identified by a version or timestamp. Snapshots make time travel and concurrent writes safe.

```mermaid
flowchart TB
    catalog[Catalog: name to location and schema]
    table[Table format: Delta or Iceberg or Hudi]
    log[Transaction log and snapshots]
    parts[Partition directories]
    files[Parquet files with row groups]
    readers[Readers: SparkSQL, Snowflake, agents]
    writers[Writers: batch jobs, streams, manual]

    catalog --> table
    table --> log
    table --> parts
    parts --> files
    readers --> catalog
    writers --> catalog
    log --> readers
    log --> writers
```

**Operational vocabulary** (extends the core model; needed for the walk-through and failure modes):

- **Row group** — the chunked unit inside a Parquet file. Each row group has min/max statistics per column, which is what makes predicate pushdown effective.
- **Predicate pushdown** — filter applied inside the file reader so non-matching row groups are skipped. See [Course 1](../01-sparksql-and-distributed-execution/README.md) for the reader's perspective.
- **Partition pruning** — entire partition directories skipped when a query filters on the partition column.
- **Compaction** — rewriting many small files into fewer larger ones to reduce listing and task overhead. Delta calls this `OPTIMIZE`.
- **Z-order / clustering** — co-locating rows by a secondary column inside files so non-partition filters can still prune row groups effectively.
- **Schema evolution** — adding, renaming, or retyping columns over time without rewriting history.
- **Upsert** — a write that inserts new rows and updates existing rows in one operation, matched on a key. Required for late-arriving corrections.
- **Time travel** — querying a table as of a previous version or timestamp.
- **Retention / VACUUM** — bounding how long old snapshots and orphan files stick around, to control storage cost.
- **Transaction log** — the append-only record of every commit to the table. In Delta this is the `_delta_log/` directory next to the data files.

## 3. Walk-Through Of A Real Example (20–30 min)

**Workload.** Stand up a daily-refresh `customer_events` table on the lakehouse. It is read by audience jobs, ML feature pipelines, and a dashboard aggregate job. New events arrive throughout the day; corrections arrive late.

**End-to-end path:**

1. **Pick a file format.** *Decision point:* Parquet — columnar, mature, supported everywhere in scope. *Rejected alternative:* CSV, which loses types, has no per-column statistics, and forces full-file scans even for one column.
2. **Pick a table format.** *Decision point:* Delta, because Databricks is in scope and we need ACID writes for late corrections. *Rejected alternative:* writing raw Parquet directories, which lets readers see half-written data and provides no time travel for corrections.
3. **Choose the partition column.** *Decision point:* event date — every consumer filters on it, cardinality is bounded, and partitions are large enough to be efficient. *Rejected alternative:* `customer_id`, which has millions of values and would create millions of tiny partition directories.
4. **Set a target file size.** *Decision point:* ~128 MB per file post-compaction, matching the executor's preferred input split. *Rejected alternative:* leaving the writer's defaults, which often produce many small files when the input is partitioned and skewed.
5. **Schedule compaction and vacuum.** *Decision point:* `OPTIMIZE` nightly on yesterday's partition, `VACUUM` weekly with a retention longer than the longest read lookback. *Rejected alternative:* never compacting, which works for a week and slowly degrades read latency as file count grows.
6. **Define a schema-evolution policy.** *Decision point:* additive changes allowed and announced; renames and retypes require a versioned table or a parallel migration. *Rejected alternative:* implicit schema-on-read with no announcement, which breaks downstream consumers silently.
7. **Decide on incremental vs full refresh.** *Decision point:* incremental upserts keyed by `(customer_id, event_id)` for late-arriving corrections, with a full backfill path defined separately. *Rejected alternative:* full daily rewrite, which is simpler but burns compute proportional to history and complicates concurrent reads.

**What to show in the artifacts:** the Delta `_delta_log/` directory, one transaction log entry, a partition layout listing, file count and sizes before and after `OPTIMIZE`, and the schema in the catalog.

## 4. Hands-On Lab (20–30 min)

**Setup.** A teaching workspace with write access to a sandbox lake path and a sample events stream. Provide a notebook with skeleton code.

**Task.** Build the `customer_events` table from the walk-through, then inspect what the table format actually wrote.

**Steps:**

1. Create the Delta table partitioned by `event_date`. Write one day of events.
2. Inspect the resulting layout: list partition directories, file count, and file sizes. Look at one entry in `_delta_log/`.
3. Run a query filtering on `event_date` and confirm partition pruning fired (input size on the reader matches the partition size, not the whole table).
4. Deliberately rewrite the filter to use `year(event_date) = ... and month(event_date) = ...`. Run again and observe the full-table scan.
5. Append a second day's worth of events in many small files (simulate a misconfigured writer). Run a typical read query and record the runtime.
6. Run `OPTIMIZE` on the affected partition. Re-run the read and compare runtime and file count.

**Optional stretch.** Run a `time travel` query as of an earlier version to recover a pre-correction view of the table.

**Done state.** Learner can show where the table lives, point at the transaction log, demonstrate one query that prunes and one that does not, and show a measurable improvement from compaction.

## 5. Failure Modes And Anti-Patterns (10 min)

> TODO: replace generic examples below with one real team incident per failure mode, with date and Splunk or post-mortem reference. The patterns themselves are correct; grounding them in real history makes the lesson stick.

- **High-cardinality partition column.** Symptom: millions of tiny files; slow listing; planner time dominates runtime. Cause: partitioning by something like `customer_id` or a raw timestamp. Fix: partition by a coarse column (date, region), and use Z-order or clustering for secondary access patterns.
- **No table format.** Symptom: readers see half-written data; corrections require manual coordination. Cause: writing raw Parquet directories without Delta, Iceberg, or Hudi. Fix: adopt a table format and update writers to go through it.
- **Silent schema change.** Symptom: downstream jobs fail or, worse, succeed with wrong data after a producer change. Cause: implicit schema-on-read and no announcement. Fix: declare a schema-evolution policy, gate breaking changes behind a parallel table, and add a contract test on the producer.
- **No operational maintenance.** Symptom: read latency grows week over week with file count, and storage cost grows faster than data volume. Cause: no scheduled `OPTIMIZE` or `VACUUM`, so small files accumulate and time-travel snapshots are retained indefinitely. Fix: schedule compaction per partition, set a bounded retention longer than the longest read lookback, and monitor file count and storage cost as platform metrics.

## 6. Decision Checklist (5 min)

Before standing up a new table on the lakehouse, the learner should be able to answer:

- What file format and what table format, and why?
- What partition column matches the dominant read pattern, and is its cardinality bounded?
- What is the target file size, and what enforces it?
- What is the compaction and vacuum schedule, and who owns running it?
- What is the schema-evolution policy, and how do consumers learn about changes?
- Is the table refreshed incrementally or fully, and what is the backfill path?
- What is the snapshot retention window, and is it longer than the longest read lookback?

## 7. Next Steps (5 min)

**Follow-up resources:**

- Delta Lake documentation on `OPTIMIZE`, `VACUUM`, schema evolution, and time travel.
- Iceberg and Hudi documentation if the team's format choice is still open.
- [Course 1 — SparkSQL And Distributed Execution](../01-sparksql-and-distributed-execution/README.md) for how readers exploit the layout this course produces.

**Open questions touched by this course** (see [11 Open Questions](../../docs/11-open-questions.md)):

- Lake vs lakehouse and which table format is standardized.
- Which catalog is in use and who owns it.
- Standard lookback windows, which constrain the retention policy.

**Suggested next-two-weeks project.** Pick one existing table that consumers complain about, measure its file count per partition and read-side input volume, and bring at least one metric (file count, listing time, or scan size) below the median for comparable tables. If no baseline exists yet, the first step is to capture one.
