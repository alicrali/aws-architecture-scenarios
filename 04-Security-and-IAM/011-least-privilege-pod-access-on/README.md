# AWS Architecture Scenario #011
## Least-Privilege Pod Access on Amazon EKS with Kubernetes Service Accounts and IAM Roles

**Topics:** Amazon EKS, Kubernetes Service Accounts, AWS IAM, Amazon DynamoDB, Amazon S3
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company runs an application on an Amazon EKS cluster on Amazon EC2 instances.

- The UI of the application uses Amazon DynamoDB.
- The data services of the application use Amazon S3.
- The UI Pods must be able to access only Amazon DynamoDB.
- The data services Pods must be able to access only Amazon S3.
- The company uses AWS Identity and Access Management (IAM).

**Business challenge:** How can each group of Pods on the same cluster get only the AWS permissions it needs, instead of sharing the permissions of the underlying EC2 instances?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| UI Pods access only DynamoDB | Kubernetes service account for the UI that assumes an IAM role with DynamoDB access |
| Data services Pods access only S3 | Kubernetes service account for the data services that assumes an IAM role with S3 access |
| Separate permissions on one cluster | Pod-level IAM permissions through service accounts, not node-level permissions |
| Uses IAM | IAM roles with AWS managed policies attached |
| Runs on EC2 | Amazon EKS cluster with EC2 worker nodes |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), with the EKS cluster inside one VPC.

1. The UI Pods run in the Amazon EKS cluster and use the UI Kubernetes service account.
2. The data services Pods run in the same cluster and use the data services Kubernetes service account.
3. The UI service account assumes an IAM role that has the AmazonDynamoDBFullAccess policy.
4. The data services service account assumes an IAM role that has the AmazonS3FullAccess policy.
5. The UI Pods reach Amazon DynamoDB with the permissions of their role.
6. The data services Pods reach Amazon S3 with the permissions of their role.
7. Neither group of Pods has permissions for the other service.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon EKS cluster on EC2:** Runs the UI and data services Pods.
- **Two Kubernetes service accounts:** One for the UI and one for the data services.
- **Two IAM roles:** Each service account assumes its own role.
- **AmazonDynamoDBFullAccess policy:** Attached to the role of the UI service account.
- **AmazonS3FullAccess policy:** Attached to the role of the data services service account.

### How the Services Work Together

- **Step 1 – Create:** Create separate Kubernetes service accounts for the UI and the data services.
- **Step 2 – Map:** Associate each service account with its own IAM role.
- **Step 3 – Attach:** Attach the DynamoDB policy to the UI role and the S3 policy to the data services role.
- **Step 4 – Run:** Run each group of Pods with its service account.
- **Step 5 – Access:** Each group of Pods reaches only its own AWS service.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon EKS | Managed Kubernetes cluster that runs the Pods |
| Kubernetes service account | Identity of a group of Pods inside the cluster |
| AWS IAM role | Permissions that the service account assumes |
| AWS IAM policy | Defines the allowed access to DynamoDB or S3 |
| Amazon DynamoDB | Database used by the UI |
| Amazon S3 | Object storage used by the data services |
| Amazon EC2 instance profile | Permissions shared by every Pod on the node, not per Pod |

---

## 6. Why We Should Not Think About the Other Options

- **Both policies on the EC2 instance profile + RBAC:** Every Pod on the node inherits both S3 and DynamoDB permissions. Kubernetes RBAC controls access to the Kubernetes API, not to AWS services.
- **IAM policies attached directly to Pods:** IAM policies attach to IAM identities such as roles, not to Pods.
- **Service accounts with IRSA, but with the permissions reversed:** This gives the UI Pods access to S3 and the data services Pods access to DynamoDB, which is the opposite of the requirement.

---

## 7. Takeaways

Remember these relationships:

- **Different AWS permissions for different Pods:** Separate Kubernetes service accounts, each with its own IAM role.
- **EC2 instance profile:** Shared by every Pod on the node, so it cannot separate permissions per Pod.
- **Kubernetes RBAC:** Controls Kubernetes API access, not AWS service access.
- **IAM policies:** Attach to IAM roles, not directly to Pods.
- **Read the mapping carefully:** The right mechanism with the wrong assignment still fails.
- **UI to DynamoDB, data services to S3, least privilege:** Separate service accounts that assume IAM roles with the matching policies.
