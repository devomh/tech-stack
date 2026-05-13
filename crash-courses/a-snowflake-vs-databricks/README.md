# Snowflake Vs Databricks Decision-Making (Optional Add-On)

A 100-minute crash course on choosing between Snowflake and Databricks for a defined workload, and articulating the tradeoff in cost, latency, and operational complexity. Built from the template defined in [crash-courses.md](../../crash-courses.md).

- **Audience:** Engineers and tech leads who influence platform choice.
- **Prerequisites:** Some exposure to either platform.
- **Source docs:** [04 Platforms and Workloads](../../docs/04-platforms-and-workloads.md), [11 Open Questions](../../docs/11-open-questions.md).
- **Length:** ~100 minutes.

## 1. Framing (5–10 min)

**What this is.** Snowflake and Databricks both run SQL and both read lake data, but they were built around different mental models for compute and billing. Picking the wrong one for a workload usually shows up as cost surprise or as operational complexity that outlives the original decision. This course is the structured way to make and defend that choice.

**Where it sits.** The brief lists both platforms without ordering them. [04 Platforms and Workloads](../../docs/04-platforms-and-workloads.md) compares them at a glance; whether one is primary and the other secondary is an [open question](../../docs/11-open-questions.md). This course assumes both are real options and helps a learner pick per workload.

**Non-goals.** This course does not cover SQL or compute internals (see [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md)), table layout (see [Course 2 — Lakehouse Storage](../02-lakehouse-storage/README.md)), or operational readiness in depth (see [Course 4 — Operational Readiness](../04-operational-readiness/README.md)). It is also not a vendor sales comparison — both platforms are competent at most workloads. The question is fit.

## 2. Mental Model (10–15 min)

**Core concepts:**

- **Warehouse** — Snowflake's compute unit. A virtual warehouse of a fixed size (XS through 6XL) that runs SQL, billed per second while active, auto-suspends after an idle window, and resumes on the next query.
- **Cluster** — Databricks' compute unit. A long-running or job-scoped set of VMs running Spark, billed per VM-second, with autoscaling between a minimum and a maximum and an idle timeout.
- **Workload class** — the shape of the work: short interactive SQL, scheduled batch transform, streaming ingest, ML training and scoring, ad hoc exploration. Different classes match different compute models.
- **Cost shape** — how a platform's bill responds to load. Snowflake charges per second of warehouse uptime; Databricks charges per VM-second of cluster uptime. Listed $/hour rates rarely predict actual cost because auto-suspend, idle behavior, and concurrency dominate.
- **Interop boundary** — where data and metadata cross between platforms, and what crosses (table reference, file path, sharing protocol, or a copy). Defining this boundary up front prevents accidental duplication.

```mermaid
flowchart TD
    workload[New workload]
    classify{Workload class?}
    sql[Short interactive SQL]
    batch[Batch transform or ML]
    stream[Streaming ingest]
    snow[Snowflake warehouse]
    dbx[Databricks cluster]
    cost[Model cost shape against actual usage]
    gov[Map governance and access control]
    interop[Define interop boundary with the lake and the other platform]
    pick[Recommend with documented rationale]

    workload --> classify
    classify -- Interactive SQL --> snow
    classify -- Batch / ML --> dbx
    classify -- Streaming --> dbx
    snow --> cost
    dbx --> cost
    cost --> gov --> interop --> pick
```

**Operational vocabulary** (extends the core model; needed for the walk-through and failure modes):

- **Warehouse size** — Snowflake's compute capacity per warehouse, scaling roughly 2× per step from XS upward. Bigger size finishes faster but costs more per second.
- **Multi-cluster warehouse** — Snowflake's way of handling concurrent SQL by running multiple identical warehouses behind one name.
- **Auto-suspend** — Snowflake's automatic shutdown of an idle warehouse, the key reason interactive SQL on Snowflake is often cheaper than naive $/hour math suggests.
- **Job cluster** — a Databricks cluster created for a single job and torn down after. Cheap for batch; bad for interactive.
- **Interactive cluster** — a long-running Databricks cluster shared by notebook users; needed for low-latency exploration.
- **External table** — a table reference that points at lake-resident files without copying them into the platform's managed storage.
- **Result cache** — Snowflake's automatic cache of recent query results; can make repeated dashboard queries effectively free.
- **Unity Catalog** — Databricks' governance layer for tables, files, models, and lineage. Snowflake's equivalent is its native role-based access control plus object hierarchy.
- **Lineage** — the tracked relationships between data inputs, transformations, and outputs. Available on both platforms with different fidelity.
- **Egress** — data leaving a platform or region; an interop-boundary cost line (cross-reference [Course 3](../03-cloud-and-networking/README.md)).
- **Dual-running** — operating the workload on both platforms simultaneously during a migration. Doubles cost for the window but de-risks the cutover. The duration is part of the migration's total cost.
- **Decision sheet** — the one-page artifact this course produces per workload: classification by piece, platform recommendation with rationale, cost model with assumptions, governance map, and interop boundary. Reviewed, dated, and revisited when the workload changes shape.

## 3. Walk-Through Of A Real Example (20–30 min)

**Workload.** A new initiative: a daily-refresh customer audience job plus an interactive SQL surface that lets internal analysts slice the audience and its underlying events. Source data is `customer_events` on the lakehouse (see [Course 2](../02-lakehouse-storage/README.md)). The team must decide which platform runs which piece.

**End-to-end path:**

1. **Classify the workload by class, not as one thing.** *Decision point:* split into two pieces — a scheduled batch transform that produces the audience, and an interactive SQL surface for analysts. Each can pick a platform independently. *Rejected alternative:* treating the whole workload as one and picking a single platform, which forces compromise on one of the two pieces.
2. **Identify the data plane.** *Decision point:* source data lives on the lakehouse and stays there; both platforms read it as external tables or via the table format directly. *Rejected alternative:* copying the source data into the platform's managed storage to "simplify," which creates two sources of truth and a sync problem.
3. **Map the batch transform to a compute model.** *Decision point:* Databricks job cluster, because the transform is Spark-heavy, runs on a schedule, and tears down after — matching the cluster model's strengths. *Rejected alternative:* running it as a large Snowflake SQL statement on an oversized warehouse, which works but loses Spark's distributed feature engineering and ML library access.
4. **Map the interactive SQL surface to a compute model.** *Decision point:* Snowflake virtual warehouse, because the queries are short, bursty, and benefit from auto-suspend and result cache; configure it as a multi-cluster warehouse if peak analyst concurrency exceeds what one warehouse can serve. *Rejected alternative:* an always-on Databricks interactive cluster, which costs steadily even when no analyst is querying.
5. **Model cost shape against expected usage.** *Decision point:* estimate cost using actual usage shape — Databricks job cluster runs ~3 hours nightly; Snowflake warehouse handles ~6 hours of bursty interactive use spread over a day with auto-suspend covering the gaps. *Rejected alternative:* comparing $/hour rates straight across, which makes both platforms look ~2× more expensive than reality.
6. **Map governance and access control.** *Decision point:* Unity Catalog governs the lake-resident tables and the audience output; Snowflake roles control access to the interactive SQL surface, with the underlying tables read via external tables that respect lake-level permissions. *Rejected alternative:* deferring governance design, which means at least one platform's access model has to be retrofitted later under pressure.
7. **Define the interop boundary.** *Decision point:* the audience output table on the lake (Delta or Iceberg) is the boundary; Databricks writes it and Snowflake reads it via an external table. No copy, no scheduled sync. *Rejected alternative:* having Databricks write to its managed storage and a nightly job copy the output into Snowflake, which doubles storage cost and adds a sync failure mode.
8. **Recommend and document the rationale.** *Decision point:* write a one-page decision sheet with the workload classification, the platform per piece, the cost model with assumptions, the governance map, and the interop boundary, and circulate it for review. *Rejected alternative:* leaving the choice informal so it gets relitigated every time someone joins the project.

**What to show in the artifacts:** the one-page decision sheet with workload classification, platform mapping per piece, cost model with the usage assumptions visible, governance summary, and the interop boundary diagram.

## 4. Hands-On Lab (20–30 min)

**Setup.** Provide a written description of one real upcoming workload (or a realistic stand-in if specifics are sensitive), the source data location, expected usage shape, and any known governance constraints.

**Task.** Produce a one-page decision sheet for the workload, then deliberately invert the recommendation and articulate why that would be worse.

**Steps:**

1. Classify the workload into its constituent pieces (batch transform, interactive SQL, streaming, ML, ad hoc). For each, name the workload class.
2. For each piece, map to Snowflake's warehouse model and Databricks' cluster model. Note which is the natural fit and why in one sentence.
3. Model cost shape for each piece on each platform using actual usage assumptions — runtime, concurrency, idle behavior, result cache, auto-suspend.
4. Map governance requirements (who can read what, what audit is required) to each platform's access model. Identify any retrofitting required.
5. Define the interop boundary — what is shared on the lake, what crosses platforms, in which direction, and what is *not* allowed to cross.
6. Write the one-page decision sheet with the recommendation per piece.
7. **Inverted-decision exercise.** Swap the platform for each piece. Articulate one specific failure that the inverted choice would produce within the first three months — cost, latency, governance gap, or operational complexity. If you cannot name one, the original choice was probably weaker than you think.

**Optional stretch.** Schedule a 30-minute peer review of the decision sheet with someone from a workload that already runs on the other platform.

**Done state.** Learner has a one-page decision sheet for one real workload with a documented recommendation, an interop boundary defined on the lake, and at least one named failure for each inverted alternative.

## 5. Failure Modes And Anti-Patterns (10 min)

> TODO: replace generic examples below with one real team incident per failure mode, with date and Splunk or post-mortem reference. The patterns themselves are correct; grounding them in real history makes the lesson stick.

- **Picking by team familiarity, not workload shape.** Symptom: a batch ML workload ends up on Snowflake because the team knew SQL, or an interactive SQL surface ends up on Databricks because the team had a cluster. Performance and cost are mediocre on both. Cause: the platform choice optimized for ramp time, not steady-state fit. Fix: classify by workload class first, name the natural fit, and only deviate with a written reason.
- **Cost compared as $/hour, not by usage shape.** Symptom: a workload picks a platform on paper economics and the actual bill is 2× what was projected, or the supposedly more expensive option turns out to be cheaper once auto-suspend is included. Cause: $/hour comparisons ignore idle behavior, result caching, autoscaling latency, and concurrency. Fix: model cost using realistic usage — runtime, concurrency, idle gaps — and price both platforms on the same usage shape.
- **Duplicated data across platforms.** Symptom: the same source table exists in lake-resident form, Databricks-managed form, and Snowflake-managed form; corrections require updating three copies. Cause: no interop boundary was defined, so each platform pulled what it needed into its own storage. Fix: pick a single canonical location (typically the lake), make every other reference an external table or view, and document the interop boundary explicitly.
- **Governance retrofitted after launch.** Symptom: a workload ships, then a compliance or access review forces a redesign of the access model under pressure. Cause: governance was treated as a launch blocker to defer, not a design input. Fix: map governance requirements to each platform's access model during the decision sheet, and treat retrofitting cost as part of the platform choice.

## 6. Decision Checklist (5 min)

Before recommending a platform for a workload, the learner should be able to answer:

- Is the workload split into pieces by class, or treated as one block?
- Is the natural fit named per piece, with a one-sentence rationale?
- Is the cost shape modeled against realistic usage, not as flat $/hour?
- Are governance and access requirements mapped to each platform's model?
- Is the interop boundary explicit, with one canonical data location?
- If migration is on the table, is the migration cost — including dual-running — accounted for?
- Have you produced the inverted recommendation and named at least one failure for it?

## 7. Next Steps (5 min)

**Follow-up resources:**

- Snowflake documentation on warehouse sizing, multi-cluster warehouses, auto-suspend, and result cache.
- Databricks documentation on cluster types, autoscaling, job clusters, and Unity Catalog.
- [Course 4 — Operational Readiness](../04-operational-readiness/README.md) for capacity, quotas, and peak readiness once the platform is chosen, and [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md) for the Databricks-side execution model.

**Open questions touched by this course** (see [11 Open Questions](../../docs/11-open-questions.md)):

- Whether Snowflake or Databricks is the primary platform and the other secondary, or whether multi-platform is permanent.
- Primary cloud and data residency, which constrain interop.
- Whether GPU compute is in scope and on which platform.

**Suggested next-two-weeks project.** Pick one upcoming or under-review workload, produce its one-page decision sheet using the lab structure, and circulate it to one peer from each platform for challenge. If the team has no decision-sheet template yet, the first step is to publish this one.
