# AWS Architecture Scenario #013
## Cost-Optimized Batch Processing with Amazon EC2 On-Demand Instances and Amazon S3 Lifecycle Policies

**Topics:** Amazon EC2 On-Demand, Amazon S3 Standard, Amazon S3 Glacier Deep Archive, S3 Lifecycle, Batch Processing, Cost Optimization
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is migrating its data processing application to the AWS Cloud.

- The application processes several short-lived batch jobs that cannot be disrupted.
- Data is generated after each batch job is completed.
- The data is accessed for 30 days and retained for 2 years.
- The company wants to keep the cost of running the application in the AWS Cloud as low as possible.

**Business challenge:** How can uninterruptible batch jobs be run, and their output stored, at the lowest cost for a 30-day access period and a 2-year retention period?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Batch jobs cannot be disrupted | Amazon EC2 On-Demand Instances (not interrupted by AWS) |
| Short-lived jobs, no long commitment | On-Demand pricing, pay only while jobs run |
| Data accessed for the first 30 days | Amazon S3 Standard |
| Cheapest storage after 30 days | S3 Lifecycle transition to Amazon S3 Glacier Deep Archive |
| Retain for 2 years, then remove | S3 Lifecycle expiration after 2 years |
| Keep cost as low as possible | On-Demand only while jobs run, plus the lowest-cost archive tier |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. The data processing application runs the batch jobs on Amazon EC2 On-Demand Instances.
2. After each batch job completes, the data is written to an Amazon S3 Standard bucket.
3. The data is accessed in S3 Standard for the first 30 days.
4. An S3 Lifecycle rule moves the data to Amazon S3 Glacier Deep Archive after 30 days.
5. The same lifecycle rule expires (deletes) the data after 2 years.
6. Amazon CloudWatch, in the Region, monitors the instances and the bucket.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon EC2 On-Demand Instances:** Run the batch jobs without the risk of interruption.
- **Amazon S3 Standard:** Stores the new data for the 30-day access period.
- **S3 Lifecycle rule:** Automatically transitions the data and expires it, with no manual work.
- **Amazon S3 Glacier Deep Archive:** The lowest-cost storage for data that is rarely accessed.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Process:** The batch jobs run on EC2 On-Demand Instances.
- **Step 2 – Store:** Each job's output is written to S3 Standard.
- **Step 3 – Access:** The data is read from S3 Standard for 30 days.
- **Step 4 – Archive:** The lifecycle rule moves the data to S3 Glacier Deep Archive after 30 days.
- **Step 5 – Expire:** The lifecycle rule deletes the data after 2 years.
- **Step 6 – Monitor:** CloudWatch tracks instance and bucket metrics.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon EC2 On-Demand | Compute that is not interrupted by AWS |
| Amazon EC2 Spot | Lowest-cost compute, but can be interrupted with short notice |
| Amazon S3 Standard | Frequently accessed data |
| Amazon S3 Glacier Deep Archive | Lowest-cost archive storage for rarely accessed data |
| Amazon S3 Glacier Flexible Retrieval | Archive storage that costs more than Deep Archive |
| Amazon S3 Glacier Instant Retrieval | Archive storage with millisecond access, at a higher cost than Deep Archive |
| S3 Lifecycle | Automatic transitions and expiration |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **Spot Instances + Glacier Instant Retrieval after 30 days (A):** Spot Instances can be interrupted, which breaks the requirement that jobs cannot be disrupted, and Glacier Instant Retrieval costs more than Deep Archive.
- **On-Demand + Glacier Instant Retrieval first, then Deep Archive (B):** Writing straight to Glacier Instant Retrieval is a poor fit for data accessed for 30 days, and the extra tier adds cost.
- **Spot Instances + Glacier Flexible Retrieval after 30 days (C):** Spot Instances can be interrupted, and Glacier Flexible Retrieval costs more than Deep Archive.

---

## 7. Takeaways

Remember these relationships:

- **Jobs that cannot be disrupted:** On-Demand Instances, not Spot.
- **Data accessed for a short period:** S3 Standard first.
- **Cheapest long-term retention:** Move to S3 Glacier Deep Archive with a lifecycle rule.
- **Delete after a retention period:** S3 Lifecycle expiration.
- **Uninterruptible batch jobs + 30-day access + 2-year retention + lowest cost:** EC2 On-Demand, S3 Standard, a lifecycle transition to Glacier Deep Archive after 30 days, and expiration after 2 years.
