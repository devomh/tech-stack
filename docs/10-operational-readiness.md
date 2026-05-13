# Operational Readiness

The brief calls out cluster capacity, seasonality, and holiday readiness as concerns. These are not afterthoughts — they shape what compute path is even viable for a given workload. This document collects the operational topics that were previously scattered across the platforms, architecture, and checklist documents.

## Why It Matters

The notes say:

- Cluster capacity is a function of the workload the system sees.
- Seasonality and holiday readiness are explicit concerns.
- Interactive session counts and concurrency need coordination.

In a customer-facing SQL and compute platform, an operational failure during peak traffic is more visible than any feature gap. Prepare accordingly.

## Capacity Planning

Capacity is sized to workload shape, not the platform's marketing limits.

Inputs to the estimate:

- Data volume per run, including the selected lookback window.
- Number of concurrent users, sessions, and scheduled jobs.
- Required latency for interactive vs batch paths.
- Retry, backfill, and reprocessing budget.
- Cost ceiling and any quota limits.
- Headroom for failure recovery without queue collapse.

Practical outputs:

- Cluster size or warehouse size per workload class.
- Autoscaling bounds and warmup expectations.
- Admission control or queuing rules.
- Cost projection per run and per month.

## Seasonality And Holiday Readiness

Customer-facing workloads typically spike during specific windows. Plan before the spike, not during it.

Checklist:

- Identify peak windows from prior traffic data.
- Confirm quotas with the cloud provider and managed services.
- Pre-warm clusters or warehouses where applicable.
- Freeze risky changes ahead of peak.
- Add extra capacity for backfills that may land during a spike.
- Confirm on-call coverage and escalation paths.
- Decide which workloads can degrade gracefully versus which must stay strict.

## Interactive Sessions And Concurrency

The notes mention "distributed conquer for num of sessions and interactive." Likely interpretation: distributed concurrency control for interactive session counts. See [Open Questions](11-open-questions.md) before relying on this reading.

Key questions for any interactive-session workload:

- How many simultaneous sessions are supported per user, tenant, or cluster?
- Are sessions isolated by customer, team, or workload class?
- What happens at capacity: queue, reject, throttle, or route?
- How are idle sessions reclaimed?
- How are long-running queries cancelled, and by whom?

## Failure Handling

Distributed systems fail in partial ways. Define behavior before the failure.

Prepare answers for:

- Worker failure mid-job: retry, partial result, or full restart?
- Driver failure: is the job lost or recoverable?
- Upstream data delay: skip, wait, or run with stale inputs?
- Downstream write failure: idempotent retry or manual recovery?
- Metadata or coordination service outage: degraded mode or full stop?

## Observability

Without observability, the rest of this document is theoretical.

Minimum surface area:

- Splunk for application, job, and request logs. See [Application Architecture](06-application-architecture.md) for the role of each store.
- Metrics for runtime, throughput, queue depth, shuffle volume, memory pressure, and failure rate.
- Query plan or Spark stage inspection for slow runs.
- Dashboard freshness indicators for customer-visible aggregates.
- Audit trails where customer data or privileged access is involved.

## Backfills And Reprocessing

Backfills are normal, not exceptional. Treat them as a first-class workload.

Decide in advance:

- Which datasets are backfillable, and over what window.
- Whether backfills run in the same cluster as live workloads or a separate one.
- How backfill output replaces or augments existing data.
- How downstream consumers learn that a backfill happened.

## Dashboard Aggregates

The notes mention "aggregates on dashboarding." Likely interpretation: pre-computed aggregate tables feed dashboards. See [Open Questions](11-open-questions.md) for the alternative reading.

Operational concerns:

- Refresh cadence and freshness SLO.
- Backfill behavior when source data is corrected.
- Metric definition ownership and change process.
- Escalation path when numbers look wrong.

## Readiness Loop

```mermaid
flowchart LR
    plan[Plan capacity]
    deploy[Deploy workload]
    observe[Observe traffic and cost]
    adjust[Adjust autoscaling, quotas, schedules]
    peak[Pre-peak freeze and validation]
    review[Post-event review]

    plan --> deploy
    deploy --> observe
    observe --> adjust
    adjust --> peak
    peak --> observe
    observe --> review
    review --> plan
```

## Pre-Launch Checklist

- Capacity estimate documented and reviewed.
- Autoscaling bounds and quotas verified.
- Concurrency and admission control defined.
- Failure modes mapped with expected behavior.
- Logs, metrics, and dashboards instrumented.
- Backfill path tested.
- Holiday or peak readiness plan written.
- On-call coverage and escalation confirmed.
