# AWS Architecture Scenario #024
## Routing AWS Account Notifications by Category with Root Email Aliases and Alternate Contacts

**Topics:** AWS Organizations, Root User Email, Alternate Contacts, Email Aliases, Distribution Lists, Account Security
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company creates dedicated AWS accounts in AWS Organizations for its business units.

- Recently, an important notification was sent to the root user email address of a business unit account instead of the assigned account owner.
- The company wants to ensure that all future notifications can be sent to different employees based on the notification categories of billing, operations, or security.
- The solution must be the MOST secure.

**Business challenge:** How can AWS account notifications reach the right team for each category, without tying an account's root user to one person or to a broad group?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Notifications reach different employees by category | Alternate contacts for billing, operations, and security |
| Billing, security, and operations teams get their own messages | A distribution list for each category |
| Root user email is not owned by one individual | Root user email aliases that go to a centralized, company-managed mailbox |
| Each account needs a unique root email address | One email alias for each account |
| Most secure handling of root user email | A controlled, centralized mailbox instead of many individual or broad inboxes |
| Consistent setup across many accounts | One business-managed distribution list for each category, reused for each account |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The company email system sits outside AWS. The accounts sit in AWS, in an organization managed with AWS Organizations.

1. Each business unit account has a root user email address that is an alias.
2. The aliases deliver to one centralized, company-managed mailbox.
3. Each account also has alternate contacts configured for billing, security, and operations.
4. Each alternate contact points to a single business-managed distribution list for that category.
5. AWS sends root user notifications to the alias, and the centralized mailbox receives them.
6. AWS sends billing, security, and operations notifications to the matching distribution list, so the right team gets each one.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Root user email aliases:** A unique address for each account that delivers to a centralized mailbox.
- **Centralized mailbox:** A company-managed inbox that receives root user email for all accounts.
- **Alternate contacts:** Billing, security, and operations contacts configured on each account.
- **Business-managed distribution lists:** One for each category, so the right team receives each notification.
- **AWS Organizations:** Provides the multi-account structure.

### How the Services Work Together

- **Step 1 – Alias:** Each account's root user email is a unique alias.
- **Step 2 – Centralize:** All aliases deliver to one company-managed mailbox.
- **Step 3 – Assign:** Each account's alternate contacts point to the billing, security, and operations distribution lists.
- **Step 4 – Notify:** AWS routes each notification by category to the matching contact.
- **Step 5 – Respond:** The right team receives the message and acts on it.

---

## 5. AWS Services to Remember

| AWS Service or Feature | Main Responsibility |
|---|---|
| AWS Organizations | Multi-account management |
| Root user email | Sign-in and recovery address for the account, which must be unique for each account |
| Alternate contacts | Billing, operations, and security contacts for an account |
| Email alias | Unique address for each account that forwards to a shared mailbox |
| Distribution list | One address that reaches a whole team |

---

## 6. Why We Should Not Think About the Other Options

- **A single email address for every account, with all owners reading it (A):** Every AWS account needs its own unique root user email address, and giving all owners access to one shared mailbox widens access to root user messages.
- **A different distribution list of administrators for each business unit (B):** Many administrators can read root user email, which widens access to sensitive account recovery messages.
- **One person's individual email as the root address (C):** This ties the account's root user to one individual, which is the problem that caused the missed notification, and it fails when that person changes roles or leaves.

---

## 7. Takeaways

Remember these relationships:

- **Route notifications by category:** Alternate contacts for billing, operations, and security.
- **Reach teams, not individuals:** Point alternate contacts at distribution lists.
- **Unique root email for each account, without many inboxes:** Email aliases that go to a centralized mailbox.
- **Root user email:** Keep it controlled and company-managed, not tied to one person or a broad group.
- **Multi-account notifications + most secure:** Root email aliases to a centralized mailbox, plus alternate contacts that use business-managed distribution lists.
