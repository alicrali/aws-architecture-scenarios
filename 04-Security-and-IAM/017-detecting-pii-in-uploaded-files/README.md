# AWS Architecture Scenario #017
## Detecting PII in Uploaded Files with Amazon S3, Amazon Macie and Amazon SNS

**Topics:** Amazon S3, Amazon Macie, Amazon EventBridge, Amazon SNS, Data Protection
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has an application that provides marketing services to stores, based on the previous purchases of the store customers.

- The stores upload transaction data to the company through SFTP.
- The data is processed and analyzed to generate new marketing offers.
- Some of the files can exceed 200 GB in size.
- Some stores uploaded files that contain personally identifiable information (PII) that should not have been included.
- The company wants administrators to be alerted if PII is shared again, and wants to automate the remediation.
- The solution must need the least development effort.

**Business challenge:** How can PII in very large uploaded files be detected and reported automatically, without writing and maintaining custom scanning code?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Central landing place for the uploaded files | Amazon S3 bucket as the secure transfer point |
| Detect PII in the files | Amazon Macie sensitive data discovery |
| Files over 200 GB | Macie scans S3 objects at scale, with no size limits to manage in code |
| Alert the administrators | Macie findings sent through Amazon EventBridge to an Amazon SNS topic |
| Least development effort | Managed service, no custom scanning algorithms |
| Remediation | Administrators remove the flagged objects after the notification |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon S3, Amazon Macie, Amazon EventBridge and Amazon SNS are regional managed services.

1. The stores upload their transaction data files to an Amazon S3 bucket, the secure transfer point.
2. Amazon Macie scans the objects in the bucket for PII.
3. When Macie finds PII, it creates a finding.
4. The finding is published to Amazon EventBridge.
5. EventBridge triggers an Amazon SNS topic.
6. Amazon SNS notifies the administrators.
7. The administrators remove the objects that contain PII.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3 bucket:** Secure transfer point for the uploaded files.
- **Amazon Macie:** Managed service that discovers PII in S3 objects.
- **Amazon EventBridge:** Receives the Macie findings.
- **Amazon SNS:** Sends the alert to the administrators.

### How the Services Work Together

- **Step 1 – Land:** Use an Amazon S3 bucket as the secure transfer point.
- **Step 2 – Scan:** Use Amazon Macie to scan the objects in the bucket.
- **Step 3 – Alert:** When Macie finds PII, use Amazon SNS to notify the administrators.
- **Step 4 – Remove:** The administrators remove the objects that contain PII.

> **Note:** To make the removal fully automatic, an AWS Lambda function can be added as another subscriber of the SNS topic to delete the flagged object.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Secure transfer point for the files |
| Amazon Macie | Discovers sensitive data such as PII in S3 |
| Amazon EventBridge | Routes the Macie findings |
| Amazon SNS | Notifies the administrators |
| Amazon Inspector | Vulnerability scanning of compute and containers, not PII |
| AWS Lambda | Custom code, more development effort |
| Amazon SES | Email sending, not a PII solution |

---

## 6. Why We Should Not Think About the Other Options

- **S3 + Amazon Inspector + S3 Lifecycle policy:** Amazon Inspector scans workloads for software vulnerabilities, not objects for PII, and a Lifecycle policy removes objects by age, not by content.
- **Custom scanning in Lambda + SNS:** It needs custom scanning algorithms to be built and maintained, which is the most development effort, and Lambda is not suited to scanning 200 GB files.
- **Custom scanning in Lambda + SES + Lifecycle policy:** It has the same custom development, and a Lifecycle policy cannot remove objects based on their content.

---

## 7. Takeaways

Remember these relationships:

- **Find PII in Amazon S3:** Amazon Macie.
- **Least development effort:** Managed service instead of custom code.
- **Alert the administrators:** Macie finding, through EventBridge, to an Amazon SNS topic.
- **Amazon Inspector:** Vulnerabilities, not PII.
- **S3 Lifecycle policy:** Acts on age, not on content.
