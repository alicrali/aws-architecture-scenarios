# AWS Architecture Scenario #009
## Fast Offline Migration of 70 TB of Video Files to Amazon S3 with AWS Snowball Edge

**Topics:** AWS Snowball Edge, Amazon S3, Data Migration, NFS, Network Bandwidth
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company stores large video files on on-premises network attached storage (NAS) using NFS.

- Each video file ranges from 1 MB to 500 GB.
- The total storage is 70 TB and is no longer growing.
- The company decides to migrate the files to Amazon S3.
- The migration must finish as soon as possible.
- The migration must use the least possible network bandwidth.

**Business challenge:** How can 70 TB of static data reach Amazon S3 quickly without saturating the company's network connection?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Migrate 70 TB to Amazon S3 | AWS Snowball Edge device with data import into Amazon S3 |
| Finish as soon as possible | Local transfer at LAN speed, then shipping, instead of a long network upload |
| Least possible network bandwidth | Offline transfer that moves the data physically |
| Very large files (up to 500 GB) | Snowball Edge client copies large files to the device |
| Data is not growing | One-time bulk migration, with no ongoing sync needed |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture spans the company's data center and the AWS Cloud, in one Region (us-east-1).

1. The company creates an AWS Snowball Edge job in the AWS Cloud.
2. AWS delivers a Snowball Edge device to the on-premises data center.
3. The Snowball Edge client reads the video files from the NAS over NFS.
4. The client copies the files to the Snowball Edge device over the local network.
5. The company returns the device to AWS.
6. AWS imports the data from the device into an Amazon S3 bucket.
7. Amazon CloudWatch, in the Region, monitors the S3 bucket.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS Snowball Edge:** A physical device that carries the data to AWS.
- **Snowball Edge client:** Software that transfers the files from the NAS to the device.
- **Amazon S3:** The destination bucket for the video files.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Order:** Create a Snowball Edge job for the S3 bucket.
- **Step 2 – Receive:** Receive the Snowball Edge device on premises.
- **Step 3 – Copy:** Use the Snowball Edge client to transfer the data to the device.
- **Step 4 – Ship:** Return the device so that AWS can import the data.
- **Step 5 – Import:** AWS loads the data into Amazon S3.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS Snowball Edge | Physical device for offline transfer of large datasets |
| Amazon S3 | Object storage that receives the migrated video files |
| AWS Storage Gateway (S3 File Gateway) | Ongoing hybrid access to S3 over the network |
| AWS Direct Connect | Dedicated network connection, not a fast one-time bulk transfer |
| AWS CLI | Command-line uploads over the network |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **AWS CLI copy to S3:** It sends all 70 TB over the network, which takes a long time and uses a lot of bandwidth.
- **S3 File Gateway with a public service endpoint:** It also sends all the data over the internet connection, so it is slow and uses a lot of bandwidth.
- **Direct Connect + S3 File Gateway:** A Direct Connect connection takes weeks to provision, and the data still moves over the network, so it is neither fast nor low-bandwidth.

---

## 7. Takeaways

Remember these relationships:

- **Large one-time migration with limited bandwidth:** AWS Snowball Edge.
- **Data transferred over the network:** Slow for tens of terabytes, and it uses bandwidth.
- **S3 File Gateway:** Ongoing hybrid access, not the fastest bulk migration.
- **Direct Connect:** Long to provision, so it is not the quickest way to migrate once.
- **Static data of 70 TB:** Copy locally to Snowball Edge, ship, and import into Amazon S3.
- **Fast migration + least bandwidth:** Offline transfer with AWS Snowball Edge.
