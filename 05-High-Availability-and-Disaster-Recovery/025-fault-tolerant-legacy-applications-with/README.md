# AWS Architecture Scenario #025
## Fault-Tolerant Legacy Applications with AMIs, EC2 Across Availability Zones, and a Network Load Balancer

**Topics:** Amazon Machine Image (AMI), Amazon EC2, Network Load Balancer, Multi-AZ, Fault Tolerance, Lift and Shift
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is migrating a data center from its on-premises location to AWS.

- The company has several legacy applications hosted on individual virtual servers.
- Changes to the application designs cannot be made.
- Each virtual server currently runs as its own EC2 instance.
- The applications must be reliable and fault tolerant after the migration.
- The applications will run on Amazon EC2 instances.

**Business challenge:** How can unchangeable legacy applications, each running on a single server, become fault tolerant without any redesign?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Applications cannot be changed | Run the same application on EC2 instances created from an AMI |
| Reproduce each application server | Amazon Machine Image (AMI) of each application instance |
| Survive an instance failure | Two EC2 instances for each application |
| Survive an Availability Zone failure | Instances placed in separate Availability Zones |
| Spread traffic and skip failed instances | Network Load Balancer with the instances as targets |
| Support legacy protocols | Network Load Balancer works at layer 4 for TCP and UDP traffic |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1) with two Availability Zones.

1. An AMI is created from each application's EC2 instance.
2. Two new EC2 instances are launched from the AMI, one in each of two Availability Zones.
3. A Network Load Balancer has both instances as targets.
4. Users send traffic to the Network Load Balancer.
5. The Network Load Balancer sends traffic to healthy instances.
6. If an instance or an Availability Zone fails, traffic goes to the instance in the other zone.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon Machine Image (AMI):** Captures each application server so identical instances can be launched with no code changes.
- **Two EC2 instances in separate Availability Zones:** Remove the single point of failure.
- **Network Load Balancer:** Distributes traffic across the instances and checks their health.

### How the Services Work Together

- **Step 1 – Capture:** Create an AMI of the application instance.
- **Step 2 – Launch:** Start one instance per Availability Zone from the AMI.
- **Step 3 – Balance:** The Network Load Balancer sends traffic to both instances.
- **Step 4 – Fail over:** Traffic moves to the healthy instance when one fails.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Machine Image (AMI) | Template that launches identical instances |
| Amazon EC2 | Runs the legacy applications unchanged |
| Network Load Balancer | Layer 4 load balancing with health checks across Availability Zones |
| Application Load Balancer | Layer 7 load balancing for HTTP and HTTPS applications |
| AWS Backup | Backup and restore, not instant failover |

---

## 6. Why We Should Not Think About the Other Options

- **Auto Scaling group with minimum one and maximum one + ALB:** The application still runs on one instance, so there is downtime while a failed instance is replaced, and an ALB only handles HTTP and HTTPS traffic, which may not suit legacy applications.
- **AWS Backup hourly backups + restore process:** Restoring from a backup takes time and can lose up to an hour of data, so the applications are not fault tolerant.
- **Refactor each application onto ECS with Fargate:** This requires breaking each application into components, and the applications cannot be changed.

---

## 7. Takeaways

Remember these relationships:

- **Legacy application that cannot change:** Rehost the same server from an AMI.
- **Fault tolerance:** At least two instances in separate Availability Zones behind a load balancer.
- **Legacy protocols:** Network Load Balancer, which works at layer 4.
- **Backups:** Allow recovery, but do not provide fault tolerance.
- **Unchangeable legacy apps + fault tolerance:** AMI, two EC2 instances in two Availability Zones, and a Network Load Balancer.
