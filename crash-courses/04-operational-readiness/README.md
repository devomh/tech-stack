# Operational Readiness

A 100-minute crash course on the work that decides whether a customer-facing workload survives peak traffic, partial failures, and concurrent backfills. Built from the template defined in [crash-courses.md](../../crash-courses.md).

- **Audience:** On-call engineers, platform owners, and anyone launching customer-facing workloads.
- **Prerequisites:** Familiarity with at least one of the compute platforms in scope.
- **Source docs:** [10 Operational Readiness](../../docs/10-operational-readiness.md), [05 Preparation Checklist](../../docs/05-preparation-checklist.md), [11 Open Questions](../../docs/11-open-questions.md).
- **Length:** ~100 minutes.

## 1. Framing (5–10 min)

**What this is.** An operational failure during peak traffic is more visible than any feature gap. Readiness is the practice of deciding what will happen — to capacity, to interactive sessions, to backfills, to observability — before the load arrives, not during the incident.

**Where it sits.** The brief explicitly calls out cluster capacity, seasonality, and holiday readiness. This course pulls together the operational concerns referenced in [10 Operational Readiness](../../docs/10-operational-readiness.md) and the per-project loop in [05 Preparation Checklist](../../docs/05-preparation-checklist.md).

**Non-goals.** This course does not cover SQL or compute internals (see [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md)), table layout (see [Course 2 — Lakehouse Storage](../02-lakehouse-storage/README.md)), or cloud and network configuration (see [Course 3 — Cloud And Networking](../03-cloud-and-networking/README.md)). It assumes those are competent and focuses on what wraps around them.

## 2. Mental Model (10–15 min)

**Core concepts:**

- **Workload shape** — the measurable characterization of a workload: volume per run, concurrency, latency target, lookback window, seasonality, and downstream consumers. Sizing starts here.
- **Capacity** — provisioned resources (cluster size, warehouse size, parallelism) matched to workload shape, with headroom, bounded by cloud and platform quotas.
- **Admission control** — what happens to a request when capacity is exhausted. The four options are queue, throttle, reject, or route to a different cluster. "Whatever the platform does by default" is not an answer.
- **Failure mode** — what happens when a component breaks, decided and documented before the failure. Defined per component (driver, worker, upstream data, downstream write, metadata, coordination).
- **Observability** — the surface that makes the other four measurable: logs, metrics, query plans, and dashboard freshness. Without it, the rest is theoretical.

```mermaid
flowchart LR
    plan[Plan: shape, capacity, admission, failure, observability]
    deploy[Deploy and steady state]
    observe[Observe traffic, cost, errors]
    adjust[Adjust autoscaling, quotas, schedules]
    peak[Pre-peak freeze and pre-warm]
    review[Post-event review]

    plan --> deploy --> observe --> adjust --> peak --> observe
    observe --> review --> plan
```

**Operational vocabulary** (extends the core model; needed for the walk-through and failure modes):

- **Saturation** — the state where demand is at or beyond provisioned capacity. Admission control decides what saturation looks like to a user.
- **Pre-warm** — provisioning capacity before traffic arrives so autoscaling does not need to react cold.
- **Freeze** — pausing risky changes for a window around peak. Specifies what is paused, when it lifts, and who can grant an exception.
- **Backfill** — recomputing historical output after a fix or new requirement. Treated as a first-class workload, not an exception.
- **Quota** — ceiling from the cloud or platform that gates provisioning (cross-reference [Course 3](../03-cloud-and-networking/README.md)).
- **SLO / SLI** — service-level objective (the target) and indicator (what you measure against it). Common ones here: output freshness, query latency, job success rate.
- **Idle timeout** — the autoscaling trigger that releases capacity when load drops, balancing cost against warmup latency on the next request.
- **Headroom** — capacity provisioned beyond expected peak so that backfills, retries, and traffic spikes have room without forcing admission control to activate. Expressed as a percentage of peak.
- **Versioned output path** — writing each correction or backfill to a new identifiable version of the output (a new path, partition, or table snapshot) so consumers can switch deliberately rather than reading mid-write. See [Course 2 — Lakehouse Storage](../02-lakehouse-storage/README.md) for the storage-side mechanics.
- **Tabletop drill** — a walked-through simulation of a failure, run on paper or in chat, to find readiness gaps without launching real traffic.

## 3. Walk-Through Of A Real Example (20–30 min)

**Workload.** Prepare the nightly customer-audience job for the holiday peak. The job runs nightly, reads a 30-day lookback of events (see [Course 2's `customer_events` table](../02-lakehouse-storage/README.md)), and writes audiences consumed by an ad platform and a dashboard aggregate. Today it fits in a three-hour window at off-peak; peak adds an estimated 1.7× event volume and tightens the downstream freshness expectation.

**End-to-end path:**

1. **Characterize workload shape.** *Decision point:* document volume per run, concurrency with other jobs on the cluster, latency target tied to the downstream consumer's wake-up time, lookback, and seasonality multiplier. *Rejected alternative:* reusing last year's sizing because "it worked then," which assumes shape has not changed and hides any new consumer.
2. **Size capacity from shape.** *Decision point:* cluster size that completes at 1.7× volume within the window with 30% headroom, with quota inventory taken from [Course 3](../03-cloud-and-networking/README.md). *Rejected alternative:* picking the platform vendor's "recommended" size, which does not know your shape or your downstream deadline.
3. **Define admission control for interactive paths.** *Decision point:* run the batch job on a dedicated cluster so interactive users are not preempted; interactive submissions queue past a defined depth and reject beyond a defined wait. *Rejected alternative:* sharing one cluster across batch and interactive, which works until peak and then turns into a fairness incident.
4. **Map failure modes per component.** *Decision point:* driver failure reruns the job from the last commit; worker failure relies on Spark task retries with a documented retry budget; late upstream data delays the job up to a documented threshold then runs with what arrived and flags partial output; downstream write failure uses idempotent retries against a versioned output path. *Rejected alternative:* assuming "Spark handles it" and not writing the recovery path down, which means the on-call decides under pressure.
5. **Plan backfills as a first-class workload.** *Decision point:* late corrections trigger a backfill on a separate cluster, writing a new version of the output, with consumers notified through an existing channel. *Rejected alternative:* rerunning the live cluster mid-day, which doubles peak capacity needs and stalls live traffic.
6. **Wire observability.** *Decision point:* Splunk for job and request logs, platform metrics for runtime, shuffle, memory, and failure rate, query plans for the slowest stage, and a dashboard freshness indicator tied to the downstream SLO. *Rejected alternative:* relying on the platform's default dashboard, which does not capture customer-visible freshness.
7. **Pre-peak freeze, pre-warm, and on-call.** *Decision point:* change freeze begins three days before the peak window, clusters pre-warm one hour before nightly runs, on-call coverage and escalation are scheduled and documented. *Rejected alternative:* business-as-usual deploys during the peak window, which is fine until a deploy lands on the worst possible night.

**What to show in the artifacts:** a one-page readiness sheet for the workload with the shape table, capacity estimate, admission rules, failure-mode table, backfill path, observability surface, and the freeze schedule with named on-call coverage.

## 4. Hands-On Lab (20–30 min)

**Setup.** Provide the learner with one real workload (an audience job, a transform, or a dashboard aggregate), its current sizing, its consumers, and read access to the platform's metrics and Splunk.

**Task.** Produce a one-page readiness sheet for the workload, then run a paper saturation drill against it.

**Steps:**

1. Fill in the workload shape table: volume per run, concurrency, latency target, lookback, seasonality multiplier, downstream consumers.
2. Produce a capacity estimate at 1×, 1.5×, and 2× current volume. Identify the quota that would block 2× (cross-reference [Course 3](../03-cloud-and-networking/README.md)).
3. Define the admission-control behavior for any interactive path the workload shares capacity with.
4. List one failure mode per component (driver, worker, upstream data, downstream write, metadata) with a one-line recovery plan and an owner.
5. Define the backfill path: which cluster, which output path, which notification channel.
6. List the observability surface: logs in Splunk, key metrics, the query plan or stage to watch, the dashboard freshness indicator.
7. **Paper saturation drill.** Walk through "tomorrow we hit 2× concurrency." Identify at least one gap in the readiness sheet that the drill exposes — a missing failure mode, an unmonitored metric, an unowned recovery step, or a quota nobody had measured.

**Optional stretch.** Schedule the drill as a 30-minute tabletop with the actual on-call rotation, not just the learner.

**Done state.** Learner has a single-page readiness sheet for one real workload and at least one drill-found gap added as a follow-up.

## 5. Failure Modes And Anti-Patterns (10 min)

> TODO: replace generic examples below with one real team incident per failure mode, with date and Splunk or post-mortem reference. The patterns themselves are correct; grounding them in real history makes the lesson stick.

- **Capacity sized for average, not peak.** Symptom: workload runs fine for months, then misses its window during peak or a backfill day. Cause: sizing used current average volume and skipped seasonality and concurrency. Fix: size from documented workload shape including the seasonality multiplier and concurrent workloads, and add headroom for backfills.
- **Saturation behavior left implicit.** Symptom: at peak, some users get fast responses, others time out unpredictably, and the team cannot explain why. Cause: no admission policy defined, so whichever workload arrives first wins capacity. Fix: pick one of queue, throttle, reject, or route for each interactive path and document the wait threshold; isolate batch from interactive.
- **Backfill collides with live traffic.** Symptom: a routine correction triggers a backfill that doubles cluster load and pushes live jobs past their SLO. Cause: backfills run on the live cluster with no separate capacity or scheduling rule. Fix: run backfills on a separate cluster or a scheduled off-peak window, write to versioned output paths, and notify consumers through an existing channel.
- **Observability gaps surface in the incident.** Symptom: during an outage the on-call cannot tell whether the problem is upstream data, the compute platform, or a downstream write. Cause: logs and metrics were instrumented for happy-path runs, not for failure isolation. Fix: name the three or four failure modes the on-call needs to distinguish, and add one signal per mode before launch — not after the first incident.

## 6. Decision Checklist (5 min)

Before launching or scaling a customer-facing workload, the learner should be able to answer:

- Is the workload shape documented (volume, concurrency, latency, lookback, seasonality, downstream consumers)?
- Does the capacity estimate cover peak with headroom, and is it within cloud and platform quotas?
- What does saturation look like to a user, and is that behavior intentional?
- Is there a failure mode and a named recovery owner for each component?
- Is the backfill path defined, tested, and isolated from live traffic?
- Does observability cover logs, key metrics, query plans, and customer-visible freshness?
- Are pre-peak freeze, pre-warm, and on-call coverage scheduled with documented escalation?

## 7. Next Steps (5 min)

**Follow-up resources:**

- The chosen compute platform's documentation on autoscaling, admission control, and quota limits.
- The team's internal incident runbook and on-call rotation (confirm both exist and are current).
- [Course 3 — Cloud And Networking](../03-cloud-and-networking/README.md) for cloud quotas and identity, and [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md) for query-level observability.

**Open questions touched by this course** (see [11 Open Questions](../../docs/11-open-questions.md)):

- Holiday and peak windows — exact dates and which workloads are in scope.
- Audience targets and the freshness expectations of downstream consumers.
- Customer-data scope, which affects how aggressively a workload can degrade or delay.

**Suggested next-two-weeks project.** Pick one production workload, produce its one-page readiness sheet, and schedule a 30-minute tabletop drill with the actual on-call rotation. Add at least one gap found by the drill to the backlog with an owner. If no readiness baseline exists yet, the first step is to publish this one as the template.
