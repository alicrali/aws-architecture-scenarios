# AWS Architecture Scenario #007
## Alerting on Amazon EC2 CreateImage API Calls with Amazon EventBridge and Amazon SNS

**Topics:** Amazon EC2, AMI, AWS CloudTrail, Amazon EventBridge, Amazon SNS, Event-Driven Alerting
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company wants to manage Amazon Machine Images (AMIs).

- The company currently copies AMIs to the same AWS Region where the AMIs were created.
- The company needs an application that captures AWS API calls.
- The application must send an alert whenever the Amazon EC2 `CreateImage` API operation is called in the company's account.
- The solution must have the least operational overhead.

**Business challenge:** How can the company get an automatic alert on every AMI creation without writing, running or maintaining custom code or query infrastructure?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Capture AWS API calls | AWS CloudTrail management events |
| Detect only the EC2 `CreateImage` call | Amazon EventBridge rule with an event pattern |
| Send an alert | Amazon SNS topic as the rule target |
| Least operational overhead | Fully managed, serverless, no custom code |
| Near real-time notification | EventBridge matches events as they arrive |
| Same-Region operation | Rule and topic in the Region where AMIs are created |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. A Job Producer (an IAM user, role or automation) calls the EC2 `CreateImage` API to create an AMI.
2. Amazon EC2 handles the call, and AWS CloudTrail records it as a management event.
3. The management event is delivered to Amazon EventBridge.
4. An EventBridge rule matches the event pattern: source `aws.ec2`, detail-type `AWS API Call via CloudTrail`, eventName `CreateImage`.
5. The rule's target is an Amazon SNS topic.
6. Amazon SNS sends the alert to its subscribers (email, SMS or an HTTPS endpoint).

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS CloudTrail:** Records EC2 API calls as management events.
- **Amazon EventBridge rule:** Filters for the `CreateImage` API call.
- **Amazon SNS topic:** Delivers the alert to subscribers.

### How the Services Work Together

- **Step 1 – Capture:** CloudTrail records every EC2 API call in the account.
- **Step 2 – Match:** Create an EventBridge rule with an event pattern for `CreateImage`.
- **Step 3 – Target:** Set an Amazon SNS topic as the rule's target.
- **Step 4 – Subscribe:** Add the administrators' email, SMS or HTTPS endpoint as topic subscribers.
- **Step 5 – Alert:** When anyone calls `CreateImage`, the rule fires and SNS sends the alert.

### Example Event Pattern

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["ec2.amazonaws.com"],
    "eventName": ["CreateImage"]
  }
}
```

---

## 5. Why We Should Not Think About these Options

- **Lambda function querying CloudTrail logs:** Requires custom code, a schedule or trigger, and maintenance, so overhead is higher than a managed rule.
- **CloudTrail + SNS on S3 log delivery + Athena table and queries:** Several services to configure, logs arrive in batches, and the queries are manual and not real-time.
- **SQS FIFO queue as a CloudTrail target + Lambda + SNS:** CloudTrail cannot send logs directly to an SQS queue as a target, and it adds a queue and function to manage.

---

## 6. Takeaways

Remember these relationships:

- **React to an AWS API call:** CloudTrail event + EventBridge rule.
- **Send a notification:** Amazon SNS as the EventBridge target.
- **Least operational overhead:** Managed services with no custom code.
- **Athena on CloudTrail logs:** Investigation and analysis, not alerting.
- **Lambda polling logs:** Works, but adds code to maintain.
- **CreateImage alert:** EventBridge rule, SNS topic.
