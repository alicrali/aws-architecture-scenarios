# AWS Architecture Scenario #012
## Hybrid Windows File Storage with Amazon FSx for Windows File Server and Amazon FSx File Gateway

**Topics:** Amazon FSx for Windows File Server, Amazon FSx File Gateway, Hybrid Storage, SMB, AWS Site-to-Site VPN
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has more than 5 TB of file data on Windows file servers that run on premises.

- Users and applications use the data every day.
- The company is moving its Windows workloads to AWS.
- During the move, both AWS and on-premises must access the file storage with minimum latency.
- The solution must minimize operational overhead and require no significant changes to the existing file access patterns.
- The company uses an AWS Site-to-Site VPN connection for connectivity to AWS.

**Business challenge:** How can Windows file data be shared between on premises and AWS with low latency and no change to how users access files?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Windows file shares in AWS | Amazon FSx for Windows File Server |
| Low-latency access from on premises | Amazon FSx File Gateway with a local cache |
| No change to file access patterns | SMB file shares, the same protocol Windows uses today |
| Minimal operational overhead | Fully managed file system and gateway |
| Cloud workloads access the same data | Cloud workloads use FSx for Windows File Server directly |
| Connectivity | AWS Site-to-Site VPN |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture spans the on-premises data center and the AWS Cloud, in one Region (us-east-1), connected by an AWS Site-to-Site VPN.

1. On-premises users and applications access file shares through an Amazon FSx File Gateway.
2. The FSx File Gateway caches frequently used data locally for low latency.
3. The gateway connects over the Site-to-Site VPN to Amazon FSx for Windows File Server in AWS.
4. Amazon FSx for Windows File Server stores the file data as the main copy.
5. Windows workloads running in AWS access FSx for Windows File Server directly.
6. Amazon CloudWatch, in the Region, monitors the file system.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon FSx for Windows File Server:** Managed Windows file system on AWS that holds the data.
- **Amazon FSx File Gateway:** On-premises gateway with a local cache for low-latency access to the FSx file system.
- **AWS Site-to-Site VPN:** Connects the on-premises network to AWS.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Deploy FSx:** Create an Amazon FSx for Windows File Server file system on AWS.
- **Step 2 – Deploy gateway:** Deploy an Amazon FSx File Gateway on premises.
- **Step 3 – Move data:** Move the on-premises file data to the FSx file system through the gateway.
- **Step 4 – Cloud access:** Cloud workloads use FSx for Windows File Server directly.
- **Step 5 – On-premises access:** On-premises workloads use the FSx File Gateway.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon FSx for Windows File Server | Managed Windows (SMB) file storage on AWS |
| Amazon FSx File Gateway | Local cache and low-latency on-premises access to FSx |
| AWS Site-to-Site VPN | Network connection between on premises and AWS |
| Amazon S3 File Gateway | Gateway that stores files as objects in S3 |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **FSx only, with all workloads reconfigured to AWS:** On-premises users would reach the data across the VPN with higher latency, and it does not give local, low-latency access during the move.
- **S3 File Gateway used by on-premises and cloud workloads:** S3 File Gateway stores files as objects in S3 and is not the best fit for Windows file shares, and cloud workloads would have to go through an on-premises gateway.
- **S3 File Gateway with S3 direct access:** Moves the data to object storage and forces workloads to change how they access files, which breaks the requirement of no significant changes.

---

## 7. Takeaways

Remember these relationships:

- **Windows file shares on AWS:** Amazon FSx for Windows File Server.
- **Low-latency on-premises access to FSx:** Amazon FSx File Gateway.
- **S3 File Gateway:** Stores files as S3 objects, so it is not the answer for Windows file server data.
- **No change to file access patterns:** Keep SMB file shares.
- **Hybrid Windows file storage + low latency:** FSx for Windows File Server plus an FSx File Gateway on premises.
