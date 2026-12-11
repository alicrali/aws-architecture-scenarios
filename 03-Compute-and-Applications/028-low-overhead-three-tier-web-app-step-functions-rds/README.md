# AWS Architecture Scenario #028
## Low-Overhead Three-Tier Web Application with Amazon CloudFront, AWS Step Functions and Amazon RDS Multi-AZ

**Topics:** Amazon S3, Amazon CloudFront, AWS Step Functions, AWS Fargate, Amazon RDS Multi-AZ
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs to design a cost-effective, highly available, three-tier web application on AWS.

- The application is expected to attract a large global user base.
- The web tier serves static web pages.
- The application tier consists of workflows that are long running.
- The database tier uses an Amazon RDS MySQL database.
- The preferred solution minimizes the ongoing management and operational overhead.

**Business challenge:** How can each tier be made scalable, highly available and cheap to run, when the web tier is global and the workflows run for a long time?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Static web pages for a global user base | Amazon S3 with Amazon CloudFront |
| Long-running workflows | AWS Step Functions Standard workflows (up to one year) |
| Compute for long-running steps | AWS Fargate tasks on Amazon ECS, no servers to manage |
| RDS MySQL database | Amazon RDS for MySQL |
| High availability | RDS Multi-AZ deployment, tasks spread across Availability Zones |
| Cost-effective | Pay only for the storage, requests and tasks that run |
| Minimal management overhead | Managed and serverless services |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), with Amazon CloudFront serving the global users from the edge. The application tier and the database run in a VPC that spans two Availability Zones.

1. The global users request the static web pages from Amazon CloudFront.
2. CloudFront serves the pages from its edge locations and gets them from an Amazon S3 bucket, which is the origin.
3. The web application sends workflow requests to Amazon API Gateway.
4. API Gateway starts an AWS Step Functions workflow.
5. Step Functions runs and tracks the long-running workflow, and runs each step as an AWS Fargate task in the VPC.
6. The Fargate tasks read and write data in the Amazon RDS MySQL database, on the primary instance in Availability Zone A.
7. RDS replicates the data to a standby instance in Availability Zone B, which takes over automatically if the primary fails.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3 and Amazon CloudFront (web tier):** Low-cost, global delivery of static pages.
- **Amazon API Gateway and AWS Step Functions (application tier):** Start and orchestrate the long-running workflows.
- **AWS Fargate on Amazon ECS:** Runs the workflow steps with no servers to manage.
- **Amazon RDS for MySQL Multi-AZ (database tier):** Managed, highly available database.

### How the Services Work Together

- **Step 1 – Web tier:** Host the static pages in Amazon S3 and deliver them with CloudFront.
- **Step 2 – Start:** Use API Gateway to start the workflows.
- **Step 3 – Orchestrate:** Use Step Functions to run and track the long-running workflows.
- **Step 4 – Run:** Run the steps as Fargate tasks.
- **Step 5 – Store:** Keep the data in Amazon RDS for MySQL with Multi-AZ turned on.

> **Note:** An Auto Scaling group of EC2 instances that read jobs from an Amazon SQS queue is another valid design for the application tier, but it has more to manage than Step Functions with Fargate.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Stores the static web pages |
| Amazon CloudFront | Delivers the pages to a global user base with low latency |
| AWS Step Functions | Orchestrates long-running workflows |
| AWS Fargate | Serverless compute for the workflow steps |
| Amazon API Gateway | Entry point that starts the workflows |
| Amazon RDS Multi-AZ | Managed MySQL with automatic failover |
| Amazon VPC | Private network spanning both Availability Zones |
| AWS Lambda | Serverless functions limited to 15 minutes per run |

---

## 6. Why We Should Not Think About the Other Options

- **Web servers on EC2 instances serving the static pages:** They cost more and need more management than S3 with CloudFront, and they are not global at the edge.
- **AWS Lambda for the whole long-running workflow:** A Lambda function can run for 15 minutes at most, which is too short for long workflows.
- **MySQL installed on EC2 instances:** The company would manage the patches, backups and failover, and the requirement says to use Amazon RDS.
- **Amazon RDS in a single Availability Zone:** It is not highly available, so an Availability Zone failure would take the database down.

---

## 7. Takeaways

Remember these relationships:

- **Static pages for a global audience, at low cost:** Amazon S3 with Amazon CloudFront.
- **Long-running workflows:** AWS Step Functions with Fargate, not Lambda alone.
- **Highly available RDS:** Multi-AZ deployment.
- **Minimal overhead:** Managed and serverless services across the tiers.
- **Lambda:** 15-minute limit per run.
