# AWS Architecture Scenario #022
## Serverless Object Storage with Per-User Quota Tracking and Threshold Notifications

**Topics:** Amazon S3, Amazon API Gateway, AWS Lambda, Amazon DynamoDB, Amazon SNS, Amazon SES, Amazon Cognito
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is building an object storage service with two subscription levels.

- The free tier is limited to 5 GB per user.
- The paid tier is limited to 100 GB per user.
- Every user's storage activity must be tracked.
- Users must be notified when they reach 80% and 95% of their allocated limit.

**Business challenge:** How can a storage service enforce per-user limits, track every upload and delete, and send threshold alerts with no servers to manage?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Object storage | Amazon S3 (one prefix per user) |
| Free tier (5 GB) and paid tier (100 GB) | Tier stored per user in Amazon Cognito group and DynamoDB |
| Track each user's storage activity | S3 event notifications + AWS Lambda + Amazon DynamoDB |
| Notify at 80% of the limit | Amazon SNS topic triggered by the usage tracker |
| Notify at 95% of the limit | Amazon SNS topic triggered by the usage tracker |
| Deliver notifications to users | Amazon SES (email) via SNS |
| Authenticate users and know their tier | Amazon Cognito |
| No server maintenance, scale on demand | Serverless services only |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)

> Diagram: see `project-11-storage-quota.eraserdiagram` (paste into Eraser as a Cloud Architecture diagram).

### Architecture Flow

1. Users reach the service through Amazon Route 53 and Amazon CloudFront.
2. Amazon Cognito authenticates the user and returns a token that includes the tier (free or paid).
3. Upload requests go to Amazon API Gateway, which invokes the **Upload API** Lambda function.
4. The Upload API reads the user's current usage from Amazon DynamoDB and rejects the request if the limit would be exceeded.
5. If allowed, the Upload API returns an S3 presigned URL and the user uploads directly to Amazon S3.
6. S3 sends `ObjectCreated` and `ObjectRemoved` events to the **Usage Tracker** Lambda function.
7. The Usage Tracker updates the user's used bytes in DynamoDB with an atomic counter and writes an entry to the activity log table.
8. When usage crosses 80% or 95%, the Usage Tracker publishes a message to Amazon SNS.
9. SNS triggers Amazon SES, which emails the user.
10. Amazon CloudWatch collects logs and metrics from Lambda and S3.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3:** Durable object storage with one prefix per user (`users/{userId}/...`).
- **Amazon Cognito:** User sign-in and a group per tier (free, paid).
- **Amazon API Gateway + AWS Lambda:** Serverless API that validates quota and issues presigned URLs.
- **S3 Event Notifications + AWS Lambda:** Event-driven usage tracking on every upload and delete.
- **Amazon DynamoDB (on-demand):** Per-user usage counters and an activity log.
- **Amazon SNS + Amazon SES:** Threshold notifications delivered by email.
- **Amazon CloudFront + Route 53:** Fast, highly available entry point.

### Data Model

**UserUsage table**

| Attribute | Example | Purpose |
|---|---|---|
| `userId` (partition key) | `u-1042` | One item per user |
| `tier` | `free` | Determines the limit |
| `limitBytes` | `5368709120` | 5 GB (free) or 107374182400 (100 GB, paid) |
| `usedBytes` | `4294967296` | Updated atomically |
| `notified80` | `true` | Prevents duplicate 80% alerts |
| `notified95` | `false` | Prevents duplicate 95% alerts |

**ActivityLog table**

| Attribute | Example |
|---|---|
| `userId` (partition key) | `u-1042` |
| `timestamp` (sort key) | `2026-11-17T20:13:34Z` |
| `action` | `upload` or `delete` |
| `objectKey` | `users/u-1042/report.pdf` |
| `sizeBytes` | `1048576` |

### Threshold Logic

| Tier | Limit | 80% alert | 95% alert |
|---|---|---|---|
| Free | 5 GB | 4 GB | 4.75 GB |
| Paid | 100 GB | 80 GB | 95 GB |

### How the Services Work Together

- **Step 1: Authenticate.** Cognito identifies the user and the tier.
- **Step 2: Check quota.** The Upload API compares `usedBytes` with `limitBytes` before issuing a presigned URL.
- **Step 3: Upload.** The user uploads straight to S3, so no server handles the file.
- **Step 4: Track.** The S3 event triggers the Usage Tracker, which runs `UpdateItem` with `ADD usedBytes :size` (negative size on delete).
- **Step 5: Evaluate.** The Usage Tracker calculates `usedBytes / limitBytes`.
- **Step 6: Notify.** If usage is at or above 80% and `notified80` is false, it sets the flag with a conditional write and publishes to SNS. The same applies to 95% and `notified95`.
- **Step 7: Reset.** If usage drops below a threshold after deletes, the flag is cleared so the user can be alerted again.

### Design Notes

- Atomic counters and conditional writes keep usage correct when many uploads happen at the same time.
- An optional Amazon SQS queue between S3 and the Usage Tracker adds buffering and retries.
- On upgrade from free to paid, a Lambda function updates `tier` and `limitBytes` and clears the notification flags.
- Presigned URLs should include a `Content-Length` condition so a single upload cannot exceed the remaining quota.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Object storage per user |
| Amazon S3 Event Notifications | Trigger on upload and delete |
| Amazon Cognito | Authentication and tier groups |
| Amazon API Gateway | Managed API front door |
| AWS Lambda | Upload API and Usage Tracker |
| Amazon DynamoDB on-demand | Usage counters and activity log |
| Amazon SNS | Threshold alert fan-out |
| Amazon SES | Email delivery to users |
| Amazon CloudFront | CDN and edge delivery |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Takeaways

Remember these relationships:

- **Track per-user storage activity:** S3 events + Lambda + DynamoDB.
- **Per-user limits (5 GB / 100 GB):** Store the limit per user and check it before upload.
- **Notify at 80% and 95%:** Lambda evaluates thresholds, SNS + SES deliver the message.
- **Avoid duplicate alerts:** Use `notified80` and `notified95` flags with conditional writes.
- **No servers to manage:** S3, Lambda, DynamoDB, SNS, SES and Cognito are all managed.
- **Direct-to-S3 uploads:** Presigned URLs keep large files off the compute layer.
