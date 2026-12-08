# General template issues

## Generic possible issues
There are certain issues that can arise that are common to many of the app templates. Please check [here](https://github.com/OfficeDev/microsoft-teams-stickers-app/wiki/Troubleshooting) for reference to these.

# Problems deploying to Azure

## 1. Code deployment failure
```
{
    "id": "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Resources/deployments/Microsoft.Template/operations/E46C6DE7BE4DE2F9",
    "operationId": "E46C6DE7BE4DE2F9",
    "properties": {
        "provisioningOperation": "Create",
        "provisioningState": "Failed",
        "timestamp": "2019-08-19T19:42:57.0367572Z",
        "duration": "PT22M52.4117137S",
        "trackingId": "8ca12d86-552a-402d-8b06-4fc8fb450bbb",
        "statusCode": "Conflict",
        "statusMessage": {
            "status": "Failed",
            "error": {
                "code": "ResourceDeploymentFailure",
                "message": "The resource operation completed with terminal provisioning state 'Failed'."
            }
        },
        "targetResource": {
            "id": "/subscriptions/<subscription-id>/resourceGroups/<resource-group>/providers/Microsoft.Web/sites/<resource-name>/sourcecontrols/web",
            "resourceType": "Microsoft.Web/sites/sourcecontrols",
            "resourceName": "<resource-name>/web"
        }
    }
}
```
The resource type `Microsoft.Web/sites/sourcecontrols` failed to deploy. The transitive dependency set of the front-end web app pulls in over 1,000 NPM packages, and sometimes there is an error fetching all of the packages. It can also fail with a plain `503 Server Unavailable` from the underlying Kudu/source-control service — a transient Azure-side hiccup during the initial Git clone, unrelated to your code or parameters.

Either way, the symptom in the Azure Portal looks like this: two (or more) resources show a red error icon in the ARM deployment's "Deployment details" list, with `Type = Microsoft.Web/sites/sourcecontrols` and `Status = BadRequest`, while everything else (App Settings, the other Function Apps) shows green/`OK`.

#### Fix — recommended: re-run via Azure CLI (works for everyone, no portal quirks)

**Do not try to fix this from the Azure Portal's "Deployment Center" blade** — on current App Service, its "Continuous Deployment (CI/CD)" tab only offers GitHub/Bitbucket/Azure Repos (which would require authorizing GitHub Actions, a different mechanism than this template uses), and its "Manual Deployment (Push)" → "External Git" option will refuse to save with **"SCM basic authentication is disabled for your app"** — do **not** enable that setting just to work around this; it weakens your app's security posture for no good reason, and it isn't actually required by the mechanism below.

Instead, re-create the exact same `sourcecontrols` resource the ARM template was trying to create, directly via Azure CLI. This works identically whether the failed resource is the Web App or any of the three Function Apps:

```powershell
# For the Web App:
az webapp deployment source config --name <your-web-app-name> --resource-group <your-resource-group> --repo-url "https://github.com/pgriziotti/company-communicator-reloaded.git" --branch main --manual-integration

# For any Function App (Prep/Send/Data) that failed the same way:
az functionapp deployment source config --name <your-function-app-name> --resource-group <your-resource-group> --repo-url "https://github.com/pgriziotti/company-communicator-reloaded.git" --branch main --manual-integration
```

Run the matching command for each resource that showed the error. Each command triggers an immediate clone + build — this can take a few minutes, especially for the Web App (building the React client). You can check progress with:

```powershell
az webapp deployment source show --name <your-web-app-name> --resource-group <your-resource-group>
```

A successful result shows `"repoUrl"` and `"branch"` populated (they were previously `null`). If you want to watch the build itself, `az webapp log deployment show --name <your-web-app-name> --resource-group <your-resource-group>` or the "Deployment Center → Logs" tab in the portal both work fine for monitoring — it's only the interactive *re-configuration* step that the current portal UI can't do cleanly for this template's deployment mechanism.

#### Faster alternative: run it against all 4 apps at once with a script

If you'd rather not run the CLI command separately for each affected resource (or you just want to pre-emptively sync all 4 apps without checking which ones show the red error first), this fork ships [`Deployment/Force-SourceControlSync.ps1`](https://github.com/pgriziotti/company-communicator-reloaded/blob/main/Deployment/Force-SourceControlSync.ps1), which wraps the same `deployment source config --manual-integration` calls shown above for the Web App and all three Function Apps in one idempotent script:

```powershell
.\Force-SourceControlSync.ps1 -ResourceGroupName <your-resource-group> -BaseResourceName <your-baseResourceName>
```

It derives all 4 resource names from `baseResourceName`, skips any resource that doesn't exist in the group (rather than erroring out), and is safe to re-run against apps that already synced successfully. Pass `-RepoUrl`/`-Branch` if you're deploying from a fork or a non-`main` branch.

If you had to do this, you may not have received the **authorBotId**, **userBotId** and **appDomain** values at the end of the deployment. To find them, go to the "Configuration" section of your Web App.

* **authorBotId:** This is the author Microsoft Application ID for the Company Communicator app. It can be found in the "AuthorAppId" field of your configuration e.g. 5630f8a2-c2a0-4cda-bdfa-c2fa87654321. For the following steps, it will be referred to as %authorBotId%.
* **userBotId:** This is the user Microsoft Application ID for the Company Communicator app. It can be found in the "UserAppId" field of your configuration e.g. 5630f8a2-c2a0-4cda-bdfa-c2fa87654321. For the following steps, it will be referred to as %userBotId%.
* **appDomain:** This is the base domain for the Company Communicator app. It is the value in the "AzureAd:ApplicationIdURI" field of your configuration without the "api://" e.g. appName.azurefd.net. For the following steps, it will be referred to as %appDomain%.

We are currently looking into how to make this process more resilient to intermittent failures.


## 2. Forgetting the botId or appDomain
If you forgot to copy your **authorBotId**, **userBotId** and **appDomain** values from the end of the deployment. You can find them in the "Configuration" section of your Web App.

* **authorBotId:** This is the author Microsoft Application ID for the Company Communicator app. It can be found in the "AuthorAppId" field of your configuration e.g. 5630f8a2-c2a0-4cda-bdfa-c2fa87654321. For the following steps, it will be referred to as %authorBotId%.
* **userBotId:** This is the user Microsoft Application ID for the Company Communicator app. It can be found in the "UserAppId" field of your configuration e.g. 5630f8a2-c2a0-4cda-bdfa-c2fa87654321. For the following steps, it will be referred to as %userBotId%.
* **appDomain:** This is the base domain for the Company Communicator app. It is the value in the "AzureAd:ApplicationIdURI" field of your configuration without the "api://" e.g. appName.azurefd.net. For the following steps, it will be referred to as %appDomain%.


## 3. Error when attempting to reuse a Microsoft Azure AD application ID for the bot registration
```
Bot is not valid. Errors: The Microsoft App ID is already registered to another bot application.. See https://aka.ms/bot-requirements for detailed requirements.
```

* Creating the resource of type Microsoft.BotService/botServices failed with status "BadRequest"

This happens when the Microsoft Azure application ID entered during the setup of the deployment has already been used and registered for a bot, for instance, if a previous deployment step failed **after** the bot was created.

#### Fix
Either register a new Microsoft Azure AD application or delete the bot registration that is currently using the attempted Microsoft Azure application ID.

## 4. Proactive app installation is not working
If proactive app installation for a user is not working as expected, make sure you have performed the following:

1. Grant Admin consent to the application for all the graph permissions mentioned in [Deployment guide](Deployment-guide).
2. "ProactivelyInstallUserApp" configuration is enabled (set to "true") for the web app and the prep-function.
3. "UserAppExternalId" configuration matches with the User app Id (in the Teams App manifest) for the web app.
4. [Upload](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams) the User app to your tenant's app catalog so that it is available for everyone in your tenant to install.

## 5. ARM template deployment timeout/error message
If you encounter the following error message while deploying with the PowerShell script. This is expected and the script will recover from this failure automatically.
![Screenshot of ARM template deployment timeout](images/ARM-Deployment-Timeout.png)

## 6. Unable to sign-in after upgrading the Company Communicator from a version prior to v4 (legacy — predates this fork)
> **Historical note:** this fork (`pgriziotti/company-communicator-reloaded`) starts from the upstream community fork's v5.31 baseline, now modernized to 6.0 — it never shipped a v3/pre-v4 version, so this item cannot apply to any installation deployed from this repository. It's kept only because it was inherited from the original upstream wiki, in case it's still relevant to someone upgrading a much older, non-fork installation.

Go to the tenant where app is installed and open **Enterprise Applicationss** page [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/EnterpriseApps) and search for the app you created in Company Communicator v3.
1. Under **Manage**, click on **Properties** and then **Delete**.
![Remove app registration](images/remove_registration.png)

## 7. When upgrading Company Commmunicator from a version prior to v4, please ensure that the **users** app is installed in the teams to send messages to the team or its members. (legacy — predates this fork)
> Same historical caveat as item 6 above — not applicable to installations deployed from this fork.

Install the **User** app (the `company-communicator-users.zip` package) to the teams that will be the target audience.

## 8. "Failed to add identifier URI" when setting the Application ID URI (manual ARM deployment)
```
Failed to update application Authentication. Error detail: Failed to add identifier URI api://<yourapp>.azurefd.net.
All newly added URIs must contain a tenant verified domain, tenant ID, or app ID, as per the default tenant policy of your organization.
```

This happens in **Step 3 ("Set-up Authentication") → "Expose an API" → Set Application ID URI** of the manual ARM [Deployment guide](Deployment-guide) / [Deployment guide certificate](Deployment-guide-certificate). Most tenants enforce a policy that blocks assigning an Application ID URI on a non-verified custom domain — such as the Azure Front Door hostname this app uses by default (`<name>.azurefd.net`) — **unless the app has already opted in to v2 access tokens**. That's exactly what the error message itself hints at ("If the requestedAccessTokenVersion is set to 2, this restriction may not apply").

#### Fix
Before setting the Application ID URI, edit the app's **Manifest** (under **Manage**) and set:
```json
"requestedAccessTokenVersion": 2,
```
Click **Save**, then go back to **Expose an API** and set the Application ID URI again — it will now succeed.

`deploy.ps1` already does this automatically (it sets `requestedAccessTokenVersion` via `az ad app update --set api.requestedAccessTokenVersion=2` before setting the identifier URI), so this only affects the manual ARM deployment path. Both manual deployment guides now call this out explicitly, right before the step where it would otherwise fail.

## 9. Web App / Function App shows "HTTP Error 500.30 - ASP.NET Core app failed to start" right after deployment

The app pool starts, but the ASP.NET Core process inside it crashes immediately on every request. The Web App itself reports `state: Running` in Azure, which can be misleading — the *platform* is fine, the *application* isn't.

#### Root cause: a tenant governance policy silently disabled network access to Storage/Key Vault

Some tenants (this is common in Microsoft-internal/MCAPS-governed subscriptions, but any tenant can have an equivalent policy) have an **Azure Policy assigned at the management group level** with a **"modify" effect** — typically named something like `*_PublicNetwork_Modify` — that **silently forces `publicNetworkAccess` to `Disabled`** on every Storage Account and Key Vault created in the tenant, **regardless of what the ARM/Bicep template explicitly requests**. The deployment itself succeeds with no visible error; the policy engine flips the setting afterwards. The Web App/Function App then can't reach Table/Blob Storage or resolve `@Microsoft.KeyVault(SecretUri=...)` app settings over the network — even though Managed Identity and RBAC role assignments are entirely correct — and ASP.NET Core crashes during startup trying to read its configuration, producing the generic 500.30 page.

#### How to confirm this is your issue

```powershell
# Does the storage account report Disabled even though the template requested Enabled?
az storage account show --name <storageAccountName> --query publicNetworkAccess -o tsv

# Same check for Key Vault
az keyvault show --name <keyVaultName> --query properties.publicNetworkAccess -o tsv

# Find the exact policy assignment responsible (look for an action: "modify" entry)
$storageId = az storage account show --name <storageAccountName> --resource-group <resourceGroup> --query id -o tsv
az policy state list --resource $storageId --query "[?policyDefinitionAction=='modify'].{policy:policyDefinitionName, assignment:policyAssignmentId}" -o table
```

If `publicNetworkAccess` comes back `Disabled`/`null` and the policy state list shows a `*_PublicNetwork_Modify` entry with a `policyAssignmentId`, this is it.

#### Fix: create a policy exemption, then re-enable public network access

This must be done per-environment (per resource group) — it cannot be baked into the shared ARM/Bicep templates, since they have no way to know in advance whether a given tenant enforces this kind of policy, nor permission to manage policy exemptions at the management group level during an ordinary resource-group-scoped deployment.

```powershell
# Storage account
$storageId = az storage account show --name <storageAccountName> --resource-group <resourceGroup> --query id -o tsv
az policy exemption create `
  --name "cc-storage-public-network-exemption" `
  --scope $storageId `
  --policy-assignment "<policyAssignmentId-from-the-az-policy-state-list-command-above>" `
  --exemption-category Waiver `
  --display-name "Company Communicator - temporary public network access"
az storage account update --name <storageAccountName> --resource-group <resourceGroup> --public-network-access Enabled

# Key Vault (repeat with its own resource ID - it is very often hit by the same policy)
$kvId = az keyvault show --name <keyVaultName> --resource-group <resourceGroup> --query id -o tsv
az policy exemption create `
  --name "cc-keyvault-public-network-exemption" `
  --scope $kvId `
  --policy-assignment "<policyAssignmentId>" `
  --exemption-category Waiver `
  --display-name "Company Communicator - temporary public network access"
az keyvault update --name <keyVaultName> --resource-group <resourceGroup> --public-network-access Enabled

# Finally, restart everything so the apps pick up working network access
az webapp restart --name <webAppName> --resource-group <resourceGroup>
az functionapp restart --name <prepFunctionName> --resource-group <resourceGroup>
az functionapp restart --name <sendFunctionName> --resource-group <resourceGroup>
az functionapp restart --name <dataFunctionName> --resource-group <resourceGroup>
```

Verified live on a real failed deployment: both the Web App and the affected Key Vault had been silently forced to `Disabled`/network-blocked by this exact policy pattern; the exemption + re-enable + restart sequence above took the Web App from a 500.30 crash loop to a clean `200 OK` with no code or template changes.

> **Service Bus note:** the same management-group policy assignment typically also touches the Service Bus namespace, but with a *different* modify policy — `ServiceBus_DisableLocalAuth_Modify`, which forces `disableLocalAuth: true` (SAS keys disabled). This is **not a problem** for this app: the templates already use Managed Identity to talk to Service Bus, never SAS connection strings, so this particular policy effect requires no exemption and no action. Only check `publicNetworkAccess` on the Service Bus namespace itself (`az servicebus namespace show --query publicNetworkAccess`) — if that one has also been forced to `Disabled` (not the local-auth setting), it needs the same exemption treatment as storage/Key Vault above.
>
> **Restart all 4 apps, not just the Web App.** All three Function Apps (Prep, Send, Data) depend on the same Storage Account and Key Vault and can independently be stuck in their own crash loop even after the Web App recovers. A symptom of this: a notification appears stuck in "queued" status and never sends, because `*-prep-function` (which picks messages off the `prepare-to-send` queue) is still returning `503`/crashing, even though the Service Bus queues themselves are healthy and not the actual bottleneck. Check all four endpoints and restart whichever ones are still unhealthy:
> ```powershell
> az functionapp show --name <prepFunctionName> --resource-group <resourceGroup> --query state
> az functionapp show --name <sendFunctionName> --resource-group <resourceGroup> --query state
> az functionapp show --name <dataFunctionName> --resource-group <resourceGroup> --query state
> ```
>
> **`state: Running` is NOT enough to confirm the fix worked — check the Key Vault reference status too.** Restarting only the resource that was visibly crash-looping (e.g. the Web App, if that's what a collateral command happened to restart) is not sufficient: **every** app whose Key Vault secret references failed to resolve while `publicNetworkAccess` was `Disabled` keeps that **failed resolution cached** even after you create the exemption and re-enable network access — it does not retry on its own. A Function App stuck this way reports a perfectly healthy `state: Running` and even a normal-looking `/admin/host/status`, while silently failing every operation that needs a Key Vault-backed secret (e.g. the bot's `UserAppPassword`/`AuthorAppPassword`, or even `APPINSIGHTS_INSTRUMENTATIONKEY` itself — meaning **no exceptions get logged anywhere**, since Application Insights telemetry depends on that same, unresolved key). The visible symptom in this case is messages reaching `MaxDeliveryCountExceeded` and landing in a Service Bus queue's dead-letter sub-queue with zero matching exceptions in Application Insights. After creating the exemption and re-enabling network access, **explicitly restart all 4 apps** (not just whichever one already happened to restart for an unrelated reason) and confirm every Key Vault reference shows `Resolved`:
> ```powershell
> az rest --method get --url "https://management.azure.com/subscriptions/<sub>/resourceGroups/<resourceGroup>/providers/Microsoft.Web/sites/<appName>/config/configreferences/appsettings?api-version=2021-02-01" -o json | ConvertFrom-Json | Select-Object -ExpandProperty value | Select-Object name, @{n='status';e={$_.properties.status}}
> ```
> Run this for all 4 apps — every row must say `Resolved`, not `AccessToKeyVaultDenied`, before considering the fix complete.

> **Note:** `azuredeploy.json`/`azuredeploywithcert.json` already explicitly declare `publicNetworkAccess: 'Enabled'` on the storage account and Key Vault, so in tenants **without** this kind of governance policy, the deployment works correctly out of the box with no manual steps at all. This fix is only needed in governed tenants where a management-group policy overrides that setting after the fact.

## 10. How to read Application Insights logs to diagnose issues like these yourself

Every issue on this page (and most production issues you'll ever hit) leaves a trail in **Application Insights**, which this solution enables by default. This item is a general how-to for anyone who hasn't used it before — where to look, and copy-pasteable queries for the four questions you'll ask most often.

#### Where to find it
1. Azure Portal → your resource group → the Application Insights resource (same base name as your deployment).
2. Left menu → **Logs** (under "Monitoring"). This opens a Kusto Query Language (KQL) editor over everything collected from the Web App and all 3 Function Apps. Close any example-query popup and paste a query from below into the empty box, then **Run**.

| Table | What it contains | Use it to... |
|---|---|---|
| `requests` | Every inbound HTTP call to the Web App | Confirm the Teams UI is really calling the backend, and see the status code it got back (200/401/404/500) |
| `dependencies` | Every outbound call the app makes (Table Storage, Key Vault, Service Bus, Graph API) | Confirm the backend is actually reading/writing data, and to which account/vault/namespace |
| `exceptions` | Unhandled .NET exceptions | Root-cause crashes, 500s, and Key Vault/Graph auth failures |
| `traces` | Free-text log lines, including the Azure Functions host lifecycle (`Job host started`/`Job host stopped`) | Confirm a Function App's host actually came back up after a restart |

> `cloud_RoleName` on every row tells you **which** of the 4 apps produced it — add `| where cloud_RoleName == "<app-name>"` to any query below, since telemetry from the Web App and all 3 Function Apps is mixed together by default.

#### Recipe A — "Is the UI's data real, or is a call failing silently?"
```kql
requests
| where timestamp > ago(1h)
| where name contains "sentNotifications" or name contains "draftNotifications"
| project timestamp, name, resultCode, success, duration
| order by timestamp desc
```
No rows at all from your own session → the call never reached the server (check Front Door routing, or that you're testing inside Teams — SSO only works inside the Teams client, not a plain browser tab). Rows with `resultCode = 401` → see item 11 below. Rows with `200` → the data is real; verify directly in Table Storage if still in doubt.

#### Recipe B — "Is the backend actually talking to Storage / Key Vault / Service Bus?"
```kql
dependencies
| where timestamp > ago(1h)
| where type in ("Azure table", "Azure blob", "Azure Key Vault", "Azure Service Bus")
| project timestamp, type, target, name, resultCode, success
| order by timestamp desc
```
`target` shows the exact hostname being called — compare it against the `StorageAccountName`/`AzureAd:ApplicationIdURI`/etc. app settings to rule out a mismatch between apps. `success = false` with `resultCode = 403` usually means either an RBAC problem or the network-layer lockdown from item 9 above.

#### Recipe C — "Something crashed, what was the exception?"
```kql
exceptions
| where timestamp > ago(1h)
| project timestamp, cloud_RoleName, type, outerMessage
| order by timestamp desc
```

#### Recipe D — "Did my Function App actually restart, or is it stuck?"
```kql
traces
| where timestamp > ago(30m)
| where cloud_RoleName == "<your-function-app-name>"
| where message contains "Job host started" or message contains "Job host stopped"
| order by timestamp asc
```
A healthy restart always shows `Job host started` shortly after `Job host stopped`. If you only ever see `Job host stopped` entries with no matching start afterwards, the worker process isn't coming back on its own — see item 13 below.

> All of these can be run from the CLI too, e.g. for pasting into a support ticket:
> ```powershell
> az monitor app-insights query --app <app-insights-resource-name> --analytics-query "requests | where timestamp > ago(1h) | project timestamp, name, resultCode | order by timestamp desc" -o table
> ```

## 11. Teams UI looks stuck on old data (e.g. "Queued..." forever) and every real API call returns 401

#### Root cause
This solution's deployment parameter **`graphAppId`** (mapped to the `GraphAppId` and `AzureAd:ClientId` app settings) must be the **Application (client) ID of this solution's own Azure AD app registration** — the one whose "Expose an API" Application ID URI matches your custom domain (e.g. `api://<your-domain>`) — **not your Tenant ID**, and not any other app's ID. Both are GUIDs with no visual difference, and the Tenant ID is already visible/copied several times during setup, making it an easy value to accidentally paste into this field instead. Once wrong, the backend validates every SSO token from Teams against the wrong audience, so authentication silently fails on **every** API call, even though the app otherwise looks perfectly healthy (`/healthz` returns 200, platform state is "Running").

#### How to confirm this is your issue
1. Run Recipe A above and confirm real browser calls are coming back `401`.
2. Find your solution's own app registration (the one matching `AzureAd:ApplicationIdURI`):
   ```powershell
   az ad app list --all --query "[?identifierUris[0]=='<value of AzureAd:ApplicationIdURI setting>'].{displayName:displayName, appId:appId}" -o table
   ```
3. Compare that `appId` against the `GraphAppId`/`AzureAd:ClientId` settings on the Web App **and** the `*-prep-function`:
   ```powershell
   az webapp config appsettings list --name <webAppName> --resource-group <resourceGroup> --query "[?name=='GraphAppId' || name=='AzureAd:ClientId']"
   az functionapp config appsettings list --name <prepFunctionName> --resource-group <resourceGroup> --query "[?name=='GraphAppId']"
   ```
   If either value matches your **Tenant ID** (`az account show --query tenantId`) instead of the `appId` from step 2, you've found the bug.

#### Fix
```powershell
$correctAppId = "<appId from step 2 above>"
az webapp config appsettings set --name <webAppName> --resource-group <resourceGroup> --settings "AzureAd:ClientId=$correctAppId" "GraphAppId=$correctAppId"
az functionapp config appsettings set --name <prepFunctionName> --resource-group <resourceGroup> --settings "GraphAppId=$correctAppId"
az webapp restart --name <webAppName> --resource-group <resourceGroup>
az functionapp restart --name <prepFunctionName> --resource-group <resourceGroup>
```
Re-run Recipe A — the same calls that returned 401 should now return 200.

## 12. Deployed successfully, but sometime later a Function App starts crashing / a message gets stuck in a Service Bus queue forever

This is **not** the same as a human manually changing the SKU to save cost (which is a different, self-inflicted scenario) — here, nobody touched anything.

#### Root cause
Some subscriptions — in particular **internal Microsoft demo/sandbox subscriptions** (recognizable by `az account show --query quotaId` returning something like `Internal_2014-09-01`, or a subscription name pattern like `ME-<tenant>-<user>-<n>`) — run a **tenant-managed cost-governance automation** (a service principal, not a human) that periodically scans resources and resizes expensive App Service Plan SKUs down to contain cost, completely independently of your deployment parameters. In the observed case this happened roughly an hour after a successful deployment with `hostingPlanSku=Standard`/`hostingPlanSize=2`.

The downgraded tier (`D1`/Shared or `F1`/Free) has a very small, shared disk quota and does not reliably support Durable Functions (used by `*-prep-function`), producing:
```
System.IO.IOException: There is not enough space on the disk. : 'C:\home\ASP.NET\DataProtection-Keys'
```
immediately followed (Recipe D above) by repeated `Job host stopped` trace lines with no successful restart, and a Service Bus queue (`az servicebus queue show ... --query countDetails`) whose `activeMessageCount` never decreases.

#### How to confirm this is your issue
```powershell
# What tier is ACTUALLY running right now, regardless of what you deployed with?
az appservice plan list --resource-group <resourceGroup> --query "[].{name:name, sku:sku.name, tier:sku.tier}" -o table

# Confirm it was an automated change, not a person
$planId = az appservice plan show --name <planName> --resource-group <resourceGroup> --query id -o tsv
az monitor activity-log list --resource-id $planId --start-time <deploymentTime> --query "[].{time:eventTimestamp, operation:operationName.value, caller:caller, status:status.value}" -o table
# A 'caller' that is a GUID (not an email) is a service principal. Resolve its name:
az ad sp show --id <caller-guid> --query displayName -o tsv
```
A display name containing "Governance" or "Automation" confirms this is tenant-managed cost control, not a template bug.

#### Fix
```powershell
az appservice plan update --name <planName> --resource-group <resourceGroup> --sku S2
```
(use whatever tier/size you actually need). **This alone is often not enough** to bring a Function App back after it has been crash-looping — continue to item 13 below.

> This cannot be fixed in the shared ARM/Bicep templates for the same reason as item 9: it's a tenant/subscription-level policy outside the template's control. If you consistently see this on a given sandbox subscription, periodically re-check the plan's SKU with the command above, or use a non-sandbox subscription for any environment that needs to stay up reliably.

## 13. After fixing items 11/12, messages still don't move — the Function App's worker process is stuck (IIS Rapid Fail Protection)

#### Symptom
`az functionapp show --query state` reports `Running`, `/healthz`/`/admin/host/status` on the Web App respond `200`, yet Recipe D above still shows only `Job host stopped` entries with no `Job host started` after your fix — even minutes after an `az functionapp restart` — and the Service Bus queue the app should be consuming from keeps a non-zero `activeMessageCount` indefinitely.

#### Root cause
After a Function App has crashed repeatedly in a short window (as it does while stuck on an undersized plan — item 12), the underlying **IIS Rapid Fail Protection** feature can mark the worker process's application pool as failed and stop trying to restart it automatically. A normal `az functionapp restart` (or the portal's "Restart" button) asks the *already-failed* process to restart itself and does not reliably clear this state — it keeps reporting `Running` at the platform/ARM level (which only reflects whether the App Service *resource* is enabled, not whether its worker process is healthy) while the real .NET worker process never comes back.

#### How to confirm this is your issue
If SCM basic authentication is disabled in your tenant (common alongside the governance policy in item 9), you can still reach Kudu using an Azure AD bearer token instead of the disabled username/password:
```powershell
$token = az account get-access-token --resource "https://management.azure.com" --query accessToken -o tsv
$headers = @{ "Authorization" = "Bearer $token" }
Invoke-RestMethod -Uri "https://<functionAppName>.scm.azurewebsites.net/api/processes" -Headers $headers -Method Get
(Invoke-WebRequest -Uri "https://<functionAppName>.scm.azurewebsites.net/api/vfs/LogFiles/eventlog.xml" -Headers $headers -Method Get).Content
```
Look for repeated `"has shutdown"` entries for `MACHINE/WEBROOT/APPHOST/<functionAppName>` with no matching `"started successfully"` entry after the most recent one.

#### Fix
Issue an explicit **stop**, then **start** — not just a restart, which does not reliably clear Rapid Fail Protection state:
```powershell
az functionapp stop --name <functionAppName> --resource-group <resourceGroup>
Start-Sleep -Seconds 15
az functionapp start --name <functionAppName> --resource-group <resourceGroup>
```
Give it 1-3 minutes, then confirm recovery with the admin host status endpoint (works even with SCM basic auth disabled — it's a data-plane call authenticated with the function's own master key, not Kudu):
```powershell
$masterKey = az rest --method post --url "https://management.azure.com/subscriptions/<sub>/resourceGroups/<resourceGroup>/providers/Microsoft.Web/sites/<functionAppName>/host/default/listkeys?api-version=2022-03-01" --query masterKey -o tsv
Invoke-RestMethod -Uri "https://<functionAppName>.azurewebsites.net/admin/host/status?code=$masterKey"
```
A small, recently-reset `processUptime` (milliseconds) confirms the host just came back up cleanly. Re-check the Service Bus queue's `activeMessageCount` — it should start decreasing as the backlog is processed.

> **If you hit items 11, 12, and 13 together** (as can happen on a fresh sandbox deployment left untouched for a while): fix them in that order — SSO/auth first, then the hosting plan SKU, then an explicit stop/start of any Function App that was crash-looping — re-verifying with Recipe A/D after each step rather than assuming the first fix alone resolved everything.

## 14. "Send in chat to members of the following M365 groups..." shows "Permissions needed. Ask your IT admin to enable this option for you." even though the Graph app has the right permissions and admin consent is granted

#### Symptom
In **New message**, selecting the **"Send in chat to members of the following M365 groups, Distribution groups or Security groups"** option shows a red **"Permissions needed. Ask your IT admin to enable this option for you."** message instead of letting you pick groups — even though, checking the Microsoft Graph app registration's **API permissions** blade, every required permission (`GroupMember.Read.All` Delegated + Application, `AppCatalog.Read.All`, `User.Read`, `User.Read.All`, `TeamsAppInstallation.ReadWriteForUser.All`) shows a green "Granted for `<tenant>`" status, and signing out/back into Teams doesn't help.

#### Root cause
This option is gated by the backend's `GET /api/groupdata/verifyaccess` endpoint, which doesn't call Microsoft Graph directly — it only checks whether an ASP.NET Core authorization policy (`MSGraphGroupDataPolicy`) succeeds. That policy performs an **On-Behalf-Of (OBO)** token exchange (swapping the user's Teams SSO token for a Microsoft Graph delegated token with the `GroupMember.Read.All` scope) and **caches the result in-memory** (`.AddInMemoryTokenCaches()` in `AuthenticationServiceCollectionExtensions.cs`) for the lifetime of the running process.

If you tested this option **before** admin consent was fully granted (or before all the required API permissions were added), the first OBO exchange fails and that failure can remain effectively "stuck" in the Web App's in-memory token cache. Granting consent and retrying afterwards — even with a fresh Teams sign-out/sign-in — does **not** help, because the stale/failed cache entry lives in the **server's** process memory, not in anything client-side that a browser/Teams refresh can clear.

#### How to confirm this is your issue
1. Double-check the Graph app's **API permissions** blade shows a green "Granted for `<tenant>`" on every row (not just a checkmark on the "Grant admin consent" button once) — if any row is missing consent, fix that first; this is a separate, more common cause of the same symptom.
2. If permissions and consent are both already correct, this item applies: the fix is simply to clear the server-side cache by recycling the Web App process.

#### Fix
Restart (or just run any command that implicitly restarts) the Web App to clear its in-memory OBO token cache, then retry in Teams:
```powershell
az webapp restart --name <webAppName> --resource-group <resourceGroup>
```
> In the observed case, running `az webapp log config --application-logging filesystem --level verbose` (done for unrelated diagnostic purposes) incidentally triggered this same restart and immediately resolved the issue — confirming the fix is simply clearing the process's in-memory cache, not anything related to permissions, secrets, or the Key Vault reference.

No code change is needed and this is not a template bug — it is an expected consequence of using an in-memory (rather than distributed, e.g. Redis) token cache for a single-instance deployment. If you routinely grant Graph consent *after* already testing the app once, get in the habit of restarting the Web App afterwards to avoid hitting this.

# Didn't find your problem here?
Please report the issue [here](https://github.com/pgriziotti/company-communicator-reloaded/issues/new)
