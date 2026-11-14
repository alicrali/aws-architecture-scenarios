# AWS Architecture Scenario #015
## Serverless PDF-to-JPG Conversion with Amazon S3 and AWS Lambda

**Topics:** Amazon S3, S3 Event Notifications, AWS Lambda, Serverless, Cost Optimization
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company runs its infrastructure on AWS and has a registered base of 700,000 users for its document management application.

- The company wants to create a product that converts large .pdf files to .jpg image files.
- The .pdf files average 5 MB in size.
- The company needs to store both the original files and the converted files.
- The solution must scale to demand that will grow rapidly over time, as cost-effectively as possible.

**Business challenge:** How can file storage and conversion scale with fast-growing demand while paying only for what is used?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Store the original .pdf files | Amazon S3 bucket |
| Store the converted .jpg files | Amazon S3 (same or another bucket) |
| Convert each file as it arrives | S3 PUT event that invokes AWS Lambda |
| Scale with rapidly growing demand | S3 and Lambda scale automatically |
| Most cost-effective | Pay per request, no servers or provisioned storage |
| Minimal operational overhead | Fully managed, serverless services |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon S3, AWS Lambda and Amazon CloudWatch are regional managed services.

1. The users of the document management application upload .pdf files to an Amazon S3 bucket.
2. Each new object creates an S3 PUT event.
3. The event invokes an AWS Lambda function.
4. Lambda reads the .pdf file from S3 and converts it to .jpg format.
5. Lambda stores the .jpg file back in Amazon S3.
6. Both the original and the converted files stay in S3, which is durable and scales without limit.
7. Amazon CloudWatch, in the Region, monitors the Lambda function.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3:** Stores the original .pdf files and the converted .jpg files.
- **S3 event notification:** Invokes the function on every new upload.
- **AWS Lambda:** Runs the conversion and scales with the number of uploads.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Upload:** Save the .pdf files to Amazon S3.
- **Step 2 – Trigger:** Configure an S3 PUT event to invoke an AWS Lambda function.
- **Step 3 – Convert:** The Lambda function converts the file to .jpg.
- **Step 4 – Store:** The function stores the .jpg file back in Amazon S3.
- **Step 5 – Monitor:** Use CloudWatch to watch invocations, errors and duration.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Durable, low-cost storage for the .pdf and .jpg files |
| S3 event notifications | Trigger the function when a file arrives |
| AWS Lambda | Serverless conversion that scales automatically |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon DynamoDB | Key-value database, not for storing large files |
| Amazon EBS and Amazon EFS | Block and file storage attached to instances, more costly for this use |

---

## 6. Why We Should Not Think About the Other Options

- **PDFs in DynamoDB with DynamoDB Streams + Lambda:** DynamoDB has an item size limit of 400 KB, so 5 MB files do not fit, and it is far more expensive than S3 for large files.
- **Elastic Beanstalk with EC2 and EBS storage:** EBS volumes belong to one instance and do not scale as shared storage, and always-on EC2 instances cost more than Lambda.
- **Elastic Beanstalk with EC2 and EFS storage:** EFS costs more than S3 for storing large files, and the always-on EC2 instances add cost and operational overhead.

---

## 7. Takeaways

Remember these relationships:

- **Store large files cheaply and durably:** Amazon S3.
- **Process files when they arrive:** S3 event notification that invokes Lambda.
- **Demand that grows rapidly:** Serverless services that scale automatically.
- **DynamoDB:** Items up to 400 KB, so it is not for 5 MB files.
- **EC2 with EBS or EFS:** More cost and operational overhead than S3 with Lambda.
