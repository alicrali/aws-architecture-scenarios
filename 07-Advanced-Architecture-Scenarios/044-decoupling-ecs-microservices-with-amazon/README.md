# AWS Architecture Scenario #044
## Decoupling ECS Microservices with Amazon SQS

**Topics:** Amazon ECS, Amazon SQS, Microservices, Decoupling, Asynchronous Messaging
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has a legacy data processing application that runs on Amazon EC2 instances.

- The application uses a monolithic architecture.
- Data is processed sequentially, and the order of results does not matter.
- The only way to scale is to increase the size of the instances.
- The developers are rewriting the application as microservices on Amazon ECS.

**Business challenge:** How should the new microservices communicate so that producers and consumers can scale independently and no data is lost?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Microservices architecture | Amazon ECS services for producers and consumers |
| Scale without bigger instances | Scale the number of ECS tasks horizontally |
| Order of results does not matter | Amazon SQS standard queue |
| Producers and consumers independent | Queue between them (loose coupling) |
| No data loss when consumers are busy | Messages stored durably in the queue |
| Same-Region low latency | Everything in one AWS Region |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). The ECS services run inside one VPC that spans two Availability Zones, and Amazon SQS is a regional managed service.

1. The incoming data (Data Sources) reaches the data producers, an Amazon ECS service in Availability Zone A.
2. The producers send each data item as a message to an Amazon SQS queue.
3. The queue stores the messages durably and acts as a buffer between the microservices.
4. The data consumers, an Amazon ECS service in Availability Zone B, poll the queue and receive messages.
5. Each consumer processes its message and deletes it from the queue.
6. When demand grows, more consumer tasks are added and process messages in parallel.
7. Amazon CloudWatch, in the Region, monitors the queue (for example, queue depth).

---

## 4. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon ECS | Runs the producer and consumer microservices |
| Amazon SQS | Message queue between the microservices |
| Amazon VPC | Private network spanning both Availability Zones |
| Availability Zones | Fault isolation inside a Region |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon SNS | Pub/sub fan-out, not a work queue |
| Amazon DynamoDB Streams | Change data capture, not messaging |

---

## 5. Why We Should Not Think About the Other Options

- **Amazon SNS topic:** SNS pushes every message to all subscribers (fan-out) and does not hold messages for consumers to pull, so it does not distribute work between consumers.
- **AWS Lambda function to pass messages:** Producers call the function directly, so the services stay tightly coupled, and Lambda is not a message store or a queue.
- **DynamoDB table with DynamoDB Streams:** It is a data store with change capture, not a messaging service, so it adds complexity and cost for something SQS does natively.

---

## 6. Takeaways

Remember these relationships:

- **Decoupling microservices:** Amazon SQS queue between producers and consumers.
- **Order does not matter:** SQS standard queue, FIFO is not needed.
- **Scaling the workload:** Add more consumer tasks, not bigger instances.
- **SNS:** Fan-out to many subscribers, not a work queue.
- **Lambda or DynamoDB Streams as messaging:** Wrong tool, tight coupling and extra complexity.
- **ECS microservices + asynchronous processing:** Producers, SQS queue and consumers.
