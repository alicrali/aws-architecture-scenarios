# AWS Architecture Scenario #024
## Scalable VPC-to-VPC Connectivity with AWS Transit Gateway

**Topics:** AWS Transit Gateway, Amazon VPC, VPC Peering, Hub-and-Spoke Networking, Shared Services VPC
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company is migrating five on-premises applications to VPCs in the AWS Cloud.

- Each application is deployed in an isolated virtual network on premises and should be deployed similarly in AWS.
- The applications need to reach a shared services VPC.
- All the applications must be able to communicate with each other.
- If the migration is successful, the company will repeat the process for more than 100 applications.
- The solution must have the least administrative overhead.

**Business challenge:** How can many VPCs be connected to a shared services VPC and to each other, in a way that keeps working as the number of VPCs grows past 100?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Isolated network per application | One Amazon VPC per application |
| Reach a shared services VPC | Shared services VPC attached to a central hub |
| All applications communicate with each other | Transit gateway routing between all attached VPCs |
| Scale to more than 100 applications | Each new VPC needs only one attachment to the transit gateway |
| Least administrative overhead | Central hub, no full mesh of connections to manage |
| Route traffic between VPCs | Route table entries in each VPC pointing to the transit gateway |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. A transit gateway is deployed as a central hub in the Region.
2. Each application VPC is attached to the transit gateway.
3. The shared services VPC is attached to the same transit gateway.
4. Each VPC has route table entries that send traffic for the other VPCs to the transit gateway.
5. The transit gateway forwards traffic between any two attached VPCs.
6. For each new application, the company creates a VPC, attaches it, and adds routes.

---

## 4. Recommended AWS Solution

The architecture uses:

- **AWS Transit Gateway:** The central hub that connects all the VPCs.
- **VPC attachments:** One attachment per VPC, including the shared services VPC.
- **VPC route table entries:** Send traffic for other VPCs to the transit gateway.

### How the Services Work Together

- **Step 1 – Deploy:** Create the transit gateway.
- **Step 2 – Attach:** Attach every application VPC and the shared services VPC.
- **Step 3 – Route:** Add routes in the VPC subnets that point to the transit gateway.
- **Step 4 – Communicate:** Any attached VPC can reach any other attached VPC.
- **Step 5 – Grow:** Repeat the attach and route steps for each new application.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| AWS Transit Gateway | Central hub that connects VPCs and on-premises networks |
| Amazon VPC | Isolated virtual network for each application |
| VPC peering | One-to-one connection between two VPCs, with no transitive routing |
| AWS Site-to-Site VPN | Encrypted tunnels, mainly for on-premises connectivity |
| AWS Direct Connect | Dedicated connection between on premises and AWS |

---

## 6. Why We Should Not Think About the Other Options

- **Software VPN tunnels between VPCs:** Each tunnel must be built, monitored, and maintained, which creates heavy administrative work as the number of VPCs grows.
- **VPC peering:** Peering is one-to-one and not transitive, so letting all applications talk to each other needs a full mesh. With more than 100 VPCs, that means thousands of peering connections and routes.
- **AWS Direct Connect between VPCs:** Direct Connect links an on-premises network to AWS, so it is not a way to connect VPCs to each other.

---

## 7. Takeaways

Remember these relationships:

- **Connect many VPCs with the least overhead:** AWS Transit Gateway.
- **VPC peering:** One-to-one and not transitive, so it does not scale to many VPCs that must all communicate.
- **Direct Connect:** On premises to AWS, not VPC to VPC.
- **Adding a new VPC:** One attachment and a few routes.
- **Shared services VPC + all VPCs communicate + 100+ future VPCs:** Transit gateway hub and spoke.
