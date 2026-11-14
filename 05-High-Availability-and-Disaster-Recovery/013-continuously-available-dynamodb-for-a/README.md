# AWS Architecture Scenario #013
## Continuously Available DynamoDB for a Gaming Platform with Global Tables, Provisioned Capacity and Auto Scaling

**Topics:** Amazon DynamoDB, Global Tables, Multi-Region Replication, Provisioned Capacity, Auto Scaling
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

An online gaming company is moving its user data storage to Amazon DynamoDB to support a growing user base.

- The DynamoDB tables contain user profiles, achievements, and in-game transactions.
- The architecture must be robust, continuously available, and resilient.
- The gaming experience must stay seamless for users.
- The solution must be the most cost-effective one.

**Business challenge:** How can the company keep its DynamoDB data available across Regional failures while controlling cost for a workload that is large and steady?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Continuous availability | Tables in multiple AWS Regions |
| Resilience to a Regional failure | DynamoDB global tables with automatic multi-Region replication |
| No custom replication code | Fully managed replication by global tables |
| Growing user base | DynamoDB auto scaling for read and write capacity |
| Most cost-effective | Provisioned capacity mode with auto scaling |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, across two Regions (us-east-1 and eu-west-1).

1. The gaming application sends reads and writes to the DynamoDB replica table in a nearby Region.
2. Each Region has its own replica table that is part of one DynamoDB global table.
3. DynamoDB replicates changes between the Regions automatically.
4. Each replica table uses provisioned capacity mode.
5. Auto scaling adjusts the read and write capacity of each replica table to the load.
6. If one Region becomes unavailable, the players continue to use the replica in the other Region.
7. Amazon CloudWatch metrics drive the auto scaling.

---

## 4. Recommended AWS Solution

The architecture uses:

- **DynamoDB global tables:** Managed multi-Region, multi-active replication.
- **Tables in multiple Regions:** A replica table in each Region for availability and resilience.
- **Provisioned capacity mode:** Lower cost than on-demand for a steady and predictable workload.
- **DynamoDB auto scaling:** Adjusts provisioned capacity as the load changes.

### How the Services Work Together

- **Step 1 – Create:** Create the DynamoDB table in one Region.
- **Step 2 – Replicate:** Add replica Regions so the table becomes a global table.
- **Step 3 – Provision:** Use provisioned capacity mode on each replica.
- **Step 4 – Scale:** Enable auto scaling to follow the load.
- **Step 5 – Fail over:** If a Region fails, players use the replica in another Region.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon DynamoDB | Scalable NoSQL database for the user data |
| DynamoDB global tables | Automatic multi-Region replication and multi-active access |
| Provisioned capacity mode | Cost-effective capacity for predictable workloads |
| DynamoDB auto scaling | Adjusts the provisioned capacity automatically |
| DynamoDB Accelerator (DAX) | In-memory cache for reads, not multi-Region availability |
| DynamoDB Streams | Change log of a table, the basis of replication but not a replication solution on its own |
| Amazon CloudWatch | Monitoring and metrics for scaling |

---

## 6. Why We Should Not Think About the Other Options

- **Single Region + on-demand capacity + global tables:** The wording says single Region for the tables while also using global tables, which is contradictory. On-demand capacity also costs more than provisioned capacity with auto scaling for a steady workload.
- **DAX + single Region + manual Cross-Region Replication:** DAX only speeds up reads, and a single Region is not resilient to a Regional failure. Manual replication adds operational work and risk compared with managed global tables.
- **Tables in multiple Regions + on-demand + DynamoDB Streams replication:** Building replication yourself with Streams is more work and less reliable than global tables. On-demand capacity also costs more for a steady workload.

---

## 7. Takeaways

Remember these relationships:

- **Multi-Region DynamoDB availability:** Global tables.
- **Manual replication with Streams:** More operational work than managed global tables.
- **DAX:** Read caching, not resilience across Regions.
- **Steady, predictable workload:** Provisioned capacity with auto scaling is cheaper than on-demand.
- **Unpredictable or spiky workload:** On-demand capacity.
- **Continuous availability + resilience + lowest cost on DynamoDB:** Global tables, multiple Regions, provisioned capacity, and auto scaling.
