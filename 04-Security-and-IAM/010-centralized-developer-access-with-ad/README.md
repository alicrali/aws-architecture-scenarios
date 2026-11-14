# AWS Architecture Scenario #010
## Centralized Developer Access with AD Connector and AWS IAM Identity Center

**Topics:** AWS IAM Identity Center, AD Connector, AWS Directory Service, AWS Organizations, Permission Sets
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company needs to give a globally distributed development team secure access to its AWS resources.

- The access must comply with the company's security policies.
- The company uses an on-premises Active Directory for internal authentication.
- The company uses AWS Organizations to manage multiple AWS accounts for multiple projects.
- The solution must integrate with the existing infrastructure for centralized identity management and access control.
- The solution must have the least operational overhead.

**Business challenge:** How can developers sign in with their existing corporate identities and get the right access to many AWS accounts without managing users and permissions account by account?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Reuse the on-premises Active Directory | AD Connector in AWS Directory Service |
| Centralized identity management | AWS IAM Identity Center with the Active Directory as the identity source |
| Access to multiple AWS accounts | Integration of IAM Identity Center with AWS Organizations |
| Access control per project and team | Permission sets assigned to Active Directory groups |
| Secure access for a global team | Single sign-on with temporary credentials |
| Least operational overhead | No directory to run in AWS and no IAM users to manage |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture spans the company's data center and the AWS Cloud, in one Region (us-east-1), with AWS Organizations managing the project accounts.

1. A developer signs in to AWS IAM Identity Center.
2. IAM Identity Center authenticates the user through AD Connector.
3. AD Connector proxies the authentication requests to the on-premises Active Directory.
4. The on-premises Active Directory validates the user and returns the group membership.
5. IAM Identity Center finds the permission sets assigned to the user's Active Directory groups.
6. The developer gets temporary access to the project accounts in AWS Organizations.
7. Access to each account matches the permission set assigned to the group.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AD Connector:** A proxy that connects AWS to the existing on-premises Active Directory, with no data stored in AWS.
- **AWS IAM Identity Center:** Central single sign-on for all AWS accounts in the organization.
- **Permission sets:** Define what each Active Directory group can do in each account.
- **AWS Organizations:** Groups the project accounts so IAM Identity Center can manage them in one place.

### How the Services Work Together

- **Step 1 – Connect:** Create an AD Connector that points to the on-premises Active Directory.
- **Step 2 – Integrate:** Use AD Connector as the identity source of IAM Identity Center.
- **Step 3 – Define:** Create permission sets for the roles developers need.
- **Step 4 – Assign:** Assign Active Directory groups to accounts with permission sets.
- **Step 5 – Sign in:** Developers use single sign-on with their corporate credentials.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS IAM Identity Center | Central single sign-on and access to multiple AWS accounts |
| AD Connector | Proxy to the existing on-premises Active Directory |
| AWS Directory Service | Directory options: AD Connector, AWS Managed Microsoft AD, Simple AD |
| AWS Organizations | Management of multiple AWS accounts |
| Permission sets | Templates of permissions assigned to groups per account |
| AWS Managed Microsoft AD | Full directory hosted in AWS, with more to operate |
| Amazon Cognito | Identity for application users, not for AWS account access |

---

## 6. Why We Should Not Think About the Other Options

- **AWS Managed Microsoft AD + trust + IAM roles:** It works, but the company must build and operate a directory in AWS, set up the trust, and manage IAM roles in every account, so the overhead is higher.
- **IAM user for each developer:** Users and permissions are managed manually in every account, which does not scale and is not centralized.
- **Amazon Cognito federation:** Cognito is built for the users of applications, not for workforce access to many AWS accounts, and it does not provide permission sets across AWS Organizations.

---

## 7. Takeaways

Remember these relationships:

- **Workforce access to multiple AWS accounts:** AWS IAM Identity Center.
- **Existing on-premises Active Directory:** AD Connector, with no directory data stored in AWS.
- **Per-group access to accounts:** Permission sets.
- **IAM users per developer:** High overhead and no central control.
- **Amazon Cognito:** For application users, not for AWS account access.
- **AWS Managed Microsoft AD:** More to operate than AD Connector.
- **Global team + on-premises AD + multiple accounts + least overhead:** AD Connector with AWS IAM Identity Center and permission sets.
