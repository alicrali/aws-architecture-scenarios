# AWS Architecture Scenario #014
## Warm Standby Disaster Recovery with Amazon Route 53 Failover and Amazon Aurora Global Database

**Topics:** Disaster Recovery, Amazon Route 53, Amazon Aurora Global Database, Application Load Balancer, EC2 Auto Scaling, Multi-Region
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company runs a web application on Amazon EC2 instances in an Auto Scaling group behind an Application Load Balancer (ALB).

- The application stores data in an Amazon Aurora MySQL DB cluster.
- The company needs to create a disaster recovery (DR) solution.
- The acceptable recovery time for the DR solution is up to 30 minutes.
- The DR solution does not need to support customer usage when the primary infrastructure is healthy.

**Business challenge:** How can a second AWS Region be prepared so that the application recovers within 30 minutes of a failure, without paying to run a full second environment?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| DR in a separate location | A second AWS Region |
| Recovery within 30 minutes | Pre-built DR infrastructure that scales up on failover |
| DR does not serve customers when the primary is healthy | Active-passive failover, with the DR side on standby |
| Keep DR cost low | Auto Scaling group in the DR Region set to a minimum capacity |
| Database ready in the DR Region | Amazon Aurora global database (cross-Region replication) |
| Route traffic to the DR Region on failure | Amazon Route 53 active-passive failover with ALB endpoints |
| Monitoring | Amazon Route 53 health checks and Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture spans two AWS Regions: a primary Region (us-east-1) and a DR Region (us-west-2).

1. Users reach the application through Amazon Route 53, which is configured for active-passive failover.
2. While the primary is healthy, Route 53 sends traffic to the ALB in the primary Region.
3. The ALB distributes traffic to the EC2 instances in the Auto Scaling group.
4. The application reads and writes data in the Aurora MySQL primary cluster.
5. The Aurora global database replicates data to a secondary cluster in the DR Region.
6. The DR Region already has an ALB and an Auto Scaling group set to a minimum capacity.
7. If the primary fails its health check, Route 53 fails over to the DR ALB, the secondary Aurora cluster is promoted, and the Auto Scaling group is scaled up.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Second AWS Region:** Holds the DR infrastructure.
- **ALB and Auto Scaling group in the DR Region:** Pre-built, with desired and maximum capacity set to a minimum value until a failover.
- **Amazon Aurora global database:** Replicates the database to the DR Region, so it can be promoted quickly.
- **Amazon Route 53 active-passive failover:** Routes traffic to the DR Region only when the primary fails its health check.

### How the Services Work Together

- **Step 1 – Route:** Route 53 sends users to the primary ALB while it is healthy.
- **Step 2 – Serve:** The primary Auto Scaling group runs the application against the primary Aurora cluster.
- **Step 3 – Replicate:** The Aurora global database copies data to the DR Region.
- **Step 4 – Detect:** Route 53 health checks detect a failure in the primary Region.
- **Step 5 – Fail over:** Route 53 points users at the DR ALB.
- **Step 6 – Recover:** The secondary Aurora cluster is promoted and the DR Auto Scaling group is scaled up.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Route 53 | DNS with health checks and failover routing |
| Application Load Balancer | Distributes traffic to the EC2 instances in each Region |
| Amazon EC2 Auto Scaling | Runs the application, kept at a minimum size in the DR Region |
| Amazon Aurora global database | Fast cross-Region replication and promotion |
| AWS Backup | Backup and restore, slower than a replicated database |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **Active-active across Regions with an Auto Scaling group spanning both (B):** An Auto Scaling group cannot include instances from a second Region, and active-active is more than the requirement asks for.
- **AWS Backup restore of Aurora + active-active (C):** An Auto Scaling group cannot span Regions, and restoring a database from backup is unlikely to meet the 30-minute recovery time.
- **AWS Backup of the infrastructure configuration + capacity set to zero (D):** AWS Backup does not back up this infrastructure configuration for rebuilding it, and recreating the infrastructure after a failure adds recovery time.

---

## 7. Takeaways

Remember these relationships:

- **DR with a 30-minute recovery time:** Pre-built infrastructure in a second Region, kept small.
- **Standby that does not serve customers:** Route 53 active-passive failover.
- **Fast cross-Region database recovery:** Aurora global database.
- **An Auto Scaling group is Regional:** It cannot include instances from another Region.
- **Restoring from backup:** Slower than a replicated database.
- **Aurora DR + 30-minute recovery:** A second Region with ALB and minimal Auto Scaling group, an Aurora global database, and Route 53 active-passive failover.
