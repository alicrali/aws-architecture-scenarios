# AWS Architecture Scenario #009
## Scalable and Highly Available Three-Tier Application with AWS Elastic Beanstalk, Amazon RDS Multi-AZ and Amazon S3

**Topics:** AWS Elastic Beanstalk, Amazon EC2, Elastic Load Balancing, Auto Scaling, Amazon RDS Multi-AZ, Amazon S3
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has a three-tier application for image sharing.

- One Amazon EC2 instance runs the front-end layer.
- A second EC2 instance runs the application layer.
- A third EC2 instance runs a MySQL database.
- A solutions architect must design a scalable and highly available solution.
- The solution must require the least amount of change to the application.

**Business challenge:** How can the company remove the single points of failure in each tier and let each tier scale, without rewriting the application?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Scalable front-end and application layers | AWS Elastic Beanstalk with Auto Scaling and a load balancer for each layer |
| High availability for the compute layers | Multi-AZ Elastic Beanstalk environments |
| Least change to the application | Elastic Beanstalk runs the same code on EC2 |
| Same MySQL engine, no code change | Amazon RDS for MySQL |
| High availability for the database | Amazon RDS Multi-AZ DB instance with a standby |
| Scalable storage and delivery of images | Amazon S3 |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC that spans two Availability Zones.

1. Users (Job Producers) send requests to a load balancer in front of the front-end layer.
2. The front-end layer runs in an AWS Elastic Beanstalk environment, with EC2 instances in an Auto Scaling group across Availability Zone A and Availability Zone B.
3. The front-end instances call a second load balancer, which sits in front of the application layer.
4. The application layer runs in a second load-balanced, Multi-AZ Elastic Beanstalk environment, with EC2 instances in an Auto Scaling group across both Availability Zones.
5. The application layer reads and writes data in an Amazon RDS for MySQL Multi-AZ DB instance.
6. The primary database is in Availability Zone A and a standby is in Availability Zone B, with synchronous replication between them.
7. If the primary database or its Availability Zone fails, Amazon RDS fails over to the standby automatically.
8. The application stores users' images in Amazon S3, and users get the images from Amazon S3.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Load-balanced Multi-AZ Elastic Beanstalk environments:** Host the front-end layer and the application layer with Auto Scaling, each behind its own load balancer.
- **Amazon RDS Multi-AZ DB instance:** A managed MySQL database with automatic failover.
- **Amazon S3:** Stores and serves users' images.

### How the Services Work Together

- **Step 1 – Deploy:** Deploy the front-end and application layers as separate load-balanced, Multi-AZ Elastic Beanstalk environments.
- **Step 2 – Balance:** Each layer sits behind its own load balancer, one in front of the front-end layer and one between the front-end and application layers.
- **Step 3 – Scale:** Elastic Beanstalk uses Auto Scaling to add and remove EC2 instances in each layer.
- **Step 4 – Migrate:** Move the MySQL database from the EC2 instance to an Amazon RDS Multi-AZ DB instance.
- **Step 5 – Store:** Store and serve the images from Amazon S3.
- **Step 6 – Fail over:** If the primary database fails, Amazon RDS promotes the standby.

---

## 5. Why We Should Not Think About these Options

- **S3 front end + Lambda + DynamoDB:** DynamoDB is a NoSQL database, so moving from MySQL to DynamoDB and rewriting the layers as Lambda functions is a large change to the application.
- **Beanstalk + RDS with multiple read replicas serving the images:** Read replicas improve read scale, not high availability, and a database is not the right place to serve images.
- **S3 front end + Auto Scaling EC2 + memory optimized database instance:** The database stays on a single instance, so it is still a single point of failure and it does not serve images well.

---

## 6. Takeaways

Remember these relationships:

- **Scalable and highly available compute with little change:** Elastic Beanstalk with Multi-AZ and Auto Scaling.
- **Each layer behind a load balancer:** One in front of the front-end layer and one in front of the application layer.
- **Highly available MySQL database:** Amazon RDS Multi-AZ, not read replicas.
- **Read replicas:** Read scaling, not automatic high availability.
- **Storing and serving images:** Amazon S3, not the database.
- **Least change to the application:** Keep MySQL and EC2-based code, avoid a rewrite to Lambda and DynamoDB.
- **Three-tier application:** Elastic Beanstalk environments, RDS Multi-AZ, S3.
