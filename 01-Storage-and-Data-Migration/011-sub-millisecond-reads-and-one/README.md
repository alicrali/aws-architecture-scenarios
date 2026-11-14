# AWS Architecture Scenario #011
## Sub-Millisecond Reads and One-Time Historical Queries for a Multiplayer Game with Amazon DynamoDB, DAX, Amazon S3 and Amazon Athena

**Topics:** Amazon DynamoDB, DynamoDB Accelerator (DAX), Amazon S3, Amazon Athena, DynamoDB Export to S3
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company hosts a multiplayer gaming application on AWS.

- The application must read data with sub-millisecond latency.
- The company also wants to run one-time queries on historical data.
- The solution must have the least operational overhead.

**Business challenge:** How can the company serve frequently accessed game data in microseconds and still analyze historical data on demand, without building pipelines or running servers?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Sub-millisecond read latency | Amazon DynamoDB with DynamoDB Accelerator (DAX), an in-memory cache |
| Frequently accessed game data | DynamoDB table, with DAX serving cached reads |
| Query historical data once in a while | Export DynamoDB data to Amazon S3 and query it with Amazon Athena |
| No custom pipelines or scripts | DynamoDB table export is a managed feature |
| No servers to manage for queries | Athena is serverless and charges per query |
| Least operational overhead | Fully managed, serverless services |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in one AWS Region.

1. Players use the multiplayer game application.
2. The application reads frequently accessed data through DynamoDB Accelerator (DAX).
3. DAX returns cached items in microseconds and fetches items from DynamoDB on a cache miss.
4. Game data is stored in an Amazon DynamoDB table.
5. DynamoDB table export writes the data to an Amazon S3 bucket, with no custom code.
6. Analysts run one-time SQL queries on the exported data with Amazon Athena.
7. Athena reads the data directly from Amazon S3.
---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon DynamoDB with DAX:** Single-digit millisecond reads from DynamoDB, and microsecond reads from the DAX cache.
- **DynamoDB table export to Amazon S3:** Managed export of table data, with no impact on table performance and no custom script.
- **Amazon Athena:** Serverless SQL queries directly on the data in Amazon S3.

### How the Services Work Together

- **Step 1 – Store:** Keep game data in an Amazon DynamoDB table.
- **Step 2 – Accelerate:** Put a DAX cluster in front of the table for frequently accessed reads.
- **Step 3 – Export:** Use DynamoDB table export to send the data to an Amazon S3 bucket.
- **Step 4 – Query:** Run one-time queries on the exported data in S3 by using Amazon Athena.

---

## 5. Design Details

| Topic | Decision |
|---|---|
| Operational database | Amazon DynamoDB |
| Read acceleration | DAX in-memory cache (microsecond reads) |
| Historical data store | Amazon S3 |
| Moving data to S3 | DynamoDB table export (managed) |
| Ad hoc analytics | Amazon Athena (serverless, pay per query) |

---

## 6. Why We Should Not Think About these Options

- **A. RDS for frequent data + periodic custom script to export to S3:** RDS cannot deliver sub-millisecond reads, and a custom export script is code to write, run and maintain.
- **B. Store everything directly in S3 + Lifecycle to Glacier Deep Archive + Athena:** S3 does not provide sub-millisecond reads for a game. Data in S3 Glacier Deep Archive cannot be queried by Athena until it is restored, which makes one-time queries slow and awkward.
- **D. DynamoDB + Kinesis Data Streams + Kinesis Data Firehose + S3:** There is no sub-millisecond read solution, since DAX is missing. Streaming adds several services to configure and manage, which is more operational overhead than a managed table export.

---

## 7. Takeaways

Remember these relationships:

- **Sub-millisecond (microsecond) reads from DynamoDB:** DynamoDB Accelerator (DAX).
- **One-time or ad hoc SQL queries on data in S3:** Amazon Athena.
- **Move DynamoDB data to S3 with the least effort:** DynamoDB table export to S3.
- **RDS:** Not built for sub-millisecond reads at this scale.
- **Kinesis Data Streams + Firehose:** Works for streaming, but adds services to manage when a managed export is enough.
- **Answer to remember:** Option C – DynamoDB with DAX, table export to S3, Athena for queries.
