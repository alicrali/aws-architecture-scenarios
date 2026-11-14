# AWS Architecture Scenario #022
## Resilient Order Processing with ALB, EC2 Auto Scaling, Amazon SQS, and Amazon RDS Multi-AZ

**Topics:** Application Load Balancer, EC2 Auto Scaling, Amazon SQS, Amazon RDS Multi-AZ, Decoupled Architecture, Resilience
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs to design a resilient web application to process customer orders.

- The application must automatically handle increases in web traffic and application usage.
- The customer experience must not be affected during increases in load.
- No customer orders can be lost.

**Business challenge:** How can an order system absorb traffic spikes, keep running, and never lose an order?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Distribute incoming web traffic | Application Load Balancer (ALB) |
| Handle increases in traffic and usage automatically | Amazon EC2 Auto Scaling groups |
| Do not lose unprocessed orders | Amazon SQS queue that stores orders durably until they are processed |
| Keep the web tier and the processing tier independent | Queue between the order-receiving and order-processing tiers |
| Store processed orders safely | Amazon RDS with a Multi-AZ deployment |
| Survive an Availability Zone failure | Multi-AZ RDS with automatic failover, instances across zones |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. Customers send orders to the Application Load Balancer.
2. The ALB distributes the traffic to EC2 instances in an Auto Scaling group that receives the orders.
3. The receiving tier places each unprocessed order in an Amazon SQS queue.
4. A second EC2 Auto Scaling group reads orders from the queue and processes them.
5. The processing tier writes processed orders to a Multi-AZ Amazon RDS database.
6. Both Auto Scaling groups add or remove instances as traffic and queue size change.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Application Load Balancer:** Distributes web traffic across the instances.
- **EC2 Auto Scaling groups:** Receive and process orders and scale with demand.
- **Amazon SQS:** Stores unprocessed orders durably so none are lost.
- **Amazon RDS Multi-AZ:** Stores processed orders with a standby in another Availability Zone.

### How the Services Work Together

- **Step 1 – Receive:** The ALB sends orders to the receiving instances.
- **Step 2 – Queue:** Each order is stored in SQS until it is processed.
- **Step 3 – Process:** The processing instances take orders from the queue.
- **Step 4 – Store:** Processed orders are saved in Multi-AZ RDS.
- **Step 5 – Scale:** Auto Scaling matches capacity to traffic and queue size.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Application Load Balancer | Distributes HTTP and HTTPS traffic |
| EC2 Auto Scaling | Adds and removes instances automatically |
| Amazon SQS | Durable queue for unprocessed orders |
| Amazon RDS Multi-AZ | Relational database with automatic failover |
| NAT Gateway | Outbound internet access for private subnets, not for managing web traffic |
| Gateway Load Balancer | Deploys network appliances, not for receiving orders |
| Amazon Redshift | Data warehouse for analytics, not for transactional orders |

---

## 6. Why We Should Not Think About the Other Options

- **NAT gateway + EC2 Auto Scaling to store orders + Lambda:** A NAT gateway provides outbound internet access and does not manage incoming web traffic, and storing orders on Auto Scaling instances risks losing them when instances are replaced.
- **NLB + ALB + Redshift Multi-AZ:** Chaining two load balancers adds complexity for no benefit, and Redshift is a data warehouse for analytics, not a transactional order store.
- **GWLB + ECS + DynamoDB:** A Gateway Load Balancer is for network appliances, not for managing web traffic, and it cannot capture or store orders.

---

## 7. Takeaways

Remember these relationships:

- **Web traffic distribution:** Application Load Balancer.
- **Automatic scaling:** EC2 Auto Scaling groups.
- **No lost orders during spikes:** An SQS queue between the tiers.
- **Resilient relational storage:** Amazon RDS Multi-AZ.
- **NAT gateway and Gateway Load Balancer:** Not for managing web traffic.
- **Resilient, scalable order processing:** ALB, Auto Scaling groups, SQS, and RDS Multi-AZ.
