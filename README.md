# Microsoft Entra ID | Theory, Lab Steps, and Revision Notes

Use one scenario throughout the module. A trainee needs to **view Azure resources in `rg-entra-lab`**, complete MFA when required, and activate a temporary directory role for a separate support task.

**Lab setup** · Use a test tenant, an Azure subscription linked to that tenant, and separate administrator and trainee accounts. Use an existing test resource group or create `rg-entra-lab`. Conditional Access and PIM require the licenses listed below.

## 1. Microsoft Entra ID — Users, Groups, and Tenants

| Concept | Meaning | Lab example |
|---|---|---|
| Tenant | A dedicated Microsoft Entra directory that contains identities and identity settings | The directory selected in the Entra admin center |
| User | An identity that represents a person. A workforce tenant can contain employees and invited external users | `entra-trainee01` |
| Security group | A collection of identities you can use to grant access or target policies | `SG-Entra-Lab-Trainees` |
| Microsoft 365 group | A group designed for collaboration across Microsoft 365 services | A project team with a shared mailbox and calendar |
| Azure subscription | A container for Azure resources and billing that trusts a Microsoft Entra tenant for identity | The subscription containing `rg-entra-lab` |

**Portal steps**

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com) and switch to the test tenant.
2. Go to **Entra ID → Users → New user → Create new user**. Create `entra-trainee01` using the tenant’s domain. Use a **User Administrator** account for this step.
3. Go to **Entra ID → Groups → All groups → New group**. Select **Security**, choose **Assigned** membership, name it `SG-Entra-Lab-Trainees`, and add the trainee. Use a **Groups Administrator** account for this step.
4. Open the group’s **Members** page and verify that the trainee appears.

**Remember.** One tenant can serve multiple Azure subscriptions. Each subscription trusts one tenant at a time. Use an existing test tenant for this lab. Microsoft restricts creation of additional workforce tenants through the admin center to eligible paid customers. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/fundamentals/create-new-tenant?utm_source=chatgpt.com)

## 2. Authentication vs. Authorization

| Concept | Question | Example |
|---|---|---|
| **Authentication** | Who are you, and how can you prove it? | The trainee signs in using a password and Microsoft Authenticator |
| **Authorization** | What are you allowed to do? | Azure allows the trainee to view a resource group through the Reader role |

**Practice.** Sign in as the trainee before assigning Azure RBAC. Check that the identity sign-in succeeds, then try opening the test resource group. If the account has no applicable Azure role, access to that group is denied. Repeat after the Reader assignment in the next lab.

**Remember.** A successful sign-in establishes identity. Each application or service still evaluates what that identity can access. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication?utm_source=chatgpt.com)

## 3. Azure RBAC Deep Dive

An Azure role assignment combines **who** receives access, **what** they can do, and **where** they can do it.

| Component | Meaning | Lab value |
|---|---|---|
| Security principal | User, group, service principal, or managed identity | `SG-Entra-Lab-Trainees` |
| Role definition | The permissions granted | **Reader** |
| Scope | Where the assignment applies | `rg-entra-lab` |

**Scope hierarchy** · Management group → Subscription → Resource group → Resource. Assignments at a parent scope generally apply to its child scopes.

| Built-in role | What it allows |
|---|---|
| **Reader** | View Azure resource configuration |
| **Contributor** | Create and manage Azure resources. Role assignment management is outside its permissions |
| **Owner** | Manage Azure resources and assign Azure roles |

**Portal steps**

1. In the [Azure portal](https://portal.azure.com), open **Resource groups → rg-entra-lab → Access control (IAM)**.
2. Select **Add → Add role assignment**. Your admin account needs `Microsoft.Authorization/roleAssignments/write` at that scope.
3. Select **Reader → Next → User, group, or service principal → Select members**. Choose `SG-Entra-Lab-Trainees` and select **Review + assign**.
4. Use **Access control (IAM) → Check access** to inspect the trainee’s assignments. Sign in as the trainee in a private browser window and verify that the trainee can view the resource group while a write action remains unavailable. Allow time for the assignment to propagate.

**Remember.** Microsoft Entra roles such as **User Administrator** manage directory objects. Azure RBAC roles such as **Reader** manage access to Azure resources. Azure resource configuration and resource data can also require separate permissions. For example, use **Storage Blob Data Reader** to grant blob read access through Microsoft Entra authorization. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal?utm_source=chatgpt.com)

## 4. Multifactor Authentication (MFA)

MFA requires proof from at least two distinct factor categories.

| Factor | Example |
|---|---|
| Something you know | Password or PIN |
| Something you have | Registered phone or security key |
| Something you are | Fingerprint or facial recognition |

**Portal steps**

1. In the Entra admin center, go to **Entra ID → Authentication methods → Policies**. Confirm that an approved method, such as **Microsoft Authenticator**, is available to the trainee.
2. Sign in as the trainee at [Security info](https://mysignins.microsoft.com/security-info), select **Add sign-in method**, and register the method.
3. Test a sign-in to an app covered by an MFA requirement. Review **Entra ID → Monitoring & health → Sign-in logs → Authentication Details** to see how the requirement was satisfied.

**Remember.** Registration makes an authentication method available. Enforcement determines when MFA is required. **Security defaults** provide baseline protections for Entra ID Free tenants. Conditional Access gives licensed tenants more control. For privileged accounts, prefer phishing-resistant methods such as **FIDO2 passkeys**. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/authentication/overview-authentication?utm_source=chatgpt.com)

## 5. Conditional Access

Conditional Access evaluates signals such as **user or group, target application, location, device state, and risk**. A policy can block access or require conditions such as MFA or a compliant device. Standard Conditional Access requires **Entra ID P1 or equivalent**. Sign-in risk and user risk policies require **Entra ID P2** capabilities. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview?utm_source=chatgpt.com)

**Lab — Require MFA for a pilot group**

1. Sign in as a **Conditional Access Administrator** and go to **Entra ID → Conditional Access → Policies → New policy**.
2. Name it `CA-Lab-Require-MFA`. Under **Users**, include `SG-Entra-Lab-Trainees`.
3. Under **Target resources**, select a test application the trainee can already access.
4. Under **Grant**, select **Grant access → Require authentication strength → Multifactor authentication**.
5. Set **Enable policy** to **Report-only** and create it. Sign in to the test app as the trainee and inspect the event’s **Report-only** results in **Sign-in logs**.
6. In a test tenant configured for Conditional Access, switch the policy to **On** after validating the result. Retest and check **Authentication Details**. An existing MFA claim can satisfy the requirement during a sign-in.

**Remember.** Report-only evaluates the policy and records the result. Plan the transition from security defaults before enabling Conditional Access policies, since the two enforcement approaches cannot operate together. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-mandatory-multifactor-authentication?utm_source=chatgpt.com)

## 6. Zero Trust Model

| Principle | Meaning | Entra and Azure example |
|---|---|---|
| **Verify explicitly** | Evaluate identity and sign-in context when making access decisions | Require strong authentication and evaluate device compliance where applicable |
| **Use least privilege** | Limit access to the permissions, scope, and duration required | Give trainees Reader on one resource group |
| **Assume breach** | Design controls to limit damage and detect suspicious activity | Separate admin accounts, monitor sign-ins, and limit standing privilege |

**Practice.** For a production maintenance task, identify the application or resource, the smallest suitable scope, the required authentication method, and the access expiry time.

**Remember.** Conditional Access evaluates whether a sign-in meets policy. Azure RBAC controls resource permissions. PIM can limit the time that a privileged role stays active. [Microsoft Learn](https://learn.microsoft.com/en-us/security/compass/compass?utm_source=chatgpt.com)

## 7. Privileged Identity Management (PIM)

PIM supports **just-in-time access** for privileged roles. An **eligible** assignment lets the user request activation. An **active** assignment lets the user exercise the role while that assignment is in effect. A role’s activation policy can require MFA, justification, approval, and a time limit. This lab requires **Microsoft Entra ID P2 or Microsoft Entra ID Governance** licensing for the applicable users. [Microsoft Learn](https://learn.microsoft.com/entra/id-governance/privileged-identity-management/pim-how-to-add-role-to-user?utm_source=chatgpt.com)

**Lab — Activate an eligible directory role**

1. As a **Privileged Role Administrator**, open **ID Governance → Privileged Identity Management → Microsoft Entra roles → Assignments → Add assignments**.
2. Choose a limited role such as **Directory Readers**, select the trainee, and set the assignment type to **Eligible**. Set a short eligibility window for the lab.
3. As the trainee, open **Privileged Identity Management → My roles → Microsoft Entra roles → Eligible assignments**. Select **Activate** and complete the configured requirements.
4. Verify that the assignment appears as **Active**. After expiry or deactivation, verify that the active assignment is gone and review the activation in PIM audit history.

**Remember.** The **eligibility window** controls when a user can request activation. The **activation duration** controls how long the role stays active after activation. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-role?utm_source=chatgpt.com)

## 8. Identity Security Best Practices

- **Scope access to the job.** Use group-based Azure RBAC where practical. Review inherited assignments before granting additional access. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal?utm_source=chatgpt.com)
- **Protect privileged identities.** Use separate administrator accounts, require phishing-resistant authentication, and use PIM for time-limited elevation. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/conditional-access/plan-conditional-access?utm_source=chatgpt.com)
- **Test policies before enforcement.** Start with a pilot group, review report-only results, and expand in stages. [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-mfa-strength?utm_source=chatgpt.com)
- **Plan for admin lockout.** Maintain at least two cloud-only emergency access accounts. Exclude them from Conditional Access policies that could block emergency sign-in, use phishing-resistant credentials, alert on use, and test the accounts regularly. [Microsoft Learn](https://learn.microsoft.com/en-us/azure/active-directory/roles/security-emergency-access?wt.mc_id=MVP_429763\&utm_source=chatgpt.com)

**Lab cleanup.** Remove the test Conditional Access policy, PIM assignment, and Azure Reader assignment. Remove the trainee account and group if they were created solely for this lab.
