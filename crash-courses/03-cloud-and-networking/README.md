# Cloud And Networking For Data Platforms

A 100-minute crash course on the cloud and network choices that decide whether a workload can launch, scale, and stay reachable. Built from the template defined in [crash-courses.md](../../crash-courses.md).

- **Audience:** Anyone deploying, scaling, or debugging workloads on Azure or AWS.
- **Prerequisites:** Basic operating-system and HTTP literacy.
- **Source docs:** [08 Deep-Dive Study Priorities](../../docs/08-deep-dive-study-priorities.md), [04 Platforms and Workloads](../../docs/04-platforms-and-workloads.md), [11 Open Questions](../../docs/11-open-questions.md).
- **Length:** ~100 minutes.

## 1. Framing (5–10 min)

**What this is.** A request from a user to a query result crosses several network and identity boundaries. Each boundary can block the request, slow it down, or surprise the team with egress cost. Cloud and networking design is the set of choices that make those boundaries explicit before they fail.

**Where it sits.** The brief lists cloud and networking as two of three "deeper attention" priorities. Almost every other course assumes the cloud and network layers work — when they don't, none of them do. See [08 Deep-Dive Study Priorities](../../docs/08-deep-dive-study-priorities.md).

**Non-goals.** This course does not cover SQL or compute internals (see [Course 1 — SparkSQL](../01-sparksql-and-distributed-execution/README.md)), capacity planning in depth (see [Course 4 — Operational Readiness](../04-operational-readiness/README.md)), or vendor-specific service catalogs. Whether Azure or AWS is the primary cloud is an [open question](../../docs/11-open-questions.md); examples use whichever names are clearer for the concept.

## 2. Mental Model (10–15 min)

**Core concepts:**

- **VM / instance** — the compute unit. Belongs to a family (general, compute-optimized, memory-optimized, GPU) and a size. Lives in a region and an availability zone.
- **Identity** — who is making a call. Comes as a user identity, a service principal (Azure), a managed identity (Azure), an IAM role (AWS), or a service account. Identity decides what a call is allowed to do.
- **Virtual network** — the addressing boundary. Called VPC on AWS and VNet on Azure. Split into subnets, each with its own IP range and routing.
- **Private endpoint** — a network interface inside your virtual network that connects to a managed service (storage, Databricks, Snowflake) without sending traffic over the public internet.
- **Quota** — a ceiling, soft or hard, on how much of a resource you can provision (VM cores per region, public IPs, private endpoints). Quotas block launches more often than capacity does.

```mermaid
flowchart LR
    user[User]
    app[App Service VM in subnet A]
    appid[App identity]
    dbx[Compute platform API]
    cluster[Cluster VMs in subnet B]
    clusterid[Cluster identity]
    lake[(Lake storage)]
    pe1[Private endpoint to compute API]
    pe2[Private endpoint to storage]

    user --> app
    app -- uses --> appid
    app --> pe1 --> dbx
    dbx --> cluster
    cluster -- uses --> clusterid
    cluster --> pe2 --> lake
```

**Operational vocabulary** (extends the core model; needed for the walk-through and failure modes):

- **Region** — a physical cloud location. Calls across regions add latency and usually cost.
- **Availability zone** — an isolated datacenter inside a region; redundancy unit.
- **Autoscaling** — adding or removing VMs based on load, bounded by a min, a max, and an idle timeout.
- **Security group / NSG** — stateful firewall rules attached to a subnet or network interface.
- **DNS resolution** — turning a service hostname into an IP. Private endpoints rely on a private DNS zone overriding the public name.
- **Egress** — traffic leaving the cloud account or region; metered and often the largest network cost line.
- **TLS termination** — where the encrypted connection is decrypted; matters for inspection and certificate scope.
- **Load balancer** — a fronting service that accepts client connections, terminates TLS, and distributes requests across backend VMs. The usual public entry point for an application.
- **Hot path** — the request flow that user-visible latency depends on. Distinguished from background paths like logging and metrics, which can tolerate more latency.
- **Least privilege** — granting an identity only the permissions it needs.

## 3. Walk-Through Of A Real Example (20–30 min)

**Workload.** A user submits an interactive SparkSQL query through the application service. The query reads the `customer_events` table on the lake (see [Course 2](../02-lakehouse-storage/README.md)) and returns rows. Trace the request from browser to result.

**End-to-end path:**

1. **User hits the application service.** *Decision point:* the app service runs in a private subnet behind a load balancer; only the load balancer has a public IP. *Rejected alternative:* exposing the app's VMs directly to the internet, which removes the rate-limiting and TLS termination layer.
2. **App authenticates the user and decides where to run the query.** *Decision point:* the app uses its own service principal to call the compute platform, after checking the user's permissions in metadata. *Rejected alternative:* passing the user's raw credentials through to the compute platform, which couples customer auth to platform auth and makes audit harder.
3. **App calls the compute platform API.** *Decision point:* the call leaves the app subnet and resolves to a private endpoint for the compute platform; traffic never reaches the public internet. *Rejected alternative:* using the platform's public endpoint, which is reachable but adds an internet hop and shows up as egress cost.
4. **Compute platform schedules the job on a cluster.** *Decision point:* the cluster runs in a dedicated subnet sized to hold the maximum number of executors plus headroom; autoscaling is bounded by a max and an idle timeout. *Rejected alternative:* a small shared subnet, which silently caps autoscaling once IPs run out.
5. **Cluster VMs come from a specific family.** *Decision point:* memory-optimized VMs because the workload is shuffle-heavy and OOMs were the previous bottleneck. *Rejected alternative:* general-purpose VMs at higher count, which look cheaper per hour but lose to memory pressure and retries.
6. **Cluster identity reads the lake.** *Decision point:* the cluster uses a managed identity granted least-privilege access to the specific storage path. *Rejected alternative:* a long-lived static access key shared across clusters, which is harder to rotate and gives more access than any one cluster needs.
7. **Lake access goes through a private endpoint.** *Decision point:* the storage account exposes a private endpoint in the cluster's region; DNS is overridden so the public hostname resolves to the private IP. *Rejected alternative:* leaving public access on the storage account, which works but creates an egress charge per read and a public attack surface.
8. **Result returns to the user.** *Decision point:* result rows flow back through the compute platform to the app and out to the user via the same load balancer. Logs and metadata are written to Splunk, MongoDB, and Elasticsearch on separate private network paths. *Rejected alternative:* writing logs over the public internet, which is cheaper to set up and harder to defend during an incident.

**What to show in the artifacts:** the subnet diagram for the environment, the identity for each call (app, cluster, storage), the private DNS zone entries, and the VM core quota for the region.

## 4. Hands-On Lab (20–30 min)

**Setup.** Provide the learner with read access to the cloud console for a non-production environment, plus the network diagram and identity inventory for one real workload.

**Task.** Trace a single production workload from user to result and back, then find one quota that would block a 10× scale-up.

**Steps:**

1. List every network hop the request makes. For each hop, identify the subnet on both sides and whether traffic is public or private.
2. For each hop, identify the calling identity and the authorization it relies on. Note any identity that holds broader permissions than it needs.
3. Resolve the hostname of the storage account from inside the cluster's network and confirm it returns the private endpoint IP, not the public one.
4. Look up the region's VM core quota for the cluster's VM family. Compare it to the maximum cluster size at 10× current load.
5. Deliberately scale autoscaling's `max` past the subnet's available IP count and observe the failure mode in the platform UI without actually launching.

**Optional stretch.** Identify one cross-region call in the hot path and estimate the latency cost it adds per query.

**Done state.** Learner can name every network hop, every identity, and at least one quota that would block a 10× scale-up. Bonus: learner has identified one identity to tighten and one path to make private.

## 5. Failure Modes And Anti-Patterns (10 min)

> TODO: replace generic examples below with one real team incident per failure mode, with date and Splunk or post-mortem reference. The patterns themselves are correct; grounding them in real history makes the lesson stick.

- **Quota blocks the launch.** Symptom: launches succeed in test, then fail at scale or during peak with "quota exceeded." Cause: regional VM core, public IP, or private endpoint quotas were sized for current load, not for peak. Fix: inventory the quotas that gate each workload, request increases ahead of peak, and add quota usage to the readiness checklist in [Course 4](../04-operational-readiness/README.md).
- **Identity has more access than it needs.** Symptom: an incident or audit shows one identity could touch storage paths or APIs outside its workload. Cause: copy-pasted role assignment, expedient "give it admin" during setup, or grants that grew over time. Fix: split identities per workload, scope grants to specific paths and operations, and review with each major change.
- **Public path used by accident.** Symptom: unexpected egress charges, a security alert, or a workload that breaks when public access is turned off elsewhere. Cause: DNS resolves to the public hostname because the private DNS zone is missing or not linked to the VNet. Fix: link the private DNS zone to every VNet that needs the service, and add a probe test that confirms resolution returns the private IP.
- **Subnet too small for autoscaling.** Symptom: autoscaling stops below its configured `max`, with no obvious failure in the cluster itself. Cause: subnet's IP range is exhausted; new VMs can't get IPs. Fix: size subnets to autoscaling max plus headroom for rolling updates, and monitor free IPs as a platform metric.

## 6. Decision Checklist (5 min)

Before launching or scaling a workload, the learner should be able to answer:

- Where does each component run (subnet, region, availability zones)?
- Which identity makes each call, and is it least-privileged?
- Which network paths are public, which are private, and is that intentional for each?
- What quota gates this workload, and how close are we to it at peak?
- Is autoscaling's max compatible with subnet size, VM core quota, and managed-service limits?
- Are there cross-region calls in the hot path? If so, what is the latency and egress cost?
- If a private endpoint or DNS zone breaks, what is the fallback?

## 7. Next Steps (5 min)

**Follow-up resources:**

- Azure or AWS cloud architecture documentation for VPC/VNet, private endpoints, and identity.
- The team's internal network and identity runbook (confirm one exists).
- [Course 4 — Operational Readiness](../04-operational-readiness/README.md) for capacity sizing, quota inventories, and peak preparation.

**Open questions touched by this course** (see [11 Open Questions](../../docs/11-open-questions.md)):

- Primary cloud — Azure, AWS, or both — and whether one is the workload home and the other secondary.
- Whether GPU compute is on the same cloud as the rest or a separate platform.
- Standard region strategy and any data-residency constraints.

**Suggested next-two-weeks project.** Pick one production workload, produce a single-page network and identity diagram for it, and bring at least one item below the median for comparable workloads — an over-broad identity tightened, a public path made private, or a documented quota gap closed. If no baseline exists yet, the first step is to capture one.
