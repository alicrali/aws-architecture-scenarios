# AWS Architecture Scenario #018
## Ingesting Edge Device Alerts with Amazon Kinesis Data Firehose, Amazon S3 and S3 Glacier

**Topics:** Amazon Kinesis Data Firehose, Amazon S3, S3 Lifecycle, Amazon S3 Glacier, Data Ingestion
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has thousands of edge devices that together generate 1 TB of status alerts each day.

- Each alert is approximately 2 KB in size.
- The alerts must be ingested and stored for future analysis.
- The solution must be highly available, minimize costs and need no additional infrastructure to manage.
- 14 days of data must stay available for immediate analysis.
- Data older than 14 days must be archived.

**Business challenge:** How can a large stream of small alerts be ingested, stored and archived without servers to manage and at the lowest cost?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Ingest 1 TB a day of small alerts from many devices | Amazon Kinesis Data Firehose delivery stream |
| Highly available ingestion | Firehose is a managed, multi-AZ service |
| No infrastructure to manage | Fully managed, serverless services |
| Store the alerts for analysis | Amazon S3 bucket |
| 14 days available for immediate analysis | Data stays in S3 for 14 days |
| Archive data older than 14 days, at low cost | S3 Lifecycle configuration that transitions data to Amazon S3 Glacier |
| Minimize costs | S3 and Glacier storage, with no clusters or instances |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon Kinesis Data Firehose, Amazon S3 and Amazon S3 Glacier are regional managed services.

1. The edge devices send their status alerts to an Amazon Kinesis Data Firehose delivery stream.
2. Firehose batches the small alerts and delivers them to an Amazon S3 bucket.
3. The alerts stay in S3 and are available for immediate analysis for 14 days.
4. An S3 Lifecycle configuration transitions the data to Amazon S3 Glacier after 14 days.
5. The archived data stays in S3 Glacier at a low cost for future analysis.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon Kinesis Data Firehose:** Managed ingestion that scales automatically and delivers to S3.
- **Amazon S3:** Durable storage for the alerts that are less than 14 days old.
- **S3 Lifecycle configuration:** Moves older data to the archive automatically.
- **Amazon S3 Glacier:** Low-cost archive for data older than 14 days.

### How the Services Work Together

- **Step 1 – Ingest:** Create an Amazon Kinesis Data Firehose delivery stream to ingest the alerts.
- **Step 2 – Deliver:** Configure the stream to deliver the alerts to an Amazon S3 bucket.
- **Step 3 – Archive:** Set up an S3 Lifecycle configuration to transition the data to Amazon S3 Glacier after 14 days.

> **Note:** AWS has renamed Amazon Kinesis Data Firehose to Amazon Data Firehose. It works the same way, and the exam answer still uses the old name.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Kinesis Data Firehose | Managed ingestion and delivery of streaming data |
| Amazon S3 | Durable, low-cost storage for the alerts |
| S3 Lifecycle configuration | Moves data to an archive tier after a set time |
| Amazon S3 Glacier | Low-cost archive storage |
| Amazon OpenSearch Service | Search and analytics cluster, more costly and managed by the company |
| Amazon SQS | Message queue, not long-term storage or archive |
| Amazon EC2 and Elastic Load Balancing | Servers to manage, more operational overhead |

---

## 6. Why We Should Not Think About the Other Options

- **EC2 instances behind an Elastic Load Balancer, script stores alerts in S3:** The company would have to manage and patch the instances and the script, which goes against the requirement of not managing infrastructure.
- **Firehose to Amazon OpenSearch Service with manual snapshots:** An OpenSearch cluster costs more to run, needs sizing and management, and the snapshots and deletions are manual work.
- **Amazon SQS with a 14-day retention and consumers that copy old messages to S3:** SQS is a queue, not an analysis store, and the consumers must be built and managed to poll, check the age and copy the messages.

---

## 7. Takeaways

Remember these relationships:

- **Ingest streaming data with no servers to manage:** Amazon Kinesis Data Firehose.
- **Deliver streaming data to storage:** Firehose to Amazon S3.
- **Archive after a set time:** S3 Lifecycle configuration to Amazon S3 Glacier.
- **Minimize cost and operational overhead:** Serverless services, no clusters or instances.
- **OpenSearch or EC2:** More cost and more to manage.
- **SQS:** A queue to buffer messages, not an archive.
