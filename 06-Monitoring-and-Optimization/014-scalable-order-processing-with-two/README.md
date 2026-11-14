# AWS Architecture Scenario #014
## Scalable Order Processing with Two Amazon SQS Queues and Queue-Based Auto Scaling

**Topics:** Amazon SQS, Amazon EC2 Auto Scaling, Amazon CloudWatch, Decoupling, Queue Depth Scaling
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company operates a food delivery service and is growing quickly.

- The order processing system has scaling problems during peak traffic hours.
- One Auto Scaling group of Amazon EC2 instances collects orders from the application.
- A second Auto Scaling group of Amazon EC2 instances fulfills the orders.
- Order collection is quick, but order fulfillment can take longer.
- Data must not be lost because of a scaling event.

**Business challenge:** How can both the collection stage and the fulfillment stage scale independently during peak hours without losing any order?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Collection and fulfillment scale separately | One Amazon SQS queue for each stage |
| No data loss during scaling | Durable message storage in Amazon SQS |
| Fast collection, slow fulfillment | A queue between the stages absorbs the difference in speed |
| Scale adequately at peak hours | Auto Scaling based on the number of messages in each queue |
| Instances take work at their own pace | EC2 instances poll their respective queues |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). The Auto Scaling groups run inside one VPC.

1. The food delivery application sends each order to the order collection queue.
2. The collection EC2 instances poll the collection queue and process the orders.
3. The collection instances send the orders to the order fulfillment queue.
4. The fulfillment EC2 instances poll the fulfillment queue and fulfill the orders.
5. Orders stay in a queue until an instance processes them, so a scaling event does not lose data.
6. Amazon CloudWatch tracks the number of messages in each queue.
7. Each Auto Scaling group scales out or in based on the number of messages in its own queue.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Two Amazon SQS queues:** One for order collection and one for order fulfillment.
- **Two EC2 Auto Scaling groups:** One for each stage, polling its own queue.
- **Scaling on the number of messages:** The size of each queue drives its Auto Scaling group.
- **Amazon CloudWatch:** Provides the queue metrics for scaling.

### How the Services Work Together

- **Step 1 – Queue:** The application sends each order to the collection queue.
- **Step 2 – Collect:** The collection instances poll the queue and pass the orders on.
- **Step 3 – Hand off:** Orders wait in the fulfillment queue.
- **Step 4 – Fulfill:** The fulfillment instances poll their queue and fulfill the orders.
- **Step 5 – Scale:** Each group scales on the number of messages in its own queue.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon SQS | Durable queue that buffers orders between stages |
| Amazon EC2 | Instances that collect and fulfill the orders |
| EC2 Auto Scaling | Adds and removes instances in each group |
| Amazon CloudWatch | Queue metrics and alarms for scaling |
| Amazon SNS | Push notifications, not a metric that drives Auto Scaling |
| Amazon VPC | Private network for the instances |

---

## 6. Why We Should Not Think About the Other Options

- **CPU monitoring + minimum capacity at peak value:** It keeps peak capacity running all the time, which is costly and does not remove the coupling between the stages. CPU is also a poor signal of queue backlog.
- **CPU alarm + SNS to create additional Auto Scaling groups:** Creating new Auto Scaling groups on demand is complex and slow, and it does not decouple the stages.
- **Two SQS queues + scaling on notifications that the queues send:** Queues do not send notifications that drive Auto Scaling. The supported approach is to scale on the number of messages with CloudWatch metrics.

---

## 7. Takeaways

Remember these relationships:

- **Stages with different speeds:** Put an Amazon SQS queue between them.
- **No data loss when instances scale:** Messages stay in the queue until processed.
- **Scale workers:** Use the number of messages in the queue, not CPU.
- **Fixed peak capacity:** Works, but costs more and does not decouple the stages.
- **Queue notifications:** Not the mechanism for scaling Auto Scaling groups.
- **Collection and fulfillment must both scale + no data loss:** Two SQS queues, polling EC2 instances, and scaling based on the number of messages in each queue.
