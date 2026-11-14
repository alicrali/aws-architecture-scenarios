# AWS Architecture Scenario #019
## Real-Time Transaction Streaming with Amazon Kinesis Data Streams, AWS Lambda and Amazon DynamoDB

**Topics:** Amazon Kinesis Data Streams, AWS Lambda, Amazon DynamoDB, Streaming Data, Data Sanitization
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company runs an online marketplace web application on AWS.

- The application serves hundreds of thousands of users during peak hours.
- The company needs a scalable, near-real-time solution to share the details of millions of financial transactions with several other internal applications.
- The transactions must also be processed to remove sensitive data.
- The sanitized transactions must be stored in a document database for low-latency retrieval.

**Business challenge:** How can millions of transactions be shared with many applications in near real time, while the stored copy has the sensitive data removed?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Scalable, near-real-time ingestion of millions of transactions | Amazon Kinesis Data Streams |
| Share the data with several internal applications | Multiple consumers read from the same data stream |
| Remove sensitive data from every transaction | AWS Lambda function integrated with the stream |
| Document database with low-latency retrieval | Amazon DynamoDB |
| Scale with peak hours | Kinesis, Lambda and DynamoDB scale automatically |
| Minimal operational overhead | Managed, serverless services |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon Kinesis Data Streams, AWS Lambda and Amazon DynamoDB are regional managed services.

1. The online marketplace web application streams each transaction into an Amazon Kinesis data stream.
2. The stream makes the transactions available in near real time to every consumer.
3. An AWS Lambda function, integrated with the stream, reads the transactions.
4. Lambda removes the sensitive data from every transaction.
5. Lambda stores the sanitized transactions in Amazon DynamoDB, for low-latency retrieval.
6. The other internal applications consume the transactions directly from the Kinesis data stream.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon Kinesis Data Streams:** Ingests the transactions and shares them with several consumers in near real time.
- **AWS Lambda:** Removes the sensitive data from every transaction.
- **Amazon DynamoDB:** Document database for low-latency retrieval of the sanitized data.

### How the Services Work Together

- **Step 1 – Stream:** Stream the transactions into Amazon Kinesis Data Streams.
- **Step 2 – Sanitize:** Use the AWS Lambda integration to remove the sensitive data from every transaction.
- **Step 3 – Store:** Store the sanitized transactions in Amazon DynamoDB.
- **Step 4 – Share:** The other applications consume the transactions off the Kinesis data stream.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Kinesis Data Streams | Real-time streaming ingestion with multiple consumers |
| AWS Lambda | Processes each record and removes the sensitive data |
| Amazon DynamoDB | Low-latency document and key-value database |
| Amazon Kinesis Data Firehose | Delivery to storage, not for several real-time consumers |
| DynamoDB Streams | Change feed of one table, not a place to sanitize data |
| Amazon S3 | Object storage, not near-real-time sharing |

---

## 6. Why We Should Not Think About the Other Options

- **DynamoDB with a rule to remove sensitive data on write, DynamoDB Streams to share:** DynamoDB has no rule feature that removes data on write, so the sensitive data would be stored and then shared through the stream.
- **Kinesis Data Firehose to DynamoDB and S3, others read from S3:** Firehose does not deliver to DynamoDB, and reading from S3 files is not near real time.
- **Batched files in S3, Lambda processes each file, others read the files:** Batch files add delay, so it is not near real time, and the sensitive data sits in S3 before it is removed.

---

## 7. Takeaways

Remember these relationships:

- **Near-real-time streaming shared with several applications:** Amazon Kinesis Data Streams.
- **Process each record in a stream:** AWS Lambda integration.
- **Document database with low-latency retrieval:** Amazon DynamoDB.
- **Kinesis Data Firehose:** Delivers to destinations such as S3, not several real-time consumers.
- **Batch files in S3:** Not near real time.
