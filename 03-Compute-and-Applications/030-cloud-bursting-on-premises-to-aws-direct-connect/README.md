# AWS Architecture Scenario #030
## Cloud Bursting from On-Premises to AWS with Route 53, ALB, Auto Scaling and Direct Connect

**Topics:** Amazon Route 53, Application Load Balancer, Amazon EC2 Auto Scaling, AWS Direct Connect, Virtual Private Gateway, Amazon CloudWatch
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company runs a multi-tier online application on-premises and needs cloud bursting on AWS.

- AWS will extend the on-premises application whenever additional capacity is required.
- The architecture in AWS must be scalable and highly available.
- The on-premises database tier serves both the on-premises and the AWS environments.
- A Direct Connect connection is already in place.

**Business challenge:** How can the company absorb traffic spikes in AWS while keeping the database on-premises and avoiding a permanent investment in extra hardware?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Cloud bursting when extra capacity is needed | Route 53 weighted routing between the on-premises site and AWS |
| Scalable in AWS | Amazon EC2 Auto Scaling behind an Application Load Balancer |
| Highly available in AWS | Two Availability Zones, ALB and Auto Scaling health replacement |
| On-premises database used by both sides | Private connectivity over AWS Direct Connect |
| Direct Connect already in place | Private virtual interface to a Virtual Private Gateway attached to the VPC |
| Same application in both places | Golden AMI and launch template matching the on-premises application |
| Detect overload and trigger scaling | Amazon CloudWatch metrics and alarms |
| Resilient connectivity | Site-to-Site VPN as a backup path (optional) |

---

## 3. Architecture

![Architecture diagram](architecture.png)

> Diagram: see the Eraser file, diagram "Project 13 - Cloud Bursting from On-Premises to AWS".

### Architecture Flow

1. Users resolve the application domain through Amazon Route 53.
2. Route 53 uses weighted routing with health checks. Most traffic goes to the on-premises load balancer during normal load.
3. When on-premises capacity is exhausted, the weight toward AWS is raised and traffic bursts to the AWS Application Load Balancer.
4. The ALB distributes requests across EC2 instances in an Auto Scaling group spanning two Availability Zones.
5. Instances launch from a golden AMI and launch template that match the on-premises application.
6. The AWS instances reach the on-premises database through the Virtual Private Gateway and the existing Direct Connect private virtual interface.
7. A Site-to-Site VPN provides an encrypted backup path if Direct Connect fails.
8. Amazon CloudWatch collects metrics that drive Auto Scaling and alarms.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon Route 53:** Weighted routing and health checks to shift traffic between on-premises and AWS.
- **Application Load Balancer:** Distributes burst traffic across Availability Zones.
- **Amazon EC2 Auto Scaling:** Adds and removes instances automatically as demand changes.
- **Golden AMI and launch template:** Keep AWS servers identical to the on-premises application.
- **AWS Direct Connect and Virtual Private Gateway:** Private, low-latency access to the on-premises database.
- **Site-to-Site VPN (optional):** Backup connectivity for the database path.
- **Amazon CloudWatch:** Monitoring, alarms and scaling triggers.

### How the Services Work Together

- **Step 1 – Normal load:** Route 53 sends most users to the on-premises site.
- **Step 2 – Spike detected:** On-premises capacity runs out or health checks fail.
- **Step 3 – Burst:** Route 53 weight shifts toward the AWS ALB.
- **Step 4 – Scale:** Auto Scaling launches instances from the launch template across two AZs.
- **Step 5 – Data:** Burst instances read and write the on-premises database over Direct Connect.
- **Step 6 – Scale in:** When the spike ends, the weight returns to on-premises and Auto Scaling terminates the extra instances.

### Design Notes

- Weighted routing supports gradual bursting. Failover routing is the simpler alternative if on-premises is strictly primary.
- Keep the Route 53 record TTL low so traffic shifts quickly.
- The database stays on-premises, so size the Direct Connect bandwidth for the burst traffic and watch latency.
- Optional: use Amazon ElastiCache in AWS to reduce calls to the on-premises database.
- The Auto Scaling group should span two or more AZs.

### Why Not the Other Options

| Option | Why it falls short |
|---|---|
| Migrating the database to AWS | Not asked for and the database must stay on-premises |
| Site-to-Site VPN only | Direct Connect already exists and gives more consistent performance |
| Fixed number of EC2 instances | Not scalable and wastes cost when idle |
| Single Availability Zone | Not highly available |
| AWS Application Migration Service | Used to migrate servers, not to burst |

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Route 53 | Weighted routing and health checks between sites |
| Application Load Balancer | Load balancing in AWS |
| EC2 Auto Scaling | Elastic burst capacity |
| AMI and launch template | Consistent server configuration |
| AWS Direct Connect | Dedicated private link to the on-premises database |
| Virtual Private Gateway | VPC endpoint of the private connection |
| Site-to-Site VPN | Encrypted backup connectivity |
| Amazon CloudWatch | Metrics, alarms and scaling triggers |

---

## 6. Takeaways

Remember these relationships:

- **Cloud bursting:** Route 53 weighted routing plus Auto Scaling in AWS.
- **Scalable and highly available in AWS:** ALB and Auto Scaling across two or more AZs.
- **On-premises database from AWS:** Direct Connect private virtual interface through a Virtual Private Gateway.
- **Backup for Direct Connect:** Site-to-Site VPN.
- **Identical servers on both sides:** Golden AMI and launch template.
- **Burst traffic and scale in:** Pay for AWS capacity only while the spike lasts.
