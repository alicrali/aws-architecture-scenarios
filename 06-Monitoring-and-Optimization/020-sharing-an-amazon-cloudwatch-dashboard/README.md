# AWS Architecture Scenario #020
## Sharing an Amazon CloudWatch Dashboard with a User Who Has No AWS Account

**Topics:** Amazon CloudWatch Dashboards, Dashboard Sharing, Least Privilege, Access Control
**Difficulty:** Beginner

---

## 1. Real-World Business Problem

A company is launching a new application and will display application metrics on an Amazon CloudWatch dashboard.

- The company's product manager needs to access the dashboard periodically.
- The product manager does not have an AWS account.
- Access must follow the principle of least privilege.

**Business challenge:** How can someone without an AWS account view one dashboard, and nothing else, with the least effort and the least access?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Display application metrics | Amazon CloudWatch dashboard |
| Access for someone without an AWS account | CloudWatch dashboard sharing by email address |
| Periodic access | Shareable link the product manager can reuse |
| Least privilege | Access limited to the one shared dashboard, with no IAM user or account access |
| Minimal operational overhead | Built-in sharing in the CloudWatch console, with nothing to deploy |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. The new application publishes its metrics to Amazon CloudWatch.
2. The metrics are displayed on a CloudWatch dashboard.
3. The solutions architect shares the dashboard from the CloudWatch console and enters the product manager's email address.
4. The sharing steps are completed, which produces a shareable link for the dashboard.
5. The product manager receives the link and opens the dashboard from outside AWS.
6. The product manager can view only the shared dashboard.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon CloudWatch dashboard:** Displays the application metrics.
- **CloudWatch dashboard sharing:** Lets the company share a dashboard with a person by email address, with no AWS account needed.
- **Shareable link:** Gives the product manager repeat access to that one dashboard.

### How the Services Work Together

- **Step 1 – Publish:** The application sends metrics to CloudWatch.
- **Step 2 – Display:** The metrics appear on the CloudWatch dashboard.
- **Step 3 – Share:** Share the dashboard from the CloudWatch console with the product manager's email address.
- **Step 4 – Link:** Complete the sharing steps and provide the shareable link.
- **Step 5 – View:** The product manager opens the link to view the dashboard.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon CloudWatch dashboards | Display application metrics |
| CloudWatch dashboard sharing | Share a dashboard with people who have no AWS account |
| AWS IAM | Users and policies for people who need an AWS account |
| CloudWatchReadOnlyAccess policy | Read access to all of CloudWatch, broader than one dashboard |
| ViewOnlyAccess policy | Read-only access across many AWS services, broader still |

---

## 6. Why We Should Not Think About the Other Options

- **IAM user with CloudWatchReadOnlyAccess and shared credentials:** Creates an AWS identity just for viewing, and the policy gives read access to all of CloudWatch, not just one dashboard, so it breaks least privilege.
- **IAM user for employees with ViewOnlyAccess and shared credentials:** Grants even broader read access, and sharing a login among people is poor security.
- **Bastion server with cached AWS credentials:** Needs a server to deploy and manage, exposes RDP credentials, and stores AWS credentials on the server, which is the opposite of least privilege.

---

## 7. Takeaways

Remember these relationships:

- **Dashboard viewer with no AWS account:** Share the CloudWatch dashboard by email address and give them the link.
- **Least privilege:** Give access to only the one dashboard that is needed.
- **IAM users for viewers:** Add accounts and credentials to manage, and the managed policies are broader than one dashboard.
- **Bastion server:** Extra infrastructure and risk for a simple viewing task.
- **External person + one dashboard + least privilege:** CloudWatch dashboard sharing with a shareable link.
