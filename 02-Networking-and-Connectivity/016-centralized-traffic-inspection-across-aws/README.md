# AWS Architecture Scenario #016
## Centralized Traffic Inspection Across AWS Accounts with Gateway Load Balancer

**Topics:** Gateway Load Balancer, GWLB Endpoints, AWS Organizations, Network Security, Traffic Inspection, Multi-Account
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

An ecommerce company runs several internal applications in multiple AWS accounts.

- The company uses AWS Organizations to manage its AWS accounts.
- A security appliance in the company's networking account must inspect interactions between applications across AWS accounts.

**Business challenge:** How can traffic from applications in many accounts be sent to one security appliance in the networking account for inspection?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Multiple accounts managed centrally | AWS Organizations |
| One security appliance in the networking account | Appliance fleet behind a Gateway Load Balancer (GWLB) |
| Inspect traffic transparently | GWLB sends traffic to the appliance and returns it after inspection |
| Reach the appliance from application accounts | GWLB endpoints (interface endpoints for GWLB) in each application account |
| Private connectivity across accounts | AWS PrivateLink |
| Scale and balance the appliances | GWLB distributes flows across appliance instances |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. A Gateway Load Balancer is deployed in the networking account, in front of the security appliance.
2. A GWLB endpoint is created in each application account.
3. Traffic from an application is routed to the GWLB endpoint in its account.
4. The endpoint sends the traffic privately to the GWLB in the networking account.
5. The GWLB forwards the traffic to the security appliance for inspection.
6. The appliance returns the inspected traffic to the GWLB, which sends it back toward its destination.
7. Amazon CloudWatch, in the Region, monitors the load balancer and the appliance.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Gateway Load Balancer:** Deployed in the networking account to send traffic to the security appliance.
- **Security appliance:** Inspects the traffic, running behind the GWLB.
- **GWLB endpoints:** Created in the application accounts to send traffic to the GWLB.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Route:** An application's traffic is routed to the GWLB endpoint in its account.
- **Step 2 – Connect:** The endpoint sends the traffic privately to the GWLB in the networking account.
- **Step 3 – Inspect:** The GWLB passes the traffic to the security appliance.
- **Step 4 – Return:** The appliance returns the traffic to the GWLB, and it continues to its destination.
- **Step 5 – Monitor:** CloudWatch tracks load balancer and appliance metrics.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Gateway Load Balancer | Deploys and scales third-party virtual appliances for traffic inspection |
| GWLB endpoint | Sends traffic from a VPC to a GWLB, across accounts |
| AWS Organizations | Central management of multiple accounts |
| AWS PrivateLink | Private connectivity behind the endpoints |
| Network Load Balancer | Layer 4 load balancing, not built for transparent appliance inspection |
| Application Load Balancer | Layer 7 load balancing, not built for transparent appliance inspection |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **NLB + interface VPC endpoint (A):** An NLB with an interface endpoint exposes a service, but it does not transparently pass traffic through an appliance and return it for inspection, as a GWLB does.
- **ALB in the application accounts sending traffic to the appliance (B):** An ALB is an application-layer load balancer, and it is not designed to send traffic through a security appliance.
- **Interface VPC endpoint directly to the appliance (D):** An endpoint needs a service behind it, such as a load balancer, and a plain interface endpoint is not a GWLB endpoint for inspection.

---

## 7. Takeaways

Remember these relationships:

- **Inspect traffic with a third-party security appliance:** Gateway Load Balancer.
- **Reach the GWLB from other accounts or VPCs:** GWLB endpoints in each application account.
- **Centralized security appliance in a networking account:** GWLB in that account, endpoints in the application accounts.
- **NLB and ALB:** Load balance traffic, but are not designed for appliance inspection.
- **Multi-account inspection + security appliance:** GWLB in the networking account plus GWLB endpoints in the application accounts.
