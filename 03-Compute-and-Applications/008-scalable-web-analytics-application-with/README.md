# AWS Architecture Scenario #008
## Scalable Web Analytics Application with Auto Scaling, Spot Instances, ALB and Amazon Aurora

**Topics:** Amazon EC2 Auto Scaling, Spot Instances, Application Load Balancer, Amazon Aurora MySQL, Launch Templates
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company hosts a website analytics application on a single Amazon EC2 On-Demand Instance.

- The analytics software is written in PHP and uses a MySQL database.
- The software, the PHP web server, and the database server all run on the same EC2 instance.
- The application slows down during busy times and returns 5xx errors.
- The application must scale seamlessly, and the solution must be the most cost-effective.

**Business challenge:** How can a single-instance, all-in-one application scale automatically at the lowest cost?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Fix 5xx errors during busy times | Load balancing across multiple instances |
| Scale seamlessly | EC2 Auto Scaling group |
| Repeatable instance setup | AMI of the web application plus a launch template |
| Separate and scale the database | Amazon Aurora MySQL (managed, scalable) |
| Most cost-effective compute | Spot Instances in the Auto Scaling group |
| Distribute traffic | Application Load Balancer |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC.

1. Website visitors send requests to an Application Load Balancer.
2. The Application Load Balancer distributes the requests across the web instances in an Auto Scaling group.
3. The Auto Scaling group launches its instances from a launch template, which uses the AMI of the web application and requests Spot capacity.
4. Each web instance runs the PHP analytics application only, with no database on the instance.
5. All instances read and write to a shared Amazon Aurora MySQL database.
6. When load rises, the Auto Scaling group adds instances. When load falls, it removes them.
7. Amazon CloudWatch, in the Region, monitors the group and the load.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon Aurora MySQL:** Moves the database off the web instance into a managed, scalable service.
- **AMI and launch template:** Capture the web application so every new instance is identical.
- **Amazon EC2 Auto Scaling group:** Adds and removes web instances automatically.
- **Spot Instances:** The launch template requests Spot capacity to cut compute cost.
- **Application Load Balancer:** Spreads traffic across the instances.
- **Amazon CloudWatch:** Monitoring and scaling metrics.

### How the Services Work Together

- **Step 1 – Migrate:** Move the MySQL database to Amazon Aurora MySQL.
- **Step 2 – Image:** Create an AMI of the web application.
- **Step 3 – Template:** Create a launch template that uses the AMI and Spot.
- **Step 4 – Scale:** Create an Auto Scaling group from the launch template.
- **Step 5 – Balance:** Attach an Application Load Balancer to the Auto Scaling group.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon EC2 Auto Scaling | Adds and removes instances automatically |
| Launch template and AMI | Define identical web instances |
| Spot Instances | Low-cost compute for the web tier |
| Application Load Balancer | Distributes traffic across instances |
| Amazon Aurora MySQL | Managed, scalable database shared by all instances |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon Route 53 | DNS routing, not health-aware load balancing here |

---

## 6. Why We Should Not Think About the Other Options

- **RDS + second On-Demand instance + ALB:** Only two fixed instances, so it does not scale seamlessly, and On-Demand costs more than Spot.
- **RDS + second On-Demand instance + Route 53 weighted routing:** Fixed capacity with no automatic scaling, and weighted DNS is not a true load balancer.
- **Aurora + Lambda to resize one instance:** Stopping the instance to change its type causes downtime, and it scales up on a single instance, not out.

---

## 7. Takeaways

Remember these relationships:

- **Seamless scaling:** Auto Scaling group behind an Application Load Balancer.
- **Identical instances:** AMI plus launch template.
- **Lowest compute cost:** Spot Instances.
- **Database on the web instance:** Move it to a managed database such as Aurora so instances stay stateless.
- **Resizing one instance:** Causes downtime and is not seamless scaling.
- **Single-instance app with 5xx errors + low cost:** Aurora, Auto Scaling group with Spot, and an Application Load Balancer.
