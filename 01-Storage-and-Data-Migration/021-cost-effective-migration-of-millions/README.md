# AWS Architecture Scenario #021
## Cost-Effective Migration of Millions of Small Files with AWS DataSync and S3 Glacier Storage Classes

**Topics:** AWS DataSync, Amazon S3 Glacier Instant Retrieval, S3 Glacier Deep Archive, S3 Lifecycle, Small Objects, Cost Optimization
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is using AWS DataSync to migrate millions of files from an on-premises system to AWS, and the files average 10 KB in size.

- The company wants to use Amazon S3 for file storage.
- For the first year after the migration, the files will be accessed once or twice and must be immediately available.
- After 1 year, the files must be archived for at least 7 years.
- The solution must be the most cost-effective.

**Business challenge:** How can millions of tiny files be stored and archived cheaply, when per-object overhead and minimum object sizes make small files expensive?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Millions of files averaging 10 KB | Archive tool that groups the small files into large objects before the transfer |
| Migrate the files to S3 | AWS DataSync |
| Files accessed once or twice in year 1 | S3 Glacier Instant Retrieval (low storage cost for rarely accessed data) |
| Files must be immediately available | Glacier Instant Retrieval returns data in milliseconds |
| Archive for at least 7 years | S3 Lifecycle transition to S3 Glacier Deep Archive after 1 year |
| Lowest cost for long-term retention | S3 Glacier Deep Archive, the lowest-cost storage class |
| Retain for 7 years | Retention period configured for 7 years |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture spans the on-premises environment and the AWS Cloud, in one Region (us-east-1).

1. An archive tool on premises groups the small files into large objects.
2. AWS DataSync transfers the large objects to Amazon S3.
3. The objects are stored in S3 Glacier Instant Retrieval for the first year, where they stay immediately available.
4. An S3 Lifecycle configuration moves the objects to S3 Glacier Deep Archive after 1 year.
5. The objects are retained in Glacier Deep Archive for 7 years.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Archive tool:** Combines the many small files into large objects to avoid per-object costs.
- **AWS DataSync:** Moves the objects from on premises to Amazon S3.
- **S3 Glacier Instant Retrieval:** Stores the objects for the first year at low cost with immediate access.
- **S3 Lifecycle configuration:** Moves the objects to Glacier Deep Archive after 1 year.
- **S3 Glacier Deep Archive:** Holds the objects for the 7-year retention period at the lowest cost.

### How the Services Work Together

- **Step 1 – Group:** The archive tool turns millions of small files into large objects.
- **Step 2 – Migrate:** DataSync copies the objects to S3.
- **Step 3 – Store:** The objects sit in Glacier Instant Retrieval for year 1.
- **Step 4 – Transition:** The lifecycle rule moves them to Glacier Deep Archive after 1 year.
- **Step 5 – Retain:** The objects are kept for 7 years.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS DataSync | Transfers data from on premises to AWS storage |
| S3 Glacier Instant Retrieval | Low-cost storage for rarely accessed data with millisecond access |
| S3 Glacier Flexible Retrieval | Archive storage with retrieval in minutes to hours |
| S3 Glacier Deep Archive | Lowest-cost storage for long-term retention |
| S3 Standard-IA | Infrequent access storage with a minimum billable object size |
| S3 Lifecycle | Moves objects between storage classes on a schedule |

---

## 6. Why We Should Not Think About the Other Options

- **Group files + S3 Standard-IA, then Glacier Instant Retrieval after 1 year:** Standard-IA costs more than Glacier Instant Retrieval for data accessed once or twice a year, and Glacier Instant Retrieval costs more than Deep Archive for 7 years of archiving.
- **No grouping + Glacier Instant Retrieval, then Glacier Flexible Retrieval:** Millions of 10 KB objects are billed with per-object overhead and minimum object size charges, and Flexible Retrieval costs more than Deep Archive for long-term retention.
- **No grouping + S3 Standard-IA, then Deep Archive:** The small files still carry minimum billable size and per-object overhead, and Standard-IA costs more than Glacier Instant Retrieval for this access pattern.

---

## 7. Takeaways

Remember these relationships:

- **Millions of small files:** Group them into large objects to avoid per-object overhead.
- **Rarely accessed but immediately available:** S3 Glacier Instant Retrieval.
- **Long-term archive at the lowest cost:** S3 Glacier Deep Archive.
- **Move data after a set time:** S3 Lifecycle configuration.
- **Small files + 1 year of rare access + 7-year archive:** Archive tool, DataSync, Glacier Instant Retrieval, then Deep Archive.
