# AWS Solutions Architect

## Real-World AWS Architecture Scenarios & Solutions

Learn AWS architecture by working through practical problems, comparing alternatives, and understanding why a design fits its requirements.

This repository is organized as an educational study resource. Each scenario is self-contained, with its problem context, requirements, architecture, trade-offs, and diagram.

**Learning path**

`Problem → Requirements → Alternatives → Comparison → Architecture → Decision`

## Browse scenarios

- [Getting Started](00-Getting-Started/README.md) — architecture fundamentals, the Well-Architected Framework, and a scenario template.
- [Storage and Data Migration](01-Storage-and-Data-Migration/README.md) — storage services, hybrid file systems, and data movement.
- [Networking and Connectivity](02-Networking-and-Connectivity/README.md) — VPC connectivity, traffic inspection, and private access.
- [Compute and Applications](03-Compute-and-Applications/README.md) — serverless, containers, and application modernization.
- [Security and IAM](04-Security-and-IAM/README.md) — identity, permissions, data protection, and account controls.
- [High Availability and Disaster Recovery](05-High-Availability-and-Disaster-Recovery/README.md) — resilient workloads, failover, and recovery strategies.
- [Monitoring and Optimization](06-Monitoring-and-Optimization/README.md) — observability, queue-driven scaling, and cost controls.
- [Advanced Architecture Scenarios](07-Advanced-Architecture-Scenarios/README.md) — event-driven systems, streaming, and multi-service patterns.
- [Architecture Decision Records](08-Architecture-Decision-Records/README.md) — capture significant design decisions and their trade-offs.
- [Messaging](09-Messaging/README.md) — queues, notifications, event-driven integration, and streaming.

## How to study a scenario

1. Start with the business problem and identify the constraints.
2. Turn the constraints into explicit functional and non-functional requirements.
3. Compare viable AWS approaches, including their operational and cost trade-offs.
4. Follow the architecture diagram and verify how data and requests move through the system.
5. Review the decision, failure modes, security boundaries, and Well-Architected considerations.

Scenarios are educational examples, not deployment instructions. Confirm current AWS service behavior, quotas, pricing, and security requirements before applying a design.

## Scenario organization

Each scenario lives in its own directory and contains a `README.md` and an `architecture.png`. Scenario IDs are unique across the repository and follow an approximate beginner-to-advanced progression (#001 to #068), based on service count and architectural complexity; the topic slug identifies the scenario.

## Contributing

Use the [scenario template](00-Getting-Started/Scenario-Template.md). Explain the reasoning behind the selected design, state assumptions, compare alternatives, and include a clear diagram. Prefer links to current AWS documentation and never include credentials or real customer data.

Architecture diagrams should use current AWS Architecture Icons, show relevant account/Region/VPC boundaries, make traffic direction clear, and label important protocols or data flows. Keep colors and notation consistent and include a legend when needed.

## License

A reuse license has not been selected yet.
