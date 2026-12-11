# AWS Architecture Scenario #037
## Protected Global Static Website with Amazon S3, Amazon CloudFront, AWS WAF and AWS Shield

**Topics:** Amazon S3, Amazon CloudFront, AWS WAF, AWS Shield Standard, Geographic Restrictions
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs a cost-effective solution to serve the static content of a website hosted on AWS.

- The solution must serve a global user base.
- It must be scalable and highly available.
- It must be resilient against malicious internet traffic.
- It must be protected from new common vulnerabilities.
- It must be able to block traffic from certain countries.
- It must need the least ongoing overhead.

**Business challenge:** How can a static website reach users worldwide, stay up under attack, and block unwanted traffic, without servers or manual rule updates?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Static content at low cost | Amazon S3 bucket |
| Global user base, low latency | Amazon CloudFront edge locations |
| Scalable and highly available | S3 and CloudFront scale automatically and are highly available |
| Resilient against malicious internet traffic | AWS Shield Standard (DDoS protection, included with CloudFront) |
| Protection from new common vulnerabilities | AWS WAF with AWS managed rule groups, which AWS keeps updated |
| Block traffic from certain countries | CloudFront geographic restrictions or an AWS WAF geo match rule |
| Least ongoing overhead | Managed services, with no servers or rule maintenance |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud. Amazon CloudFront serves the users from the edge, and the Amazon S3 bucket is in one Region (us-east-1).

1. The global users request the website from Amazon CloudFront.
2. AWS Shield Standard protects CloudFront against common DDoS attacks, automatically.
3. AWS WAF, attached to the CloudFront distribution, checks every request with AWS managed rule groups against common web vulnerabilities.
4. A geo match rule, or the CloudFront geographic restriction, blocks the requests from the unwanted countries.
5. Allowed requests are served from the CloudFront edge cache.
6. On a cache miss, CloudFront gets the content from the Amazon S3 bucket, which is the origin and accepts requests only from CloudFront.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3:** Stores the static content at low cost.
- **Amazon CloudFront:** Delivers the content globally with caching.
- **AWS WAF with managed rules:** Blocks common vulnerabilities and the unwanted countries.
- **AWS Shield Standard:** Automatic DDoS protection at no extra cost.
- **Origin access control:** Keeps the S3 bucket private, reachable only through CloudFront.

### How the Services Work Together

- **Step 1 – Store:** Put the static content in an Amazon S3 bucket.
- **Step 2 – Deliver:** Create an Amazon CloudFront distribution with the bucket as the origin.
- **Step 3 – Protect:** Attach an AWS WAF web ACL with AWS managed rule groups.
- **Step 4 – Block:** Block the countries with a geo match rule or the CloudFront geographic restriction.
- **Step 5 – Lock down:** Use an origin access control so users cannot reach S3 directly.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Static content storage |
| Amazon CloudFront | Global edge delivery and caching |
| AWS WAF | Filters web requests, with managed rules and geo match |
| AWS Shield Standard | Automatic DDoS protection |
| AWS Shield Advanced | Extra DDoS protection and support, at a higher cost |
| Origin access control | Restricts the S3 bucket to CloudFront |

---

## 6. Why We Should Not Think About the Other Options

- **Web servers on EC2 instances:** They cost more, need patching and scaling, and are not global at the edge.
- **S3 website hosting without CloudFront:** It serves from one Region, so global latency is high, and AWS WAF cannot be attached to it.
- **Custom blocking rules written and maintained by the company:** They need ongoing work to follow new vulnerabilities, while AWS managed rule groups are updated by AWS.
- **AWS Shield Advanced:** It adds a high monthly cost that this cost-effective static site does not need, as Shield Standard is included.

---

## 7. Takeaways

Remember these relationships:

- **Static content for a global audience:** Amazon S3 with Amazon CloudFront.
- **Protection from new common vulnerabilities with no upkeep:** AWS WAF managed rule groups.
- **Block certain countries:** CloudFront geographic restrictions or an AWS WAF geo match rule.
- **DDoS protection at no extra cost:** AWS Shield Standard.
- **Keep S3 private:** Origin access control.
