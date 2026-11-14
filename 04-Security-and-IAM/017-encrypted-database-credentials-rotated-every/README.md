# AWS Architecture Scenario #017
## Encrypted Database Credentials Rotated Every 14 Days with AWS Secrets Manager

**Topics:** AWS Secrets Manager, AWS KMS, Amazon Aurora MySQL, Credential Rotation, Amazon EC2
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company hosts a multi-tier web application that uses an Amazon Aurora MySQL DB cluster for storage.

- The application tier runs on Amazon EC2 instances.
- The IT security guidelines require the database credentials to be encrypted.
- The IT security guidelines require the credentials to be rotated every 14 days.
- The solution must need the least operational effort.

**Business challenge:** How can the company store, encrypt, and rotate database credentials on a fixed schedule without writing and maintaining its own rotation code?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Encrypted credentials | AWS Secrets Manager secret encrypted with an AWS KMS key |
| Rotation every 14 days | Secrets Manager automatic rotation with a custom 14-day schedule |
| Works with Aurora MySQL | Secret associated with the Aurora DB cluster, using the built-in rotation for the database |
| Least operational effort | Managed rotation, with no custom rotation code to build or run |
| Application keeps access | The application retrieves the current credentials from the secret |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). The EC2 application tier and the Aurora cluster run inside one VPC.

1. The company creates an AWS KMS encryption key.
2. The company creates a secret in AWS Secrets Manager with the database credentials, encrypted with the KMS key.
3. The secret is associated with the Aurora MySQL DB cluster.
4. A custom rotation period of 14 days is configured on the secret.
5. Every 14 days Secrets Manager rotates the credentials in the Aurora cluster and updates the secret.
6. The EC2 instances of the application tier retrieve the current credentials from Secrets Manager.
7. The application connects to Aurora with the credentials it retrieved.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS KMS key:** Encrypts the secret.
- **AWS Secrets Manager:** Stores the credentials and rotates them automatically.
- **Association with the Aurora DB cluster:** Lets Secrets Manager change the database credentials.
- **Custom rotation period of 14 days:** Matches the security guideline.
- **Amazon EC2 application tier:** Reads the current secret when it needs to connect.

### How the Services Work Together

- **Step 1 – Encrypt:** Create a KMS key for the secret.
- **Step 2 – Store:** Create the secret with the database credentials in Secrets Manager.
- **Step 3 – Associate:** Link the secret to the Aurora DB cluster.
- **Step 4 – Schedule:** Set the rotation period to 14 days.
- **Step 5 – Use:** The application retrieves the latest credentials from the secret.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS Secrets Manager | Stores secrets and rotates them automatically |
| AWS KMS | Creates and manages the keys that encrypt the secrets |
| Amazon Aurora MySQL | Managed relational database for the application |
| Amazon EC2 | Hosts the application tier |
| AWS Systems Manager Parameter Store | Stores parameters and secrets, without built-in rotation |
| Amazon EFS | Shared file storage, not a place for credentials |
| Amazon S3 | Object storage, not a place for credentials |
| AWS Lambda | Runs custom code, which means more to build and maintain |

---

## 6. Why We Should Not Think About the Other Options

- **Parameter Store + SecureString + custom Lambda rotation:** Parameter Store has no built-in rotation, so the company must write, run, and maintain a Lambda function to rotate the password.
- **Credentials in a file on an encrypted EFS file system + Lambda rotation:** It needs custom rotation code and file permission management, and it spreads the credentials across file systems that the instances mount.
- **Credentials in a file in an encrypted S3 bucket + Lambda rotation:** It needs custom rotation code, and the application must download the file regularly. Credentials stored in a file are also harder to control and audit.

---

## 7. Takeaways

Remember these relationships:

- **Automatic rotation of database credentials:** AWS Secrets Manager.
- **Encryption of the secret:** An AWS KMS key.
- **Built-in rotation for Aurora:** Associate the secret with the DB cluster and set the rotation period.
- **Parameter Store:** Stores parameters and secrets but does not rotate them automatically.
- **Credentials in files on EFS or S3:** Custom code and more operational work.
- **Encrypted credentials + 14-day rotation + least effort:** AWS Secrets Manager with a KMS key, associated with the Aurora cluster, and a 14-day rotation period.
