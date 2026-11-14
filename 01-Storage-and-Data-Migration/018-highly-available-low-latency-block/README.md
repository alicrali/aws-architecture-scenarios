# AWS Architecture Scenario #018
## Highly Available Low-Latency Block Storage for a Windows Application with Amazon FSx for NetApp ONTAP

**Topics:** Amazon FSx for NetApp ONTAP, Multi-AZ, iSCSI, Amazon EC2, High Availability
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company runs an on-premises stock trading application on Microsoft Windows Server and wants to move it to the AWS Cloud.

- The solution must be highly available.
- The solution must give low-latency access to block storage across multiple Availability Zones.
- The solution must need the least implementation effort.

**Business challenge:** How can a Windows application keep fast block storage available when one Availability Zone fails, without building and operating its own replication?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Run the Windows trading application | Amazon EC2 instances |
| High availability | Application instances in two Availability Zones, one active and one standby |
| Block storage across multiple Availability Zones | Amazon FSx for NetApp ONTAP Multi-AZ file system, accessed over iSCSI |
| Low latency | SSD-based storage in the same Region as the instances |
| Storage replication between zones | Synchronous replication managed by the FSx file system |
| Least implementation effort | Managed replication and failover for the storage, with no custom replication to build |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC that spans two Availability Zones.

1. Stock traders send requests to the active application server on an EC2 instance in Availability Zone A.
2. The active server reads and writes data on the FSx for NetApp ONTAP file system over iSCSI.
3. The file system has a preferred file server in Availability Zone A and a standby file server in Availability Zone B.
4. FSx replicates the data synchronously between the two file servers.
5. A second EC2 instance in Availability Zone B runs the application in standby mode.
6. If Availability Zone A fails, FSx fails over to the standby file server and the standby application server takes over.
7. Amazon CloudWatch, in the Region, monitors the active instance.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Two Amazon EC2 instances:** One active and one in standby mode, in different Availability Zones.
- **Amazon FSx for NetApp ONTAP Multi-AZ:** A managed file system that provides block storage with built-in replication across two Availability Zones.
- **iSCSI protocol:** Gives the Windows servers block-level access to the storage.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Deploy:** Launch the application on EC2 instances in two Availability Zones.
- **Step 2 – Create storage:** Create an FSx for NetApp ONTAP Multi-AZ file system.
- **Step 3 – Connect:** Access the data from the instances with the iSCSI protocol.
- **Step 4 – Replicate:** FSx replicates the data between the Availability Zones.
- **Step 5 – Fail over:** On a failure, the standby instance and the standby file server take over.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon FSx for NetApp ONTAP | Managed shared storage with iSCSI block access and Multi-AZ replication |
| Amazon EC2 | Hosts the Windows trading application |
| Availability Zones | Fault isolation inside a Region |
| iSCSI | Protocol for block-level access to shared storage |
| Amazon FSx for Windows File Server | File storage over SMB, not block storage |
| Amazon EBS | Block storage tied to one Availability Zone |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **Windows Server cluster + FSx for Windows File Server:** FSx for Windows File Server provides file storage over SMB, not block storage, and building a Windows cluster adds more to set up and operate.
- **Windows Server cluster + EBS gp3 + application-level replication:** An EBS volume exists in only one Availability Zone, so the company must build and maintain its own replication between the volumes, which is a lot of implementation effort.
- **Active/standby EC2 + EBS io2 + EBS-level replication:** EBS does not replicate a volume to another Availability Zone on its own, and no such EBS-level replication feature exists, so the company would again have to build the replication itself.

---

## 7. Takeaways

Remember these relationships:

- **Block storage shared across Availability Zones:** Amazon FSx for NetApp ONTAP Multi-AZ with iSCSI.
- **Amazon EBS:** Tied to one Availability Zone, so cross-zone replication is up to you.
- **Amazon FSx for Windows File Server:** File storage over SMB, not block storage.
- **Built-in replication:** Less implementation effort than application-level or custom replication.
- **Windows server clusters:** More to build and operate than active and standby instances.
- **Windows application + multi-AZ block storage + least effort:** Active and standby EC2 instances with an Amazon FSx for NetApp ONTAP Multi-AZ file system over iSCSI.
