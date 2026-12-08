# Manual in-place migration to 6.0 (same tenant, keeping history)

> # 🛑 MEGA DISCLAIMER — READ THIS FIRST
>
> **This procedure replaces your application's code with this fork's (`pgriziotti/company-communicator-reloaded`) 6.0 codebase.** If your existing installation has any custom modifications — custom code, a patched template, custom features, anything beyond stock configuration parameters — **all of it is lost** the moment the Web App/Function Apps are redeployed from this repo. There is no merge; the old code is simply replaced. Only your **data** (Table Storage) and your **Teams app identity/installation state** survive, because the Storage account, Key Vault, and app registrations are deliberately preserved. See the full explanation on [Upgrading from an older version](Upgrade-path). If your installation is customized and you need to keep those customizations, **stop and port them onto this fork's codebase first** — this procedure does not do that for you.

This page documents the **manual ARM re-deploy path** referenced from [Upgrading from an older version](Upgrade-path) for installations that can't (or shouldn't) use `deploy.ps1 -isUpgrade` directly — for example when you want full control over exactly what gets deleted and recreated, or when validating the migration step by step before trusting it to a script.

**Goal of this procedure:** replace the compute/runtime layer of an existing Company Communicator installation with 6.0, while preserving:
- The **Author app's message history** (sent/draft notifications, delivery stats) — lives in Table Storage.
- The **recipients' Teams chat history** with the bot — lives in Teams/Skype backend, tied to the bot's Azure AD Application (client) ID, not to any Azure resource.
- The **existing Teams app installations** on users' devices — so people don't have to reinstall the app after the migration.

> ⚠️ **Read [Single-tenant requirement](Single-tenant-requirement) first.** If your existing app registrations are multitenant, convert them to single-tenant before starting this procedure — step 2 below assumes they already are.

## Why order and naming matter — read this before doing anything

Several resource names in the 6.0 ARM template (`Deployment/azuredeploy.json`) are **deterministic**, computed from parameters rather than freely chosen:

| Resource | Name formula | Consequence |
|---|---|---|
| Storage account | `uniqueString(resourceGroup().id, baseResourceName)` | Same subscription + same resource group name + same `baseResourceName` → **same computed name every time**. This is what lets a redeploy "find" the existing storage account instead of creating a new empty one. |
| Key Vault | `baseResourceName + "vault"` | Deterministic by name, but Key Vault has **soft-delete enabled** in this template. If you delete it, the name is reserved during the retention window and can't be reused until purged (and purge may be blocked entirely if the tenant enforces purge protection). |
| Web App / Function Apps / Bot Service / Service Bus namespace | Directly `baseResourceName` (± suffix like `-function`) | Globally-unique Azure names; safe to delete and recreate with the same `baseResourceName`, they just need a few minutes to free up. |
| Bot messaging endpoint | `https://<baseResourceName>.azurewebsites.net/api/messages/...` | **Not** related to any custom domain or Front Door — stays identical automatically as long as `baseResourceName` is reused. |
| Front Door endpoint hostname (`appDomain` output) | Auto-assigned random suffix by the Front Door service itself | **Not deterministic** — recreating the Front Door endpoint gives you a brand-new hostname every time, even with the same `baseResourceName`. This is the one piece of config you cannot avoid updating post-migration. |

This has two direct implications for the steps below:
1. **Don't delete the Storage account.** Doing so throws away all message/delivery history and conversation references.
2. **Don't delete the Key Vault either**, even though it's not explicitly called out as "data" — the soft-delete + possible purge-protection policy makes it unnecessarily risky to recreate. The redeploy will simply write new secret versions into it under the same deterministic secret names; no conflict.

## Procedure

### 1. Inventory — collect everything *before* deleting anything

Do this first, against the **live, still-running** old installation:

- ☐ **User app external ID** (`UserAppExternalId` ARM parameter / the Teams catalog app's `id` field in its manifest) — three ways to find it, in order of preference:
  1. If you still have the original `manifest_users.json` or the uploaded zip package, read the top-level `"id"` field directly.
  2. If the Web App resource still exists (do this *before* step 4 deletes it): Configuration → Application settings → `UserAppExternalId`.
  3. From Teams Admin Center → **Manage apps**, search for the installed User app, open it, and copy the **App ID** shown on its details page — this is the Teams catalog `externalId`, which is the same GUID as `UserAppExternalId`. This is the only option left if you've already deleted the Web App without checking option 2 first.
- ☐ ~~Author app's own catalog ID~~ — **not needed.** Unlike the User app's external ID, the Author app's message history (the list of past notifications shown in its UI) is read live from Table Storage, not tied to Teams conversation state or the app's catalog ID — see step 7 for why a fresh ID works fine here.
- ☐ **App display name** (`appDisplayName` ARM parameter — only affects the Bot Service resources' display name, not a continuity-critical value, but worth matching for consistency). Preferred source: **Teams Admin Center → Manage apps**, search for the installed app, open it, and copy the **Name** shown on its details page — this is what end users actually see, so it's the most faithful source. Fallback sources if you can't access Teams Admin Center: the original Teams manifest's `name.short` field (if you still have the zip/source file), or the Azure AD app registration display names (this template names them `"<appDisplayName> User"`/`"<appDisplayName> Author"`, so strip the trailing "User"/"Author" suffix from whichever app registration name you see).
- ☐ **Author/User/Graph app registration Application (client) IDs** — Azure AD → App registrations. You're keeping these, just converting to single-tenant if needed and rotating secrets (steps 2-3), so note them down for the ARM parameters.

  > You only need the **Application (client) IDs** here, not the existing secret values — the secrets are rotated from scratch in step 3, so the old ones become irrelevant and don't need to be saved anywhere.
- ☐ **Tenant Id** — Azure AD → App registrations → open any of the three apps → **Overview** page → **Directory (tenant) ID** field. You'll have this screen open anyway in step 2 (converting to single-tenant), so grab it at the same time.
- ☐ **`baseResourceName`, resource group name, and subscription ID** of the existing deployment — these three values together determine the storage account name; get them exactly right (case-sensitive).

  > Not sure what the exact `baseResourceName` value is? Read it straight off the **App Service plan**'s name in the resource group — unlike the Web App/Function Apps (which add suffixes like `-function`), the hosting plan is named with `baseResourceName` alone, unmodified. The Service Bus namespace and the bot (user) are also named exactly `baseResourceName`, so any of those work as a cross-check too.
- ☐ **Any customized `parameters.json` values** that aren't template defaults — company name, support URLs, `SupportedCultures`, feature flags, custom domain option, etc. — so the new deployment matches the old one's configuration, not just its infrastructure.
- ☐ **Image upload / targeting mode settings**, read from the Web App → Configuration → Application settings **before you delete it in step 4** (they're only visible there, not recoverable afterward):
  - `ImageUploadBlobStorage` (bool) and `ImageUploadBlobStorageSasDurationHours` (int)
  - `TargetingEnabled` (bool) and `MasterAdminUpns` (semicolon-delimited UPN list).

    > ⚠️ `MasterAdminUpns`/**Master Admin Upns** is a **required** ARM parameter (the template has no default for it) — you must fill it in on the deployment form regardless of whether `TargetingEnabled` is `true` or `false`, otherwise the deployment is rejected at validation. If the old installation already has targeting mode configured, read its current value from the Web App's `MasterAdminUpns` application setting before deleting it. If it isn't configured (or the setting is empty), reuse the same value you're using for **Sender UPN List**/`AuthorizedCreatorUpns` — a sensible default per the template's own parameter description.
  - `AuthorizedCreatorUpns` — this is the **Sender UPN List** ARM parameter. It's a semicolon-delimited list of email addresses (the people authorized to send messages from the Author app), **not a secret** — don't confuse it with any of the client secrets you're also rotating in step 3.
- ☐ **Current Teams app package versions** (`manifest.json` → `version` field) for both apps, so you can bump them correctly in step 7.

### 2. Convert the app registrations to single-tenant (if they aren't already)

6.0 **requires** single-tenant Azure AD app registrations and single-tenant Bot Service resources — this has to be true *before* you rotate secrets or redeploy, otherwise the Bot Service creation in step 5 is rejected outright. See [Single-tenant requirement](Single-tenant-requirement) for the full why.

For **each** of the three app registrations (Author, User, Graph):

1. Azure AD → App registrations → open the app → Authentication.
2. Check **Supported account types**. If it already shows "Accounts in this organizational directory only (Single tenant)", nothing to do for this app.
3. If it shows "Accounts in any organizational directory" (multitenant), change it to single-tenant here.

> ⚠️ This step is purely an Azure AD object change — it does not affect the existing Bot Service resource yet (that's still the old, pre-migration one, deleted in step 4 and recreated single-tenant in step 5). Do this for all three apps before moving on, so step 5's deployment doesn't fail partway through on a mismatched app.

### 3. Rotate Azure AD app secrets

For the same Author, User, and Graph app registrations (**do not create new app registrations**):

1. Certificates & secrets → **+ New client secret**.
2. Copy each new secret value immediately (shown once).
3. You can leave the old secrets in place until the new deployment is confirmed working, then delete them — this gives you a rollback window without re-touching Azure AD.

Because the Application (client) IDs don't change, the recipients' existing Teams conversations with the bot, and the Teams-side app installation state, are both untouched by steps 2-3.

### 4. Delete the resources that are safe to replace

In the resource group, delete:
- Web App (`baseResourceName`)
- Function Apps (`-prep-function`, `-function`, `-data-function`)
- Both Bot Service resources (`baseResourceName`, `baseResourceName-author`)
- Service Bus namespace (`baseResourceName`) — the queues are transient work queues, no history is stored there
- App Service plan (hosting plan)
- Application Insights component
- Front Door profile/endpoint (its hostname will not survive anyway — see table above)

**Do not delete:**
- Storage account
- Key Vault

> If you ever do need to delete the Key Vault for some other reason, check first whether purge protection is enforced on it or by tenant policy (`az keyvault show --name <vault> --query properties.enablePurgeProtection`) — if it is, the name is unavailable for the full retention period (default 90 days) and this procedure's "same `baseResourceName`" trick won't work for the vault until that window passes.

#### If you accidentally deleted the Key Vault (or an app registration) — purging soft-deleted resources

Two resource types in this procedure have soft-delete behavior, and knowing how to check/purge them matters if a mistake happens during step 4:

**Key Vault** — deleting it does **not** free up the name immediately; it lands in a soft-deleted state.

```powershell
# List soft-deleted key vaults in the subscription
az keyvault list-deleted -o table

# Check whether purge protection is blocking you (if true, you must wait out the retention window — no purge possible)
az keyvault show-deleted --name <vaultName> --query properties.purgeProtectionEnabled -o tsv

# If purge protection is false/not set, permanently delete it and free the name immediately
az keyvault purge --name <vaultName> --location <region>

# Alternative: if you'd rather keep its history than free the name, recover it instead
az keyvault recover --name <vaultName>
```

**Azure AD app registrations** — these should **never** be deleted in this procedure (only secrets are rotated — see step 3), but if one is deleted by mistake, it also lands in a soft-deleted/recoverable state for a limited window (this project already hit this once, with 13 soft-deleted app registrations needing a purge during an earlier from-scratch install — see [Troubleshooting](Troubleshooting)).

```powershell
# List soft-deleted applications (requires Application.ReadWrite.All or Directory.ReadWrite.All)
az rest --method GET --url "https://graph.microsoft.com/v1.0/directory/deletedItems/microsoft.graph.application"

# Restore one instead of purging — this is almost always what you want here, since it keeps the same Application (client) ID
az rest --method POST --url "https://graph.microsoft.com/v1.0/directory/deletedItems/{object-id}/restore"

# Only if you deliberately want it gone for good (frees up the name/identifierUris immediately)
az rest --method DELETE --url "https://graph.microsoft.com/v1.0/directory/deletedItems/{object-id}"
```

> Restoring an app registration brings back the same `appId` (Application/client ID) and its existing Service Principal, which is exactly what you want if you deleted it by accident mid-migration — recreating it from scratch instead would issue a **new** `appId` and break the "same bot identity" continuity this whole procedure is designed to preserve.

### 5. Redeploy the ARM template

Click the button below to open the Azure Portal's template deployment page, pre-loaded with `azuredeploy.json` and a form for all its parameters:

[![Deploy to Azure](https://raw.githubusercontent.com/wiki/pgriziotti/company-communicator-reloaded/images/deploybutton.png)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fpgriziotti%2Fcompany-communicator-reloaded%2Fmain%2FDeployment%2Fazuredeploy.json)

On the "Basics" screen, under **Resource group**, select **Select existing** and pick the resource group that still holds your Storage account and Key Vault (the one you deleted everything else from in step 4) — do **not** create a new resource group here.

Then fill in the parameters:
- **Base Resource Name**: the **same `baseResourceName`** as the old installation (exact case match — see the tip in step 1 for where to read it from).
- **Tenant Id**: the **same `tenantId`** as before.
- The rotated secrets and existing Application IDs from steps 2-3.
- All the customized `parameters.json` values you captured in step 1.
- **Master Admin Upns**: required — the form will reject an empty value regardless of whether Targeting mode is enabled. See step 1 for where to source it.
- The **11 "...RoleNameGuid" parameters** (`serviceBusWebAppRoleNameGuid`, `serviceBusPrepFuncRoleNameGuid`, `serviceBusSendFuncRoleNameGuid`, `serviceBusDataFuncRoleNameGuid`, `storageAccountWebAppRoleNameGuid`, `storageAccountPrepFuncRoleNameGuid`, `storageAccountDataFuncRoleNameGuid`, `keyVaultWebAppRoleNameGuid`, `keyVaultPrepFuncRoleNameGuid`, `keyVaultSendFuncRoleNameGuid`, `keyVaultDataFuncRoleNameGuid`): **generate 11 fresh GUIDs** for these (e.g. via [guidgenerator.com](https://guidgenerator.com/)) instead of leaving the template's defaults. These are just unique names for RBAC role-assignment objects, not identity-critical values — but the template's hardcoded defaults may already be in use on your **surviving** Storage account and Key Vault from the original deployment (pointing at the old, now-deleted Web App/Function App managed identities). Reusing the same GUID to re-point an existing role assignment to a *different* principal is rejected by Azure as a conflict, so fresh GUIDs sidestep the problem entirely.

  > Don't confuse these with the User app external ID from step 1 — that's the opposite case: an identity value you must **keep unchanged** for Teams continuity (the Author app's catalog ID, by contrast, doesn't need preserving at all — see step 1 and step 7). The 11 RoleNameGuid parameters are the only values in this whole procedure that should be deliberately regenerated.

  > ⚠️ **These 11 parameters don't cover every role assignment in the template.** Eight more Storage-account role assignments (`StorageBlobDataContributor`/`StorageQueueDataContributor`/`StorageTableDataContributor` for the Web App and three Function Apps) are named with a non-parametrized `guid(resourceId(...))` expression instead — there's no form field for these, so fresh GUIDs can't be supplied for them. If your old Web App/Function Apps were deleted (as in step 4), these 8 assignments are **still pointing at the old, now-nonexistent managed identities**, and the deployment will fail on them with `RoleAssignmentUpdateNotPermitted`. See "If the deployment fails with RoleAssignmentUpdateNotPermitted" right below.
- The **six "Enable..." feature-flag parameters** (`EnableSendToTeams`, `EnableSendToRosters`, `EnableSendToAllUsers`, `EnableSendToGroups`, `EnableSendToCsv`, `EnableExportReport`): leave these at their default `true` for this deployment, even if your old installation had some of them turned off. Re-apply your actual values **after** the deployment finishes, directly on the Web App — Azure Portal → your Web App (`baseResourceName`) → **Configuration** → **Application settings**, find the matching setting name (same as the parameter name) and flip it to `false`. This is a plain app setting restart, no redeploy needed, and avoids having to track down six more individual pre-deletion values during step 1 when you can just read today's running settings from the new Web App instead.

#### If the deployment fails with `RoleAssignmentUpdateNotPermitted`

This is expected the first time you run this migration (see the warning above) and is safe to fix without restarting the whole deployment. The error message reads: *"Tenant ID, application ID, principal ID, role definition ID, and scope are not allowed to be updated."*

Run [`Remove-StaleRoleAssignments.ps1`](https://github.com/pgriziotti/company-communicator-reloaded/blob/main/Deployment/Remove-StaleRoleAssignments.ps1) against both the Storage account and the Key Vault — it automatically finds role assignments whose principal no longer exists (i.e. belonged to a deleted Web App/Function App) and removes just those, leaving any still-valid assignments untouched. You don't need to know which specific GUIDs are stale — it works it out for you by checking each `principalId` against Azure AD:

```powershell
.\Remove-StaleRoleAssignments.ps1 -Scope "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.Storage/storageAccounts/<storageAccountName>"
.\Remove-StaleRoleAssignments.ps1 -Scope "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.KeyVault/vaults/<keyVaultName>"
```

Add `-WhatIf` to preview what would be deleted without actually deleting anything. Once it's done, re-submit the same ARM deployment (or click "Redeploy" on the failed deployment in the portal) — it will recreate the 8 role assignments cleanly against the new managed identities.

The deployment will recompute the storage account name to the same value, find the existing resource, and treat it as an update rather than a new resource — same for the Key Vault. You'll hit the usual first-deploy quirks described in the [Deployment guide](Deployment-guide) (transient 503 on the Kudu source-control sync for the Web App and each Function App — fix with `az webapp/functionapp deployment source config ... --manual-integration`, or run [`Force-SourceControlSync.ps1`](https://github.com/pgriziotti/company-communicator-reloaded/blob/main/Deployment/Force-SourceControlSync.ps1) against all 4 apps at once — see [Troubleshooting, item 1](Troubleshooting#1-code-deployment-failure); possible tenant policy forcing `publicNetworkAccess: Disabled` on Storage/Key Vault — needs a policy exemption plus restarting all four apps, see [Troubleshooting](Troubleshooting)).

### 6. Re-apply the Azure AD configuration that the ARM template can't touch

The Front Door endpoint hostname is **usually** new (see table above) — but not always: if you redeploy soon after deleting the old Front Door profile, Azure sometimes reuses the exact same generated hostname. Either way, check it rather than assume:

- **Where to find the current `appDomain`/Front Door hostname:**
  1. Easiest: Azure Portal → your resource group → the **Front Door and CDN profile** (named `baseResourceName`) → **Endpoint manager** → open the endpoint (also named `baseResourceName`) → copy its **Endpoint hostname** (looks like `<baseResourceName>-xxxxxxxxxxxxxxxx.b01.azurefd.net`).
  2. Or read it straight from the Web App: Configuration → Application settings → `AzureAd:ApplicationIdURI` — strip the `api://` prefix to get the hostname. The ARM template sets this automatically on every deploy, so it always reflects the current endpoint.
  3. Or, if you have the deployment's own outputs handy: the ARM template's `appDomain` output returns exactly this value — visible on the deployment's "Outputs" tab in the portal, or via `az deployment group show -g <rg> -n <deploymentName> --query properties.outputs.appDomain.value -o tsv`.

The ARM template automatically updates the Web App's own CORS allowed origins and its `AzureAd:ApplicationIdURI` app setting to match — **no action needed there**. What it does **not** touch is the actual Graph app registration object in Azure AD. Follow these in order — this matches the sequence in [Deployment guide, step 3](Deployment-guide#3-set-up-authentication-for-microsoft-graph-azure-ad-app), which matters because of a specific tenant-policy gotcha explained in step 2 below:

1. Azure AD → App registrations → your Graph app → **Authentication** → check the **Redirect URI** under the "Web" platform. This is maintained manually, not by the ARM template — compare it against the `appDomain` you found above:
   - **If it already matches** `https://<appDomain>/signin-simple-end` — nothing to do.
   - **If it doesn't match** — click the existing redirect URI entry and update it to `https://<appDomain>/signin-simple-end`.
2. Azure AD → App registrations → your Graph app → **Manifest** → check `requestedAccessTokenVersion`. It should already be `2` from the original install (this app registration was never recreated, only its secret rotated) — but verify it before touching "Expose an API" in the next step. If it has somehow reverted to `null`/`1`, set it to `2` and save **first**: attempting to change the Application ID URI below with the wrong token version fails with *"Failed to add identifier URI ... All newly added URIs must contain a tenant verified domain..."*.
3. Azure AD → App registrations → your Graph app → **Expose an API** → check the **Application ID URI**. Compare it against the `appDomain` you found above.
   - **If it already matches** `api://<appDomain>` (e.g. the hostname was reused, as above) — nothing to do.
   - **If it doesn't match** (a genuinely new hostname) — update it now that step 2 confirmed `requestedAccessTokenVersion=2`.
4. Still on **Expose an API**, confirm the `access_as_user` scope and the two pre-authorized Teams client application IDs (desktop and web) under "Authorized client applications" are still present — they should be, since you didn't recreate the app registration, but it's worth a quick visual check against [the reference screenshot](Deployment-guide#3-set-up-authentication-for-microsoft-graph-azure-ad-app) in the deployment guide.
5. Azure AD → App registrations → your Graph app → **Manifest** (a second, separate edit to the same file from step 2) → confirm the `optionalClaims` block still has the `upn` access token claim configured:
   ```json
   "optionalClaims": {
       "idToken": [],
       "accessToken": [
           {
               "name": "upn",
               "source": null,
               "essential": false,
               "additionalProperties": []
           }
       ],
       "saml2Token": []
   },
   ```
   This should already be present from the original install — if it's missing, add it and save.
6. Azure AD → App registrations → your Graph app → **API permissions** → confirm the full permission set from [Deployment guide, step 4](Deployment-guide#4-add-permissions-to-your-microsoft-graph-azure-ad-app) is still present (Delegated: `GroupMember.Read.All`, `AppCatalog.Read.All`; Application: `GroupMember.Read.All`, `User.Read.All`, `TeamsAppInstallation.ReadWriteForUser.All`) and that the **"Granted for `<tenant>`"** status still shows green for all of them. This should already be the case since the app registration itself wasn't recreated — but if admin consent was somehow revoked or a permission is missing, re-add it and click **"Grant admin consent for `<tenant>`"** again before moving on.


### 7. Repackage and update the Teams apps

The User and Author apps need **different treatment** here — the User app's history/continuity is tied to Teams conversation state (so its catalog `id` must stay the same), while the Author app's history is read live from Table Storage regardless of the Teams app's identity (so a fresh `id` is fine, and is in fact the simpler path).

**User app:**
1. Regenerate the User manifest package using [`New-TeamsManifestPackage.ps1`](Manifest-package-wizard) (faster and less error-prone than hand-editing the placeholders), with:
   - The **same external `id`** (`UserAppExternalId`) — this is what makes Teams treat the upload as a version update of the already-installed app, not a new app.
   - A **bumped `version`** number (Teams requires version to increase for catalog updates to take effect).
   - The **new `appDomain`** (Front Door hostname) in `validDomains`, `configurationUrl`, `webApplicationInfo.resource`.

   > Easiest way to answer the wizard's prompts without hunting through step 1's notes again: open **Teams Admin Center → Manage apps**, search for the installed User app, and open its details page — the current `id` and other fields are visible right there, already applied to the live installation.
2. Upload the update: **Teams Admin Center → Manage apps** → search for the Company Communicator User app → open its details page → click **Upload** (or **Update**, depending on the Admin Center version) and select the new `.zip` package. Uploading against the existing catalog entry (rather than "Upload new app") is what makes Teams treat it as an update instead of creating a second, duplicate app.
3. Because the bot's Application (client) ID didn't change, already-installed users keep their existing conversation reference — no reinstall prompt, no lost chat history.

**Author app:**
1. Regenerate the Author manifest package the same way, with a **fresh, randomly-generated `id`** (no need to track down the old one) and the new `appDomain`.
2. In whichever team(s) the Author app is pinned, remove the existing Author app first, then install the freshly repackaged version as if it were new.
3. Once reinstalled, the message history (past notifications, delivery stats) reappears automatically in the Author app's UI — it's read live from Table Storage on every page load, not tied to the Teams app's catalog `id` or to any conversation state. The only manual follow-up is re-pinning the tab to its usual spot in the team, since removing the app resets that.

### 8. Verification checklist

- ☐ `/healthz` on the new Web App returns 200.
- ☐ Author app loads without the generic "Ooops! An unexpected error..." screen (a sign of a broken Graph/token chain — see [Troubleshooting](Troubleshooting)).
- ☐ Previously sent notifications are still visible in the Author app's message list (confirms Table Storage continuity).
- ☐ Send a new test message to a small group that includes at least one previously-installed user and one brand-new user — confirm both receive it (the former via the preserved conversation reference, the latter via a fresh proactive install).
- ☐ Cancel/export flows on an old notification still work (exercises the same Table Storage read path).

## What this procedure does *not* preserve

- **Service Bus queue contents** — if you migrate while a send is actually mid-flight (messages sitting in `company-communicator-prep`/`-data`/`-send`), those in-flight sends are lost. Wait for the queues to drain (or confirm nothing is actively sending) before step 4.
- **Application Insights history** — the old telemetry/log data does not carry over since the component itself is deleted and recreated. If you need to keep it for audit purposes, export or note what you need before step 4.
