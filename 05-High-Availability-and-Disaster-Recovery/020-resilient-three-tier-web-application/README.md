# AWS Architecture Scenario #020
## Resilient Three-Tier Web Application with Multi-AZ EC2 Auto Scaling, Amazon RDS Multi-AZ, and Amazon CloudFront

**Topics:** EC2 Auto Scaling, Amazon RDS Multi-AZ, Amazon S3, Amazon CloudFront, High Availability, Resilience
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

An ecommerce company is preparing to deploy a web application on AWS to ensure continuous service for customers.

- The web application is hosted on Amazon EC2 instances.
- The data is stored in a relational database in Amazon RDS.
- The static assets are stored in Amazon S3.
- The company wants a robust and resilient architecture.

**Business challenge:** How can every tier of the application survive the failure of an Availability Zone without interrupting customers?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Web tier keeps running if an Availability Zone fails | EC2 instances in an Auto Scaling group across multiple Availability Zones |
| Replace failed instances automatically | EC2 Auto Scaling health checks and replacement |
| Database survives an Availability Zone failure | Amazon RDS Multi-AZ deployment with automatic failover |
| Static assets stored durably | Amazon S3 |
| Fast, resilient delivery of static assets | Amazon CloudFront distribution in front of the assets |
| Relational database | Amazon RDS |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1) with two Availability Zones.

1. Customers send requests to the web application on Amazon EC2 instances in an Auto Scaling group that spans two Availability Zones.
2. If an instance or an Availability Zone fails, Auto Scaling keeps capacity running in the healthy zone.
3. The web application reads and writes data in a Multi-AZ Amazon RDS DB instance.
4. RDS keeps a synchronous standby copy in the second Availability Zone and fails over automatically.
5. Customers load static assets through Amazon CloudFront.
6. CloudFront fetches the assets from the Amazon S3 bucket.

---

## 4. Recommended AWS Solution

The architecture uses:

- **EC2 Auto Scaling group across multiple Availability Zones:** Keeps the web tier available and replaces failed instances.
- **Multi-AZ Amazon RDS DB instance:** Keeps a standby in another Availability Zone with automatic failover.
- **Amazon S3:** Stores the static assets durably.
- **Amazon CloudFront:** Delivers the static assets from edge locations.

### How the Services Work Together

- **Step 1 – Serve:** Instances in two Availability Zones handle customer requests.
- **Step 2 – Store:** The application uses the Multi-AZ RDS database.
- **Step 3 – Replicate:** RDS copies data synchronously to the standby.
- **Step 4 – Fail over:** If the primary fails, RDS promotes the standby.
- **Step 5 – Deliver:** CloudFront serves static assets from S3.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| EC2 Auto Scaling | Keeps instances running across Availability Zones |
| Amazon RDS Multi-AZ | Relational database with a standby and automatic failover |
| Amazon S3 | Durable object storage for static assets |
| Amazon CloudFront | Content delivery network for static assets |
| Amazon EFS One Zone-IA | Single Availability Zone storage, not resilient to a zone failure |

---

## 6. Why We Should Not Think About the Other Options

- **Single Availability Zone for EC2 and RDS + S3 versioning:** Everything except S3 sits in one Availability Zone, so a zone failure takes the application down.
- **EC2 in one Availability Zone + RDS in a second zone + assets served from EC2:** The web tier is still a single point of failure, and a single RDS instance in another zone does not give automatic failover.
- **Lambda + Aurora Serverless v2 + EFS One Zone-IA:** EFS One Zone stores data in a single Availability Zone, so the static assets are not resilient to a zone failure, and EFS is not the right place for static web assets.

---

## 7. Takeaways

Remember these relationships:

- **Resilient web tier:** EC2 Auto Scaling group across multiple Availability Zones.
- **Resilient relational database:** Amazon RDS Multi-AZ.
- **Static assets:** Amazon S3 with Amazon CloudFront in front.
- **Single Availability Zone designs:** Not resilient to a zone failure.
- **Continuous service for a three-tier application:** Multi-AZ at every tier, with CloudFront for static content.
