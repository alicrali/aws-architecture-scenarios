# AWS Architecture Scenario #008
## Serverless Event-Driven JSON Processing with Amazon S3, AWS Lambda and Amazon Aurora

**Topics:** Amazon S3, AWS Lambda, Amazon Aurora, Event-Driven Architecture, Serverless
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has a small Python application that processes JSON documents.

- The application runs thousands of times each day.
- It outputs the results to an on-premises SQL database.
- The company wants to move the application to the AWS Cloud.
- The solution must be highly available, maximize scalability and minimize operational overhead.

**Business challenge:** How can a small, frequently run Python job be moved to AWS without managing servers, while scaling automatically with the number of documents?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Store JSON documents | Amazon S3 bucket |
| Run small Python code thousands of times a day | AWS Lambda function |
| Process documents as they arrive | S3 event notification that triggers Lambda |
| Maximum scalability | Lambda scales automatically with the number of events |
| Minimal operational overhead | Serverless services, no instances to manage |
| High availability | S3 and Lambda are Multi-AZ, Aurora replicates across AZs |
| SQL database for results | Amazon Aurora DB cluster |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon S3, AWS Lambda and Amazon CloudWatch are regional managed services, and the Aurora DB cluster runs in a VPC that spans two Availability Zones.

1. The JSON documents (Data Sources) are uploaded to an Amazon S3 bucket.
2. Each new object in the bucket generates an S3 event notification.
3. The event triggers an AWS Lambda function that runs the Python code.
4. Lambda reads the JSON document from S3 and processes it.
5. Lambda writes the results to the Amazon Aurora DB cluster, to the writer instance in Availability Zone A.
6. Aurora replicates the data to a reader instance in Availability Zone B, which can take over if the writer fails.
7. Amazon CloudWatch, in the Region, monitors the Lambda function (invocations, errors, duration).

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3:** Stores the JSON documents and emits an event for every new object.
- **AWS Lambda:** Runs the Python code once per document and scales automatically.
- **Amazon Aurora:** Managed, highly available SQL database for the results.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Store:** Place the JSON documents in an Amazon S3 bucket.
- **Step 2 – Trigger:** Configure an S3 event notification to invoke the Lambda function when a document arrives.
- **Step 3 – Process:** The Lambda function runs the Python code to process the document.
- **Step 4 – Save:** Lambda stores the results in the Amazon Aurora DB cluster.
- **Step 5 – Monitor:** Use CloudWatch to watch invocations, errors and duration.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Durable storage for the JSON documents and event source |
| AWS Lambda | Serverless compute that runs the Python code |
| Amazon Aurora | Managed, highly available SQL database for results |
| Amazon VPC | Private network spanning both Availability Zones |
| Availability Zones | Fault isolation inside a Region |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon SQS | Queue for decoupling, not needed for this simple trigger |
| Amazon ECS | Container orchestration, more overhead than Lambda |

---

## 6. Why We Should Not Think About the Other Options

- **S3 + multiple EC2 instances + Aurora:** EC2 instances must be patched, scaled and kept highly available by the company, which is high operational overhead.
- **EBS Multi-Attach + EC2 + RDS DB instance:** EBS Multi-Attach is limited to one Availability Zone and needs a cluster-aware file system, and a single RDS instance is not highly available.
- **SQS + ECS with EC2 launch type + RDS DB instance:** The EC2 launch type means the company still manages the cluster instances, and a single RDS instance is not highly available.

---

## 7. Takeaways

Remember these relationships:

- **Small code that runs on events, thousands of times a day:** AWS Lambda.
- **Process files as they arrive in S3:** S3 event notification triggers Lambda.
- **Minimal operational overhead:** Serverless services, no EC2 instances to manage.
- **Highly available SQL database:** Amazon Aurora DB cluster.
- **EBS Multi-Attach:** One Availability Zone only, not highly available.
- **ECS with EC2 launch type:** You still manage the instances.
