# AWS Architecture Scenario #011
## Modernizing a Multi-Tier Application with Amazon API Gateway, AWS Lambda and Amazon SQS

**Topics:** Amazon API Gateway, AWS Lambda, Amazon SQS, Serverless, Loose Coupling, Application Modernization
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company wants to move a multi-tiered application from on premises to the AWS Cloud to improve its performance.

- The application tiers communicate with each other through RESTful services.
- Transactions are dropped when one tier becomes overloaded.
- The solution must resolve these issues and modernize the application.
- The solution must be the most operationally efficient.

**Business challenge:** How can tiers that call each other directly stop dropping transactions under load, with the least operational effort?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Receive RESTful requests | Amazon API Gateway |
| Application layer without servers to manage | AWS Lambda functions |
| Stop dropped transactions when a tier is overloaded | Amazon SQS queue buffering the messages |
| Loose coupling between tiers | SQS as the communication layer between services |
| Scale automatically | API Gateway and Lambda scale with demand |
| Modernize with minimal operations | Fully managed, serverless services |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. Clients send RESTful requests to Amazon API Gateway.
2. API Gateway directs each transaction to an AWS Lambda function in the application layer.
3. The first Lambda function sends work for the next tier to an Amazon SQS queue instead of calling it directly.
4. The SQS queue holds the messages until the next tier is ready.
5. A second Lambda function reads from the queue and processes the work at its own pace.
6. Amazon CloudWatch, in the Region, monitors the API, the functions, and the queue.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon API Gateway:** Fully managed entry point for the RESTful requests.
- **AWS Lambda:** Runs the application layer with no servers to manage and scales automatically.
- **Amazon SQS:** Sits between the services so an overloaded tier no longer drops transactions.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Receive:** API Gateway accepts the RESTful request.
- **Step 2 – Process:** A Lambda function handles the transaction.
- **Step 3 – Buffer:** The function places the next step in an SQS queue.
- **Step 4 – Consume:** Another Lambda function reads the queue as capacity allows.
- **Step 5 – Monitor:** CloudWatch tracks errors, throttles, and queue depth.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon API Gateway | Managed entry point for RESTful requests |
| AWS Lambda | Serverless application layer |
| Amazon SQS | Buffer that decouples the tiers |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon EC2 Auto Scaling | Scales servers, but you still manage them |
| Amazon SNS | Pub/sub notifications, not a queue |

---

## 6. Why We Should Not Think About the Other Options

- **Larger EC2 instances sized to peak:** Still tightly coupled and over-provisioned, and an overloaded tier can still drop transactions. It does not modernize the application.
- **SNS between EC2 servers, scaling on the SNS queue length:** SNS is not a queue, so it has no queue length to monitor, and the servers must still be managed.
- **SQS between EC2 servers in an Auto Scaling group:** Decouples the tiers, but scaling up only after failures are detected is reactive, and managing EC2 is more operational work than serverless.

---

## 7. Takeaways

Remember these relationships:

- **Dropped transactions between tiers:** Put an SQS queue between them.
- **Most operationally efficient modernization:** API Gateway, Lambda, and SQS (serverless).
- **SNS:** Has no queue length, so it cannot be scaled on that metric.
- **Bigger instances:** Do not fix tight coupling.
- **EC2 with Auto Scaling:** Works, but it is not the least operational effort.
- **RESTful tiers dropping transactions + least overhead:** API Gateway, Lambda, and SQS.
