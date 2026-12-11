# AWS Architecture Scenario #007
## Low-Cost Data Lake with Amazon S3, AWS Glue and Amazon Athena

**Topics:** Amazon S3, AWS Glue, AWS Glue Data Catalog, Amazon Athena, Data Lake
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs a solution to store large-scale datasets from business applications, social media, internet-connected sensors and other devices.

- The data includes structured and unstructured components.
- The company must be able to run infrequent SQL queries on the stored data, for analytics.
- The solution must minimize infrastructure costs.
- The solution must need the least ongoing overhead.

**Business challenge:** How can very large, mixed data be stored cheaply and queried with SQL only when needed, without running any servers?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Store large-scale structured and unstructured data | Amazon S3 data lake |
| Data from many sources | Upload or stream the data into Amazon S3 |
| SQL queries on the stored data | Amazon Athena |
| Queries are infrequent | Pay per query with Athena, nothing runs between queries |
| Understand the structure of the data | AWS Glue crawler and AWS Glue Data Catalog |
| Minimize infrastructure costs | S3 storage with Intelligent-Tiering, no clusters or databases |
| Least ongoing overhead | Serverless, fully managed services |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon S3, AWS Glue and Amazon Athena are regional managed services.

1. Business applications, social media, sensors and other devices send their data to an Amazon S3 bucket, which is the data lake.
2. S3 stores the structured and unstructured data durably, and the S3 Intelligent-Tiering storage class keeps the storage cost low.
3. An AWS Glue crawler scans the data in the bucket.
4. The crawler creates table definitions in the AWS Glue Data Catalog.
5. The analysts run SQL queries with Amazon Athena.
6. Athena uses the Data Catalog to know the structure of the data, and queries the data directly in S3.
7. The analysts pay only for the queries they run, with no servers to manage.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3:** Durable, low-cost storage for all kinds of data.
- **AWS Glue crawler and Data Catalog:** Discover the data and keep its table definitions.
- **Amazon Athena:** Serverless SQL queries directly on the data in S3.

### How the Services Work Together

- **Step 1 – Store:** Land all the datasets in an Amazon S3 bucket.
- **Step 2 – Catalog:** Run an AWS Glue crawler to create tables in the Glue Data Catalog.
- **Step 3 – Query:** Use Amazon Athena to run SQL queries on the data in place.
- **Step 4 – Optimize:** Use S3 Intelligent-Tiering to keep the cost of rarely used data low.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Data lake storage for structured and unstructured data |
| AWS Glue crawler | Discovers the data and its schema |
| AWS Glue Data Catalog | Stores the table definitions for the data |
| Amazon Athena | Serverless SQL queries on S3, pay per query |
| Amazon Redshift | Data warehouse cluster, costs more for infrequent queries |
| Amazon EMR | Managed big data clusters, more to manage |

---

## 6. Why We Should Not Think About the Other Options

- **Amazon Redshift cluster:** It runs and costs money all the time, even when queries are infrequent, and the data must be loaded into it first.
- **Amazon RDS or Amazon Aurora:** They hold structured data only, and their instances run and cost money all the time.
- **Amazon EMR cluster:** It needs a cluster to launch, size and manage, which is more cost and more overhead.
- **Amazon DynamoDB:** It is a key-value database and is not built for SQL analytics on large datasets.

---

## 7. Takeaways

Remember these relationships:

- **Store large, mixed data cheaply:** Amazon S3 data lake.
- **Infrequent SQL queries with no servers:** Amazon Athena.
- **Schema discovery:** AWS Glue crawler and Data Catalog.
- **Lowest cost and least overhead:** Serverless services that charge only when used.
- **Always-running clusters or databases:** Cost more for infrequent queries.
