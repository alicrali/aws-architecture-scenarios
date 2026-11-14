# AWS Architecture Scenario #016
## Cost-Optimized Call Transcript Storage with S3 Intelligent-Tiering, S3 Glacier Flexible Retrieval and Amazon Athena

**Topics:** Amazon S3, S3 Intelligent-Tiering, S3 Lifecycle Policies, S3 Glacier Flexible Retrieval, Amazon Athena
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company stores call transcript files on a monthly basis.

- Users access the files randomly within 1 year of the call.
- Users access the files infrequently after 1 year.
- Users must be able to query and retrieve the files that are less than 1 year old as quickly as possible.
- A delay in retrieving older files is acceptable.
- The solution must be the most cost-effective.

**Business challenge:** How can recent files stay instantly available, while old, rarely used files move to the cheapest storage, and both can still be queried?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Random, unpredictable access in the first year | S3 Intelligent-Tiering moves objects between access tiers automatically |
| Fast query and retrieval of recent files | Amazon Athena queries the files directly in Amazon S3 |
| Rare access after 1 year | S3 Lifecycle policy moves files to S3 Glacier Flexible Retrieval |
| A delay for old files is acceptable | S3 Glacier Flexible Retrieval (retrieval in minutes to hours) |
| Query archived files | S3 Glacier Select |
| Most cost-effective | Pay for the tier each file needs, with no servers to run |
| Minimal operational overhead | Managed, serverless services |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). Amazon S3, Amazon Athena and S3 Glacier are regional managed services.

1. The monthly call transcript files are stored as individual files in an Amazon S3 bucket that uses S3 Intelligent-Tiering.
2. Intelligent-Tiering moves each file between access tiers automatically, based on how often it is accessed.
3. Users query and retrieve the files that are less than 1 year old with Amazon Athena, directly in Amazon S3.
4. After 1 year, an S3 Lifecycle policy moves the files to S3 Glacier Flexible Retrieval.
5. Users query and retrieve the older files from S3 Glacier by using S3 Glacier Select, accepting the retrieval delay.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3 Intelligent-Tiering:** Optimizes the cost of files with unpredictable access in the first year.
- **S3 Lifecycle policy:** Moves files to S3 Glacier Flexible Retrieval after 1 year.
- **Amazon Athena:** Queries the recent files in Amazon S3.
- **S3 Glacier Flexible Retrieval and S3 Glacier Select:** Low-cost archive and query for the older files.

### How the Services Work Together

- **Step 1 – Store:** Store the individual files in Amazon S3 Intelligent-Tiering.
- **Step 2 – Archive:** Create an S3 Lifecycle policy that moves the files to S3 Glacier Flexible Retrieval after 1 year.
- **Step 3 – Query recent files:** Use Amazon Athena to query and retrieve the files that are in Amazon S3.
- **Step 4 – Query old files:** Use S3 Glacier Select to query and retrieve the files that are in S3 Glacier.

> **Note:** AWS has stopped offering S3 Glacier Select to new customers. The answer follows the exam wording. In a new build, restore the archived files to S3 and query them with Athena.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 Intelligent-Tiering | Automatic cost optimization for unpredictable access |
| S3 Lifecycle policies | Move files to an archive tier after a set time |
| S3 Glacier Flexible Retrieval | Low-cost archive, retrieval takes minutes to hours |
| Amazon Athena | Serverless SQL queries on data in Amazon S3 |
| S3 Glacier Select | Query archived objects in S3 Glacier |
| S3 Glacier Instant Retrieval | Archive with millisecond access, costs more than Flexible Retrieval |
| S3 Glacier Deep Archive | Cheapest archive, retrieval takes hours |

---

## 6. Why We Should Not Think About the Other Options

- **Everything in S3 Glacier Instant Retrieval, queried by tags:** It is built for rarely accessed data, so retrieving files randomly for a year costs more than Intelligent-Tiering, and tags are not a query engine.
- **S3 Standard with metadata in S3, then Glacier Instant Retrieval after 1 year:** S3 Standard costs more than Intelligent-Tiering for random access, Glacier Instant Retrieval is more than the old files need, and searching metadata files by hand adds work.
- **S3 Standard, Glacier Deep Archive after 1 year, metadata in Amazon RDS:** The RDS database adds cost and operational overhead, and S3 Standard costs more than Intelligent-Tiering for the first year.

---

## 7. Takeaways

Remember these relationships:

- **Random, unpredictable access:** S3 Intelligent-Tiering.
- **Rarely used after a set time:** S3 Lifecycle policy to an archive tier.
- **A delay is acceptable:** S3 Glacier Flexible Retrieval, cheaper than Instant Retrieval.
- **Query data in S3 without servers:** Amazon Athena.
- **Query archived data:** S3 Glacier Select (exam answer, no longer available to new customers).
- **Extra database for search metadata:** More cost and operational overhead.
