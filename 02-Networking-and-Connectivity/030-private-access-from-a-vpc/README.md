# AWS Architecture Scenario #030
## Private Access from a VPC to Amazon S3 with a Gateway VPC Endpoint

**Topics:** Amazon S3, Gateway VPC Endpoint, Amazon VPC, Route Tables, Private Connectivity
**Difficulty:** Beginner

---

## 1. Real-World Business Problem

A company runs its legacy web application on AWS.

- The web application server runs on an Amazon EC2 instance in the public subnet of a VPC.
- The server collects images from customers and stores them on a locally attached Amazon EBS volume.
- The image files are uploaded every night to an Amazon S3 bucket for backup.
- The uploads currently reach Amazon S3 through the public endpoint.
- Traffic to Amazon S3 must not use the public endpoint.

**Business challenge:** How can an EC2 instance reach Amazon S3 without the traffic using the public endpoint?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Traffic to S3 must not use the public endpoint | Gateway VPC endpoint for Amazon S3 |
| Keep the traffic on the AWS network | Gateway endpoint reaches S3 privately from the VPC |
| EC2 instance finds the endpoint | Subnet route table entry that points S3 traffic to the endpoint |
| Control who can use the endpoint | Endpoint policy and S3 bucket permissions |
| No extra infrastructure | Gateway endpoints add no servers to manage |
| Monitoring | Amazon CloudWatch and AWS CloudTrail |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC.

1. Customers upload images to the web application server on the Amazon EC2 instance in the public subnet.
2. The server stores the images on the attached Amazon EBS volume.
3. Every night, the backup job uploads the image files to the Amazon S3 bucket.
4. The subnet route table sends the S3 traffic to the gateway VPC endpoint.
5. The gateway VPC endpoint carries the traffic to Amazon S3 without using the public endpoint.
6. Amazon CloudWatch, in the Region, monitors the instance.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Gateway VPC endpoint for Amazon S3:** Private connection from the VPC to S3, with the necessary permissions for the VPC.
- **Subnet route table:** Configured to use the gateway VPC endpoint for S3 traffic.
- **Amazon S3 bucket:** Stores the backup copy of the images.
- **Amazon EC2 instance with Amazon EBS:** Runs the web application and stores the images.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Create:** Create a gateway VPC endpoint for Amazon S3 in the VPC.
- **Step 2 – Permit:** Give it the necessary permissions for the VPC.
- **Step 3 – Route:** Update the subnet route table to use the endpoint.
- **Step 4 – Upload:** The nightly upload now travels to S3 through the endpoint.
- **Step 5 – Verify:** Confirm the traffic no longer uses the public endpoint.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Gateway VPC endpoint | Private route from a VPC to Amazon S3 or DynamoDB |
| Amazon VPC route table | Directs S3 traffic to the endpoint |
| Amazon S3 | Backup storage for the images |
| Amazon S3 access points | Manage access to shared bucket data, not a network path |
| AWS Direct Connect | Dedicated link between on premises and AWS |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **Move the S3 bucket inside the VPC:** S3 buckets are regional services and cannot be placed inside a VPC.
- **S3 access point for the EC2 instance inside the VPC:** An access point simplifies permissions for a bucket, but by itself it does not change the network path, so traffic can still use the public endpoint.
- **AWS Direct Connect between the VPC and S3:** Direct Connect links an on-premises network to AWS, so it does not apply to an EC2 instance already inside AWS.

---

## 7. Takeaways

Remember these relationships:

- **Reach S3 from a VPC without the public endpoint:** Gateway VPC endpoint.
- **Gateway endpoints:** Used for Amazon S3 and Amazon DynamoDB, with a route table entry.
- **S3 buckets:** Regional services that do not live inside a VPC.
- **S3 access points:** Simplify access management, but are not a private network path on their own.
- **Direct Connect:** For on-premises to AWS connectivity, not for traffic between AWS resources.
- **EC2 in a VPC to S3 without the public endpoint:** Gateway VPC endpoint plus a route table entry.
