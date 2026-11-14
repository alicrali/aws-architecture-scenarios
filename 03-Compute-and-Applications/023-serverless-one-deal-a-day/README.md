# AWS Architecture Scenario #023
## Serverless One-Deal-a-Day Website with Amazon S3, Amazon CloudFront, API Gateway, AWS Lambda and Amazon DynamoDB

**Topics:** Amazon S3, Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon DynamoDB
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

An ecommerce company wants to launch a one-deal-a-day website on AWS.

- Each day features exactly one product on sale for 24 hours.
- The website must handle millions of requests each hour.
- It must respond with millisecond latency during peak hours.
- The solution must need the least operational overhead.

**Business challenge:** How can a website absorb huge, spiky traffic with very low latency, without servers or clusters to manage?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Host the website content | Amazon S3 bucket for the static content |
| Millisecond latency for millions of requests | Amazon CloudFront edge caching |
| Backend logic for the deal and the orders | Amazon API Gateway with AWS Lambda functions |
| Millisecond data access at any scale | Amazon DynamoDB |
| Handle peaks automatically | All the services scale automatically |
| Least operational overhead | Fully managed, serverless services |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), with Amazon CloudFront serving users from the edge. Amazon S3, Amazon CloudFront, Amazon API Gateway, AWS Lambda and Amazon DynamoDB are all managed services.

1. The shoppers send their requests to an Amazon CloudFront distribution.
2. CloudFront serves the website's static content from its edge locations, which gives millisecond latency.
3. For content that is not cached, CloudFront gets it from the Amazon S3 bucket, which is the origin.
4. The website calls the backend APIs through Amazon API Gateway.
5. API Gateway invokes AWS Lambda functions that run the backend logic.
6. The Lambda functions read and write the deal and order data in Amazon DynamoDB.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3:** Hosts the static content of the website.
- **Amazon CloudFront:** Caches the content at the edge for low latency at any scale.
- **Amazon API Gateway and AWS Lambda:** Serverless backend APIs that scale automatically.
- **Amazon DynamoDB:** Database with millisecond latency at any scale.

### How the Services Work Together

- **Step 1 – Host:** Use an Amazon S3 bucket to host the website's static content.
- **Step 2 – Deliver:** Deploy an Amazon CloudFront distribution with the S3 bucket as the origin.
- **Step 3 – API:** Use Amazon API Gateway and AWS Lambda functions for the backend APIs.
- **Step 4 – Store:** Store the data in Amazon DynamoDB.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Static website content |
| Amazon CloudFront | Edge caching and low-latency delivery |
| Amazon API Gateway | Managed front door for the backend APIs |
| AWS Lambda | Serverless backend code |
| Amazon DynamoDB | Millisecond key-value and document database |
| Amazon RDS | Relational database, needs sizing and scaling work |
| Amazon EKS | Managed Kubernetes, still needs cluster management |

---

## 6. Why We Should Not Think About the Other Options

- **Full website in S3 buckets with CloudFront, orders stored in S3:** S3 cannot run backend logic, and storing orders as objects does not give the database features that order data needs.
- **EC2 instances in Auto Scaling groups with two ALBs and RDS for MySQL:** The company manages the instances, the scaling and the database capacity, which is high operational overhead, and a relational database is harder to scale for sudden peaks.
- **Containers on Amazon EKS with the Cluster Autoscaler and RDS for MySQL:** Kubernetes needs a lot of cluster management, and RDS is harder to scale for sudden peaks than DynamoDB.

---

## 7. Takeaways

Remember these relationships:

- **Static content at low latency and any scale:** Amazon S3 with Amazon CloudFront.
- **Backend with the least operational overhead:** Amazon API Gateway with AWS Lambda.
- **Millisecond latency at massive scale:** Amazon DynamoDB.
- **EC2 or EKS:** More operational overhead than serverless.
- **S3 alone:** Cannot run the backend logic or act as an order database.
