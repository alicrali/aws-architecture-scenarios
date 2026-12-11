# AWS Architecture Scenario #066
## Near-Real-Time Clickstream Analytics with Amazon Data Firehose, Amazon S3, Amazon Athena and Amazon QuickSight

**Topics:** Amazon Data Firehose (Kinesis Data Firehose), Amazon S3, Amazon Athena, Amazon QuickSight, Streaming Analytics
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company will collect clickstream data from multiple online shopping websites in near-real time.

- The data must be available for analytics, to gain insights in a timely manner.
- The solution must be cost-effective.
- The solution must need the least ongoing overhead.

**Business challenge:** How can click events from many websites be collected continuously and analyzed soon after they happen, without servers or clusters?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Collect clickstream data from multiple websites | Amazon Data Firehose (formerly Kinesis Data Firehose) delivery stream |
| Near-real-time delivery | Firehose batches and delivers the data within about a minute |
| Store the data for analytics | Amazon S3 |
| Timely insights with SQL | Amazon Athena queries the data in S3 |
| Dashboards | Amazon QuickSight |
| Cost-effective | Pay for the data ingested, stored and queried |
| Least ongoing overhead | Serverless, fully managed services |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon Data Firehose, Amazon S3, Amazon Athena and Amazon QuickSight are regional managed services.

1. The online shopping websites send the click events to an Amazon Data Firehose delivery stream.
2. Firehose scales automatically and batches the events.
3. Firehose delivers the data to an Amazon S3 bucket in near real time.
4. Amazon Athena runs SQL queries on the data in S3.
5. Amazon QuickSight connects to Athena and shows the insights on dashboards.
6. The analysts see the new data soon after it arrives.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon Data Firehose:** Managed ingestion with automatic scaling and delivery to S3.
- **Amazon S3:** Durable, low-cost storage for the clickstream data.
- **Amazon Athena:** Serverless SQL queries on the data in S3.
- **Amazon QuickSight:** Dashboards for the insights.

### How the Services Work Together

- **Step 1 – Ingest:** Send the click events from the websites to a Firehose delivery stream.
- **Step 2 – Store:** Deliver the data to an Amazon S3 bucket.
- **Step 3 – Query:** Use Amazon Athena to query the data with SQL.
- **Step 4 – Visualize:** Use Amazon QuickSight to build dashboards on top of Athena.

> **Note:** AWS has renamed Amazon Kinesis Data Firehose to Amazon Data Firehose. It works the same way.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Data Firehose | Managed streaming ingestion and delivery |
| Amazon S3 | Storage for the clickstream data |
| Amazon Athena | Serverless SQL analytics on S3 |
| Amazon QuickSight | Dashboards and visualization |
| Amazon Kinesis Data Streams | Real-time streaming that needs shards and consumers to manage |
| Amazon Redshift | Data warehouse cluster, costs more when it runs all the time |

---

## 6. Why We Should Not Think About the Other Options

- **Kinesis Data Streams with custom consumers:** It needs shards to size and consumer code to build and run, which is more cost and more overhead.
- **Self-managed Apache Kafka on EC2:** The company would run and patch the servers, which is the highest overhead.
- **Loading the data into an Amazon Redshift cluster:** The cluster costs money all the time and needs management, more than Athena needs.
- **Batch jobs that load files into S3 every few hours:** The data would not be available in near real time.

---

## 7. Takeaways

Remember these relationships:

- **Near-real-time ingestion with no servers:** Amazon Data Firehose.
- **Deliver streaming data to storage:** Firehose to Amazon S3.
- **SQL analytics with no servers:** Amazon Athena.
- **Dashboards:** Amazon QuickSight.
- **Kinesis Data Streams:** Choose it when you need custom real-time consumers, not for least overhead.
