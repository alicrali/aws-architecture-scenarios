# AWS Architecture Scenario #008
## Encrypted, Highly Available Object Storage with S3, SSE-KMS and Intelligent-Tiering

**Topics:** Amazon S3, S3 Intelligent-Tiering, AWS KMS, AWS IAM, S3 Bucket Policy, AWS CloudTrail
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs object storage for an application hosted on AWS.

- The storage must be highly available, durable and unlimited in scale.
- Objects must be encrypted at rest.
- Uploads that do not request encryption must be denied.
- The company must control who can access the encryption keys, but does not need to manage or rotate them.
- The access pattern to the objects is unknown.
- Cost must be kept as low as possible.

**Business challenge:** How can the company store any amount of data securely, enforce encryption on every upload, and avoid paying for the wrong storage class when access patterns are unknown?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Highly available and durable | Amazon S3 (data stored across multiple AZs, 99.999999999% durability) |
| Unlimited scalability | Amazon S3 (no capacity planning) |
| Encryption at rest | SSE-KMS with the AWS managed key `aws/s3` |
| Deny uploads without encryption | Bucket policy denying `s3:PutObject` without `x-amz-server-side-encryption: aws:kms` |
| Control who can access the keys, no management or rotation | AWS managed KMS key: AWS rotates it automatically, access controlled with IAM and CloudTrail auditing |
| Unknown access pattern | S3 Intelligent-Tiering |
| Lowest possible cost | Intelligent-Tiering, S3 Bucket Keys, Gateway VPC endpoint |
| Control who can access objects | IAM roles and policies, bucket policy, Block Public Access |

---

## 3. Architecture

![Architecture diagram](architecture.png)

> Diagram: see the Eraser file, diagram "Project 10 - Encrypted Highly Available Object Storage on S3".

### Architecture Flow

1. Users reach the application through Amazon Route 53 and an Application Load Balancer.
2. The application runs on servers in two Availability Zones inside a VPC.
3. The servers use an IAM role to call Amazon S3. They never hold long-term credentials.
4. Traffic to S3 goes through a gateway VPC endpoint, so it stays on the AWS network at no extra cost.
5. Every `PutObject` request includes server-side encryption with AWS KMS (SSE-KMS).
6. The bucket policy denies any upload that does not request SSE-KMS.
7. S3 asks AWS KMS for a data key using the AWS managed key `aws/s3` and stores the object encrypted.
8. S3 Intelligent-Tiering moves objects between access tiers automatically.
9. AWS CloudTrail records object and key API calls. Amazon CloudWatch collects metrics.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3:** Highly available, durable object storage with unlimited scale.
- **S3 Intelligent-Tiering:** Moves objects between frequent and infrequent access tiers automatically, with no retrieval fees.
- **AWS KMS (AWS managed key):** Encrypts objects with a key AWS manages and rotates, while access remains controlled through IAM and audited in CloudTrail.
- **S3 Bucket Policy:** Denies uploads without encryption and restricts access.
- **AWS IAM:** Defines which roles and users can read, write and use the key.
- **Gateway VPC Endpoint:** Private, free connectivity from the VPC to S3.
- **AWS CloudTrail and Amazon CloudWatch:** Auditing and monitoring.

### Example Bucket Policy (deny unencrypted uploads)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedUploads",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::my-app-bucket/*",
      "Condition": {
        "StringNotEquals": {
          "s3:x-amz-server-side-encryption": "aws:kms"
        }
      }
    }
  ]
}
```

### How the Services Work Together

- **Step 1 – Upload:** The application calls `PutObject` with SSE-KMS.
- **Step 2 – Enforce:** The bucket policy rejects the request if encryption is missing.
- **Step 3 – Encrypt:** S3 uses KMS to encrypt the object at rest.
- **Step 4 – Store:** S3 stores the object across multiple Availability Zones.
- **Step 5 – Optimize:** Intelligent-Tiering shifts the object between tiers as access changes.
- **Step 6 – Control and audit:** IAM decides who can read objects and use the key. CloudTrail logs every call.

### Why Not the Other Options

| Option | Why it falls short |
|---|---|
| SSE-S3 | Simple and free, but gives no control over who can use the key and no key-level audit trail |
| SSE-KMS with a customer managed key | Meets access control, but adds key management and rotation work that is not required |
| SSE-C | The customer must supply and manage keys on every request |
| S3 Standard only | Higher cost when the access pattern is unknown |
| S3 Standard-IA or Glacier | Retrieval fees or delays if the access pattern guess is wrong |
| EBS or EFS | Not unlimited, higher cost, not object storage |

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Durable, scalable object storage |
| S3 Intelligent-Tiering | Automatic cost optimization for unknown access patterns |
| AWS KMS (AWS managed key) | Encryption keys managed and rotated by AWS |
| S3 Bucket Policy | Enforce encryption and restrict access |
| AWS IAM | Control who can access objects and keys |
| Gateway VPC Endpoint | Private, free path to S3 |
| AWS CloudTrail | Audit object and key usage |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Takeaways

Remember these relationships:

- **Highly available, durable, unlimited:** Amazon S3.
- **Unknown access pattern, lowest cost:** S3 Intelligent-Tiering.
- **Encrypt at rest, control key access, no key management:** SSE-KMS with the AWS managed key.
- **Deny unencrypted uploads:** Bucket policy with a condition on `s3:x-amz-server-side-encryption`.
- **Control who can access data:** IAM roles and policies, bucket policy, Block Public Access.
- **Reduce KMS request cost:** Enable S3 Bucket Keys.
