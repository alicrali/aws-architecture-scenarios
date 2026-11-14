# AWS Architecture Scenario #011
## Modernizing an ASP.NET Application with AWS App2Container and Amazon ECS on AWS Fargate

**Topics:** AWS App2Container, Amazon ECS, AWS Fargate, AWS CloudFormation, Amazon CloudWatch, Containers
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company runs an on-premises application that uses ASP.NET on Linux machines.

- The application is resource-intensive and serves customers directly.
- The company wants to modernize the application to .NET.
- The application must run on containers.
- The application must scale based on Amazon CloudWatch metrics.
- The company wants to reduce the time spent on operational maintenance.

**Business challenge:** How can an existing .NET application be containerized and run on AWS, scaling on metrics, without managing servers or clusters?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Containerize the existing .NET application | AWS App2Container (A2C) |
| Run the application on containers | Amazon ECS |
| No servers or instances to manage | AWS Fargate (serverless compute for containers) |
| Scale based on CloudWatch metrics | ECS service auto scaling driven by Amazon CloudWatch metrics |
| Repeatable deployment | AWS CloudFormation template |
| Least operational overhead | Fargate removes EC2 instance management and patching |
| Resource-intensive workload | Fargate tasks sized with the CPU and memory the application needs |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. AWS App2Container analyzes the on-premises ASP.NET application and builds a container image.
2. The container image is stored in Amazon ECR.
3. An AWS CloudFormation template deploys the application to Amazon ECS on AWS Fargate.
4. Customers send requests to the application running in Fargate tasks.
5. Amazon CloudWatch collects the application metrics.
6. ECS service auto scaling adds or removes tasks based on the CloudWatch metrics.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS App2Container:** Containerizes the existing application and generates deployment artifacts.
- **Amazon ECR:** Holds the container image.
- **AWS CloudFormation:** Deploys the stack the same way every time.
- **Amazon ECS on AWS Fargate:** Runs the containers with no servers to manage.
- **Amazon CloudWatch:** Metrics that drive scaling, plus monitoring and alerting.

### How the Services Work Together

- **Step 1 – Containerize:** App2Container turns the application into a container image.
- **Step 2 – Store:** The image is pushed to Amazon ECR.
- **Step 3 – Deploy:** CloudFormation creates the ECS service on Fargate.
- **Step 4 – Serve:** Fargate tasks handle customer traffic.
- **Step 5 – Scale:** CloudWatch metrics trigger ECS service auto scaling.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS App2Container | Containerizes existing .NET and Java applications |
| Amazon ECS | Container orchestration |
| AWS Fargate | Serverless compute for containers, no instances to manage |
| AWS CloudFormation | Infrastructure as code deployment |
| Amazon CloudWatch | Metrics for scaling, plus monitoring |
| AWS App Runner | Runs containers from images or source code, but does not containerize existing applications |
| Amazon EKS | Managed Kubernetes, more to operate than ECS on Fargate |

---

## 6. Why We Should Not Think About the Other Options

- **App2Container + ECS on Amazon EC2:** You must patch, scale, and manage the EC2 instances, which is more operational work than Fargate.
- **App Runner to containerize + ECS on Fargate:** App Runner does not containerize an existing application and does not deploy to ECS. It is a separate service that runs containers on its own.
- **App Runner to containerize + EKS on EC2:** The App Runner part is wrong for the same reason, and Kubernetes plus EC2 nodes is the highest operational overhead of all the options.

---

## 7. Takeaways

Remember these relationships:

- **Containerize an existing .NET or Java app:** AWS App2Container.
- **Least operational overhead for containers:** AWS Fargate, so there are no instances to manage.
- **Scale on CloudWatch metrics:** ECS service auto scaling.
- **App Runner:** Runs containers on its own, it is not a tool for containerizing applications or deploying to ECS or EKS.
- **Modernize to containers + low overhead:** App2Container, CloudFormation, and ECS on Fargate.
