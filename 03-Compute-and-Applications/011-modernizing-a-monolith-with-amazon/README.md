# AWS Architecture Scenario #011
## Modernizing a Monolith with Amazon ECS on AWS Fargate, Amazon RDS Multi-AZ, and Amazon S3

**Topics:** Amazon ECS, AWS Fargate, Amazon RDS Multi-AZ, Amazon S3, Containers, Modular Architecture
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A global ecommerce company uses a monolithic architecture.

- The company needs a solution to manage the increasing volume of product data.
- The solution must be scalable and have a modular service architecture.
- The company needs to maintain its structured database schemas.
- The company also needs a storage solution to store product data and product images.
- The solution must have the LEAST operational overhead.

**Business challenge:** How can a monolithic ecommerce application be modernized into scalable, modular services while keeping its relational schemas and storing product images, without managing servers?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Modular service architecture | Containerized services on Amazon ECS |
| Scalable, with no servers to manage | AWS Fargate (serverless compute for containers) |
| Maintain structured database schemas | Amazon RDS (relational database) |
| Highly available product data | Amazon RDS Multi-AZ deployment |
| Store product images | Amazon S3 (object storage) |
| Distribute web traffic | Application Load Balancer |
| Minimal operational overhead | Managed services: ECS on Fargate, RDS, S3 |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. Customers send web requests to an Application Load Balancer.
2. The load balancer routes the traffic to containerized services running on Amazon ECS with AWS Fargate.
3. The services read and write structured product data in Amazon RDS, deployed Multi-AZ.
4. The services store and retrieve product images in an Amazon S3 bucket.
5. Amazon CloudWatch, in the Region, monitors the services, the database, and the bucket.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon ECS with AWS Fargate:** Runs the containerized, modular services with no servers to manage.
- **Application Load Balancer:** Distributes web traffic across the services.
- **Amazon RDS Multi-AZ:** Stores structured product data and keeps the existing schemas, with a standby for availability.
- **Amazon S3:** Stores product images with virtually unlimited scale.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Request:** Customers send requests to the Application Load Balancer.
- **Step 2 – Route:** The load balancer sends traffic to the Fargate tasks.
- **Step 3 – Process:** The containerized services run the application logic.
- **Step 4 – Store data:** Product data goes to Amazon RDS Multi-AZ.
- **Step 5 – Store images:** Product images go to Amazon S3.
- **Step 6 – Monitor:** CloudWatch tracks service, database, and storage metrics.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon ECS | Container orchestration |
| AWS Fargate | Serverless compute for containers |
| Amazon RDS Multi-AZ | Managed relational database with a standby for availability |
| Amazon S3 | Object storage for product images |
| Application Load Balancer | Web traffic distribution |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon DynamoDB | NoSQL, does not keep structured relational schemas |
| Amazon S3 Glacier Deep Archive | Archive storage, too slow for images that are served |

---

## 6. Why We Should Not Think About the Other Options

- **EC2 Auto Scaling + RDS for data and images (A):** EC2 instances must be managed, and RDS is not the right place to store images.
- **Lambda + DynamoDB + SNS (B):** Running the existing monolith in Lambda is not a fit, and DynamoDB does not maintain the structured database schemas.
- **EKS on EC2 + Aurora + Step Functions + Glacier Deep Archive (C):** EKS on EC2 means managing the cluster and instances, and Glacier Deep Archive is archive storage, so images cannot be retrieved quickly.

---

## 7. Takeaways

Remember these relationships:

- **Modular services with minimal overhead:** Amazon ECS on AWS Fargate.
- **Maintain structured schemas:** Amazon RDS, a relational database.
- **High availability for the database:** RDS Multi-AZ.
- **Product images:** Amazon S3, not a database and not Glacier Deep Archive.
- **Monolith to modular + structured schemas + low overhead:** ECS on Fargate, RDS Multi-AZ, and S3.
