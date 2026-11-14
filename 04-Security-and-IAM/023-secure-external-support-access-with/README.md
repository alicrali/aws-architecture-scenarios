# AWS Architecture Scenario #023
## Secure External Support Access with AWS IAM Identity Center and AWS Systems Manager Session Manager

**Topics:** AWS IAM Identity Center, AWS Systems Manager Session Manager, SSM Agent, AWS Organizations, Least Privilege, Private Subnets
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has applications that run in an organization in AWS Organizations, and it outsources operational support of the applications.

- The company must give external support engineers access without compromising security.
- The engineers need access to the AWS Management Console.
- The engineers also need operating system access to the company's fleet of Amazon EC2 instances that run Amazon Linux in private subnets.
- The solution must be the most secure.

**Business challenge:** How can outside engineers get console and shell access across many accounts without long-lived credentials, open SSH ports, or public entry points?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Console access across the organization | AWS IAM Identity Center with permission sets for the external engineers |
| No long-lived IAM user credentials | Temporary credentials issued through single sign-on |
| Operating system access to instances in private subnets | AWS Systems Manager Session Manager |
| No inbound SSH ports or bastion hosts | Session Manager uses an outbound connection from the SSM Agent |
| Instances can connect to Systems Manager | SSM Agent installed and an instance profile with the Systems Manager policy |
| Control what each engineer can do | Permissions assigned centrally to the engineers |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1), across the accounts of the organization.

1. The external support engineers sign in through AWS IAM Identity Center.
2. IAM Identity Center gives them console access to the accounts and roles they are assigned.
3. The engineers start a session in AWS Systems Manager Session Manager.
4. The EC2 instances in the private subnets run the SSM Agent and have an instance profile that allows Systems Manager.
5. The SSM Agent connects outbound to Systems Manager, so no inbound ports are opened.
6. Session Manager gives the engineers shell access to the instances.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS IAM Identity Center:** Centralized sign-in and console access for the external engineers, with temporary credentials.
- **AWS Systems Manager Session Manager:** Operating system access to the instances without SSH.
- **SSM Agent and an instance profile:** Let each instance connect to Systems Manager.
- **Permissions for the engineers:** Assigned centrally to control what each engineer can reach.

### How the Services Work Together

- **Step 1 – Sign in:** Engineers authenticate through IAM Identity Center.
- **Step 2 – Authorize:** Permission sets define their console and session access.
- **Step 3 – Connect:** Session Manager opens a session to the target instance.
- **Step 4 – Reach:** The SSM Agent on the private instance accepts the session over its outbound connection.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS IAM Identity Center | Central workforce sign-in and access across accounts |
| AWS Systems Manager Session Manager | Shell access to instances without SSH, bastions, or open ports |
| SSM Agent | Connects each instance to Systems Manager |
| Instance profile | Gives the instance permission to use Systems Manager |
| AWS Organizations | Multi-account management |
| Bastion host | Public jump server, adds an exposed entry point |

---

## 6. Why We Should Not Think About the Other Options

- **Session Manager + local IAM users in each account:** Local IAM users mean separate long-lived credentials in every account, which is harder to manage and less secure than centralized sign-in with temporary credentials. Session Manager also does not provide console credentials.
- **SSH security groups + local IAM users + SSH key pairs:** SSH ports are exposed to external IP ranges, key pairs must be distributed and protected, and local IAM users add long-lived credentials.
- **Bastion host + SSH key pairs + local IAM users:** A bastion host in a public subnet is an exposed entry point, SSH keys must be managed, and local IAM users add long-lived credentials.

---

## 7. Takeaways

Remember these relationships:

- **Console access for external users across accounts:** AWS IAM Identity Center.
- **Shell access to private instances without SSH:** Systems Manager Session Manager.
- **Most secure access:** No inbound ports, no bastion hosts, no long-lived credentials.
- **Local IAM users and SSH key pairs:** Long-lived credentials that are harder to control.
- **External engineers, console and OS access:** IAM Identity Center plus Session Manager.
