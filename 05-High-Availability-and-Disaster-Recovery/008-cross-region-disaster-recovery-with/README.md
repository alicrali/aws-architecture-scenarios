# AWS Architecture Scenario #008
## Cross-Region Disaster Recovery with Amazon Route 53 Active-Passive Failover and an Amazon Aurora Replica

**Topics:** Amazon EC2, Application Load Balancer, Amazon Aurora, Amazon Route 53, Disaster Recovery, Multi-Region
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company runs a global web application on AWS.

- The application runs on Amazon EC2 instances behind an Application Load Balancer.
- The application stores its data in Amazon Aurora.
- The company needs a disaster recovery solution.
- The company can tolerate up to 30 minutes of downtime and potential data loss.
- The disaster recovery environment does not need to handle the full load while the primary infrastructure is healthy.

**Business challenge:** How can the company recover the application in another Region within 30 minutes, at a low cost, when the primary Region fails?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Disaster recovery outside the primary Region | A second AWS Region |
| Up to 30 minutes of downtime (RTO) | Infrastructure already deployed in the second Region |
| Up to 30 minutes of data loss (RPO) | Aurora Replica in the second Region with asynchronous replication |
| Automatic traffic redirection | Amazon Route 53 active-passive failover with health checks |
| No need to serve load while the primary is healthy | Passive standby, no traffic sent to the second Region |
| Cost-aware design | Standby environment kept small until a failover |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture spans the AWS Cloud and two Regions: a primary Region (us-east-1) and a secondary Region (us-west-2).

1. Users (Job Producers) send requests to the application through Amazon Route 53.
2. Route 53 sends all traffic to the Application Load Balancer in the primary Region while its health check passes.
3. In the primary Region, the Application Load Balancer forwards requests to EC2 instances in a VPC.
4. The EC2 instances read and write data in the primary Amazon Aurora database.
5. Aurora replicates data asynchronously to an Aurora Replica in the secondary Region.
6. The secondary Region already has the VPC, the Application Load Balancer and the EC2 instances deployed, but it receives no traffic (passive).
7. If the primary health check fails, Route 53 fails over to the secondary Region, and the Aurora Replica is promoted to a standalone primary database.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Application deployed in a second Region:** The required infrastructure (VPC, Application Load Balancer, EC2 instances) is already in place.
- **Amazon Route 53 active-passive failover:** Health checks detect the failure and redirect traffic.
- **Amazon Aurora Replica in the second Region:** Keeps a near-current copy of the data for fast promotion.

### How the Services Work Together

- **Step 1 – Deploy:** Deploy the application and its infrastructure in a second Region.
- **Step 2 – Replicate:** Create an Aurora Replica in the second Region from the primary Aurora database.
- **Step 3 – Route:** Configure Route 53 failover records, with the primary Region as primary and the secondary Region as secondary.
- **Step 4 – Monitor:** Add a Route 53 health check on the primary Application Load Balancer.
- **Step 5 – Fail over:** On failure, Route 53 sends traffic to the secondary Region and the Aurora Replica is promoted.

---

## 5. Why We Should Not Think About these Options

- **Scaled-down deployment + active-active failover:** Active-active sends live traffic to the second Region, which is not sized to handle the load, and the requirement is a passive standby.
- **Replicate infrastructure + active-active + Aurora restored from the latest snapshot:** Active-active is not needed, and restoring a snapshot is slow and can lose more data than the 30 minutes allowed.
- **AWS Backup + rebuild the infrastructure + second Aurora primary instance:** Rebuilding the infrastructure after the failure is too slow for a 30-minute target, and Aurora does not offer a second primary instance in another Region this way.

---

## 6. Takeaways

Remember these relationships:

- **Disaster recovery across Regions:** Infrastructure in a second Region plus data replication.
- **Failover with a passive standby:** Route 53 active-passive failover with health checks.
- **Low data loss on Aurora:** Cross-Region Aurora Replica, not snapshots.
- **Active-active:** Both Regions serve traffic, so it is not the answer for a standby that cannot take full load.
- **Backups and snapshots:** Slower recovery, they fit a longer recovery time.
- **30-minute downtime and data loss:** Pre-deployed infrastructure, Route 53 failover, Aurora Replica.
