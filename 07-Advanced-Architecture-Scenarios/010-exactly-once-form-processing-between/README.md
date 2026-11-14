# AWS Architecture Scenario #010
## Exactly-Once Form Processing Between Web and Worker Tiers with Amazon SQS FIFO

**Topics:** Amazon SQS FIFO, Two-Tier Architecture, Exactly-Once Processing, Decoupling, Durability
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A solutions architect is designing an application that helps users fill out and submit registration forms.

- The architecture is two-tier: a web application server tier and a worker tier.
- The application needs to process submitted forms quickly.
- The application needs to process each form exactly once.
- The solution must ensure that no data is lost.

**Business challenge:** How can submitted forms be passed from the web tier to the worker tier so that each form is processed exactly once and none is lost?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Hand off forms between the two tiers | Amazon SQS queue between the web tier and the worker tier |
| Process each form exactly once | Amazon SQS FIFO queue (exactly-once processing) |
| No data lost | Amazon SQS stores messages durably until a worker processes and deletes them |
| Process forms quickly | Workers poll the queue and process forms as they arrive |
| Decoupled tiers | The queue buffers form data between the tiers |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. Users fill out and submit registration forms in the web application server tier.
2. The web tier sends each submitted form to an Amazon SQS FIFO queue.
3. The SQS FIFO queue stores the form data durably and deduplicates messages.
4. The worker tier polls the queue and receives the form data.
5. A worker processes the form, then deletes the message from the queue.
6. Amazon CloudWatch, in the Region, monitors the queue and both tiers.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon SQS FIFO queue:** Stores and forwards form data with exactly-once processing and no lost messages.
- **Web application server tier:** Accepts the forms and sends them to the queue.
- **Worker tier:** Polls the queue and processes the forms.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Submit:** The user submits a registration form to the web tier.
- **Step 2 – Queue:** The web tier sends the form data to the SQS FIFO queue.
- **Step 3 – Store:** The queue holds the message durably and removes duplicates.
- **Step 4 – Process:** A worker receives the message and processes the form.
- **Step 5 – Delete:** The worker deletes the message once processing succeeds.
- **Step 6 – Monitor:** CloudWatch tracks queue depth and tier metrics.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon SQS FIFO | Ordered, exactly-once message processing with durable storage |
| Amazon SQS Standard | At-least-once delivery, so duplicates are possible |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon API Gateway | API front door, does not store and forward messages |
| AWS Step Functions | Workflow orchestration, not a message buffer between tiers |

---

## 6. Why We Should Not Think About the Other Options

- **API Gateway HTTP API (B):** It is a request/response front door and does not store messages, so data can be lost if the worker is unavailable.
- **SQS standard queue (C):** Standard queues deliver at least once, so a form can be delivered and processed more than once.
- **Step Functions synchronous workflow (D):** A synchronous workflow ties the tiers together and does not buffer data, so it risks losing forms and does not fit a store-and-forward need.

---

## 7. Takeaways

Remember these relationships:

- **Exactly-once processing:** SQS FIFO queue.
- **No data lost:** SQS stores messages durably until they are deleted.
- **SQS standard queue:** At-least-once delivery, so it does not meet an exactly-once requirement.
- **Decoupling two tiers:** A queue between them.
- **Two-tier + exactly once + no data loss:** SQS FIFO queue between the web tier and the worker tier.
