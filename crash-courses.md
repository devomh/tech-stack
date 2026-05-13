# Crash Courses

Short, preparation-oriented courses derived from the topics in [README.md](README.md) and the `docs/` set. Each course is sized to be delivered in a single sitting (roughly 60–120 minutes) and aims to make a learner functional, not expert.

Courses are ordered by leverage across the stack. The two optional add-ons at the end are useful but narrower.

Each course has its own folder under [crash-courses/](crash-courses/). Folder content for Course 1 is fully written using the [Course Template](#course-template); the rest contain stubs that link back here.

## 1. [SparkSQL And Distributed Execution](crash-courses/01-sparksql-and-distributed-execution/README.md)

**Audience:** Anyone writing SQL or DataFrame code against large datasets.
**Prerequisites:** Working SQL knowledge (joins, aggregations, window functions).
**Source docs:** [02 Core Concepts](docs/02-core-concepts.md), [03 Knowledge Requirements](docs/03-knowledge-requirements.md).

**Outline:**

- Driver, executor, partition, task — the mental model.
- How a SQL query becomes a distributed plan.
- Shuffles: when they happen, why they cost, and how to spot them.
- Joins: broadcast vs sort-merge, skew, and tuning.
- File layout: partitioning, file size, predicate pushdown.
- Reading a Spark UI or query plan to find the slow stage.

**Outcomes:** Learners can write SparkSQL that respects partitioning, diagnose a slow stage from the UI, and explain why a given query shuffles.

## 2. [Lakehouse Storage](crash-courses/02-lakehouse-storage/README.md)

**Audience:** Anyone designing tables, transforms, or ML features.
**Prerequisites:** SQL fundamentals; familiarity with file-based data.
**Source docs:** [02 Core Concepts](docs/02-core-concepts.md), [12 Glossary](docs/12-glossary.md).

**Outline:**

- Lake vs lakehouse: when a table format is required.
- Parquet basics — columnar layout, row groups, compression.
- Delta, Iceberg, Hudi — ACID, schema evolution, time travel.
- Partitioning, compaction, and small-file problems.
- Lookback windows and incremental vs full refresh.
- Catalogs and governance.

**Outcomes:** Learners can choose a sensible table layout for a new dataset, reason about lookback windows, and recognize when storage layout is the cause of slow queries.

## 3. [Cloud And Networking For Data Platforms](crash-courses/03-cloud-and-networking/README.md)

**Audience:** Anyone deploying, scaling, or debugging workloads on Azure or AWS.
**Prerequisites:** Basic operating-system and HTTP literacy.
**Source docs:** [08 Deep-Dive Study Priorities](docs/08-deep-dive-study-priorities.md), [04 Platforms and Workloads](docs/04-platforms-and-workloads.md).

**Outline:**

- VM families, sizing, and cost drivers on Azure and AWS.
- Autoscaling behavior and quota limits.
- Identity and access (IAM, service principals, role assumption).
- VPC/VNet, subnets, security groups, private endpoints.
- DNS, certificates, and cross-region latency.
- A walked example: tracing a request from user to compute to data and back.

**Outcomes:** Learners can size a cluster, identify a cloud quota that could block a launch, and trace a network path through the platform.

## 4. [Operational Readiness](crash-courses/04-operational-readiness/README.md)

**Audience:** On-call engineers, platform owners, and anyone launching customer-facing workloads.
**Prerequisites:** Familiarity with at least one of the compute platforms in scope.
**Source docs:** [10 Operational Readiness](docs/10-operational-readiness.md), [05 Preparation Checklist](docs/05-preparation-checklist.md).

**Outline:**

- Sizing capacity from workload shape, not platform marketing.
- Seasonality and holiday readiness: pre-warm, freeze, escalate.
- Interactive concurrency, admission control, and queueing.
- Failure modes: worker, driver, upstream data, downstream write.
- Backfills as a first-class workload.
- Observability: logs (Splunk), metrics, query plans, dashboard freshness.

**Outcomes:** Learners can produce a capacity estimate, write a pre-launch readiness checklist, and describe what happens to traffic when each major component fails.

## 5. [AI SQL Agents](crash-courses/05-ai-sql-agents/README.md)

**Audience:** Engineers building or maintaining natural-language SQL tools.
**Prerequisites:** SQL fluency; basic familiarity with LLM prompting.
**Source docs:** [07 AI-Assisted SQL and Agents](docs/07-ai-assisted-sql-and-agents.md).

**Outline:**

- Grounding: schema, field meanings, joins, examples, policies.
- Dialect awareness — PostgreSQL vs SparkSQL vs Snowflake vs Databricks SQL.
- Guardrails: syntax check, permissions, cost estimate, sampling defaults.
- Human review for customer-impacting outputs.
- Evaluation sets: correct table, correct join, correct lookback, safe behavior under ambiguity.
- Common failure modes: hallucinated fields, missing tenant filters, overconfident answers.

**Outcomes:** Learners can describe the minimum context an agent needs to generate trustworthy SQL, list the guardrails that must run before execution, and design a small evaluation set.

## 6. [Spark MLlib Pipelines](crash-courses/06-spark-mllib-pipelines/README.md)

**Audience:** Engineers and analysts building ML models against lake or warehouse data.
**Prerequisites:** Comfortable with SparkSQL or DataFrames; basic ML literacy.
**Source docs:** [09 Spark ML Capabilities](docs/09-spark-ml-capabilities.md).

**Outline:**

- DataFrame, Transformer, Estimator, Pipeline, Evaluator.
- Feature engineering at scale: joins, lookback windows, vector assembly.
- Train/validation/test splits, including time-aware splits.
- Tuning with CrossValidator or TrainValidationSplit and its cost.
- Persisting and loading models; registry options.
- Batch scoring patterns and feature-parity between training and scoring.

**Outcomes:** Learners can build a small end-to-end Spark ML pipeline, justify their metric choice and split strategy, and explain when Spark MLlib is the right tool versus a Python ML library or a deep learning framework.

---

## Optional Add-Ons

These are narrower but worth offering when the audience or project needs them.

### A. [Snowflake Vs Databricks Decision-Making](crash-courses/a-snowflake-vs-databricks/README.md)

**Audience:** Engineers and tech leads who influence platform choice.
**Prerequisites:** Some exposure to either platform.
**Source docs:** [04 Platforms and Workloads](docs/04-platforms-and-workloads.md).

**Outline:**

- Warehouse vs cluster mental models.
- SQL workloads, transforms, ML, and streaming — which platform fits where.
- Cost shapes: warehouse scaling vs cluster autoscaling.
- Governance, lineage, and access control.
- Interop: external tables, lake access, shared storage.
- A decision flow for a new workload.

**Outcomes:** Learners can pick a platform for a defined workload and articulate the tradeoff in cost, latency, and operational complexity.

### B. [Data Sketches](crash-courses/b-data-sketches/README.md)

**Audience:** Anyone designing analytics or audience workflows where exact computation is too expensive.
**Prerequisites:** SQL fundamentals.
**Source docs:** [02 Core Concepts](docs/02-core-concepts.md), [12 Glossary](docs/12-glossary.md).

**Outline:**

- Why approximate answers can be acceptable.
- KLL for quantiles, HyperLogLog for distinct counts, Theta for set operations.
- Error bounds and confidence — what to promise and what to avoid.
- Mergeability across partitions and time windows.
- Cost and storage savings versus exact aggregation.
- Practical pitfalls: misinterpreted error, double-counting, library compatibility.

**Outcomes:** Learners can pick a sketch type for a use case, state its error guarantees, and decide when an exact computation is still required.

---

## Course Template

The course descriptions above define audience, scope, and outcomes. When building the actual session content, organize each course using the following shape. A fixed structure means learners know what to expect and instructors can refresh a course without redesigning it.

### 1. Framing (5–10 min)

- One-sentence answer to "what is this and why does it matter here?"
- Where it sits in the stack — link to the relevant doc and the upstream/downstream pieces.
- Explicit non-goals: what this course will not cover.

### 2. Mental Model (10–15 min)

- Three to five core concepts named and defined.
- One diagram showing how they relate.
- Vocabulary anchor: the terms a learner must be able to use correctly by the end.

### 3. Walk-Through Of A Real Example (20–30 min)

- One concrete workload from the team's actual work.
- Show the end-to-end path: inputs, transformations, outputs.
- Pause at decision points and name the alternative that was rejected.

### 4. Hands-On Lab (20–40 min)

- A small task the learner does themselves on real or realistic data.
- Designed to fail in an instructive way at least once — typically by skipping a step the course just covered.
- Has a defined "done" state so learners know when to stop.

### 5. Failure Modes And Anti-Patterns (10 min)

- The three or four mistakes that cause most production incidents in this area.
- For each, the symptom, the cause, and the fix.
- Sourced from real incidents where possible.

### 6. Decision Checklist (5 min)

- A short list of questions the learner should now be able to answer before starting a project in this area.
- Doubles as a reference card after the course ends.

### 7. Next Steps (5 min)

- Two or three follow-up resources (a vendor doc, an internal runbook, a deeper course).
- The open questions from [11 Open Questions](docs/11-open-questions.md) that this topic touches.
- Suggested project to try the skill on within the next two weeks.

### Cross-Cutting Rules

- **Time-boxed.** Total length 60–120 minutes. If a section bloats, cut depth, not the section.
- **One diagram per major concept**, no more. Over-diagramming hides the point.
- **Hands-on before completion.** A course without a lab is a lecture and won't stick.
- **Sourced from the docs.** Every section should link back to the relevant doc so the course stays in sync when docs change.
- **Updated when [Open Questions](docs/11-open-questions.md) close.** Confirmed answers replace working interpretations.

---

## How To Use These Courses

- Pair each course with a short hands-on lab using the team's actual datasets where possible.
- Treat them as preparation, not certification — finishing a course means the learner is ready to read the docs and ask sharper questions, not to ship unsupervised.
- Revisit [Open Questions](docs/11-open-questions.md) after each course; some answers should be updated based on what learners surface.
