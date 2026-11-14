# AWS Architecture Scenario #023
## Developer Account Cost Controls with AWS Budgets Alerts and Budgets Actions

**Topics:** AWS Budgets, Budgets Actions, AWS Control Tower, Multi-Account Strategy, Cost Management, IAM
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company has deployed a multi-account strategy on AWS by using AWS Control Tower.

- The company has provided individual AWS accounts to each of its developers.
- The company wants to implement controls to limit the AWS resource costs that the developers incur.
- The solution must have the LEAST operational overhead.

**Business challenge:** How can each developer account be held to a spending limit, with warnings as spending grows and an automatic stop when the limit is reached?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| A spending limit for each developer | AWS Budgets, one budget for each developer account |
| Warn developers about spending | Budget alerts on actual and forecast values |
| Warn before the limit is reached | Forecast alerts, which notify when spending is expected to exceed the budget |
| Stop new spending at the limit | AWS Budgets actions that apply a DenyAll policy to the developer's IAM role |
| Least operational overhead | Managed, automatic enforcement with no custom code |
| Fits the multi-account setup | Developer accounts created and governed through AWS Control Tower |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, with one account for each developer in the organization managed by AWS Control Tower.

1. A developer launches resources in their own account through an IAM role.
2. AWS Budgets tracks the account's actual and forecasted spending against the budget.
3. When actual or forecast spending crosses a threshold, a budget alert notifies the developer.
4. When the assigned budget is reached, the AWS Budgets action applies a DenyAll policy to the developer's IAM role.
5. The DenyAll policy prevents the developer from launching additional resources.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS Budgets:** A budget for each developer account, tracking actual and forecast costs.
- **Budget alerts:** Notify developers when they exceed, or expect to exceed, their budget.
- **AWS Budgets actions:** Apply a DenyAll policy to the developer's IAM role when the budget is reached.
- **AWS Control Tower:** Provides the multi-account structure for the developer accounts.

### How the Services Work Together

- **Step 1 – Budget:** A budget is set for each developer account.
- **Step 2 – Track:** AWS Budgets compares actual and forecast spending to the budget.
- **Step 3 – Alert:** The developer is notified when spending crosses an alert threshold.
- **Step 4 – Enforce:** When the budget is reached, the budget action applies the DenyAll policy to the developer's IAM role.
- **Step 5 – Block:** The developer cannot launch new resources until the policy is removed.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS Budgets | Sets spending limits, sends alerts, and runs actions at thresholds |
| AWS Budgets actions | Apply IAM policies or other actions automatically when a threshold is crossed |
| AWS Control Tower | Sets up and governs a multi-account environment |
| AWS Cost Explorer | Reports and visualizes costs, but does not limit them |
| AWS Cost Anomaly Detection | Detects unusual spending, but does not enforce limits |
| AWS Service Catalog | Offers approved products, but does not cap spending |

---

## 6. Why We Should Not Think About the Other Options

- **Tagging + AWS Config + Lambda to terminate resources + Cost Explorer reports (A):** It depends on developers tagging correctly and adds custom code, and the reports only inform, so spending is not limited.
- **Cost Explorer reports + Cost Anomaly Detection (C):** It monitors and alerts, but does not stop spending when a limit is reached.
- **Service Catalog + Lambda to stop and resume resources daily (D):** It adds a lot of custom code in every account, and stopping resources on a schedule does not enforce a spending limit.

---

## 7. Takeaways

Remember these relationships:

- **Limit and enforce spending:** AWS Budgets with budgets actions.
- **Warn before the limit:** Budget alerts on forecast values.
- **Stop new resources at the limit:** A DenyAll policy applied by a budgets action.
- **Cost Explorer and Cost Anomaly Detection:** Report and alert, but do not enforce.
- **Per-developer account cost control + least overhead:** AWS Budgets for each account, with alerts and a DenyAll budgets action.
