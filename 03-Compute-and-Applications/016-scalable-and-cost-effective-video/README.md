# AWS Architecture Scenario #016
## Scalable and Cost-Effective Video Processing with Amazon ECS on AWS Fargate

**Topics:** Amazon ECS, AWS Fargate, Amazon Aurora, Amazon S3 Intelligent-Tiering, Containers
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A streaming media company is rebuilding its infrastructure for growing demand for video content.

- Users consume video content every day.
- The company must process terabyte-sized videos to block some content in them.
- Video processing can take up to 20 minutes.
- The solution must scale with demand.
- The solution must remain cost-effective.

**Business challenge:** How can the company run long video processing jobs at a scale that follows demand, without managing servers or overpaying for storage?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Process terabyte-sized videos | Containerized tasks with enough CPU and memory on AWS Fargate |
| Processing runs up to 20 minutes | Containers have no 15-minute execution limit |
| Scale with demand | Amazon ECS on AWS Fargate scales the number of tasks automatically |
| No servers to manage | AWS Fargate serverless compute for containers |
| Store video metadata | Amazon Aurora relational database |
| Cost-effective video storage | Amazon S3 Intelligent-Tiering |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). The ECS cluster and the Aurora database run inside one VPC.

1. Videos are uploaded to an Amazon S3 bucket that uses S3 Intelligent-Tiering.
2. Microservices on Amazon ECS with AWS Fargate read the videos from the bucket.
3. The Fargate tasks process each video and block the content that must not appear.
4. The tasks write the processed videos back to Amazon S3.
5. The tasks store the video metadata in Amazon Aurora.
6. ECS starts more Fargate tasks as demand grows and fewer as it drops.
7. Amazon CloudWatch, in the Region, monitors the tasks.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon ECS with AWS Fargate:** Runs the video processing microservices without servers to manage.
- **Amazon Aurora:** Stores the video metadata in a scalable relational database.
- **Amazon S3 Intelligent-Tiering:** Stores the video content and moves objects between access tiers automatically to save cost.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Store:** Videos land in Amazon S3 with Intelligent-Tiering.
- **Step 2 – Process:** Fargate tasks in an ECS cluster read and process the videos.
- **Step 3 – Record:** The tasks save the metadata in Amazon Aurora.
- **Step 4 – Scale:** ECS runs as many tasks as the demand needs.
- **Step 5 – Save:** Intelligent-Tiering lowers the storage cost of videos that are accessed less.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon ECS | Container orchestration for the microservices |
| AWS Fargate | Serverless compute for containers |
| Amazon Aurora | Managed relational database for the metadata |
| Amazon S3 Intelligent-Tiering | Automatic cost optimization for video storage |
| AWS Lambda | Short functions with a 15-minute maximum run time |
| Amazon S3 Glacier Deep Archive | Archive storage with long retrieval times, not for active content |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **AWS Lambda functions:** A Lambda function can run for at most 15 minutes, and the processing can take up to 20 minutes, so it cannot meet the requirement.
- **EC2 Auto Scaling group + ALB + SQS + S3 Standard:** It can work, but it needs more servers to manage and patch, and S3 Standard costs more than Intelligent-Tiering for content with changing access patterns. The ALB is also not needed for background processing.
- **EKS on EC2 + RDS in a single AZ + S3 Glacier Deep Archive:** A single-AZ database is a single point of failure. Glacier Deep Archive has long retrieval times, so it does not suit video content that users consume daily.

---

## 7. Takeaways

Remember these relationships:

- **Processing that runs longer than 15 minutes:** Containers on Amazon ECS with AWS Fargate, not AWS Lambda.
- **Containers without servers to manage:** AWS Fargate.
- **Content with changing access patterns:** Amazon S3 Intelligent-Tiering.
- **Daily-consumed content:** Not Glacier Deep Archive.
- **Single-AZ database:** A single point of failure.
- **Large videos + 20-minute processing + scale + cost-effective:** Amazon ECS on AWS Fargate, Amazon Aurora for metadata, and Amazon S3 Intelligent-Tiering for content.
