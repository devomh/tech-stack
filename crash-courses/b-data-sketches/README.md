# Data Sketches (Optional Add-On)

A 100-minute crash course on using probabilistic sketches to make expensive analytics cheap, while staying honest about the error you have just introduced. Built from the template defined in [crash-courses.md](../../crash-courses.md).

- **Audience:** Anyone designing analytics or audience workflows where exact computation is too expensive.
- **Prerequisites:** SQL fundamentals.
- **Source docs:** [02 Core Concepts](../../docs/02-core-concepts.md), [12 Glossary](../../docs/12-glossary.md), [11 Open Questions](../../docs/11-open-questions.md).
- **Length:** ~100 minutes.

## 1. Framing (5–10 min)

**What this is.** Some analytics — distinct counts, quantiles, set overlaps — get dramatically cheaper if you accept a bounded approximation. Sketches are the data structures that make that trade explicit and the answers mergeable across partitions and time. The skill is picking the right sketch, sizing it to the consumer's tolerance, and surfacing the error.

**Where it sits.** The brief lists "data / kll sketches" as one of the workloads the platform supports. The team's standardized sketch library and error-tolerance defaults are [open questions](../../docs/11-open-questions.md); this course teaches the decision framework, not a specific library API.

**Non-goals.** This course does not cover ML feature engineering (see [Course 6 — Spark MLlib](../06-spark-mllib-pipelines/README.md)), Bloom-filter-style membership tests, or the underlying probability theory. It assumes basic SQL aggregation and that the consumer is willing to discuss error tolerance.

## 2. Mental Model (10–15 min)

**Core concepts:**

- **Sketch** — a compact probabilistic data structure that approximates a query (distinct count, quantile, set membership, overlap) using far less memory than exact computation, with stated error guarantees.
- **Sketch family** — the class of question a sketch is built for. Distinct counts use HyperLogLog. Quantiles use KLL or t-digest. Set operations (union, intersection, difference, overlap counting) use Theta. Mixing families produces nonsense.
- **Error bound and confidence** — the promise a sketch makes: "the answer is within ε of truth with probability 1−δ." Both numbers must be stated together; neither alone is meaningful.
- **Mergeability** — the property that sketches over partitions can be combined without re-reading the raw data, producing the same answer as a sketch over the union. The reason sketches scale across time windows and partitions.
- **Sketch budget** — the memory or precision parameter that trades sketch size against error. Bigger sketches give tighter bounds at higher storage cost.

```mermaid
flowchart LR
    events[(Raw events per partition)]
    build[Build partition sketches at write time]
    store[(Aggregate table: one sketch per partition + key)]
    query[Query selects partitions and key range]
    merge[Merge sketches]
    result[Approximate answer + error bound]
    audit[Audit: source raw data still on lake]

    events --> build --> store --> query --> merge --> result
    events -.-> audit
    audit -.-> result
```

**Operational vocabulary** (extends the core model; needed for the walk-through and failure modes):

- **HyperLogLog (HLL)** — sketch for distinct counts (the cardinality, or number of distinct values, of a column). Relative error is roughly 1–2% at typical sizes.
- **KLL sketch** — sketch for quantiles with provable error bounds; suited for ranks, medians, and percentiles. The "kll" in the brief.
- **t-digest** — alternative quantile sketch with strong accuracy near the tails; commonly used for latency percentiles.
- **Theta sketch** — sketch for set operations including union, intersection, and difference; the right choice for overlap and exclusion analyses.
- **Relative error** — error expressed as a fraction of the true value (e.g. ±2%). Compare across magnitudes.
- **Absolute error** — error expressed in the same units as the answer (e.g. ±50 customers). Compare at a fixed scale.
- **Double-counting** — merging two sketches whose inputs overlap and treating the result as if the inputs were disjoint. The most common silent failure with set-flavored sketches.
- **Library compatibility** — whether sketches built by one library can be read or merged by another. Often "no" even within the same family; standardize the library and serialization format.
- **Aggregate table** — the materialized table that stores sketches per partition key. See [Course 2 — Lakehouse Storage](../02-lakehouse-storage/README.md) for the storage-layout side.
- **Sampling-based alternative** — `TABLESAMPLE` or reservoir sampling, which gives a different trade: simpler statistics but no mergeability guarantees.

## 3. Walk-Through Of A Real Example (20–30 min)

**Workload.** A dashboard for the marketing team. Per region and per day it shows: distinct active customers, the median and 95th-percentile session duration, and the overlap between two campaign audiences. Exact computation at the lookback the team wants (90 days × 50 regions) is too expensive to run every refresh.

**End-to-end path:**

1. **Separate exact from approximate.** *Decision point:* distinct counts, quantiles, and overlap can be sketched; revenue totals and customer-facing counts in regulated reports must stay exact. List which metric is which on the dashboard. *Rejected alternative:* making every metric approximate for consistency, which leaks approximation into reports that need to match the source of truth.
2. **Pick the sketch family per metric.** *Decision point:* distinct active customers → HyperLogLog; session-duration quantiles → KLL (or t-digest if tail accuracy matters more than overall error); campaign overlap → Theta. *Rejected alternative:* reusing one family across questions, for example using HLL union sizes to estimate quantiles, which it cannot do.
3. **Size the sketch budget.** *Decision point:* agree relative-error targets with the dashboard consumer (e.g. ±2% relative error at 95% confidence on distinct counts, ±1% on median session duration) and pick sketch parameters accordingly. *Rejected alternative:* defaulting library parameters and discovering the error budget only after the dashboard ships.
4. **Build sketches at write time, per partition.** *Decision point:* the partition key is `(region, event_date)`; one sketch per family per partition row in an aggregate table. *Rejected alternative:* rebuilding sketches from raw events at every dashboard query, which throws away the cost savings the sketch was supposed to deliver.
5. **Merge at query time across the requested partitions.** *Decision point:* dashboard query selects partitions for the region and lookback, merges sketches across that range, and reads the answer with its error bound from the merged sketch. *Rejected alternative:* aggregating raw events at query time, which is the exact computation the sketches were designed to avoid.
6. **Surface error bounds to the consumer.** *Decision point:* dashboard shows the approximate value plus a clearly labeled error band ("±2% at 95% confidence"); regulated metrics show no band because they are exact. *Rejected alternative:* showing approximate numbers without indicating they are approximate, which lets a stakeholder treat the number as exact and act on differences inside the error band.
7. **Standardize the library.** *Decision point:* one library family (typically Apache DataSketches) across producers and consumers, with one serialization version pinned; library upgrades go through a compatibility check. *Rejected alternative:* letting each producer pick its own library, which guarantees a future incident when merge or read fails silently or numerically.

**What to show in the artifacts:** the metric-by-metric exact-vs-approximate table, the chosen sketch family per metric with parameters and the resulting error/confidence, an example aggregate-table row showing serialized sketches, one query that merges across partitions, and the dashboard tile with its error band.

## 4. Hands-On Lab (20–30 min)

**Setup.** Provide a teaching events table with at least one quantile-friendly column (e.g. session duration), one identity column (e.g. customer id), and one tag column (e.g. campaign id). A notebook or SQL environment that supports the team's sketch library.

**Task.** Prototype a sketched version of one expensive metric, verify mergeability, and provoke at least one compatibility failure on purpose.

**Steps:**

1. Pick one currently-exact metric from the team's analytics that consumes more compute than its consumer's freshness need justifies. State whether it is distinct-count, quantile, or set-flavored.
2. Pick the sketch family and a first parameter value. Compute the expected error bound at that size.
3. Build sketches per `(region, event_date)` partition on a sample. Store as a column in an aggregate table.
4. Run two queries: one merges sketches across the lookback; the other computes the exact metric over the same sample. Compare and confirm the difference is inside the stated error bound.
5. Estimate the storage cost of the sketch column and the compute saving over exact computation. Write both into the prototype's notes.
6. **Deliberate-fail step.** Build the same family of sketch with a *different parameter value* on a second partition. Try to merge the two and observe what happens — incompatibility error, silent numerical wrongness, or implicit conversion. Document the observed behavior.

**Optional stretch.** Repeat step 6 using two different sketch libraries (or library versions) if more than one is available.

**Done state.** Learner has one sketched metric prototype, a measured comparison against exact computation that falls inside the stated error bound, a cost-saving estimate, and one documented compatibility failure with its observed behavior.

## 5. Failure Modes And Anti-Patterns (10 min)

> TODO: replace generic examples below with one real team incident per failure mode, with date and Splunk or post-mortem reference. The patterns themselves are correct; grounding them in real history makes the lesson stick.

- **Approximate where exact is required.** Symptom: a regulated report or a customer-visible total disagrees with the source of truth and the team cannot reconcile. Cause: a sketch was used for a metric whose consumer cannot tolerate approximation. Fix: classify every metric as exact-required or approximate-acceptable up front, and gate sketch adoption on that classification — not on whether the engineering team finds sketches convenient.
- **Double-counting on set-flavored sketches.** Symptom: a union or overlap count exceeds known totals or moves in implausible ways when the lookback changes. Cause: two sketches whose inputs overlap were merged as if disjoint, or a tenant or scope filter (a `WHERE` clause restricting to a specific customer or segment — see [Course 5](../05-ai-sql-agents/README.md)) was missing before merge. Fix: ensure inputs to a union are disjoint by partition design, use intersection or set-difference sketches when overlap matters, and add a unit-style sanity check that the union is never larger than the sum.
- **Misinterpreted error bounds.** Symptom: stakeholders treat the dashboard number as exact and act on differences inside the error band; or someone confuses ±2% relative with ±2 absolute units. Cause: the dashboard shows the number without its bound, or the bound is shown without explaining whether it is relative or absolute and at what confidence. Fix: state the error type, magnitude, and confidence together on every approximate metric, and educate the consumer once during onboarding.
- **Library or parameter incompatibility.** Symptom: a scheduled merge produces an exception, or worse, returns a numerically wrong answer with no error. Cause: sketches were built with different libraries, different serialization versions, or different parameter values that the merge operator does not catch. Fix: standardize on one library and one serialization version across producers and consumers, pin parameter values per metric, and gate library upgrades on a compatibility test.

## 6. Decision Checklist (5 min)

Before introducing a sketch into an analytics or audience workflow, the learner should be able to answer:

- Is the metric one where approximation is acceptable, with a consumer-agreed error budget?
- Does the sketch family match the question (distinct count, quantile, set operation)?
- What error bound and confidence are agreed, and what sketch parameters meet them?
- Are the sketches mergeable across the partitions and time windows the queries will use?
- Are inputs to any union disjoint, and is there a sanity check that catches violations?
- Is the library and serialization version pinned across producers and consumers?
- Does the consumer-facing surface state the error type, magnitude, and confidence?
- Is the source raw data still available for occasional exact reconciliation?

## 7. Next Steps (5 min)

**Follow-up resources:**

- Apache DataSketches documentation for HLL, KLL, and Theta family details.
- t-digest documentation if the team uses it alongside or instead of KLL.
- The compute platform's documentation on its native sketch functions (Spark `approx_count_distinct`, Snowflake `HLL`, Databricks DataSketches integration).

**Open questions touched by this course** (see [11 Open Questions](../../docs/11-open-questions.md)):

- Which sketch library is standardized across the platform.
- The default error-tolerance ranges for customer-facing outputs.
- Whether sketches are also used for streaming or only for batch aggregates.

**Suggested next-two-weeks project.** Pick one expensive exact metric, prototype a sketched version with a documented error bound and parameter choice, estimate the compute and storage delta against the existing exact path, and propose it for adoption with the consumer's signed-off error budget. If no sketch standard exists yet, the first step is to publish this one as the template.
