# AWS Architecture Scenario #061
## Fan-Out from Amazon RDS Events with Amazon SNS, Amazon SQS and AWS Lambda

**Topics:** Amazon RDS, RDS Event Notifications, Amazon SNS, Amazon SQS, Fan-Out Pattern
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has an automobile sales website that stores its listings in a database on Amazon RDS.

- When an automobile is sold, the listing must be removed from the website.
- The data about the sale must be sent to multiple target systems.

**Business challenge:** How can one event in the database be delivered reliably to several independent target systems?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Listings stored in a database | Amazon RDS |
| React when a listing is sold | RDS event notification |
| Send the data to multiple targets | Amazon SNS topic (fan-out) |
| Each target consumes at its own pace | One Amazon SQS queue per target |
| No lost messages if a target is down | Messages stored durably in each queue |
| Update the target systems | AWS Lambda functions |
| Minimal operational overhead | Managed, serverless services |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). The RDS database runs in a VPC, and Amazon SNS, Amazon SQS and AWS Lambda are regional managed services.

1. The automobile sales website stores its listings in the Amazon RDS database.
2. When a listing is sold, an RDS event notification is generated.
3. The event is published to an Amazon SNS topic.
4. The SNS topic fans the message out to multiple Amazon SQS queues, one per target system.
5. Each queue stores its copy of the message durably.
6. An AWS Lambda function for each queue polls the messages and updates its target system.

---

## 4. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon RDS | Stores the automobile listings and emits events |
| Amazon SNS | Pub/sub topic that fans the message out |
| Amazon SQS | One durable queue per target system |
| AWS Lambda | Updates each target system from its queue |
| Amazon VPC | Private network for the database |
| Amazon SQS FIFO | Strict ordering, not required here |

---

## 5. Why We Should Not Think About the Other Options

- **Lambda triggered by the RDS update + one SQS queue:** A single queue delivers each message to only one consumer, so it cannot send the same data to multiple targets.
- **Lambda triggered by the RDS update + one SQS FIFO queue:** Same problem with one queue, and FIFO ordering is not a requirement.
- **RDS event notification + SQS queue fanned out to SNS topics:** Reversed. SNS is the service that fans out to many subscribers, and SQS cannot fan out to SNS topics.

---

## 6. Takeaways

Remember these relationships:

- **One event to many targets:** Amazon SNS topic with Amazon SQS queues as subscribers (fan-out).
- **One queue:** One consumer receives each message, so it does not fan out.
- **SNS then SQS:** SNS fans out, and SQS buffers each target's copy.
- **Process queue messages without servers:** AWS Lambda.
- **FIFO:** Only when strict order is required.
