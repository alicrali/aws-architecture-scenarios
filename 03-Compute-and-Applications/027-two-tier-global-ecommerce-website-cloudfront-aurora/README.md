# AWS Architecture Scenario #027
## Two-Tier Global E-Commerce Website with CloudFront, S3, ALB, Auto Scaling and Aurora

**Topics:** Amazon CloudFront, Amazon Route 53, AWS Certificate Manager, Amazon S3, Elastic Load Balancing, Amazon EC2 Auto Scaling, Amazon Aurora
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is building a two-tier e-commerce website for a global user base.

- The site serves a mix of dynamic and static content.
- The web/app tier must not be accessible from the Internet.
- HTTPS must be used for user sessions, and the backend compute must not take part in encryption or decryption.
- The solution must be highly available and scalable.
- A custom domain name must be supported.
- A few countries are banned from accessing the content.
- The database is a multi-AZ Aurora database (out of scope).
- User experience is critical and the solution must be cost-effective.

**Business challenge:** How can a global e-commerce site deliver fast HTTPS access, block specific countries and keep the application tier private, without loading the servers with TLS work or overspending?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Mix of static and dynamic content | Amazon S3 for static, application servers for dynamic |
| Global users and great user experience | Amazon CloudFront edge caching and TCP/TLS termination near the user |
| Web/app tier not reachable from the Internet | Private subnets and an internal ALB reached through a CloudFront VPC origin |
| HTTPS for user sessions | CloudFront and ALB HTTPS listeners with AWS Certificate Manager certificates |
| Backend compute not involved in encryption | TLS terminates at CloudFront and the ALB, so EC2 serves plain HTTP inside the VPC |
| Highly available and scalable | Two Availability Zones, ALB and EC2 Auto Scaling |
| Custom domain name | Amazon Route 53 alias record to CloudFront |
| Block a few countries | CloudFront geographic restrictions (or AWS WAF geo match) |
| Multi-AZ Aurora database | Aurora in private database subnets |
| Cost-effective | CloudFront caching, S3 for static content, Auto Scaling to match demand |

---

## 3. Architecture

![Architecture diagram](architecture.png)

> Diagram: see the Eraser file, diagram "Project 12 - Two-Tier Global E-Commerce Website on AWS".

### Architecture Flow

1. Users resolve the custom domain through Amazon Route 53, which points to Amazon CloudFront.
2. CloudFront checks the viewer's country and blocks the banned countries.
3. CloudFront terminates HTTPS using an AWS Certificate Manager (ACM) certificate.
4. Static content (images, CSS, JS) is served from CloudFront cache or Amazon S3, secured with Origin Access Control.
5. Dynamic requests go from CloudFront through a VPC origin to an internal Application Load Balancer.
6. The ALB re-encrypts with its own ACM certificate and forwards plain HTTP to EC2 instances in two Availability Zones.
7. The application servers read and write the multi-AZ Aurora database in private subnets.
8. Amazon CloudWatch collects metrics and drives Auto Scaling.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon Route 53:** Custom domain with an alias record to CloudFront.
- **Amazon CloudFront:** Global edge caching, HTTPS, geographic restriction and lower latency.
- **AWS Certificate Manager:** Free public TLS certificates with automatic renewal.
- **Amazon S3:** Low-cost static content hosting, accessed only by CloudFront.
- **Internal Application Load Balancer:** Distributes traffic across Availability Zones and terminates HTTPS.
- **Amazon EC2 Auto Scaling:** Scales the private web/app tier with demand.
- **Amazon Aurora (multi-AZ):** Database tier in private subnets.

### Security and Network Layout

| Layer | Placement | Access |
|---|---|---|
| CloudFront | Global edge | Public, with country restrictions |
| S3 static bucket | Region | CloudFront only (Origin Access Control), no public access |
| Internal ALB | Private subnets | Reachable only from the CloudFront VPC origin |
| EC2 app servers | Private subnets, two AZs | Allow traffic from the ALB security group only |
| Aurora | Private DB subnets | Allow traffic from the app security group only |

### How the Services Work Together

- **Step 1 – Resolve:** Route 53 sends the user to CloudFront.
- **Step 2 – Filter:** CloudFront blocks banned countries.
- **Step 3 – Secure:** CloudFront terminates HTTPS for the viewer.
- **Step 4 – Static:** Cached static files return from the edge or S3.
- **Step 5 – Dynamic:** CloudFront forwards dynamic calls to the internal ALB over the AWS network.
- **Step 6 – Compute:** EC2 instances in private subnets process the request without doing any TLS work.
- **Step 7 – Data:** The application queries Aurora.

### Why Not the Other Options

| Option | Why it falls short |
|---|---|
| Public ALB and public EC2 | The web/app tier would be reachable from the Internet |
| TLS on every EC2 instance | The backend compute would handle encryption and decryption |
| EC2 serving all static files | Higher cost and slower for global users |
| Route 53 geolocation routing for blocking | Routes traffic but does not reliably block countries |
| Security groups to block countries | Security groups cannot filter by country |
| Single AZ deployment | Not highly available |

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Route 53 | Custom domain DNS |
| Amazon CloudFront | CDN, HTTPS and geo restriction |
| AWS Certificate Manager | TLS certificates |
| Amazon S3 | Static content |
| Internal ALB | Load balancing and TLS termination |
| EC2 Auto Scaling | Scalable private app tier |
| Amazon Aurora multi-AZ | Highly available database |
| AWS WAF (optional) | Geo match rules, rate limiting and web protection |
| Amazon CloudWatch | Monitoring and scaling triggers |

---

## 6. Takeaways

Remember these relationships:

- **Global users and best experience:** CloudFront.
- **Block specific countries:** CloudFront geographic restrictions or AWS WAF geo match.
- **Compute must not handle TLS:** Terminate HTTPS at CloudFront and the ALB with ACM certificates.
- **App tier not Internet accessible:** Private subnets and an internal ALB behind a CloudFront VPC origin.
- **Custom domain:** Route 53 alias record plus an ACM certificate in us-east-1 for CloudFront.
- **Static content:** S3 with CloudFront, never served from EC2.
- **Highly available and scalable:** Two AZs, ALB and Auto Scaling.
