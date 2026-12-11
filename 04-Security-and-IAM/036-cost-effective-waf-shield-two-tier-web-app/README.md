# AWS Architecture Scenario #036
## Cost-Effective Protection for a Two-Tier Web Application with AWS WAF, AWS Shield Standard and Security Groups

**Topics:** Application Load Balancer, AWS WAF, AWS Shield Standard, Security Groups, DDoS Protection
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs a security solution for a two-tier web application deployed on AWS across two Availability Zones.

- The web application is an auto-scaled fleet of EC2 instances in public subnets, behind an Application Load Balancer.
- The solution must improve the security posture of the application.
- It must minimize the impact of attacks generated from the internet, including DDoS attacks.
- It must be very cost-effective, with the least ongoing overhead.

**Business challenge:** How can an internet-facing application be protected from common web attacks and DDoS at the lowest cost and effort?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Protect against DDoS attacks | AWS Shield Standard, automatic and included at no extra cost |
| Protect against common web attacks | AWS WAF on the Application Load Balancer, with AWS managed rule groups |
| Reduce the exposure of the instances | Security group that accepts traffic only from the load balancer |
| Very cost-effective | Shield Standard is free, and WAF is pay as you go |
| Least ongoing overhead | Managed rule groups are updated by AWS |
| Keep the current architecture | Two Availability Zones, an auto-scaled EC2 fleet behind the ALB |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC that spans two Availability Zones.

1. The internet users send requests to the Application Load Balancer.
2. AWS Shield Standard protects the load balancer automatically against common network and transport layer DDoS attacks.
3. AWS WAF, attached to the Application Load Balancer, checks every request with AWS managed rule groups and blocks malicious ones.
4. The load balancer sends the allowed requests to the auto-scaled EC2 instances in Availability Zones A and B.
5. The instance security group accepts traffic only from the load balancer, so nobody can reach the instances directly from the internet.
6. The Auto Scaling group adds instances when the load grows, which absorbs extra traffic.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS Shield Standard:** Automatic DDoS protection for the load balancer at no extra cost.
- **AWS WAF:** Web ACL with AWS managed rules on the Application Load Balancer.
- **Security groups:** The instances accept traffic only from the load balancer.
- **Auto Scaling group:** Scales the fleet with the load.

### How the Services Work Together

- **Step 1 – DDoS:** Rely on AWS Shield Standard, which is already on for the ALB.
- **Step 2 – Filter:** Attach an AWS WAF web ACL with AWS managed rule groups to the ALB.
- **Step 3 – Restrict:** Set the instance security group to accept traffic only from the ALB security group.
- **Step 4 – Scale:** Keep the Auto Scaling group to handle the traffic increases.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS Shield Standard | Automatic network and transport layer DDoS protection |
| AWS Shield Advanced | Extra DDoS protection and response support, at a high monthly cost |
| AWS WAF | Layer 7 filtering with managed and custom rules |
| Application Load Balancer | Distributes traffic and is the point where WAF attaches |
| Security groups | Allow traffic from the ALB only |
| Amazon GuardDuty | Threat detection, not a protection layer in front of the ALB |

---

## 6. Why We Should Not Think About the Other Options

- **AWS Shield Advanced:** It adds a high fixed monthly cost, which does not meet the very cost-effective requirement for this application.
- **Third-party firewall appliances on EC2:** They cost more and need ongoing management and patching.
- **Custom blocking scripts and network ACL rules written by the company:** They need constant upkeep and do not follow new attacks the way managed rule groups do.
- **Instances that accept traffic from anywhere:** It leaves the instances exposed directly to the internet.

---

## 7. Takeaways

Remember these relationships:

- **DDoS protection at no extra cost:** AWS Shield Standard.
- **Web attacks on an ALB:** AWS WAF with managed rule groups.
- **Reduce exposure of the instances:** Security group that allows the ALB only.
- **Shield Advanced:** Only when the extra protection justifies the cost.
- **Least overhead:** Managed protections that AWS keeps updated.
