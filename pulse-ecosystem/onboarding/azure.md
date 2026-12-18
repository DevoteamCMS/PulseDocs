---
title: Azure
layout: default
parent: Onboarding
grand_parent: Pulse Ecosystem
nav_order: 1
---

# Azure Onboarding
{: .no_toc }

Connect a Microsoft Azure tenant to Pulse. The recommended path is **federated** - Pulse is granted access without a client secret, so there is nothing to rotate or expire.

<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## Required Customer Roles

Confirm you have these before you start. This is the only part of onboarding that needs privileged access - everything Pulse itself receives is read-only.

### Automated Setup (Recommended)
{: .no_toc }

| Where | Role required | Used for |
| --- | --- | --- |
| **Microsoft Entra ID** (tenant) | `Cloud Application Administrator` or `Global Administrator` (or an equivalent custom role) | Creating the service principal for the Pulse application in your tenant |
| **Azure RBAC**, at your chosen scope | `Owner` or `User Access Administrator` on the target root or management group | Assigning the `Reader` and `Billing Reader` roles (script steps 3-4) |
| **Azure RBAC**, at your chosen scope | `Owner` or `Resource Policy Contributor` on the target root or management group | Assigning the compliance policy initiative, if enabled (step 5). `User Access Administrator` alone cannot assign policies |
| **Azure RBAC**, at tenant root scope `/` | `User Access Administrator` at `/` | Assigning `Reservations Reader` and `Savings plan Reader` tenant-wide (step 7). `Owner` on a management group is not enough, and neither is the `Global Administrator` role on its own: a Global Administrator gets this access only by [elevating access](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin) |

The script runs in **Azure Cloud Shell**, so there is nothing to install locally.

### Manual Setup
{: .no_toc }

| Where | Role required | Used for |
| --- | --- | --- |
| **Microsoft Entra ID** (tenant) | `Application Developer` or higher | Creating the App Registration and its client secret |
| **Azure RBAC**, at your chosen scope | `Owner` or `User Access Administrator` | Assigning `Reader` and `Billing Reader` |
| **Azure RBAC**, at your chosen scope | `Owner` or `Resource Policy Contributor` | Assigning the compliance policy initiative |
| **Azure RBAC**, at tenant root scope `/` | `User Access Administrator` at `/` | Assigning `Reservations Reader` and `Savings plan Reader` tenant-wide (optional). A Global Administrator gets this only by [elevating access](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin) |

No Microsoft Graph or Entra application permissions are used in either path, so the SPN cannot read directory data.

### Not a role, but required
{: .no_toc }

- **Choosing a scope.** The automated path assigns at **Root Management Group** or **Management Group(s)**. Root is recommended - it covers all current *and future* subscriptions in your tenant. Assigning at root scope may require a Global Administrator to [elevate access](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin) first, since root scope is not granted by default. On the manual path you can scope however you like, including individual **subscriptions**. See [Onboarding Q&A: What scope should I choose?](faq.md#what-scope-should-i-choose)
- **CSP customers** must confirm cost is visible in the Azure portal - [Azure: enable the policy to view Azure usage charges](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/get-started-partners#enable-the-policy-to-view-azure-usage-charges). If cost is not visible to you, `Billing Reader` will not make it visible to Pulse either.

---

## Choosing an Onboarding Method

Both methods grant Pulse the same read-only access - `Reader` and `Billing Reader`, plus optionally `Reservations Reader` and `Savings plan Reader`, on an SPN - but they differ in how Pulse authenticates.

| | **Automated - Federated (Recommended)** | **Manual - SPN and Client Secret** |
| --- | --- | --- |
| Credential given to Pulse | None. Access is federated - no client secret is created or uploaded | Client secret you create, plus its expiration date |
| How it is done | One generated PowerShell script, pasted into Azure Cloud Shell | Console steps across Entra ID, RBAC and Azure Policy |
| Scope coverage | Root Management Group or Management Group(s), applied in one pass | Whichever subscriptions or groups you assign by hand |
| Microsoft cloud security benchmark | Optionally assigned for you | You assign it yourself |
| Credential rotation | Not applicable - nothing to expire or rotate | Your responsibility - Pulse loses access when the secret expires |

Use the **automated federated** flow unless your organisation specifically requires custom naming, custom roles, or a change-managed process for creating cloud credentials.

Note: Azure onboarding has **no separate cost-export step** - the `Billing Reader` role alone is sufficient for Pulse to read cost and billing data.

---

## Automated Setup - Federated (Recommended)

1. In Pulse, open **Administration → Connector Management**, click **Start Onboarding** and select **Azure** as the **Cloud provider**
2. On step **1. Onboard**, choose **Automatic** (marked Recommended) and click Next
3. On step **2. Set Up (Automated)**, configure:
   - **Tenant Name** and **Azure Tenant ID** (both required)
   - **Permission Scope & Roles** - **Root Management Group** (covers all subscriptions in your tenant automatically, including any deployed in future) or **Management Group**, which reveals a **Management Group ID** field
   - **Azure Roles to Assign** - fixed and shown for information: `Reader` and `Billing Reader` at your chosen scope, and `Reservations Reader` and `Savings plan Reader` tenant-wide
   - **Compliance Policy** - the **Microsoft Cloud Security Benchmark** initiative, assigned at the same scope. Required if you want Compliance recommendations in Pulse.
   - **Partner Admin Link (PAL)** - pre-filled with Devoteam's ID. Does not affect access, billing, or operation of your subscription, and can be cleared.
4. On step **3. Finalize**, review the *Before running* prerequisites, then click **Copy Script and Open Cloud Shell**
5. Paste the script into the Cloud Shell terminal and press Enter
6. Pulse detects completion automatically and confirms with **Onboarding completed successfully**

This flow is **federated**: no client secret is created and none is uploaded to Pulse, so there is nothing to rotate and nothing that expires.

### Before you start

The script **must be run in [Azure Cloud Shell](https://shell.azure.com) (PowerShell)**. Everything it needs is pre-installed there and you are already authenticated, so there is nothing to install locally.

**Check you are in the right directory first.** The script verifies that your active Cloud Shell session is signed in to the tenant you entered in the wizard, and stops immediately if it is not:

> STOP: Wrong tenant. In the Azure portal switch directory ⚙ (top-right) to `<tenant id>`, reopen Cloud Shell with PowerShell, and run this again.

If you see that, switch directory using the settings icon in the top-right of the portal, reopen Cloud Shell, and paste the script again. Nothing is changed in the wrong tenant.

Have your **Tenant Name** and **Azure Tenant ID** to hand, plus your **Management Group ID(s)** if you are not using Root scope. You can copy the IDs from **Management Groups** in the portal.

### What the script does

It reports each step as it goes, so you can see exactly where it got to:

| Step | Action |
| --- | --- |
| 1 | Creates the **service principal** for the Pulse application in your tenant |
| 2 | Resolves that service principal's **object ID** |
| 3 | Assigns the built-in **`Reader`** role at your chosen management group scope |
| 4 | Assigns the built-in **`Billing Reader`** role at the same scope |
| 5 | Assigns the **Microsoft Cloud Security Benchmark** policy initiative at the same scope |
| 6 | Links the **Partner Admin Link (PAL)** ID at tenant level |
| 7 | Assigns **`Reservations Reader`** and **`Savings plan Reader`** tenant-wide, so Pulse can report how your reservations and savings plans are used. Pulse cannot buy or change them |

Two things worth knowing:

- **No client secret is created**, and nothing is uploaded to Pulse - access is federated.
- The compliance initiative is assigned in **`DoNotEnforce`** mode. It evaluates your resources and reports compliance, but it does not block or change anything you deploy.

The script reports each step it could not apply, and most of those messages name the role you need. Get that role and run the script again. It is safe to run more than once, and a second run applies the steps that were missing. You can also complete a step by hand, as described below.

### Completing a step by hand

If the script reports a step as **not set** or **FAILED**, you can add that item yourself instead of running the script again. Run the commands in [Azure Cloud Shell](https://shell.azure.com), signed in to the tenant you onboarded, and replace the placeholders:

- `<object-id>` - the service principal's object ID, printed by the script in step 2 (*Resolved SP ...*)
- `<management-group-id>` - the management group you onboarded. For the Root Management Group, this is your tenant ID

<details markdown="block" class="reference-box">
  <summary>Steps 3-4 - Reader and Billing Reader</summary>

You need `Owner` or `User Access Administrator` on the management group.

1. Assign both roles:

   ```
   az role assignment create --assignee-object-id <object-id> --assignee-principal-type ServicePrincipal --role "Reader" --scope "/providers/Microsoft.Management/managementGroups/<management-group-id>"
   az role assignment create --assignee-object-id <object-id> --assignee-principal-type ServicePrincipal --role "Billing Reader" --scope "/providers/Microsoft.Management/managementGroups/<management-group-id>"
   ```

2. Check the result. The output should list `Reader` and `Billing Reader`:

   ```
   az role assignment list --assignee <object-id> --scope "/providers/Microsoft.Management/managementGroups/<management-group-id>" --query "[].roleDefinitionName" -o tsv
   ```

</details>

<details markdown="block" class="reference-box">
  <summary>Step 5 - Microsoft Cloud Security Benchmark policy</summary>

You need `Owner` or `Resource Policy Contributor` on the management group. `User Access Administrator` is not enough.

**In the Azure portal:**

1. Go to **Policy → Assignments** and set the scope to your management group. If **Microsoft cloud security benchmark** is already listed, it is already assigned and there is nothing to do
2. Click **Assign initiative**
3. On **Basics**:
   - **Scope** - your management group
   - **Initiative definition** - search for and select **Microsoft cloud security benchmark**
   - **Policy enforcement** - **Disabled**. The initiative then reports compliance without blocking or changing anything, as the script does
4. Leave the other tabs at their defaults and click **Review + create**, then **Create**

**Or with the Azure CLI:**

1. Assign the initiative:

   ```
   az policy assignment create --name "pulse-mcsb" --display-name "Microsoft cloud security benchmark" --policy-set-definition "/providers/Microsoft.Authorization/policySetDefinitions/1f3afdf9-d0c9-4c3d-847f-89da613e70a8" --scope "/providers/Microsoft.Management/managementGroups/<management-group-id>" --enforcement-mode DoNotEnforce
   ```

2. Check the result. The output should include `Microsoft cloud security benchmark`:

   ```
   az policy assignment list --scope "/providers/Microsoft.Management/managementGroups/<management-group-id>" --query "[].displayName" -o tsv
   ```

Compliance results appear once Azure Policy has evaluated the new assignment, which happens on Azure's own schedule.

</details>

<details markdown="block" class="reference-box">
  <summary>Step 6 - Partner Admin Link (PAL)</summary>

Optional. PAL does not affect access, billing or operation of your subscriptions, and Pulse works without it. If you do not need it, there is nothing to do.

</details>

<details markdown="block" class="reference-box">
  <summary>Step 7 - Reservations Reader and Savings plan Reader</summary>

These roles are assigned tenant-wide, above every management group, so you need `User Access Administrator` at root scope `/`. `Owner` on a management group does not reach that scope, and the `Global Administrator` role on its own gives no Azure access until it is elevated.

1. Sign in to the Azure portal as a **Global Administrator**
2. Go to **Microsoft Entra ID → Properties**, set **Access management for Azure resources** to **Yes**, and click **Save**. This gives you `User Access Administrator` at root scope `/`
3. **Restart Cloud Shell**, or sign out and in again, so the new access is picked up. Otherwise Azure keeps rejecting the assignment
4. Run the onboarding script again, or assign the two roles yourself:

   ```
   az role assignment create --assignee-object-id <object-id> --assignee-principal-type ServicePrincipal --role "Reservations Reader" --scope "/providers/Microsoft.Capacity"
   az role assignment create --assignee-object-id <object-id> --assignee-principal-type ServicePrincipal --role "Savings plan Reader" --scope "/providers/Microsoft.BillingBenefits"
   ```

5. Go back to **Microsoft Entra ID → Properties** and set **Access management for Azure resources** back to **No**. Microsoft recommends keeping elevated access only for as long as you need it

</details>

### Verification and timing

| What | When |
| --- | --- |
| Script completes and Pulse detects it, showing **Onboarding completed successfully** | Usually while the Finalize step is still open; otherwise the backend picks it up later |
| Resources, findings and costs load in Pulse | Up to 24 hours |

Compliance recommendations additionally depend on Azure Policy evaluating the newly assigned initiative, which happens on Azure's own schedule.

**If the Finalize countdown lapses,** nothing is lost. The roughly 10-minute timer only reflects that Pulse has not detected a deployment *yet*, so you can still run the script afterwards. Pulse shows *Deployment is taking longer than expected*, keeps checking in the background, and completes onboarding automatically once it detects the deployment - return to **Connector Management** after about 2 hours to confirm. If the deployment genuinely failed, contact support.

**If a step reports FAILED or not set,** the setup is incomplete. The usual causes are being signed in to the wrong tenant, an incorrect Management Group ID, or lacking `Owner` / `User Access Administrator` at the target scope. Fix the cause and run the script again, then [check the connector in Pulse](#after-onboarding---check-it-worked).

---

## Manual Setup - SPN and Client Secret

### Required parameters

These are the five values you will enter in Pulse at the end. All are required.

| Field | Notes |
| --- | --- |
| Tenant ID | Must be a valid GUID |
| Tenant Name | |
| Application ID | Must be a valid GUID |
| Application Secret | The secret's value, shown only once at creation |
| Expiration Date | The date the client secret expires - see [Onboarding Q&A](faq.md#what-happens-when-the-client-secret-expires) |

### Order of work

1. **Create the SPN and assign roles** - so Pulse can authenticate and read your tenant
2. **Enable compliance** - so Pulse can see compliance recommendations
3. **Onboard the SPN in Pulse**

### Customer Prerequisites - Creating SPN

1. Login to Cloud portal
2. Create one App registration (called SPN) - [Azure - Register an Application](https://learn.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app#register-an-application) with default settings. Copy the **AppID** for later use when onboarding to PULSE.
3. Add a client secret for the newly created SPN - [Azure - Add a client secret](https://learn.microsoft.com/en-us/entra/identity-platform/how-to-add-credentials?tabs=client-secret). Copy the **secret value** and **expiration date** for later use when onboarding to PULSE.

   The secret value is displayed only once. The expiration date is required when you onboard - after it passes, Pulse can no longer authenticate until you create a new secret and update it.

4. Assign the **`Reader`** and **`Billing Reader`** roles on each Subscription you want to onboard - [Azure - Assign Azure roles](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal). This can be done at Root or Management Group level to save time.

5. Optional, recommended: assign **`Reservations Reader`** and **`Savings plan Reader`** tenant-wide, so Pulse can report how your reservations and savings plans are used. Both are read-only, and Pulse cannot buy or change anything.

   These need `User Access Administrator` at root scope `/`. A Global Administrator gets it by elevating access - follow steps 1-3 and 5 of [Completing a step by hand: Step 7](#completing-a-step-by-hand), and in step 4 run these commands, using the **AppID** from step 2:

   ```
   az role assignment create --assignee <application-id> --role "Reservations Reader" --scope "/providers/Microsoft.Capacity"
   az role assignment create --assignee <application-id> --role "Savings plan Reader" --scope "/providers/Microsoft.BillingBenefits"
   ```

   These are the same four read-only roles the automated script assigns. See [Onboarding Q&A: Which roles does Pulse get?](faq.md#which-roles-does-pulse-get-and-why-are-they-all-read-only)

6. Applicable for CSP customers: ensure that you can see Cost via the Azure portal - [Azure - How to enable cost view](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/get-started-partners#enable-the-policy-to-view-azure-usage-charges)

### Customer Prerequisites - Enabling Compliance

For Pulse's Compliance recommendations to work, the built-in **Microsoft cloud security benchmark** policy initiative must be assigned at the same scope as your `Reader`/`Billing Reader` roles above. Check whether it is already assigned before creating a new one - [it often is](faq.md#what-is-the-microsoft-cloud-security-benchmark-for).

1. Go to **Azure Policy → Definitions** and search for **"Microsoft cloud security benchmark"** - then check **Policy → Compliance**, filtered to that initiative, to see if it is already assigned at or above your scope
2. If it isn't assigned yet, click **Assign**, set the Scope to the same Management Group(s)/Subscription(s) you used for the `Reader`/`Billing Reader` roles, and complete the assignment (**Review + create**)

This needs `Owner` or `Resource Policy Contributor` at that scope. `User Access Administrator` can assign roles but not policies. For the exact clicks and an Azure CLI alternative, see [Completing a step by hand: Step 5](#completing-a-step-by-hand). Use your own scope in place of the management group.

Azure registers the `Microsoft.PolicyInsights` resource provider for you, so there is nothing to do there. If compliance data never appears, you can confirm it under **Subscriptions → your subscription → Resource providers**.

### PULSE Configuration - Onboarding SPN

1. Login to the [PULSE](https://pulse.devoteam.com/platform/login) platform
2. Open **Administration → Connector Management** and click **Start Onboarding**
3. Select **Azure** as the **Cloud provider**, choose **Manual**, then enter the five values listed under *Required parameters* above
4. Save - Pulse confirms with **Onboarding completed successfully**

---

## After Onboarding - Check It Worked

**Onboarding completed successfully** means Pulse has detected your setup. It does not yet mean Pulse can see every subscription. Azure can take a while to apply new role assignments, so check your connector once onboarding finishes, whichever method you used:

1. In Pulse, open **Administration → [Connector Management](connector-management.md)** and find your Azure connector
2. Check **Subscription Count**. It should match the number of subscriptions you meant to onboard. **0** means Pulse cannot see any subscription yet
3. Expand the row. Every subscription you meant to onboard should be listed, with **Subscription Status** **Connected**
4. Check for issues. **Onboarding Status**, **Cost Data** or a subscription showing an issue count, for example *Connected (1 Issue)*, or **Disconnected** means something needs attention. Select **View Details** on that subscription to open its **Readiness Checks** and see which check is not passing

**If subscriptions are missing or the count is 0,** first give Azure time to apply the role assignments, then check again after the next **Last Credentials Check**. If they are still missing:

- **Automated setup:** check the script output. Every step that was not applied says so, and most name the role you need. Get that role and **run the script again**. Running it again is safe, and it applies the steps that were missing. Or add the missing item yourself - see [Completing a step by hand](#completing-a-step-by-hand)
- **Manual setup:** check the role assignments and the compliance initiative against the [Readiness Checklist](#readiness-checklist) below
- Make sure the missing subscriptions sit under the management group you onboarded. Pulse cannot see subscriptions outside it

**After you fix something,** Pulse picks up the change at its next check, so an issue can stay visible until then. If it is still there after 24 hours, contact support with your tenant ID, the failing readiness check and the script output.

---

## Readiness Checklist

Use this to confirm onboarding is complete, whichever method you used:

| Item | Where | Required? |
| --- | --- | --- |
| The SP object exists in the tenant, bound to your company | Microsoft Entra ID | Required |
| `Reader` role assigned to the SPN | Every subscription in scope (or inherited from Root / Management Group) | Required |
| `Billing Reader` role assigned to the SPN | Every subscription in scope (or inherited) | Required for cost and billing data |
| `Reservations Reader` and `Savings plan Reader` assigned to the SPN | Tenant-wide (`/providers/Microsoft.Capacity` and `/providers/Microsoft.BillingBenefits`) | Optional - required for reservation and savings plan reporting |
| `Microsoft.PolicyInsights` resource provider registered | Every subscription in scope | Registered by Azure automatically - check only if compliance data is missing |
| Microsoft cloud security benchmark initiative assigned at the same scope | Management Group or Subscription | Required for compliance recommendations |
| Cost view enabled - CSP customers only | Billing / partner settings | Required for cost data |
| Client secret and its expiration date recorded in Pulse | Pulse Connector Management | **Manual path only** - the federated path has no secret |
