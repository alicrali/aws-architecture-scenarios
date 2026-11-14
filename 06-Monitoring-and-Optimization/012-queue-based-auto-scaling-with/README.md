# AWS Architecture Scenario #012
## Queue-Based Auto Scaling with Amazon SQS and Amazon EC2 Auto Scaling

**Topics:** Amazon SQS, EC2 Auto Scaling, Launch Templates, Loose Coupling, Queue-Based Scaling
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A solutions architect is designing the cloud architecture for a new application on AWS.

- The processing must run in parallel.
- Application nodes must be added and removed based on the number of jobs to be processed.
- The processor application is stateless.
- The application must be loosely coupled, and the job items must be stored durably.

**Business challenge:** How can the number of processing nodes follow the amount of work waiting, without losing any job?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Jobs stored durably | Amazon SQS queue |
| Loosely coupled application | Queue between the job producers and the processors |
| Run in parallel | Multiple EC2 instances polling the same queue |
| Stateless processor | AMI of the processor application, instances are replaceable |
| Add and remove nodes as needed | EC2 Auto Scaling group with a launch template |
| Scale on the amount of work | Scaling policy based on the number of items in the SQS queue |
| High availability | Instances spread across Availability Zones |
| Monitoring | Amazon CloudWatch (queue metrics and alarms) |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). The processor instances run in one VPC that spans two Availability Zones, and Amazon SQS is a regional managed service.

1. The job producers send each job as a message to an Amazon SQS queue.
2. The queue stores the jobs durably until they are processed.
3. The processor instances, in Availability Zones A and B, poll the queue and process the jobs in parallel.
4. Each instance is launched from an AMI of the stateless processor application, through a launch template.
5. Amazon CloudWatch tracks the number of items in the queue.
6. The Auto Scaling group adds instances when the queue grows and removes instances when it shrinks.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon SQS queue:** Holds the jobs durably and decouples producers from processors.
- **AMI and launch template:** Define identical, stateless processor instances.
- **EC2 Auto Scaling group:** Adds and removes instances across Availability Zones.
- **Amazon CloudWatch:** Provides the queue-depth metric for the scaling policy.

### How the Services Work Together

- **Step 1 – Queue:** Create an Amazon SQS queue to hold the jobs.
- **Step 2 – Image:** Create an AMI of the processor application.
- **Step 3 – Template:** Create a launch template that uses the AMI.
- **Step 4 – Scale:** Create an Auto Scaling group from the launch template.
- **Step 5 – Policy:** Set the scaling policy to follow the number of items in the SQS queue.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon SQS | Durable job queue that decouples the application |
| Amazon EC2 Auto Scaling | Adds and removes processor instances |
| Launch template | Current way to define the instances (replaces launch configurations) |
| Amazon EC2 and AMI | Stateless processor nodes |
| Amazon VPC | Private network spanning both Availability Zones |
| Availability Zones | Fault isolation inside a Region |
| Amazon CloudWatch | Queue metrics and scaling alarms |
| Amazon SNS | Pub/sub, does not store jobs for processing |

---

## 6. Why We Should Not Think About the Other Options

- **SNS topic + launch configuration + CPU usage:** SNS does not hold jobs for consumers to pull, launch configurations are the older approach, and CPU usage does not reflect the number of waiting jobs.
- **SQS queue + launch configuration + network usage:** The queue is right, but network usage is not a measure of the jobs waiting, and launch configurations are the older approach.
- **SNS topic + launch template + messages published:** SNS does not store the jobs durably for processing, and messages published is not the amount of work still waiting.

---

## 7. Takeaways

Remember these relationships:

- **Durable, loosely coupled jobs:** Amazon SQS queue.
- **Scale on the amount of work:** Scaling policy based on the number of items in the SQS queue.
- **Stateless processors:** AMI plus a launch template, instances can be added or removed freely.
- **CPU or network usage:** Indirect signals, not the backlog of jobs.
- **SNS:** Fan-out, not durable storage of jobs for parallel workers.
- **Launch template:** Preferred over launch configuration.
