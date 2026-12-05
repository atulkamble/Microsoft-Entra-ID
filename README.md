# Microsoft Entra ID — Notes and Hands-On Steps

**Lab setup:** Use a test tenant, a test resource group named `rg-entra-lab`, and separate admin and trainee accounts.

## 1. Users, Groups, and Tenants

**Remember.** A tenant is your organization’s directory. A user is an identity. A group lets you manage access for multiple users together.

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com) and select your test tenant.
2. Go to **Entra ID → Users → New user → Create new user**. Create a trainee account.
3. Go to **Entra ID → Groups → All groups → New group**. Select **Security** and **Assigned** membership.
4. Name the group `SG-Entra-Lab`, add the trainee under **Members**, and create the group.

## 2. Authentication vs. Authorization

**Remember.** Authentication verifies **who you are**. Authorization determines **what you can do**.

1. Sign in to the Azure portal as the trainee. This tests **authentication**.
2. Try opening `rg-entra-lab` before assigning access. The trainee should be denied if they have no existing access.
3. Repeat after assigning **Reader** in the next section. The trainee should now be able to view the resource group. This tests **authorization**.

## 3. Azure RBAC

**Remember.** A role assignment answers three questions: **Who gets access? What can they do? Where does it apply?**

| Role | Permissions |
|---|---|
| **Reader** | View resources |
| **Contributor** | Create and manage resources |
| **Owner** | Manage resources and assign roles |

1. In the [Azure portal](https://portal.azure.com), open **Resource groups → rg-entra-lab → Access control (IAM)**.
2. Select **Add → Add role assignment → Reader → Next**.
3. Select **User, group, or service principal → Select members → SG-Entra-Lab**.
4. Select **Review + assign**. Sign in as the trainee and verify that they can view the group and its resources.
   
**Scope order** · Management group → Subscription → Resource group → Resource. A subscription-level role generally applies to its resource groups and resources. **Entra roles** manage the directory. **Azure RBAC roles** control access to Azure resources.

## 4. Multi-Factor Authentication (MFA)

**Remember.** MFA uses two different factor types, such as a password and a registered phone.

1. As the trainee, open [Security info](https://mysignins.microsoft.com/security-info).
2. Select **Add sign-in method → Microsoft Authenticator**, if available.
3. Use Authenticator to scan the QR code and complete the verification prompt.
4. Test the registered method with the Conditional Access policy below. **Registration** adds the method. **A policy** determines when MFA is required.

## 5. Conditional Access

**Remember.** Conditional Access evaluates sign-in conditions and applies rules. Standard policies require **Entra ID P1**. Risk-based policies require **P2**.

1. Go to **Entra ID → Conditional Access → Policies → New policy**.
2. Under **Users**, include `SG-Entra-Lab`. Under **Target resources**, select a test app the trainee can already access.
3. Under **Grant**, select **Grant access → Require authentication strength → Multifactor authentication**.
4. Select **Report-only → Create**. Sign in to the test app as the trainee.
5. Check **Entra ID → Monitoring & health → Sign-in logs**. Review the policy result before switching it to **On** in the test tenant.

## 6. Zero Trust

| Principle | How to apply it in this lab |
|---|---|
| **Verify explicitly** | Require MFA for the trainee’s test app. |
| **Use least privilege** | Assign Reader only on `rg-entra-lab`. |
| **Assume breach** | Review sign-in logs and limit privileged access to the time needed. |

## 7. Privileged Identity Management (PIM)

**Remember.** An **eligible** role can be activated when needed. An **active** role can be used immediately while the assignment is in effect. This lab requires **Entra ID P2** or **Entra ID Governance**.

1. As a **Privileged Role Administrator**, open **ID Governance → Privileged Identity Management → Microsoft Entra roles → Assignments → Add assignments**.
2. Select **Directory Readers**, choose the trainee, and set the assignment type to **Eligible**.
3. As the trainee, open **PIM → My roles → Microsoft Entra roles → Eligible assignments → Activate**.
4. Complete the configured prompts and verify that the role appears under **Active assignments**. After expiry, verify that the active role is gone.

## 8. Identity Security Best Practices

1. Grant access through groups at the smallest scope needed. Review **Access control (IAM) → Role assignments** regularly.
2. Use phishing-resistant MFA for admins and PIM for temporary administrative access.
3. Test Conditional Access in **Report-only** before enforcement.
4. Maintain and regularly test two cloud-only emergency access accounts.

**Lab cleanup:** Remove the test Conditional Access policy, PIM assignment, and Reader role assignment. Delete the test group and trainee account if they were created only for this lab.
