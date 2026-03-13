# 📦 Microsoft Entra ID (Azure AD) – Full Setup, Theory & Practical Guide

**Author:** Atul Kamble
**Role:** Cloud Solutions Architect | DevOps Trainer
**Brand:** Cloudnautic

Tools used:

* Azure Portal
* Azure CLI
* Microsoft Graph / PowerShell
* Terraform
* Azure Cloud Shell

---

# 1️⃣ Introduction to Microsoft Entra ID

Microsoft Entra ID (formerly **Azure Active Directory**) is Microsoft's **cloud-based Identity and Access Management (IAM) service**.

It enables organizations to:

* Manage identities
* Control access to resources
* Enforce security policies
* Implement Zero Trust architecture

### Key Functions

• Authentication
• Authorization
• Identity lifecycle management
• Security enforcement
• Application access control

---

# 2️⃣ Core Identity Concepts

| Concept                      | Description                                            |
| ---------------------------- | ------------------------------------------------------ |
| **Tenant**                   | Dedicated identity environment for an organization     |
| **Directory**                | Database storing users, groups, apps                   |
| **User**                     | Identity representing a person                         |
| **Group**                    | Logical container for users                            |
| **Application Registration** | Identity for applications                              |
| **Service Principal**        | App identity in tenant                                 |
| **Managed Identity**         | Azure-managed identity for resources                   |
| **Workload Identity**        | Secure identity for workloads (Kubernetes / pipelines) |

---

# 3️⃣ Entra ID Architecture Overview

```
Organization
     │
Tenant (Entra ID)
     │
 ├── Users
 ├── Groups
 ├── Applications
 ├── Service Principals
 ├── Policies
 └── Devices
```

Access Flow

```
User → Authentication → Conditional Access → RBAC → Resource
```

---

# 4️⃣ Identity Types in Entra ID

### 1. Human Identities

Examples:

* Employees
* Contractors
* External collaborators

### 2. Workload Identities

Examples:

* Applications
* CI/CD pipelines
* Kubernetes workloads

### 3. External Identities

Examples:

* B2B Guest users
* Partner organizations
* Customer identities

---

# 5️⃣ Authentication Methods

| Method           | Description                 |
| ---------------- | --------------------------- |
| Password         | Traditional login           |
| MFA              | Multi-factor authentication |
| Passkeys         | Passwordless authentication |
| Windows Hello    | Biometric login             |
| FIDO2 Keys       | Hardware security keys      |
| Certificate Auth | Smart card login            |

Modern organizations are moving toward:

**Passwordless authentication**

---

# 6️⃣ Authorization Model (RBAC)

Role-Based Access Control allows assigning permissions at different scopes.

### RBAC Scope Hierarchy

```
Management Group
    │
Subscription
    │
Resource Group
    │
Resource
```

### Example Roles

| Role        | Permission       |
| ----------- | ---------------- |
| Owner       | Full control     |
| Contributor | Manage resources |
| Reader      | View only        |

---

# 7️⃣ Security Capabilities

### Conditional Access

Implements **Zero Trust security**.

Example rules:

• Require MFA
• Block risky locations
• Require compliant device
• Block legacy authentication

---

### Identity Protection

Uses **AI-based risk detection**.

Detects:

• Risky sign-ins
• Leaked credentials
• Impossible travel

---

### Privileged Identity Management (PIM)

Provides **Just-in-Time admin access**.

Benefits:

• Temporary privilege elevation
• Approval workflow
• Audit logging

---

# 8️⃣ Core Administrative Labs

These labs can be executed in:

* Azure Cloud Shell
* Local CLI
* Azure Portal

---

# Lab 1 — Login to Azure

```bash
az login
```

Verify tenant

```bash
az account show
```

List tenants

```bash
az account tenant list --output table
```

---

# Lab 2 — Create a User

```bash
az ad user create \
 --display-name "Atul Kamble" \
 --user-principal-name "atul.kamble@yourtenant.onmicrosoft.com" \
 --password "StrongPassword@123"
```

Verify

```bash
az ad user list --output table
```

---

# Lab 3 — Create a Group

```bash
az ad group create \
 --display-name "DevOpsTeam" \
 --mail-nickname "devopsteam"
```

Verify

```bash
az ad group list --output table
```

---

# Lab 4 — Add User to Group

Get user ID

```bash
az ad user show --id atul.kamble@yourtenant.onmicrosoft.com --query id
```

Add member

```bash
az ad group member add \
 --group DevOpsTeam \
 --member-id <UserObjectId>
```

Verify

```bash
az ad group member list \
 --group DevOpsTeam \
 --output table
```

---

# Lab 5 — Register an Application

```bash
az ad app create \
 --display-name "terraform-app"
```

List apps

```bash
az ad app list --output table
```

---

# Lab 6 — Create Service Principal

```bash
az ad sp create-for-rbac \
 --name "tf-service-principal" \
 --role Contributor \
 --scopes /subscriptions/<subscription-id>
```

Output example

```
appId
password
tenant
```

Used for:

• Terraform
• CI/CD pipelines
• automation scripts

---

# Lab 7 — Assign Role

```bash
az role assignment create \
 --assignee <appId> \
 --role Reader
```

---

# Lab 8 — Conditional Access Policy

Portal navigation

```
Microsoft Entra ID
 → Security
 → Conditional Access
 → New Policy
```

Example policy

Require MFA for all users.

---

# Lab 9 — Identity Protection

Portal

```
Entra ID
 → Protection
 → Risky Users
 → Risky Sign-ins
```

Possible actions

• Reset password
• Block user
• Require MFA

---

# 9️⃣ Terraform Automation

### Project Structure

```
entra-terraform
│
├ provider.tf
├ users.tf
├ groups.tf
├ membership.tf
└ outputs.tf
```

---

### provider.tf

```hcl
terraform {
 required_providers {
  azuread = {
   source = "hashicorp/azuread"
   version = "~>3.0"
  }
 }
}

provider "azuread" {}
```

---

### users.tf

```hcl
resource "azuread_user" "devops_user" {

 user_principal_name = "devops@yourtenant.onmicrosoft.com"
 display_name        = "DevOps Engineer"
 password            = "Password@123"
}
```

---

### groups.tf

```hcl
resource "azuread_group" "devops_team" {

 display_name     = "DevOpsTeam"
 security_enabled = true
}
```

---

### membership.tf

```hcl
resource "azuread_group_member" "member" {

 group_object_id  = azuread_group.devops_team.id
 member_object_id = azuread_user.devops_user.id
}
```

---

### Terraform Commands

```bash
terraform init
terraform plan
terraform apply
terraform destroy
```

---

# 🔟 Identity Lifecycle Management

Modern Entra capabilities include:

### Lifecycle Workflows

Automate:

• Employee onboarding
• Access assignment
• Offboarding

---

### Access Reviews

Used to periodically verify:

• group membership
• privileged roles
• guest access

---

### Entitlement Management

Provides:

• Access packages
• Approval workflows
• Self-service access requests

---

# 1️⃣1️⃣ Monitoring and Auditing

### Audit Logs

Track administrative actions.

Portal

```
Entra ID
 → Monitoring
 → Audit Logs
```

---

### Sign-In Logs

Track authentication events.

Includes

• IP address
• device info
• location
• MFA status

---

# 1️⃣2️⃣ Troubleshooting Guide

| Issue                | Cause               | Fix              |
| -------------------- | ------------------- | ---------------- |
| CLI login fails      | expired token       | run `az login`   |
| Terraform auth error | invalid credentials | recreate SPN     |
| User not visible     | sync delay          | wait few minutes |
| Access denied        | RBAC missing        | assign role      |

---

# 1️⃣3️⃣ Interview Quick Revision

| Question           | Answer                         |
| ------------------ | ------------------------------ |
| What is Entra ID   | Cloud Identity provider        |
| Tenant             | Organization identity boundary |
| Service Principal  | App identity                   |
| Conditional Access | Policy engine                  |
| PIM                | Just-in-time admin access      |
| Managed Identity   | Azure-managed credentials      |

---

# 1️⃣4️⃣ Student Practice Labs

### Task 1

Create 5 users and a DevOps group.

---

### Task 2

Automate identity creation using Terraform.

---

### Task 3

Configure Conditional Access requiring MFA.

---

### Task 4

Create Service Principal for CI/CD pipeline.

---

### Task 5

Investigate risky sign-in logs.

---

# 1️⃣5️⃣ Learning Resources

Microsoft Docs

[https://learn.microsoft.com/entra/identity](https://learn.microsoft.com/entra/identity)

Azure CLI Reference

[https://learn.microsoft.com/cli/azure/ad](https://learn.microsoft.com/cli/azure/ad)

Terraform Provider

[https://registry.terraform.io/providers/hashicorp/azuread](https://registry.terraform.io/providers/hashicorp/azuread)

Microsoft Learn

[https://learn.microsoft.com/training/](https://learn.microsoft.com/training/)

---

# ✅ Final Result

After completing this lab you will have:

✔ Entra tenant configured
✔ Users and groups created
✔ Application identities configured
✔ RBAC permissions assigned
✔ Conditional Access enabled
✔ Terraform automation implemented

---
