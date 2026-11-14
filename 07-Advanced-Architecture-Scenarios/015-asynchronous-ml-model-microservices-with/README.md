# AWS Architecture Scenario #015
## Asynchronous ML Model Microservices with Amazon SQS and Amazon ECS Auto Scaling

**Topics:** Amazon SQS, Amazon ECS, ECS Auto Scaling, Machine Learning Microservices, Asynchronous Processing, Amazon S3
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is developing machine learning (ML) models on AWS as independent microservices.

- The microservices fetch approximately 1 GB of model data from Amazon S3 at startup and load it into memory.
- Users access the ML models through an asynchronous API.
- Users can send a request or a batch of requests.
- The company provides the ML models to hundreds of users.
- Usage is irregular: some models are not used for days or weeks, while others receive batches of thousands of requests at a time.

**Business challenge:** How can bursty, batch-style requests be buffered and served by memory-heavy ML services that scale up and down with demand?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Asynchronous API, requests or batches of requests | Amazon SQS queue behind the API |
| Absorb batches of thousands of requests | Amazon SQS buffers the requests until they are processed |
| Models load about 1 GB of data at startup | Long-running containers on Amazon ECS, loaded once and reused |
| Independent microservices | One ECS service per ML model |
| Irregular usage, some models idle for weeks | ECS Auto Scaling based on the size of the SQS queue |
| Scale the infrastructure with the services | Cluster capacity scales with the number of ECS services |
| Model data source | Amazon S3 |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. Users send a request or a batch of requests to the asynchronous API.
2. The API places the requests in an Amazon SQS queue.
3. The ML models run as Amazon ECS services that read from the queue.
4. At startup, each service fetches about 1 GB of model data from Amazon S3 and loads it into memory.
5. The services process the requests and delete the messages from the queue.
6. Amazon CloudWatch tracks the size of the queue, and ECS Auto Scaling adjusts both the number of services and the cluster capacity based on it.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon SQS queue:** Buffers requests and batches, so bursts do not overwhelm the models.
- **Amazon ECS services:** Run each ML model as a long-lived container that loads its model data once.
- **ECS Auto Scaling:** Scales the services and the cluster capacity based on the size of the queue.
- **Amazon S3:** Stores the model data fetched at startup.
- **Amazon CloudWatch:** Provides the queue metrics that drive scaling, plus monitoring and alerting.

### How the Services Work Together

- **Step 1 – Submit:** Users send requests to the asynchronous API.
- **Step 2 – Queue:** The requests are stored in the SQS queue.
- **Step 3 – Load:** Each ECS service loads its model data from S3 into memory at startup.
- **Step 4 – Process:** The services read from the queue and process the requests.
- **Step 5 – Scale:** Auto scaling adds or removes services and cluster capacity based on the queue size.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon SQS | Buffers asynchronous requests and batches |
| Amazon ECS | Runs the ML model microservices in containers |
| ECS Auto Scaling | Scales services and cluster capacity based on queue size |
| Amazon S3 | Stores the 1 GB of model data |
| Amazon CloudWatch | Queue metrics, scaling triggers, and monitoring |
| AWS Lambda | Short-lived functions, a poor fit for a 1 GB startup load |
| Application Load Balancer | Synchronous request routing, no buffering |

---

## 6. Why We Should Not Think About the Other Options

- **API + NLB + Lambda (A):** A Network Load Balancer cannot invoke Lambda functions, and loading 1 GB of model data on each Lambda start is costly.
- **API + ALB + ECS (B):** An ALB sends requests directly to the services with no buffer, so batches of thousands of requests can overwhelm them, and scaling on traffic is a weaker signal than queue size.
- **API + SQS + Lambda scaled by vCPUs (C):** Lambda does not scale by adding vCPUs based on queue size, and every cold start reloads the 1 GB of model data.

---

## 7. Takeaways

Remember these relationships:

- **Asynchronous requests and batches:** Amazon SQS queue.
- **Large model loaded at startup:** Long-running containers on Amazon ECS, not Lambda.
- **Bursty, irregular demand:** Scale on the size of the SQS queue.
- **Scale both layers:** ECS service count and cluster capacity.
- **Load balancers:** Route synchronous traffic and do not buffer bursts.
- **Async ML microservices + batches + irregular usage:** SQS queue plus ECS services scaled on queue size.
