# AWS Architecture Scenario #008
## Decoupled, Highly Scalable Message Ingestion with Amazon SNS and Amazon SQS Fan-Out

**Topics:** Amazon SNS, Amazon SQS, Fan-Out Pattern, Decoupling, Scalability
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has an application that ingests incoming messages.

- Dozens of other applications and microservices consume these messages quickly.
- The number of messages varies drastically and sometimes spikes to 100,000 per second.
- The company wants to decouple the solution and increase scalability.

**Business challenge:** How can one stream of messages reach dozens of independent consumers, during sudden spikes, without the producer and the consumers depending on each other?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Ingest messages and share them with many consumers | Amazon SNS topic that publishes to multiple subscribers |
| Decouple producer and consumers | Amazon SQS queue between the topic and each consumer |
| Each consumer gets every message | SNS fan-out to one SQS queue per consumer |
| Sudden spikes up to 100,000 messages per second | Managed, elastic scaling of Amazon SNS and Amazon SQS |
| Consumers process at their own speed | Queues buffer messages until each consumer polls them |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. The message ingestion application publishes every incoming message to an Amazon SNS topic.
2. The SNS topic fans out each message to multiple Amazon SQS queues that are subscribed to it.
3. Each consumer application or microservice has its own SQS queue.
4. Each consumer polls its own queue and processes messages at its own pace.
5. If a consumer is slow or fails, its queue keeps the messages, and the other consumers are not affected.
6. A sudden spike is absorbed by SNS and the queues, with no servers to resize.
7. Amazon CloudWatch monitors the topic and the queues.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon SNS topic:** Receives each message once and distributes it to every subscriber.
- **Multiple Amazon SQS queues:** One queue per consumer, subscribed to the topic.
- **Consumer applications and microservices:** Read and process messages from their own queue.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Publish:** The ingestion application publishes messages to the SNS topic.
- **Step 2 – Subscribe:** Each consumer's SQS queue is subscribed to the topic.
- **Step 3 – Fan out:** SNS delivers a copy of every message to every queue.
- **Step 4 – Buffer:** Each queue stores messages until its consumer is ready.
- **Step 5 – Consume:** Each consumer polls its queue and processes the messages independently.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon SNS | Publish/subscribe topic that fans messages out to many subscribers |
| Amazon SQS | Durable queue that buffers messages for each consumer |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon Kinesis Data Streams | Streaming alternative that needs shard capacity planning |
| Amazon Kinesis Data Analytics | Analyzes streaming data, not a message store for consumers |
| Amazon EC2 Auto Scaling | Scales servers, does not decouple consumers |
| Amazon DynamoDB | Database, not a message distribution layer |

---

## 6. Why We Should Not Think About the Other Options

- **Persist messages to Kinesis Data Analytics:** It is a service for analyzing streaming data with SQL or Apache Flink, not a place to persist messages for consumers to read.
- **Ingestion application on EC2 Auto Scaling based on CPU:** It scales the producer only. The consumers stay tightly coupled to the application, and CPU scaling reacts too slowly to sudden spikes.
- **Kinesis Data Streams with a single shard + Lambda + DynamoDB:** One shard handles about 1 MB or 1,000 records per second of writes, far below 100,000 messages per second. The extra Lambda and DynamoDB steps also add complexity and make consumers read from a database.

---

## 7. Takeaways

Remember these relationships:

- **Decoupling with many consumers:** SNS topic plus SQS queues.
- **Fan-out pattern:** One SNS topic delivers a copy of each message to multiple SQS queues.
- **Spikes in traffic:** Managed services such as SNS and SQS scale without capacity planning.
- **Kinesis Data Streams:** Scales with shards, and a single shard is a hard limit.
- **Kinesis Data Analytics:** For analyzing streams, not for message delivery.
- **Scaling the producer on EC2:** Does not decouple the consumers.
- **Dozens of consumers + sudden spikes + decoupling:** Amazon SNS with multiple Amazon SQS subscriptions.
