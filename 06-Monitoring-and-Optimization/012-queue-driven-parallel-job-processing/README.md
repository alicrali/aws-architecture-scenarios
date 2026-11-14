# AWS Architecture Scenario #012
## Queue-Driven Parallel Job Processing with Amazon SQS and EC2 Auto Scaling

**Topics:** Amazon SQS, Amazon EC2 Auto Scaling, Launch Templates, Loose Coupling, Parallel Processing
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A solutions architect is designing the cloud architecture for a new stateless application that will be deployed on AWS.

- The architect created an Amazon Machine Image (AMI) and a launch template for the application.
- Based on the number of jobs that need to be processed, the processing must run in parallel while adding and removing application Amazon EC2 instances as needed.
- The application must be loosely coupled.
- The job items must be durably stored.

**Business challenge:** How can jobs be stored durably and processed in parallel, with the number of EC2 instances following the amount of work waiting?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Job items must be durably stored | Amazon SQS queue (messages are stored until processed) |
| Loosely coupled application | Queue between the job producer and the workers |
| Process jobs in parallel | Multiple EC2 instances polling the same queue |
| Add and remove instances as needed | Amazon EC2 Auto Scaling group |
| Scale on the number of jobs | Scaling policy based on the number of items in the SQS queue |
| Use the existing AMI and launch template | Auto Scaling group built from the launch template |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. The job producer sends each job item to an Amazon SQS queue.
2. The SQS queue stores the jobs durably until they are processed.
3. An EC2 Auto Scaling group, built from the launch template, runs the application instances.
4. The EC2 instances poll the queue and process jobs in parallel.
5. Processed jobs are deleted from the queue.
6. Amazon CloudWatch tracks the number of items in the queue, and the scaling policy adds or removes instances based on it.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon SQS queue:** Holds the jobs durably and decouples the producer from the workers.
- **Amazon EC2 Auto Scaling group:** Launches instances from the launch template and adjusts their number.
- **Scaling policy on queue size:** Adds instances when jobs pile up and removes them when the queue drains.
- **Amazon CloudWatch:** Provides the queue metrics that drive scaling, plus monitoring and alerting.

### How the Services Work Together

- **Step 1 – Submit:** Jobs are sent to the SQS queue.
- **Step 2 – Store:** The queue keeps the jobs durably until a worker handles them.
- **Step 3 – Process:** Instances in the Auto Scaling group poll the queue and process jobs in parallel.
- **Step 4 – Measure:** CloudWatch reports the number of items in the queue.
- **Step 5 – Scale:** The scaling policy adds or removes EC2 instances based on the queue size.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon SQS | Durable job storage and decoupling |
| Amazon EC2 Auto Scaling | Adds and removes instances from the launch template |
| Amazon CloudWatch | Queue metrics, scaling triggers, and monitoring |
| Amazon SNS | Pub/sub fan-out, does not hold jobs for workers to pull |

---

## 6. Why We Should Not Think About the Other Options

- **SNS + scaling on CPU (A):** SNS does not durably hold job items for workers, and CPU usage does not reflect how many jobs are waiting.
- **SQS + scaling on network usage (B):** The queue is correct, but network usage does not reflect the number of jobs waiting.
- **SNS + scaling on messages published (D):** SNS does not store jobs for processing, and scaling on messages published does not track the work remaining.

---

## 7. Takeaways

Remember these relationships:

- **Durably stored job items + loose coupling:** Amazon SQS queue.
- **Scale workers by workload:** Scaling policy based on the number of items in the SQS queue.
- **SNS:** Used for fan-out notifications, not for holding jobs for workers.
- **CPU or network metrics:** Indirect signals, so they do not track the number of jobs waiting.
- **Parallel jobs + elastic instances:** SQS queue plus an Auto Scaling group scaled on queue size.
