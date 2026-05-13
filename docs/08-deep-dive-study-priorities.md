# Deep-Dive Study Priorities

The brief explicitly calls out cloud, distributed computing, and networking as concepts that need deeper attention. These are the foundations behind the visible tools.

## Study Map

```mermaid
mindmap
  root((Deep-Dive Priorities))
    Cloud
      Azure
      AWS
      VMs
      Storage
      IAM
      Cost
    Distributed Computing
      Parallelism
      Partitioning
      Shuffles
      Coordination
      Concurrency
      Fault tolerance
    Networking
      VPCs and VNets
      DNS
      Firewalls
      Private endpoints
      Latency
      Throughput
```

## Cloud

Cloud knowledge matters because the compute engines run on cloud infrastructure and the cost/performance profile depends on cloud choices.

Focus on:

- Azure and AWS compute primitives.
- VM families and sizing.
- Managed storage and data locality.
- Identity and access management.
- Network boundaries and private connectivity.
- Autoscaling and quotas.
- Cost monitoring and budgets.

Questions to answer before a project:

- Which cloud hosts the workload?
- Where does the data physically live?
- Which identity controls access?
- What VM family or warehouse size is used?
- What quota or capacity limit could block holiday readiness?

## Distributed Computing

Distributed computing knowledge matters because one job can run across many workers, and performance depends on how data and work are divided.

Focus on:

- Drivers, workers, executors, and tasks.
- Partitioning and data skew.
- Shuffle cost.
- Fault tolerance and retries.
- Job scheduling and queues.
- Interactive-session concurrency.
- Coordination services such as ZooKeeper.

Questions to answer before a project:

- How is the job partitioned?
- Which stage is the bottleneck?
- Does the job require a shuffle?
- Can the job recover from worker failure?
- How many concurrent jobs or sessions can run?

## Networking

Networking knowledge matters because cloud services, data stores, users, and compute clusters must communicate reliably and securely.

Focus on:

- VPC or VNet basics.
- Subnets, route tables, and security groups.
- DNS and service discovery.
- Load balancers and private endpoints.
- TLS and certificate basics.
- Latency, bandwidth, and cross-region cost.
- Firewall rules between application services, compute, metadata stores, and logging systems.

Questions to answer before a project:

- Can the application reach the compute platform?
- Can the compute platform reach the data lake?
- Are MongoDB, Splunk, Elasticsearch, and ZooKeeper reachable only from approved networks?
- Are there cross-region calls that add latency or cost?
- What network dependency could break interactive sessions?

## Practical Learning Sequence

1. Draw the request path from user to application to compute to data.
2. Identify every network hop and authentication boundary.
3. Run a small query and trace logs, metadata, search records, and compute job status.
4. Inspect the query plan or Spark stages.
5. Increase data volume or concurrency and watch bottlenecks.
6. Review cost and capacity after the run.
7. Document the operational assumptions before holiday or peak traffic periods.

