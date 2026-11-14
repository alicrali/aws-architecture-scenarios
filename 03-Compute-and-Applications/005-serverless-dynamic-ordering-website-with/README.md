# AWS Architecture Scenario #005
## Serverless Dynamic Ordering Website with S3, API Gateway, Lambda, DynamoDB and CloudFront

**Topics:** Amazon S3, Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon DynamoDB
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is building a new dynamic ordering website.

- Server maintenance and patching must be minimized.
- The website must be highly available.
- Read and write capacity must scale as quickly as possible to meet changes in user demand.

**Business challenge:** How can a dynamic website run with no servers to patch while scaling every tier instantly?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| No server maintenance or patching | Serverless services (S3, API Gateway, Lambda, DynamoDB) |
| Serve static content | Amazon S3 |
| Serve dynamic content | Amazon API Gateway + AWS Lambda |
| Instant read/write scaling | Amazon DynamoDB on-demand capacity |
| Fast, highly available delivery | Amazon CloudFront |
| Multi-AZ resilience | Lambda across Availability Zones, managed multi-AZ DynamoDB |

---

## 3. Architecture 

![Architecture diagram](architecture.png)


### Architecture Flow

1. Users reach the website through Amazon Route 53 and Amazon CloudFront.
2. CloudFront serves static content (HTML, CSS, JS, images) from Amazon S3.
3. Dynamic requests (view menu, place order) go to Amazon API Gateway.
4. API Gateway invokes AWS Lambda functions running across two Availability Zones in the VPC.
5. Lambda reads and writes orders in Amazon DynamoDB through a gateway VPC endpoint.
6. Amazon CloudWatch collects logs and metrics from every tier.

---

## 4. Recommended AWS Solution

**Option A is the intended correct answer.**

The architecture uses:

- **Amazon S3:** Hosts static content with no servers to manage.
- **Amazon API Gateway:** Managed front door for dynamic requests.
- **AWS Lambda:** Serverless compute that scales automatically.
- **Amazon DynamoDB (on-demand):** Scales reads and writes instantly with no capacity planning.
- **Amazon CloudFront:** Global caching, low latency and HTTPS delivery.

### How the Services Work Together

- **Step 1 – Request:** The user opens the site and CloudFront receives the request.
- **Step 2 – Static content:** CloudFront returns cached or S3-hosted static files.
- **Step 3 – Dynamic call:** The browser calls the API through API Gateway.
- **Step 4 – Compute:** API Gateway triggers Lambda, which runs in multiple AZs.
- **Step 5 – Data:** Lambda reads and writes DynamoDB, which scales on demand.
---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Static website content |
| Amazon CloudFront | CDN and edge delivery |
| Amazon API Gateway | Managed API front door |
| AWS Lambda | Serverless compute |
| Amazon DynamoDB on-demand | Instant read/write scaling |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon Cognito (optional) | User authentication |

---

## 6. Takeaways

Remember these relationships:

- **Minimize maintenance and patching:** Serverless, no EC2.
- **Scale read and write as quickly as possible:** DynamoDB on-demand.
- **Aurora Auto Scaling:** Scales read replicas only, slower than DynamoDB on-demand.
- **Provisioned capacity:** Needs planning. On-demand adapts instantly.
- **S3 + CloudFront:** Standard pattern for static content.
- **API Gateway + Lambda:** Standard pattern for serverless dynamic content.
