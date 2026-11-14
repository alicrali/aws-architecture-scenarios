# AWS Architecture Scenario #030
## Highly Available and Scalable Content Management System with Application Load Balancer, Auto Scaling and Amazon Aurora

**Topics:** Amazon EC2, Amazon Machine Image (AMI), Application Load Balancer, Auto Scaling, Amazon Aurora, Availability Zones
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company uses a content management system (CMS) that runs on a single Amazon EC2 instance.

- The EC2 instance contains both the web server and the database software.
- The company must make its website platform highly available.
- The website must scale to meet user demand.

**Business challenge:** How can the company remove the single point of failure and let the web tier scale, when the web server and the database share one instance?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Separate the database from the web server | Amazon Aurora as the managed database |
| High availability for the database | Aurora Replica in another Availability Zone |
| High availability for the web tier | Web servers in two Availability Zones behind an Application Load Balancer |
| Scale to meet user demand | Auto Scaling group that adds and removes EC2 instances |
| Launch identical web servers automatically | Amazon Machine Image (AMI) created from the original instance |
| No manual instance launches | Auto Scaling group instead of manual EC2 instances |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC that spans two Availability Zones.

1. An AMI is created from the original EC2 instance, so new web servers launch with the CMS already installed.
2. Users (Job Producers) send requests to an Application Load Balancer configured in two Availability Zones.
3. The Application Load Balancer distributes requests to the EC2 web servers.
4. The web servers run in an Auto Scaling group that uses the AMI and spans Availability Zone A and Availability Zone B.
5. The Auto Scaling group adds instances when demand rises and replaces unhealthy instances.
6. The database runs in Amazon Aurora, with the primary instance in Availability Zone A.
7. An Aurora Replica in Availability Zone B receives replicated data and can be promoted if the primary fails.

---

## 4. Why We Should Not Think About these Options

- **Amazon RDS + manually launched second instance in the same Availability Zone:** Everything stays in one Availability Zone, a manually launched instance does not scale automatically, and the Application Load Balancer is in one zone.
- **Aurora with a replica in the same Availability Zone + manual instance:** The replica and the web servers share one Availability Zone, so one zone failure takes the site down, and there is no Auto Scaling.
- **Database on a separate EC2 instance + backups to Amazon S3:** The self-managed database is still a single point of failure, and a backup is recovery, not high availability.

---

## 5. Takeaways

Remember these relationships:

- **High availability for the web tier:** Application Load Balancer and Auto Scaling across two Availability Zones.
- **Scaling to meet demand:** Auto Scaling group, not manually launched instances.
- **High availability for the database:** Aurora with a replica in another Availability Zone.
- **Separate the database from the web server:** A managed database service removes the shared single point of failure.
- **AMI:** The template that lets the Auto Scaling group launch identical instances.
- **Same Availability Zone:** Still a single point of failure, even with multiple instances.
