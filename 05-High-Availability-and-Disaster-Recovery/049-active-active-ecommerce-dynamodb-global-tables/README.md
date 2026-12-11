# AWS Architecture Scenario #049
## Active-Active E-Commerce Database Tier with Amazon DynamoDB Global Tables

**Topics:** Amazon DynamoDB, Global Tables, Active-Active, On-Demand Capacity, NoSQL, Serverless
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

Design the database tier for an e-commerce application deployed on AWS.

- The application is deployed in US-East-1 in the US and in EU-West-1 in Europe, in an active-active configuration.
- The database must provide consistent single-digit millisecond latency at any scale.
- A write to one Region's application must be replicated to the other Region in less than one second.
- Both deployments must support reads and writes to and from the database.
- The company does not want to manage the database.
- The database must provide a flexible schema, because the development team is unsure how the data will take shape as the application grows in popularity.
- The database must scale with the increased load without downtime.

**Business challenge:** How can two Regions both read and write the same data with very low latency, with no database to manage and no schema to fix in advance?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Active-active in US-East-1 and EU-West-1 | DynamoDB global tables with a replica table in each Region |
| Reads and writes in both Regions | Global tables are multi-active, so each replica accepts writes |
| Replication in under one second | Global tables replicate changes between Regions, typically in about a second or less |
| Consistent single-digit millisecond latency at any scale | Amazon DynamoDB |
| No database to manage | DynamoDB is fully managed and serverless |
| Flexible schema | DynamoDB is NoSQL, and only the key attributes are fixed |
| Scale with load without downtime | On-demand capacity mode scales automatically |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture spans two AWS Regions (us-east-1 and eu-west-1) in the AWS Cloud.

1. Customers in the US reach the e-commerce application in US-East-1.
2. Customers in Europe reach the e-commerce application in EU-West-1.
3. Each application reads and writes the DynamoDB table in its own Region, with single-digit millisecond latency.
4. The two tables are replicas in one DynamoDB global table.
5. DynamoDB replicates every write from each Region to the other, typically in about a second or less.
6. Each table uses on-demand capacity mode, so it scales up and down with the load and with no downtime.
7. Amazon CloudWatch, in each Region, monitors the tables and the replication latency.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon DynamoDB:** Fully managed NoSQL database with single-digit millisecond latency at any scale and a flexible schema.
- **DynamoDB global tables:** Multi-Region, multi-active replication, so both Regions can read and write.
- **On-demand capacity mode:** Scales automatically with the load, which suits a data shape and traffic that are hard to predict.
- **Amazon CloudWatch:** Monitoring and alerting, including the replication latency.

### How the Services Work Together

- **Step 1 – Create:** Create a DynamoDB table in US-East-1.
- **Step 2 – Add a replica:** Add EU-West-1 as a replica Region to make it a global table.
- **Step 3 – Capacity:** Use on-demand capacity mode.
- **Step 4 – Read and write:** Each Region's application reads and writes its local replica.
- **Step 5 – Replicate:** DynamoDB copies each write to the other Region automatically.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon DynamoDB | Managed, serverless NoSQL database with consistent low latency |
| DynamoDB global tables | Multi-Region, multi-active replication |
| On-demand capacity mode | Automatic scaling with no capacity planning |
| Amazon Aurora Global Database | Relational, with writes in one primary Region only |
| Amazon RDS | Relational and managed, with a fixed schema and capacity to plan |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **Aurora Global Database:** Relational with a fixed schema, and only the primary Region accepts writes, so it is not active-active, and it does not give a flexible schema.
- **RDS with cross-Region read replicas:** A replica is read-only, so the second Region could not write, and the company would have to manage the instances and the schema.
- **DynamoDB in each Region with custom replication code:** Needs custom code to build and run, which global tables already provide, and it goes against the wish not to manage the database.
- **A self-managed NoSQL database on EC2:** Gives a flexible schema, but the company would have to manage and scale it, which it does not want.

---

## 7. Takeaways

Remember these relationships:

- **Active-active across Regions with reads and writes everywhere:** DynamoDB global tables.
- **Single-digit millisecond latency at any scale:** Amazon DynamoDB.
- **Flexible schema with no database to manage:** DynamoDB, a managed NoSQL service.
- **Unpredictable load and no downtime when scaling:** On-demand capacity mode.
- **Aurora Global Database:** One writer Region, so it is not active-active.
- **Active-active e-commerce + flexible schema + no management:** DynamoDB global tables with on-demand capacity.
