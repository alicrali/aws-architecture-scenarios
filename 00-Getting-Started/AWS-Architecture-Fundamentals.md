# AWS Architecture Fundamentals

This guide is a starting point for reading the scenarios. It is not a substitute for current AWS service documentation.

## Think in requirements

Begin with the workload and its constraints: users, traffic shape, data volume, latency, availability, recovery time, recovery point, security, operational effort, and budget. Separate requirements from preferences so trade-offs are visible.

## Understand the boundaries

- **AWS account:** A security and administration boundary for resources, billing, and policies.
- **Region:** A geographic area containing multiple Availability Zones.
- **Availability Zone (AZ):** An isolated location within a Region. Multi-AZ designs can reduce the impact of a single AZ failure, but require a deliberate data and failover strategy.
- **VPC and subnet:** A VPC provides a logically isolated network; subnets place resources in selected AZs and route tables determine network paths.
- **IAM:** Identities and policies control who or what can access AWS resources. Prefer least privilege and temporary credentials where practical.

## Choose the right building blocks

- **Compute:** EC2, containers, and serverless services differ in control, scaling behavior, and operational responsibility.
- **Storage:** Object, block, file, and archival storage solve different access and durability needs.
- **Data services:** Select databases and analytics services based on data model, consistency, query patterns, throughput, and recovery needs.
- **Networking:** Load balancers, gateways, endpoints, and private connectivity shape reachability and traffic flow.
- **Messaging and events:** Queues, topics, and event buses help isolate components and absorb bursts; delivery, ordering, retries, and duplicates still need design.
- **Observability:** Metrics, logs, traces, and alarms help detect and diagnose behavior; define useful signals before incidents occur.

## Common design principles

1. **Decouple where independent scaling or failure isolation matters.** A queue can buffer work, but consumers still need retry, visibility-timeout, and dead-letter handling.
2. **Design for failure.** Identify failure domains and decide how the system detects, contains, and recovers from each failure.
3. **Automate repeatable operations.** Infrastructure as code and deployment automation reduce configuration drift.
4. **Secure every layer.** Use least privilege, encryption where appropriate, private network paths when needed, and managed secret storage.
5. **Measure before optimizing.** Set service-level goals and monitor relevant workload and service metrics.
6. **Evaluate total cost.** Include data transfer, requests, storage lifecycle, idle capacity, and operational effort—not just compute prices.

## Further reading

- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
