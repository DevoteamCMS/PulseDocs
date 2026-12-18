---
title: Onboarding Q&A
layout: default
parent: Onboarding
grand_parent: Pulse Ecosystem
nav_order: 5
---

# Onboarding Q&A
{: .no_toc }

Background and rationale for the onboarding steps. The cloud pages tell you *what to do*; this page explains *why*, so the step-by-step instructions stay short.

<details open markdown="block">
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

## General

### Which onboarding method should I choose?

Use the **automated** path unless your organisation specifically requires custom naming, custom least-privilege roles, or a change-managed process for creating cloud credentials. The automated path is faster, avoids permission mistakes, and can enable the supporting services Pulse reads from (AWS Config and Security Hub, the Microsoft cloud security benchmark, Security Health Analytics) that you would otherwise configure yourself.

### Do the automated and manual paths grant Pulse different access?

The same **permissions**, yes - but the **coverage** can differ. They also differ in *how the credential is held*:

| | Automated | Manual |
| --- | --- | --- |
| AWS | Federated - Pulse assumes a cross-account role, no secret leaves your account | Long-lived Access Key ID + Secret Access Key |
| Azure | Federated - no client secret is created or uploaded | SPN and client secret you create and paste in, plus its expiration date |
| Google Cloud | Federated - Pulse impersonates a read-only service account in your project, no key is created or uploaded | Service Account JSON key you create and paste in |

On all three clouds the automated path is federated, and only the manual path uses a long-lived credential.

Coverage differs because the automated path applies access more broadly than a hand-built setup usually does. On AWS the scanner role lands in every account, including ones created later, while the manual path covers only the accounts where you create the role yourself. On Google Cloud the script always binds at organisation level, while manual setup may be per project.

### How long until my data appears in Pulse?

Resources, findings and costs can take **up to 24 hours** to load after onboarding completes.

On AWS specifically, cost data cannot appear until AWS delivers the first Cost and Usage Report to your S3 bucket, which AWS usually does within 24 hours.

### Can I onboard more than one credential or cloud?

Yes. Multiple credentials and multiple cost exports per cloud are supported.

### Must accounts be onboarded before I add a cost export?

Yes, on both AWS and Google Cloud. Pulse holds a mapping per account (AWS) or per project (Google Cloud), and the cost export is resolved through that mapping - it is how Pulse knows which account's costs a given export belongs to.

Add a cost export for an account Pulse has not onboarded and there is no mapping to match, so Pulse attempts to reach the export using the wrong account and the access fails.

The onboarding scripts sequence this correctly on their own, so in practice this matters when you register a cost export **separately** from the main onboarding - reusing an existing AWS CUR with `Create CUR export` set to `false`, or adding a Google billing export after choosing *Skip billing export upload*. In those cases, complete the cloud onboarding first, then add the export.

Azure is unaffected - it has no separate cost export step.

### Can I re-run onboarding, or deploy the same setup twice?

Yes. Pulse does not track how many times you deploy or re-run. Its scanners simply use whatever credentials they hold at the time they run, provided those credentials are valid, and a **reonboarding job** checks on an ongoing basis for new or expired accounts, subscriptions and projects.

That means newly added accounts or subscriptions are picked up without you re-onboarding by hand. Whether repeating a *failed* run actually repairs it depends on the cloud:

| Cloud | Repeating a failed or partial run |
| --- | --- |
| AWS | Safe and effective - fix the cause, then deploy the stack again |
| Google Cloud | Safe and effective - fix the cause, then run the same script again. It reuses the service account and role it created, and applies the remaining steps |
| Azure | Safe and effective - fix the cause, then run the same script again. It reuses the service principal that exists and applies the steps that were missing |

---

## AWS

### What access does Pulse need in my AWS accounts?

A read-only IAM role in every account you want Pulse to see, including the management account - the scanner role the stack creates on the automated path (default `PulseCloudConnect`), or `Pulse_Viewer` on the manual path. The policy is identical either way, and the breakdown per capability is in [Why does Pulse need each AWS permission?](#why-does-pulse-need-each-aws-permission) below.

Pulse reads the AWS **control plane** and your **billing data** only. It cannot read database contents or anything inside your instances. The one exception is object data: Pulse reads the Cost and Usage Report from the export bucket you point it at, and nothing else in S3.

### What AWS permissions do I need to grant that access?

On the automated path, `AdministratorAccess` (or an equivalent deployment role) in the **management (payer) account** - one role, in one account. The stack fans everything else out organisation-wide, so you need nothing in member accounts.

The manual path needs considerably more: IAM administrator in **every** account, Data Exports and S3 rights in the payer account, permission to enable AWS Config per account and region, and Security Hub administration in the management and Security accounts. The full table is on the [AWS onboarding page](aws.md#required-customer-roles).

This privileged access is only used to *grant* Pulse its role. Pulse itself never receives it.

### Which manual onboarding scenarios are supported?

The manual flow uses one IAM user credential for an entire Organisation, plus a role of the same name in **every** account. The IAM user can live in any of these places:

- The Customer's **Management Account**
- A **Child Account** in the Customer's Organisation
- An account in the **Service Provider's Organisation**

Whichever you choose, Pulse must be able to assume the role in the **management account** - that is how it discovers the rest of the organisation. Without it, only the account holding the credentials is onboarded.

### How do I create the role in many accounts without repeating the console steps?

Deploy the role and its policy as a CloudFormation **StackSet** from the management account, or use your existing IaC pipeline. Remember that the role must exist in the management account too - service-managed StackSets skip it, so add it there separately.

### Why does Pulse need each AWS permission?

The scanner role's permission set is identical in the automated and manual paths. Each block maps to a Pulse capability:

| Statement | Needed for |
| --- | --- |
| `AccountManagement`, `Organizations` | Account discovery - Pulse enumerates the organisation by assuming the role in the **management account**. Without it, only the account holding the credentials is onboarded. |
| `ResourceScanning` | Resource inventory, backup and patching data - depends on AWS Config being enabled |
| `SecurityHub` | Managed Cloud Compliance findings and control definitions, and the region where each account's findings are aggregated |
| `IAM` | Compliance checks and Pulse's own "are my permissions correct" self-check |
| `TrustedAdvisor` | Trusted Advisor recommendations - requires a Business or Enterprise Support plan on the account |
| `GuardDuty` | Threat-detection findings |
| `Budgets`, `CloudWatch`, `CostExplorerAccess` | Managed Cloud Economics: budgets, utilisation metrics, and near-real-time cost data (Cost Explorer covers the gap while the S3 cost export catches up) |

### What is the External ID for?

In the federated flow, the scanner role's trust policy allows only Pulse's own AWS account to assume it, **and only when it presents the External ID** that Pulse generated for your organisation. It is enforced as the `sts:ExternalId` condition on the trust policy, and acts as a safeguard against confused-deputy access.

### Why must the stack be deployed from the management (payer) account?

Two reasons. The organisation-wide fan-out uses **service-managed CloudFormation StackSets**, which the template creates as the account running the stack - so that account must be the management account. (AWS also allows a registered StackSets delegated administrator to create them, but the template is not set up to run that way.) And the Cost and Usage Report export can only be created in the payer account - an export created in a member account contains only that account's costs.

This also requires **AWS Organizations with all features enabled**. Service-managed StackSets and trusted access are unavailable in a consolidated-billing-only organisation.

### Why us-east-1?

The Cost and Usage Report 2.0 Data Export resource (`AWS::BCMDataExports::Export`) is only available in us-east-1, and the Data Exports definition lives there. The S3 bucket itself can be in another region, but keep it in us-east-1 unless you have a reason not to - you will need the bucket's region for the Pulse cost export URL.

### Why does Pulse need AWS Config?

AWS Config is what gives Pulse your **resource inventory** - Pulse reads it with `config:ListDiscoveredResources` and `config:SelectResourceConfig`. In any account and region where Config is not recording, Pulse sees no resources. Security Hub controls also evaluate Config data, which is why Config must be enabled **before** Security Hub.

AWS Config is a **paid service**, billed per configuration item recorded plus S3 storage for the delivery channel. Enabling it in every region of every account has a real cost - if that matters, enable it only in the regions where you actually run resources.

### Why does Pulse need Security Hub?

Pulse's **Managed Cloud Compliance** findings come from AWS Security Hub CSPM (previously named simply "Security Hub"), reported against the **AWS Foundational Security Best Practices v1.0.0** standard. Without it, the compliance sections in Pulse stay empty; the rest of onboarding is unaffected.

Most Security Hub controls are Config-based and report `NO_DATA` without AWS Config recording in the same account and region. Security Hub is also a **paid service** and its controls consume AWS Config configuration items.

### What permissions do I need to set up Security Hub myself?

These are for the administrator performing the setup, not for Pulse:

- In the **management account**: `securityhub:EnableOrganizationAdminAccount`, `securityhub:ListOrganizationAdminAccounts`, `organizations:EnableAWSServiceAccess`, `organizations:RegisterDelegatedAdministrator`
- In the **Security account**: `securityhub:EnableSecurityHub`, plus permission to manage organisation configuration, configuration policies and policy associations

Pulse's own Security Hub permissions are separate and already in the scanner role policy (`securityhub:GetFindings`, `DescribeStandards`, `ListSecurityControlDefinitions`, `BatchGetSecurityControls`, `GetEnabledStandards`, `ListFindingAggregators`). They must be present in every account whose findings you want.

### Can I enable Security Hub without central configuration?

Yes. Central configuration is the recommended route because it covers current and future accounts in one action, but you can instead enable Security Hub and the *AWS Foundational Security Best Practices v1.0.0* standard account by account and region by region. The end state Pulse needs is identical.

### Do I need a Business or Enterprise Support plan?

Only for Trusted Advisor-based recommendations. Without it, the rest of onboarding still works - Trusted Advisor checks simply return no data.

### AWS Config or Security Hub is already managed in my organisation - what should I do?

Turn the corresponding toggle **off** in the wizard, or skip that prerequisite in the manual flow. Pulse reads whatever is already recorded or already reported, through the scanner role.

Specifically: a second AWS Config recorder in the same account/region will conflict with an existing one (for example one deployed by AWS Control Tower). And if a delegated administrator other than the one you would enter is already designated for Security Hub, the stack deliberately fails rather than silently re-pointing it - either reconcile it manually or set the toggle to `false`.

### Can I reuse an existing Cost and Usage Report?

Yes, if it is a **CUR 2.0 export with resource IDs enabled**. Set `Create CUR export` to `false` in the wizard, grant the scanner role read access to your existing bucket, and register the export in Pulse using the *PULSE Configuration - Onboarding Cost Export* steps.

### Why won't Pulse accept my cost export link?

Almost always because a **bucket URI was pasted instead of the console browser URL**. This is the most common problem customers hit on this step.

Pulse needs the URL exactly as it appears in your browser's address bar when you are looking at the export folder in the S3 console:

```
https://us-east-1.console.aws.amazon.com/s3/buckets/my-cost-bucket?region=us-east-1&bucketType=general&prefix=Pulse/DailyExports/
```

These do **not** work:

| Not accepted | Why |
| --- | --- |
| `s3://my-cost-bucket/Pulse/DailyExports/` | S3 URI, not a URL - Pulse cannot derive the region or account from it |
| `https://my-cost-bucket.s3.amazonaws.com/…` | Bucket endpoint rather than the console link |
| `arn:aws:s3:::my-cost-bucket` | Bucket ARN |
| The console URL for the bucket **root** | Must point at the folder that holds the export, not the top of the bucket |

To get the right value: open **S3**, click into the bucket, then open the folders twice - the path prefix, then the export name - until you can see the `data` and `metadata` objects. Copy the address bar at that point. The region and prefix in the URL are what Pulse uses to locate the report.

### What else should I check on the cost export bucket?

Only relevant if you deviated from the documented steps:

- The bucket must **block all public access** and stay private - Pulse reads it with the role, never anonymously.
- If the bucket is encrypted with **SSE-KMS** rather than SSE-S3, also grant the `Pulse_Viewer` role `kms:Decrypt` on the key, and allow the Data Exports service principals to encrypt with it. SSE-S3 (AES256) avoids both.
- If you add a **lifecycle rule**, keep at least the last 13 months of reports so Pulse can show year-over-year trends.
- Do not point two exports at the same bucket **prefix** - overlapping report data will be read twice.

### What happens to my AWS resources when I delete the stack?

The CUR **S3 bucket is retained** (remove it manually as part of offboarding) and the Security Hub delegated administrator designation is left in place. Everything else - scanner roles, Security Hub central configuration, and the Quick Setup Config managers - is removed with the stack. Deleting the stack therefore turns Config recording back off, if the stack was what enabled it.

---

## Azure

### What access does Pulse need in my Azure tenant?

Read-only access, through four built-in roles assigned to the Pulse service principal:

- `Reader` and `Billing Reader`, at the scope you choose: the Root Management Group, specific Management Group(s), or individual subscriptions on the manual path. Only what falls inside that scope is visible to Pulse.
- `Reservations Reader` and `Savings plan Reader`, tenant-wide. Azure keeps reservations and savings plans outside your management groups, so these two are assigned at tenant level.

Pulse reads the Azure **control plane**, your **cost and billing data** and your **reservations and savings plans** only. It cannot read the contents of disks, databases, storage accounts or virtual machines, and no Microsoft Graph or Entra application permissions are used, so the service principal cannot read directory data. See [Which roles does Pulse get, and why are they all read-only?](#which-roles-does-pulse-get-and-why-are-they-all-read-only) below.

### What Azure permissions do I need to grant that access?

Three, in your own tenant:

- **Microsoft Entra ID** - `Cloud Application Administrator` or `Global Administrator` on the automated path, or `Application Developer` or higher on the manual path, to create the service principal or App Registration.
- **Azure RBAC** at your chosen scope - `Owner` or `User Access Administrator` to assign `Reader` and `Billing Reader`, and `Owner` or `Resource Policy Contributor` to assign the compliance policy initiative.
- **Azure RBAC** at tenant root scope `/` - `User Access Administrator` to assign `Reservations Reader` and `Savings plan Reader` tenant-wide. A Global Administrator gets it by [elevating access](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin).

Assigning at Root Management Group scope may require a Global Administrator to [elevate access](https://learn.microsoft.com/en-us/azure/role-based-access-control/elevate-access-global-admin) first, since root scope is not granted by default. The full table is on the [Azure onboarding page](azure.md#required-customer-roles).

This privileged access is only used to *grant* Pulse its roles. Pulse itself never receives it.

### Which roles does Pulse get, and why are they all read-only?

Every role Pulse receives is a built-in Azure **reader** role. Pulse can see, but it cannot create, change, delete, buy or cancel anything:

| Role | Scope | What Pulse reads with it |
| --- | --- | --- |
| `Reader` | Your chosen scope | Resource inventory and configuration |
| `Billing Reader` | Your chosen scope | Cost and billing data |
| `Reservations Reader` | Tenant-wide | Your reservations, so Pulse can report how much of them is used and recommend new ones |
| `Savings plan Reader` | Tenant-wide | Your savings plans, for the same reporting and recommendations |

That is the complete set. In particular, **no Microsoft Graph or Entra application permissions are used**, so the SPN cannot read directory data.

`Reservations Reader` and `Savings plan Reader` are optional. Without them, Pulse cannot report on your reservations and savings plans, and everything else works as before.

The stronger roles you need during onboarding, such as `Owner`, `User Access Administrator` or `Resource Policy Contributor`, are only used to *grant* these reader roles. Pulse itself never receives them.

### Why is there no separate cost export step for Azure?

Because the `Billing Reader` role alone is sufficient for Pulse to read cost and billing data. There is no export to create, no storage bucket, and no second configuration step in Pulse.

### What scope should I choose?

**Root Management Group** is the recommended choice: it covers all current *and future* subscriptions in your tenant, so newly created subscriptions are picked up without any further action. Choose specific Management Group(s) only if you deliberately want to limit what Pulse sees - you will then need to repeat the assignment when subscriptions are added outside that scope.

Assigning at the Root Management Group scope may require a Global Administrator to first elevate access, since root scope is not granted by default.

### What is the Microsoft cloud security benchmark for?

It is the built-in Azure Policy initiative that Pulse's **Compliance** recommendations are reported against. It must be assigned at the same scope as your `Reader`/`Billing Reader` roles.

Without it, the compliance sections in Pulse stay empty; the rest of onboarding is unaffected.

Many subscriptions already have it assigned - **Microsoft Defender for Cloud auto-assigns it** - so on the manual path, check whether an assignment already exists at or above your scope before creating a new one. A duplicate assignment is not harmful, but it is unnecessary. On the automated path the script skips it if it is already there.

### What is the Partner Admin Link (PAL) ID?

PAL attributes your Azure usage to a partner (Devoteam) for Microsoft's partner recognition programmes. The wizard pre-fills Devoteam's own ID by default. It **does not affect access, billing, or the operation of your subscription** and can be cleared if you do not want the attribution.

### What happens when the client secret expires?

This applies to the **manual path only** - the automated path is federated and has no secret.

When a manually supplied secret expires, authentication fails and Pulse can no longer collect data until a new secret is created and updated in Pulse. Pulse records the expiration date you enter, which is why it is a required field.

To rotate, create a new secret on the same App Registration and update it in Pulse. Alternatively, switch to the automated federated flow, which has no secret at all.

### I am a CSP customer - is there anything extra?

Yes. Ensure you can see cost in the Azure portal first - see [Azure: enable the policy to view Azure usage charges](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/get-started-partners#enable-the-policy-to-view-azure-usage-charges). If cost is not visible to you, `Billing Reader` will not make it visible to Pulse either.

### Can I create a second service principal for Pulse in my tenant?

No. There is no state in which two service principal objects for the Pulse application coexist in one tenant. A different object ID is only possible by deleting the existing service principal and creating a new one, which **replaces** it - along with any role assignments tied to the old object ID.

### We deploy across several tenants. Do they share an object ID?

No. Each tenant gets its own independent service principal object with its own object ID. Many tenants, many object IDs - that is the expected shape, and one tenant's deployment has no bearing on another's.

### Onboarding a second company to an already-onboarded tenant fails. Why?

The tenant already has its service principal deployed, and Pulse binds that object ID to exactly one company. This is deliberate: it stops a tenant already onboarded by one organisation from being claimed by another. **One tenant, one deployed SPN, one owning company.**

### That tenant genuinely belongs to a different company now. How do we move it?

Clean up first, then redeploy. The existing Pulse connection has to be removed so the object ID binding is released; only then can the new company complete onboarding for that tenant.

This is not self-service by design - releasing a binding is an internal action, precisely because self-service release would reopen the gap the binding closes. Contact support to arrange it.

### How do I rotate the SPN, or recover from a broken deployment?

Delete the existing service principal, recreate it, and make sure Pulse re-verifies. The new service principal has a new object ID, so the old binding no longer matches. Redeploying **without** re-verifying in Pulse leaves a stale object ID on record and a connection that will not authenticate.

To repair a partial deployment you do not need to delete anything: fix the cause and run the script again. It reuses the service principal and applies the steps that were missing.

### What does an object ID on its own prove?

Only that some tenant created a service principal for the Pulse application - not *which* tenant. Confirming it originated in the tenant you claim is what tenant-scoped verification does before the binding is written.

---

## Google Cloud

### What access does Pulse need in my Google Cloud organisation?

A Service Account holding read-only bindings, plus `roles/billing.viewer` on the billing account and read access to the billing export table in BigQuery. The resource access depends on the path:

- **Automated** - a custom role containing 49 read-only permissions, bound at organisation level.
- **Manual** - either the built-in `roles/viewer` with `roles/browser`, or a custom role containing the 50 permissions Pulse needs, at organisation level. If you have no organisation resource, the same bindings are made per project instead.

Pulse reads the Google Cloud **control plane** and your **billing export** only. It cannot read the contents of disks, databases, buckets or virtual machines. See [What do the 50 Google Cloud permissions cover?](#what-do-the-50-google-cloud-permissions-cover) below.

### What Google Cloud permissions do I need to grant that access?

On the **automated** path the script runs in your own `gcloud` session, so you need:

- **Organisation** - Organisation Admin, or equivalent delegated IAM admin roles, to create the custom role and bind it at organisation level
- **Host project** - permission to enable APIs, create service accounts, and manage access to a service account
- **Billing account** - permission to grant roles on it, such as Billing Account Administrator, if you configure the billing role
- **Cost export table** - permission to grant access on the table, if you enter one

The **manual** path also needs permission to create Service Account keys, and `securitycenter.managedServices.update` on the organisation to enable Security Health Analytics.

The full tables are on the [Google Cloud onboarding page](google.md#required-customer-roles).

This privileged access is only used to *grant* Pulse its access. Pulse itself never receives it.

### Built-in Viewer role or Custom Resource Role - which should I pick?

This choice applies to the **manual** path only. The automated path always creates a custom role, with 49 permissions.

Both give Pulse the same functionality.

- **Built-in `roles/viewer` with `roles/browser`** is the simplest option and the default. It is a broad read-only role covering far more than Pulse actually reads.
- **Custom Resource Role** creates an organisation-level custom role containing only the 50 permissions Pulse needs. Pick this if your organisation requires least-privilege role definitions, and be aware that new Pulse functionality may require new permissions to be added to it over time.

Note that this choice applies to *resource* access only. Billing access always uses the built-in `roles/billing.viewer` role, because Google Cloud billing accounts only accept predefined roles - a custom role is never used there.

### What do the 50 Google Cloud permissions cover?

The 50 permissions are the manual path's custom role. The automated path uses the same set except `resourcemanager.projects.get` - 49 in all.

They are all read-only (`list`, `get`, `searchAll`) and group by API:

| Permission group | Count | What it reads |
| --- | --- | --- |
| `resourcemanager.*` | 3 | Organisations, projects and effective tags - your resource hierarchy |
| `cloudasset.assets.searchAllResources` | 1 | Resource inventory |
| `recommender.*` | 33 | Google Cloud Recommender output: idle and overprovisioned resources, machine-type sizing, commitments, IAM policy and change-risk recommendations, and the locations they are listed in |
| `compute.*` | 2 | Compute Engine machine images and committed use discounts |
| `securitycenter.*`, `securityposture.*`, `cloudsecuritycompliance.*` | 6 | Security Command Center findings, postures, compliance frameworks, framework summaries, control evaluations and cloud controls |
| `osconfig.*` | 3 | VM Manager patch deployments and patch jobs |
| `monitoring.timeSeries.list` | 1 | Cloud Monitoring metrics |
| `serviceusage.services.list` | 1 | Which APIs are enabled in each project |

Both full lists are on the [Google Cloud onboarding page](google.md), under *Automated Setup* and *Manual Setup*. Choosing the built-in `roles/viewer` and `roles/browser` instead grants all of this and considerably more.

### How does Pulse use my service account without a key?

On the automated path, the script grants Pulse's own service account, `pulse-gateway-prod`, the role `roles/iam.serviceAccountTokenCreator` on the service account it created in your host project - and on nothing else. That lets Pulse act as your service account, so it has exactly the read-only access the script granted that account, and no key ever exists.

To end Pulse's access, remove that binding from the service account, or remove the service account's role bindings.

### Which project must the APIs be enabled on?

The APIs go on the project where the **Service Account was created** - not the projects holding the data being read.

### Does Pulse create the Cloud Billing export for me?

No. Neither the script nor the manual steps can create or enable a Cloud Billing export to BigQuery - they only grant the service account permission to read one.

If no export exists yet, create it first (*Customer Prerequisites - Creating Cost Export* on the Google Cloud page), or choose **Skip billing export upload** in the wizard and add it later.

### Why does Pulse need Security Health Analytics?

Security Health Analytics is the Security Command Center service that produces the compliance findings Pulse reads via `securitycenter.findings.list`. It must be enabled at **organisation scope** - check that the project picker shows your organisation name, not a project. Without it, the compliance sections in Pulse stay empty.

### Project-level or table-level BigQuery access for the cost export?

Both work; pick based on what else lives in the export project.

- **Project level** grants access to every dataset and table in the project. Simplest option if the project is dedicated to billing data, or you are otherwise comfortable granting project-wide access.
- **Table level** scopes access to just the billing export dataset, leaving the rest of the project untouched. Use this if the export lives in a project alongside other data you do not want to expose.

### Can the Service Account live in a different project or organisation?

Yes. The host project holding the Service Account does not need to belong to the same organisation as the resources being scanned.

This matters for managed service providers: the provider can create and hold the Service Account in its own project, then grant that Service Account access on the customer organisation or on selected customer projects.

Remember that the required APIs are enabled on the **host project** - the one owning the Service Account - not on the projects holding the data.

### My organisation does not have a Google Cloud organisation resource - can I still onboard?

Yes, on the **manual** path. The automated flow needs an Organization ID and binds Pulse's role at organisation level, so it cannot be used without one.

On the manual path, roles must be created and assigned **per project** rather than once at organisation level, and you will need to repeat that for every project you want Pulse to see. The organisation-level path is strongly preferred where available, because new projects are then covered automatically.

### Why the 30-second wait between steps?

Google Cloud IAM changes take effect asynchronously, so a permission granted a moment ago may not yet be visible to the next call. The onboarding steps recommend waiting roughly 30 seconds after creating an object or granting a permission before continuing.
