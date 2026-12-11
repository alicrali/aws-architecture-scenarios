# AWS Architecture Scenario #047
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

## 4. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon Route 53 | DNS with health checks and failover routing |
| Application Load Balancer | Distributes traffic to the EC2 instances in each Region |
| Amazon EC2 Auto Scaling | Runs the application, kept at a minimum size in the DR Region |
| Amazon Aurora global database | Fast cross-Region replication and promotion |
| AWS Backup | Backup and restore, slower than a replicated database |
| Amazon CloudWatch | Monitoring and alerting |

---

## 5. Why We Should Not Think About the Other Options

- **Active-active across Regions with an Auto Scaling group spanning both (B):** An Auto Scaling group cannot include instances from a second Region, and active-active is more than the requirement asks for.
- **AWS Backup restore of Aurora + active-active (C):** An Auto Scaling group cannot span Regions, and restoring a database from backup is unlikely to meet the 30-minute recovery time.
- **AWS Backup of the infrastructure configuration + capacity set to zero (D):** AWS Backup does not back up this infrastructure configuration for rebuilding it, and recreating the infrastructure after a failure adds recovery time.

---

## 6. Takeaways

Remember these relationships:

- **DR with a 30-minute recovery time:** Pre-built infrastructure in a second Region, kept small.
- **Standby that does not serve customers:** Route 53 active-passive failover.
- **Fast cross-Region database recovery:** Aurora global database.
- **An Auto Scaling group is Regional:** It cannot include instances from another Region.
- **Restoring from backup:** Slower than a replicated database.
- **Aurora DR + 30-minute recovery:** A second Region with ALB and minimal Auto Scaling group, an Aurora global database, and Route 53 active-passive failover.
