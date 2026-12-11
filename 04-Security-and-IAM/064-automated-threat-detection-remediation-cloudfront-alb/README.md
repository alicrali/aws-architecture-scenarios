# AWS Architecture Scenario #064
## Automated Threat Detection and Remediation for a CloudFront and ALB Web Application

**Topics:** Amazon CloudFront, AWS WAF, AWS Shield Standard, Amazon GuardDuty, Amazon EventBridge, AWS Lambda, Amazon SNS
**Difficulty:** Advanced

---

## 1. Real-World Business Problem

A company needs a security solution for a two-tier web application deployed on AWS across two Availability Zones.

- The web application is an auto-scaled fleet of EC2 instances in public subnets, behind an Application Load Balancer (ALB).
- An Amazon CloudFront distribution serves the content, with the ALB as the origin.
- The solution must include automated detection and remediation of threats from internet sources, including DDoS attacks.
- Its goal is to improve the security posture and minimize the impact of internet-sourced attacks.
- Administrators must be notified by email.
- The solution must be efficient and very cost-effective, with the least ongoing overhead. Minor changes to the current architecture are acceptable.

**Business challenge:** How can threats be blocked at the edge, detected automatically, fixed without a person, and reported to the administrators, at a low cost?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| DDoS protection | AWS Shield Standard on CloudFront and the ALB, automatic and included |
| Block web attacks at the edge | AWS WAF web ACL on the CloudFront distribution |
| Automated detection of threats | Amazon GuardDuty findings |
| Automated remediation | Amazon EventBridge rule that invokes an AWS Lambda function, which adds the attacker IP address to a WAF block list |
| Email to the administrators | Amazon SNS topic with the administrators subscribed by email |
| Only the CloudFront path can reach the ALB | ALB security group that allows the CloudFront managed prefix list (a minor change) |
| Cost-effective with least overhead | Managed services, and event-driven code that runs only on a finding |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon CloudFront serves the users from the edge, and the ALB and the EC2 instances run in one VPC that spans two Availability Zones.

1. The internet users send requests to Amazon CloudFront.
2. AWS Shield Standard protects CloudFront against common DDoS attacks, and AWS WAF filters the requests with managed rules and a block list.
3. CloudFront forwards the allowed requests to the Application Load Balancer, which is the origin.
4. The ALB security group accepts traffic only from CloudFront, so attackers cannot bypass the edge.
5. The ALB sends the requests to the auto-scaled EC2 instances in Availability Zones A and B.
6. Amazon GuardDuty watches for threats and creates a finding when it detects suspicious activity.
7. An Amazon EventBridge rule receives the finding and invokes an AWS Lambda function.
8. The function remediates automatically, by adding the attacker IP address to the AWS WAF block list.
9. The same rule publishes the finding to an Amazon SNS topic, which emails the administrators.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon CloudFront, AWS WAF and AWS Shield Standard:** Edge protection against DDoS and web attacks.
- **Security group restriction:** Lets only CloudFront reach the ALB.
- **Amazon GuardDuty:** Managed threat detection.
- **Amazon EventBridge and AWS Lambda:** Automated remediation of the findings.
- **Amazon SNS:** Email notification to the administrators.

### How the Services Work Together

- **Step 1 – Protect:** Attach AWS WAF to CloudFront, and rely on AWS Shield Standard.
- **Step 2 – Restrict:** Allow only CloudFront to reach the ALB.
- **Step 3 – Detect:** Turn on Amazon GuardDuty.
- **Step 4 – Remediate:** Use an EventBridge rule to run a Lambda function that updates the WAF block list.
- **Step 5 – Notify:** Use the same rule to send the finding to an Amazon SNS topic that emails the administrators.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon CloudFront | Serves the content and is the entry point |
| AWS WAF | Filters requests and holds the block list |
| AWS Shield Standard | Automatic DDoS protection |
| Amazon GuardDuty | Detects threats |
| Amazon EventBridge | Routes the findings to the actions |
| AWS Lambda | Runs the automated remediation |
| Amazon SNS | Emails the administrators |
| AWS Shield Advanced | Extra DDoS protection at a high monthly cost |

---

## 6. Why We Should Not Think About the Other Options

- **AWS Shield Advanced for everything:** It has a high fixed monthly cost, which does not fit a very cost-effective solution.
- **Administrators who review logs and block addresses by hand:** There is no automated remediation, and it needs constant effort.
- **Third-party security appliances on EC2:** They cost more and need ongoing management and patching.
- **WAF without GuardDuty and EventBridge:** It blocks known patterns, but there is no automated detection of new threats and no notification.

---

## 7. Takeaways

Remember these relationships:

- **Edge protection against DDoS and web attacks:** CloudFront with AWS Shield Standard and AWS WAF.
- **Automated detection of threats:** Amazon GuardDuty.
- **Automated remediation:** EventBridge rule that invokes a Lambda function.
- **Email to the administrators:** Amazon SNS topic.
- **Protect the origin:** Allow only CloudFront in the ALB security group.
