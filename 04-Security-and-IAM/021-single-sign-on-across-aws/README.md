# AWS Architecture Scenario #021
## Single Sign-On Across AWS Accounts with AWS IAM Identity Center and an On-Premises Active Directory

**Topics:** AWS Organizations, AWS Single Sign-On (IAM Identity Center), AWS Directory Service, Active Directory Trust, Identity Federation
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is migrating applications to AWS.

- The applications are deployed in different accounts.
- The accounts are managed centrally with AWS Organizations.
- The security team needs a single sign-on (SSO) solution across all the accounts.
- The company must keep managing its users and groups in its on-premises self-managed Microsoft Active Directory.

**Business challenge:** How can users sign in once and reach every AWS account, while the identities stay in the on-premises Active Directory?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Single sign-on across all accounts | AWS Single Sign-On (AWS SSO) enabled for AWS Organizations |
| Centrally managed accounts | AWS Organizations |
| Keep users and groups in the on-premises Active Directory | AWS Directory Service for Microsoft Active Directory connected to the on-premises directory |
| Connect the two directories | Two-way forest trust |
| Minimal operational overhead | Managed services, no identity provider to build |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture spans the on-premises network and the AWS Cloud. AWS SSO is enabled in the management account of AWS Organizations, and AWS Directory Service for Microsoft Active Directory runs in a Region of the AWS Cloud.

1. The company manages its users and groups in the on-premises self-managed Microsoft Active Directory.
2. AWS Directory Service for Microsoft Active Directory is created in the AWS Cloud.
3. A two-way forest trust connects the AWS-managed directory with the on-premises Active Directory.
4. AWS SSO is enabled from the AWS SSO console and uses the AWS-managed directory as its identity source.
5. The security team members sign in once to AWS SSO with their on-premises Active Directory credentials.
6. AWS SSO gives them access to the AWS accounts of the organization, according to the permissions assigned to their groups.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS Organizations:** Central management of the accounts.
- **AWS Single Sign-On (AWS SSO):** Single sign-on across all the accounts.
- **AWS Directory Service for Microsoft Active Directory:** AWS-managed directory that connects AWS SSO to the on-premises directory.
- **Two-way forest trust:** Link between the AWS-managed directory and the on-premises Active Directory.

### How the Services Work Together

- **Step 1 – Enable:** Enable AWS SSO from the AWS SSO console.
- **Step 2 – Connect:** Create a two-way forest trust between the on-premises Active Directory and AWS Directory Service for Microsoft Active Directory.
- **Step 3 – Choose the source:** Use the directory as the identity source of AWS SSO.
- **Step 4 – Assign:** Give the Active Directory groups access to the accounts.

> **Note:** AWS Single Sign-On has been renamed AWS IAM Identity Center. It works the same way, and the exam answer still uses the old name.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS Organizations | Central management of multiple accounts |
| AWS Single Sign-On (IAM Identity Center) | Single sign-on to all the accounts |
| AWS Directory Service for Microsoft Active Directory | Managed Active Directory in AWS that can trust the on-premises directory |
| Two-way forest trust | Lets the two directories trust each other |
| On-premises Active Directory | Stays the place where users and groups are managed |
| Identity provider (IdP) | Custom federation, more to build and manage |

---

## 6. Why We Should Not Think About the Other Options

- **One-way forest or domain trust with AWS SSO:** AWS SSO needs a two-way trust to work with the on-premises directory, so a one-way trust does not meet the requirement.
- **AWS Directory Service with a two-way trust, without AWS SSO:** The trust connects the directories but gives no single sign-on across the AWS accounts, because AWS SSO is not enabled.
- **On-premises identity provider with AWS SSO:** It means deploying and managing an identity provider, which adds operational overhead, and it does not use the existing Active Directory as the source.

---

## 7. Takeaways

Remember these relationships:

- **SSO across many accounts in AWS Organizations:** AWS SSO (IAM Identity Center).
- **Keep managing users in the on-premises Active Directory:** Connect it through AWS Directory Service for Microsoft Active Directory.
- **Connecting the directories for AWS SSO:** Two-way forest trust.
- **One-way trust:** Not enough for AWS SSO.
- **Directory trust alone:** No single sign-on without AWS SSO.
