# AWS Architecture Scenario #045
## Low-Latency Multi-Region VoIP over UDP with AWS Global Accelerator and Network Load Balancers

**Topics:** AWS Global Accelerator, Network Load Balancer, UDP, Multi-Region, Automated Failover
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company provides a Voice over Internet Protocol (VoIP) service that uses UDP connections.

- The service runs on Amazon EC2 instances in an Auto Scaling group.
- The company has deployments across multiple AWS Regions.
- Users must be routed to the Region with the lowest latency.
- The company also needs automated failover between Regions.

**Business challenge:** How can UDP traffic be routed to the closest healthy Region and moved to another Region automatically when a Region fails?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| UDP connections | Network Load Balancer (Layer 4, supports UDP) |
| Instances that scale | EC2 Auto Scaling group registered with the NLB target group |
| Route users to the lowest-latency Region | AWS Global Accelerator, using the AWS global network and anycast IP addresses |
| Automated failover between Regions | Global Accelerator health checks on the endpoints |
| Multiple Regions | One NLB endpoint per Region in the accelerator |
| Minimal operational overhead | Managed services |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture spans the AWS global network and two AWS Regions (us-east-1 and eu-west-1). Each Region has one VPC that holds a Network Load Balancer and the Auto Scaling group.

1. VoIP users send UDP traffic to the static anycast IP addresses of an AWS Global Accelerator.
2. Global Accelerator brings the traffic onto the AWS global network at the edge location closest to the user.
3. Global Accelerator routes the traffic to the closest healthy Region, which gives the lowest latency.
4. In each Region, a Network Load Balancer is the Global Accelerator endpoint.
5. The Network Load Balancer sends the UDP traffic to the EC2 instances of the Auto Scaling group, through the target group.
6. If a Region becomes unhealthy, Global Accelerator health checks detect it and send the traffic to the other Region automatically.

---

## 4. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS Global Accelerator | Anycast entry point, latency-based routing and Regional failover for TCP and UDP |
| Network Load Balancer | Layer 4 load balancing, supports UDP |
| EC2 Auto Scaling | Runs and scales the VoIP instances |
| Amazon VPC | Private network in each Region |
| Application Load Balancer | Layer 7 (HTTP and HTTPS) only, no UDP |
| Amazon CloudFront | HTTP and HTTPS content delivery, no UDP |
| Amazon Route 53 | DNS routing, depends on DNS caching for failover |

---

## 5. Why We Should Not Think About the Other Options

- **ALB as the Global Accelerator endpoint:** An Application Load Balancer works at Layer 7 and supports HTTP and HTTPS, not UDP.
- **Route 53 latency record to NLBs, with CloudFront using it as an origin:** CloudFront delivers HTTP and HTTPS content and does not support UDP, so it cannot carry VoIP traffic.
- **Route 53 weighted record to ALBs, with CloudFront:** Weighted routing does not choose the lowest latency, an ALB does not support UDP, and CloudFront does not support UDP.

---

## 6. Takeaways

Remember these relationships:

- **UDP traffic:** Network Load Balancer, not Application Load Balancer.
- **Lowest latency across Regions with fast failover:** AWS Global Accelerator.
- **CloudFront:** HTTP and HTTPS only, not for UDP.
- **Route 53 latency routing:** DNS-based, so failover depends on DNS caching.
- **Auto Scaling group behind a load balancer:** Register it through the target group.
