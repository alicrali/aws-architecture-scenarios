# AWS Architecture Scenario #009
## Real-Time Streaming Search and Visualization with Amazon Kinesis Data Streams, Amazon OpenSearch Service, and Amazon QuickSight

**Topics:** Amazon Kinesis Data Streams, Amazon OpenSearch Service, Amazon QuickSight, Streaming Data, Real-Time Search, Migration
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A finance company uses an on-premises search application to collect streaming data from various producers.

- The application provides real-time updates to search and visualization features.
- The company is planning to migrate to AWS.
- The company wants to use an AWS native solution.

**Business challenge:** How can streaming data from many producers be ingested, searched, and visualized in near real time using AWS native services?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Collect streaming data from various producers | Amazon Kinesis Data Streams |
| Real-time ingestion and processing | Amazon Kinesis Data Streams (real-time stream) |
| Search the data with real-time updates | Amazon OpenSearch Service |
| Visualizations | Amazon QuickSight |
| AWS native solution | Managed AWS services, no self-built ingestion tier |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. The data producers send streaming data to Amazon Kinesis Data Streams.
2. Kinesis Data Streams ingests and processes the data in real time.
3. The processed data is delivered to Amazon OpenSearch Service.
4. OpenSearch Service indexes the data, so users can search it with real-time updates.
5. Amazon QuickSight reads the data and creates the visualizations.
6. Amazon CloudWatch, in the Region, monitors the stream and the OpenSearch domain.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon Kinesis Data Streams:** Ingests and processes streaming data in real time from many producers.
- **Amazon OpenSearch Service:** Stores, indexes, and searches the data with near real-time updates.
- **Amazon QuickSight:** Builds visualizations and dashboards.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Produce:** The producers send streaming records to Kinesis Data Streams.
- **Step 2 – Ingest:** Kinesis Data Streams ingests and processes the records in real time.
- **Step 3 – Index:** The data is delivered to Amazon OpenSearch Service and indexed.
- **Step 4 – Search:** Users search the data in OpenSearch Service with real-time updates.
- **Step 5 – Visualize:** QuickSight creates the visualizations from the data.
- **Step 6 – Monitor:** CloudWatch tracks stream throughput, errors, and domain health.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Kinesis Data Streams | Real-time ingestion and processing of streaming data |
| Amazon OpenSearch Service | Search and analytics engine with near real-time indexing |
| Amazon QuickSight | Business intelligence and visualization |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon Athena | Query data in S3, not a real-time search engine |
| Amazon Redshift Spectrum | Query data in S3 from Redshift, a data warehouse, not real-time search |

---

## 6. Why We Should Not Think About the Other Options

- **EC2 + S3 + Athena + Managed Grafana (A):** EC2 means managing the ingestion servers, and Athena queries data in S3, so it is not a real-time search engine.
- **EMR + Redshift + Redshift Spectrum + QuickSight (B):** EMR and Redshift are batch and data-warehouse oriented, with more to manage, and are not built for real-time search.
- **EKS + DynamoDB + CloudWatch dashboards (C):** EKS adds operational overhead, DynamoDB is not a search engine, and CloudWatch dashboards are not built to search and visualize this kind of data.

---

## 7. Takeaways

Remember these relationships:

- **Streaming data from many producers:** Amazon Kinesis Data Streams.
- **Real-time search:** Amazon OpenSearch Service.
- **Visualization:** Amazon QuickSight.
- **Athena and Redshift Spectrum:** Query data at rest, so they do not fit real-time search.
- **Streaming search + visualization + AWS native:** Kinesis Data Streams, OpenSearch Service, and QuickSight.
