# AWS Architecture Scenario #040
## Highly Available Two-Tier Web Application with ALB TLS Termination, Private Subnets, and Amazon RDS MySQL Multi-AZ

**Topics:** Amazon VPC, Application Load Balancer, AWS Certificate Manager, NAT Gateway, Amazon RDS MySQL Multi-AZ, EC2 Auto Scaling, Route Tables
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs to host a two-tier web application on AWS. The web/app tier runs on Amazon EC2 instances, and the database tier runs on Amazon RDS MySQL.

- For security reasons, the two tiers cannot share a routing table.
- The two tiers must not be accessible from the internet, yet they need internet access for updates.
- Traffic to the application tier must be received from an elastic load balancer only.
- The VPC design must use the minimum number of subnets.
- Client traffic must be protected in flight, but the company does not want to load certificates on the EC2 instances to manage HTTPS, to reduce instance size and cost.
- The design must be highly available and fault tolerant in one Region.

**Business challenge:** How can a private, encrypted, highly available two-tier application be built with the fewest subnets and no certificates on the web servers?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Two tiers cannot share a routing table | Separate private subnets and separate route tables for the app tier and the database tier |
| Tiers not accessible from the internet | Private subnets with no route from an internet gateway |
| Tiers need internet access for updates | NAT gateways in public subnets, with a default route from each private route table |
| App tier receives traffic from the load balancer only | Security group on the instances that allows traffic only from the load balancer security group |
| Protect client traffic in flight without certificates on EC2 | HTTPS listener on the Application Load Balancer with an AWS Certificate Manager (ACM) certificate |
| Highly available and fault tolerant in one Region | Two Availability Zones, an EC2 Auto Scaling group, a NAT gateway in each zone, and RDS Multi-AZ |
| Minimum number of subnets | Six subnets: two public, two private app, two private database |
| Database tier on RDS MySQL | Amazon RDS for MySQL Multi-AZ deployment |
| Monitoring | Amazon CloudWatch |

### Subnet and Route Table Design

| Subnet | Availability Zone | Contains | Route Table | Default Route |
|---|---|---|---|---|
| Public subnet A | A | ALB node, NAT gateway A | Public route table | Internet gateway |
| Public subnet B | B | ALB node, NAT gateway B | Public route table | Internet gateway |
| Private app subnet A | A | EC2 instances | App route table A | NAT gateway A |
| Private app subnet B | B | EC2 instances | App route table B | NAT gateway B |
| Private DB subnet A | A | RDS primary | DB route table A | NAT gateway A |
| Private DB subnet B | B | RDS standby | DB route table B | NAT gateway B |

The app tier and the database tier never share a route table.

### Security Group Design

| Security Group | Inbound Rule |
|---|---|
| ALB security group | HTTPS (443) from the internet |
| App tier security group | HTTP from the ALB security group only |
| Database security group | MySQL (3306) from the app tier security group only |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), in one VPC across two Availability Zones.

1. Clients send HTTPS requests from the internet through the internet gateway to the Application Load Balancer in the public subnets.
2. The Application Load Balancer terminates TLS with a certificate from AWS Certificate Manager, so the EC2 instances need no certificates.
3. The Application Load Balancer forwards the requests to EC2 instances in an Auto Scaling group in the private app subnets.
4. The instances accept traffic only from the load balancer security group.
5. The instances read and write data in Amazon RDS MySQL in the private database subnets.
6. RDS keeps a synchronous standby in the second Availability Zone and fails over automatically.
7. For updates, the private tiers use the NAT gateway in the public subnet of their own Availability Zone to reach the internet.
8. Amazon CloudWatch, in the Region, monitors the load balancer, the instances, and the database.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon VPC with six subnets:** Two public, two private app, and two private database subnets across two Availability Zones.
- **Application Load Balancer with an ACM certificate:** Receives all client traffic and encrypts it in flight, with no certificates on the instances.
- **EC2 Auto Scaling group across two Availability Zones:** Runs the web/app tier and replaces failed instances.
- **NAT gateway in each Availability Zone:** Gives the private tiers outbound-only internet access for updates.
- **Amazon RDS MySQL Multi-AZ:** Provides a highly available database with automatic failover.
- **Separate route tables per tier:** Keep the app tier and the database tier from sharing a route table.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Receive:** The ALB accepts HTTPS from clients in the public subnets.
- **Step 2 – Decrypt:** The ALB terminates TLS with the ACM certificate.
- **Step 3 – Forward:** The ALB sends traffic to the app tier over private addresses.
- **Step 4 – Store:** The app tier uses RDS MySQL in the private database subnets.
- **Step 5 – Update:** Each private tier reaches the internet for updates through its zone's NAT gateway.
- **Step 6 – Recover:** If a zone fails, the other zone keeps serving and RDS fails over.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Application Load Balancer | Receives client traffic and terminates HTTPS |
| AWS Certificate Manager | Provides the TLS certificate for the load balancer |
| Amazon EC2 Auto Scaling | Keeps the app tier running across Availability Zones |
| NAT Gateway | Outbound-only internet access for private subnets |
| Internet Gateway | Lets the public subnets reach the internet |
| Amazon RDS MySQL Multi-AZ | Managed database with a standby and automatic failover |
| Security Groups | Allow the app tier to receive traffic from the load balancer only |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **One route table for both tiers:** This breaks the requirement that the tiers cannot share a routing table.
- **Certificates on the EC2 instances:** This increases instance size and cost and adds certificate management, which the company wants to avoid. Terminating TLS on the ALB with ACM removes it.
- **EC2 instances in public subnets:** The instances would be reachable from the internet, and the tiers must not be.
- **A single NAT gateway:** An outage in its Availability Zone would cut off updates for the other zone, so it is not fault tolerant.
- **RDS in a single Availability Zone:** The database would be a single point of failure.
- **Fewer than six subnets:** A highly available design needs two Availability Zones, and the load balancer, the app tier, and the database tier each need their own subnet in each zone, because the tiers cannot share route tables.

---

## 7. Takeaways

Remember these relationships:

- **Protect traffic in flight without certificates on EC2:** HTTPS on the Application Load Balancer with an ACM certificate.
- **Private tiers that still need updates:** NAT gateways in public subnets.
- **Tiers that cannot share a route table:** Separate subnets with separate route tables.
- **Traffic to the app tier from the load balancer only:** Security group that allows the load balancer security group.
- **Highly available in one Region:** Two Availability Zones, Auto Scaling, a NAT gateway in each zone, and RDS Multi-AZ.
- **Minimum subnets for this design:** Six, which is two public, two private app, and two private database.
- **RDS note:** RDS patches its own instances, so the database route to the NAT gateway is included only to meet the requirement that both tiers have internet access.
