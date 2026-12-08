# Single-tenant requirement (breaking change in 6.0)

**This is the single most important thing to know before deploying or upgrading to 6.0.** If you have an older Company Communicator installation, read this page before touching anything.

## The short version

As of 6.0, every Azure AD app registration this app uses (Author bot, User bot, Graph app) **must be single-tenant** (`AzureADMyOrg` / "Accounts in this organizational directory only"), and the matching Azure Bot Service resources are deployed as `msaAppType: SingleTenant` with an explicit `msaAppTenantId`. This is not a design preference — **Azure Bot Service no longer supports creating multitenant bots** (`InvalidBotCreationData` / "Multitenant bot creation is deprecated"), so there is no way to deploy this version's templates with multitenant app registrations even if you wanted to.

## Why this changed

This was discovered the hard way, during the 6.0 infrastructure modernization: a deployment attempt using the original template's default (no `msaAppType` specified, which Azure Bot Service used to interpret as legacy "Multitenant") was rejected outright by the Bot Service resource provider. The fix — setting `msaAppType: SingleTenant` and `msaAppTenantId` to the tenant the app registrations live in — is now baked into every actively-maintained deployment template in this fork (see [Deployment folder file guide](https://github.com/pgriziotti/company-communicator-reloaded/blob/main/Deployment/README.md) for exactly which files).

## What breaks if you ignore this

If an app registration is multitenant while the matching Bot Service declares `msaAppTenantId`, or if the two are simply misaligned (e.g. the app registration lives in a different tenant than `msaAppTenantId` points to), bot authentication fails with **`AADSTS700016`** — a wrong-tenant/wrong-application error. This project hit this exact bug twice independently during the 6.0 work (in the main send-path adapter and again in the "Preview in this channel" adapter) before the root cause — the single-tenant/multitenant mismatch — was fully understood and fixed everywhere. See [What changed in 6.0](What-changed-in-6.0) for the technical detail.

## Does this affect your existing installation?

**In almost all cases, no action is needed and nothing breaks.** The overwhelming majority of Company Communicator installations already have their Azure AD subscription and the Microsoft 365/Teams tenant as the same tenant, and already have (or will get, via `deploy.ps1 -isUpgrade`) single-tenant app registrations without any manual step — `deploy.ps1` has always defaulted new app registrations to `AzureADMyOrg`.

You need to actively check your setup if **either** of the following is true:

### Case 1 — Your app registrations are currently registered as multitenant

This was common on installations deployed with the original Microsoft/community template before Azure Bot Service deprecated multitenant bot creation, or on installations that followed the manual (non-PowerShell) deployment guides, whose screenshots historically showed "Accounts in any organizational directory" as the recommended choice.

**What to do:** before redeploying/upgrading to 6.0, go to each of your three app registrations (Author, User, Graph) in Azure AD → App registrations → Authentication, and change "Supported account types" to **"Accounts in this organizational directory only"** (single tenant). Do this for all three before running `deploy.ps1 -isUpgrade` or redeploying the ARM/Bicep templates, so the Bot Service's `msaAppType: SingleTenant` matches.

### Case 2 — Your Azure subscription is in a different Azure AD tenant than your Microsoft 365/Teams tenant

Some installations were deliberately set up this way: app registrations created directly in the Microsoft 365 tenant, Azure resources deployed in a separate subscription tenant. This pattern **still works** in 6.0, but `deploy.ps1` cannot automate it (it performs a single sign-in and would create the app registrations in the wrong tenant). You must use the manual ARM deployment path instead, with the app registrations pre-created single-tenant in the Microsoft 365 tenant and the `tenantId` ARM parameter set explicitly to that tenant (not left to default to the subscription's tenant).

Full technical detail on this specific scenario: [What changed in 6.0 — cross-tenant appendix](What-changed-in-6.0#appendix-cross-tenant-azure-subscription--m365-installations) and the [Deployment guide](Deployment-guide)'s cross-tenant note.

## Pre-deployment checklist

Before running any deployment or upgrade against this version:

1. ☐ Confirm `subscriptionTenantId` (the tenant your Azure subscription is in) and `tenantId` (the tenant you're installing the Teams app into) in `parameters.json` — are they the same tenant? If not, see Case 2 above.
2. ☐ If you have existing app registrations (upgrading an older install), check their "Supported account types" in Azure AD → App registrations → Authentication. If any show "Accounts in any organizational directory" (multitenant), see Case 1 above and fix them **before** deploying.
3. ☐ Confirm you're deploying one of the single-tenant-correct templates — see the [Deployment folder file guide](https://github.com/pgriziotti/company-communicator-reloaded/blob/main/Deployment/README.md). Never deploy `azuredeploy.legacy.json` or the `GCC/` templates as-is.
4. ☐ If deployment fails with `AADSTS700016` after following this checklist, double-check that `tenantId` in your parameters exactly matches the tenant your app registrations are actually in — this is the signature symptom of a single-tenant/multitenant or tenant-ID mismatch.

## See also

* [What changed in 6.0](What-changed-in-6.0) — full technical changelog, including this change and the two independent `AADSTS700016` bugs it caused and fixed.
* [Upgrading from an older version](Upgrade-path) — this single-tenant check is now the first item in that page's assessment step.
* [Deployment guide](Deployment-guide) / [Deployment guide (PowerShell)](Deployment-guide-powershell) — updated to register/use single-tenant app registrations directly in their instructions, not just as a warning callout.
