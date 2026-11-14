# AWS Architecture Scenario #022
## Modernizing a Primary-Server Job Platform with Amazon SQS and Auto Scaling Based on Queue Size

**Topics:** Amazon SQS, Amazon EC2 Auto Scaling, Target Tracking Scaling, Amazon CloudWatch, Resiliency, Loose Coupling
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is migrating a distributed application to AWS.

- The application serves variable workloads.
- The legacy platform has a primary server that coordinates jobs across multiple compute nodes.
- The company wants to modernize the application with a solution that maximizes resiliency and scalability.

**Business challenge:** How can the single coordinating server be removed, so work is spread across compute nodes that grow and shrink with the workload?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Replace the primary server that coordinates the jobs | Amazon SQS queue as the destination for the jobs |
| Maximum resiliency | Durable queue, with no single coordinator to fail |
| Variable workloads | Compute nodes that scale with the amount of work waiting |
| Compute nodes | Amazon EC2 instances in an Auto Scaling group |
| Scale on the real workload | EC2 Auto Scaling based on the size of the queue |
| Loose coupling | Queue between the job producers and the compute nodes |
| Monitoring | Amazon CloudWatch (queue size metric) |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC.

1. The application sends the jobs to an Amazon SQS queue.
2. The SQS queue holds the jobs durably until a compute node takes them.
3. Amazon EC2 instances in an Auto Scaling group act as the compute nodes and poll the queue.
4. The compute nodes process the jobs in parallel.
5. Amazon CloudWatch, in the Region, reads the size of the queue.
6. EC2 Auto Scaling adds nodes when the queue grows and removes them when it shrinks.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon SQS queue:** Replaces the primary server as the place where jobs wait, and keeps the jobs durable.
- **Amazon EC2 Auto Scaling group:** Runs the compute nodes across Availability Zones and replaces unhealthy ones.
- **Scaling based on queue size:** Matches the number of nodes to the work waiting.
- **Amazon CloudWatch:** Provides the queue metric and alerting.

### How the Services Work Together

- **Step 1 – Queue:** Send the jobs to the SQS queue.
- **Step 2 – Compute:** Run the compute nodes as EC2 instances in an Auto Scaling group.
- **Step 3 – Poll:** The nodes pull jobs from the queue and process them.
- **Step 4 – Measure:** CloudWatch reports the queue size.
- **Step 5 – Scale:** Auto Scaling adds or removes nodes based on the queue size.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon SQS | Durable queue that holds and distributes the jobs |
| Amazon EC2 Auto Scaling | Adds and removes compute nodes automatically |
| Amazon CloudWatch | Queue size metric and alerting |
| AWS CloudTrail | Records API activity, not a place to send jobs |
| Amazon EventBridge | Routes events between services, not a job queue for workers |

---

## 6. Why We Should Not Think About the Other Options

- **SQS with scheduled scaling:** Scheduled scaling follows the clock, not the workload, so it cannot handle variable workloads.
- **Primary server and nodes in Auto Scaling, CloudTrail as the job destination:** CloudTrail only logs API activity and cannot receive jobs, and the primary server stays a single point of failure.
- **Primary server and nodes in Auto Scaling, EventBridge as the job destination:** EventBridge routes events but is not a work queue, and the primary server remains a single point of failure.

---

## 7. Takeaways

Remember these relationships:

- **Remove the coordinating server:** Put an SQS queue between the jobs and the workers.
- **Variable workloads:** Scale on the size of the queue, not on a schedule.
- **Scheduled scaling:** Works for predictable patterns, not for unpredictable work.
- **CloudTrail:** Audit logging, not a job destination.
- **EventBridge:** Event routing, not a job queue.
- **Variable distributed jobs + resiliency + scalability:** SQS queue and an Auto Scaling group scaling on queue size.
