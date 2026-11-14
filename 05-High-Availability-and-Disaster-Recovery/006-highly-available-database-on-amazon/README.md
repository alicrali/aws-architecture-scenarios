# AWS Architecture Scenario #006
## Highly Available Database on Amazon EC2 with Multi-AZ Clustering and Replication

**Topics:** Amazon EC2, Availability Zones, Database Replication, Clustering, Automatic Failover
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs to run a critical application on AWS.

- The application's database must run on Amazon EC2.
- The database must be highly available.
- The database must fail over automatically if a disruptive event occurs.

**Business challenge:** How can a self-managed database on EC2 survive the loss of an instance or an Availability Zone without manual intervention?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Database runs on EC2 | Amazon EC2 instances with the database installed |
| High availability | Instances in different Availability Zones |
| Automatic failover | Database cluster with a standby node |
| No data loss on failover | Database replication between the instances |
| Same-Region low latency | Both AZs in one AWS Region |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), inside one VPC that spans two Availability Zones.

1. The critical application (Job Producers) sends reads and writes to the primary database on an EC2 instance in Availability Zone A.
2. The primary database stores its data on an EBS volume in Availability Zone A.
3. A second EC2 instance in Availability Zone B runs the same database as the standby, with its own EBS volume.
4. The two instances are configured as a cluster, and the database replicates data from the primary to the standby.
5. If the primary or its Availability Zone fails, the cluster promotes the standby automatically.
6. The application reconnects to the new primary with no manual recovery.
7. Amazon CloudWatch, in the Region, monitors the primary database instance.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Two Amazon EC2 instances:** One per Availability Zone in the same Region and VPC.
- **Database cluster:** Detects failure and promotes the standby automatically.
- **Database replication:** Keeps the standby data current.
- **Amazon EBS:** One block storage volume attached to each instance.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Deploy:** Launch two EC2 instances in different Availability Zones of one VPC in one Region.
- **Step 2 – Install:** Install the database engine on both instances, each with its own EBS volume.
- **Step 3 – Cluster:** Configure the instances as a cluster with a primary and a standby.
- **Step 4 – Replicate:** Set up database replication from the primary to the standby.
- **Step 5 – Fail over:** On a disruptive event, the cluster promotes the standby automatically.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon EC2 | Hosts the self-managed database |
| Amazon VPC | Private network spanning both Availability Zones |
| Availability Zones | Fault isolation inside a Region |
| Amazon EBS | Block storage for each database instance |
| Amazon CloudWatch | Monitoring and alerting |
| Amazon RDS Multi-AZ | Managed alternative when EC2 is not required |
| AWS CloudFormation | Provisioning automation, not failover |

---

## 6. Why We Should Not Think About the Other Options

- **Single instance + AMI backup + CloudFormation:** Single point of failure, and rebuilding is manual and slow, so it is recovery, not automatic failover.
- **Two instances in different Regions:** More than the requirement needs, and cross-Region failover adds latency and complexity.
- **Single instance + AMI backup + EC2 automatic recovery:** It only restarts the same instance in the same Availability Zone, so an AZ failure keeps the database down.

---

## 7. Takeaways

Remember these relationships:

- **High availability on EC2:** Instances in multiple Availability Zones.
- **Automatic failover:** Cluster plus replication, not backups.
- **AMI backups and CloudFormation:** Help recovery, but they are not automatic failover.
- **EC2 automatic recovery:** Same instance, same AZ, so it is not highly available.
- **Multi-Region:** Disaster recovery, not the simplest answer for high availability.
- **EC2 database + high availability:** Two AZs, cluster and replication.
