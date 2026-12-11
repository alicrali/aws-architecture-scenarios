# AWS Architecture Scenario #039
## Highly Available Two-Tier Web Application with a Network Load Balancer, Two Elastic IP Addresses and Auto Scaling

**Topics:** Network Load Balancer, Elastic IP Addresses, EC2 Auto Scaling, Multi-AZ, Security Groups, Amazon VPC
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

Design a two-tier web application on AWS that lets users in a company's on-premises network connect to the application.

- The connectivity happens over the internet through the on-premises firewall.
- The company's security policy says access to the application must go through two whitelisted internet IP addresses on the on-premises firewall.
- The application web/app tier must be highly available, scalable, and fault tolerant.
- The database tier design is out of scope.
- Access to the web/app tier must be restricted to traffic from the suggested front-end.

**Business challenge:** How can an application be reached through exactly two fixed public IP addresses, while the servers behind it stay private, scalable, and available if an Availability Zone fails?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Users connect over the internet | Internet-facing front-end through an internet gateway |
| Access through two whitelisted IP addresses | Network Load Balancer with one Elastic IP address per Availability Zone (two zones, two fixed IPs) |
| Highly available and fault tolerant | Web/app tier instances in two Availability Zones |
| Scalable | EC2 Auto Scaling group for the web/app tier |
| Web/app tier reachable only from the front-end | Private subnets, no public IPs, and a security group that allows only the load balancer |
| Front-end limited to the company | Load balancer security group that allows only the on-premises firewall's public IPs |
| Database tier | Out of scope |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC that spans two Availability Zones.

1. Users in the on-premises network reach the application over the internet, and their traffic leaves through the on-premises firewall.
2. The company whitelists two public IP addresses on the firewall. These are the two Elastic IP addresses of the load balancer.
3. The traffic enters the VPC through the internet gateway.
4. An internet-facing Network Load Balancer receives the traffic, with one node and one Elastic IP address in a public subnet in each Availability Zone.
5. The load balancer security group allows inbound traffic only from the on-premises firewall's public IP addresses.
6. The load balancer forwards the traffic to the web/app tier instances in an Auto Scaling group, in private subnets across both Availability Zones.
7. The web/app tier security group allows inbound traffic only from the load balancer's security group, so nothing else can reach it.
8. If an instance or an Availability Zone fails, the load balancer stops sending traffic to it and the Auto Scaling group replaces the instances.
9. Amazon CloudWatch, in the Region, monitors the load balancer and the Auto Scaling group.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Network Load Balancer with Elastic IP addresses:** Internet-facing front-end with one fixed public IP address per Availability Zone, which gives the two addresses for the firewall whitelist.
- **Amazon EC2 Auto Scaling group:** Runs the web/app tier across two Availability Zones and scales with demand.
- **Public and private subnets:** The load balancer sits in public subnets, and the instances sit in private subnets with no public IP addresses.
- **Security groups:** Restrict the front-end to the on-premises IPs and the web/app tier to the front-end.
- **Amazon CloudWatch:** Monitoring, alarms, and scaling metrics.

### How the Services Work Together

- **Step 1 – Network:** Create a VPC with a public and a private subnet in each of two Availability Zones, and attach an internet gateway.
- **Step 2 – Front-end:** Create an internet-facing Network Load Balancer, and assign an Elastic IP address to each of its public subnets.
- **Step 3 – Web/app tier:** Launch an Auto Scaling group across the two private subnets, and register it as the load balancer's target group.
- **Step 4 – Restrict:** Allow the on-premises public IPs into the load balancer, and the load balancer into the instances.
- **Step 5 – Whitelist:** Give the two Elastic IP addresses to the network team to whitelist on the on-premises firewall.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Network Load Balancer | Fast layer 4 front-end that supports a static Elastic IP per Availability Zone |
| Elastic IP address | Fixed public IP address for the whitelist |
| Amazon EC2 Auto Scaling | Scale and replace the web/app tier instances |
| Amazon VPC and subnets | Network layout with public and private subnets across two Availability Zones |
| Internet gateway | Path between the VPC and the internet |
| Security groups | Allow only the front-end into the web/app tier |
| Application Load Balancer | Layer 7 load balancing, but no static IP addresses |
| AWS Global Accelerator | Alternative that gives two static anycast IPs, useful for multiple Regions |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **A single EC2 instance with one Elastic IP:** One whitelisted address is not two, and a single instance is a single point of failure, so it is neither highly available nor scalable.
- **An Application Load Balancer on its own:** Its public IP addresses can change, so they cannot be whitelisted on the firewall.
- **Web/app instances in public subnets with public IPs:** Anyone could reach them directly, which breaks the rule that only the front-end may access the web/app tier.
- **A VPN or AWS Direct Connect link:** The requirement says the connectivity happens over the internet through two whitelisted IPs, so a private link is not what the security policy asks for.

---

## 7. Takeaways

Remember these relationships:

- **Fixed IP addresses for a firewall whitelist:** Network Load Balancer with Elastic IP addresses, or AWS Global Accelerator.
- **Application Load Balancer:** No static IP addresses, so it does not fit a whitelist by itself.
- **High availability:** Instances in at least two Availability Zones behind the load balancer.
- **Scalable and fault tolerant:** EC2 Auto Scaling group that replaces failed instances.
- **Restrict access to the web/app tier:** Private subnets and a security group that allows only the load balancer.
- **Two whitelisted IPs + private, highly available web/app tier:** Network Load Balancer with two Elastic IP addresses in front of an Auto Scaling group in private subnets.
