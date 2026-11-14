# AWS Architecture Scenario #007
## Ordered Event Processing with Amazon SQS FIFO and AWS Lambda

**Topics:** Amazon SQS FIFO, AWS Lambda, Message Ordering, Event Processing, Serverless
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has a service that produces event data.

- The company wants to process the event data on AWS as it is received.
- The data is written in a specific order, and that order must be maintained throughout processing.
- The solution must minimize operational overhead.

**Business challenge:** How can event data be processed in the exact order it was written, without managing servers or custom ordering logic?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Process events as they are received | AWS Lambda triggered by the queue |
| Order must be maintained | Amazon SQS FIFO queue (first-in, first-out) |
| Reliable message holding | Amazon SQS stores messages until processed |
| Minimal operational overhead | Fully managed, serverless services (SQS + Lambda) |
| No servers to manage | Lambda scales and runs code without provisioning |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. The service that produces event data (Event Producer) sends each event to an Amazon SQS FIFO queue, in the order the events are written.
2. The SQS FIFO queue holds the messages and preserves their order (within a message group).
3. AWS Lambda polls the queue through an event source mapping.
4. The Lambda function receives the messages in order and processes them.
5. Processed messages are deleted from the queue.
6. Amazon CloudWatch, in the Region, monitors the queue and the Lambda function.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon SQS FIFO queue:** Holds the messages and guarantees first-in, first-out ordering.
- **AWS Lambda:** Processes the messages from the queue with no servers to manage.
- **Event source mapping:** Connects the queue to the function and polls it automatically.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Produce:** The event-producing service sends each event to the SQS FIFO queue.
- **Step 2 – Queue:** The FIFO queue stores the messages and keeps them in order.
- **Step 3 – Trigger:** Lambda is configured to process messages from the queue.
- **Step 4 – Process:** The function handles the messages in the order they were written.
- **Step 5 – Monitor:** CloudWatch tracks queue depth, errors, and function metrics.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon SQS FIFO | Holds messages and preserves their order |
| AWS Lambda | Serverless processing of messages |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon SQS Standard | Best-effort ordering, so not suitable here |
| Amazon SNS | Pub/sub fan-out, not ordered message holding |

---

## 6. Why We Should Not Think About the Other Options

- **SNS topic + Lambda subscriber:** SNS standard topics do not guarantee message order, and there is no queue to hold the messages.
- **SQS standard queue + Lambda:** Standard queues provide best-effort ordering only, and messages can be delivered out of order or more than once.
- **SNS topic + SQS queue subscriber:** A standard SNS topic and a standard queue do not keep the order, and the extra service adds complexity for no gain.

---

## 7. Takeaways

Remember these relationships:

- **Order must be maintained:** SQS FIFO queue.
- **Minimal operational overhead:** Managed, serverless services such as SQS and Lambda.
- **SQS standard queue:** Best-effort ordering, so it does not meet an ordering requirement.
- **SNS:** Used for fan-out notifications, not for ordered processing.
- **Ordered events + low overhead:** SQS FIFO queue plus a Lambda function.
