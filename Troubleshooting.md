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
az webapp deployment source config --name <your-web-app-name> --resource-group <your-resource-group> --repo-url "https://github.com/pgriziotti/UpdatedCC.git" --branch main --manual-integration

# For any Function App (Prep/Send/Data) that failed the same way:
az functionapp deployment source config --name <your-function-app-name> --resource-group <your-resource-group> --repo-url "https://github.com/pgriziotti/UpdatedCC.git" --branch main --manual-integration
```

Run the matching command for each resource that showed the error. Each command triggers an immediate clone + build — this can take a few minutes, especially for the Web App (building the React client). You can check progress with:

```powershell
az webapp deployment source show --name <your-web-app-name> --resource-group <your-resource-group>
```

A successful result shows `"repoUrl"` and `"branch"` populated (they were previously `null`). If you want to watch the build itself, `az webapp log deployment show --name <your-web-app-name> --resource-group <your-resource-group>` or the "Deployment Center → Logs" tab in the portal both work fine for monitoring — it's only the interactive *re-configuration* step that the current portal UI can't do cleanly for this template's deployment mechanism.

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

1. Grant Admin consent to the application for all the graph permissions mentioned [here](https://github.com/OfficeDev/microsoft-teams-company-communicator-app/wiki/Deployment-guide#4-add-permissions-to-your-app).
2. "ProactivelyInstallUserApp" configuration is enabled (set to "true") for the web app and the prep-function.
3. "UserAppExternalId" configuration matches with the User app Id (in the Teams App manifest) for the web app.
4. [Upload](https://docs.microsoft.com/en-us/microsoftteams/tenant-apps-catalog-teams) the User app to your tenant's app catalog so that it is available for everyone in your tenant to install.

## 5. ARM template deployment timeout/error message
If you encounter the following error message while deploying with the PowerShell script. This is expected and the script will recover from this failure automatically.
![Screenshot of ARM template deployment timeout](images/ARM-Deployment-Timeout.png)

## 6. Unable to sign-in after upgrading the Company Communicator from a version prior to v4.
Go to the tenant where app is installed and open **Enterprise Applicationss** page [here](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/EnterpriseApps) and search for the app you created in Company Communicator v3.
1. Under **Manage**, click on **Properties** and then **Delete**.
![Remove app registration](images/remove_registration.png)

## 7. When upgrading Company Commmunicator from a version prior to v4, please ensure that the **users** app is installed in the teams to send messages to the team or its members.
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

> **Note:** `main.bicep`/`azuredeploy.json` already explicitly declare `publicNetworkAccess: 'Enabled'` on the storage account and Key Vault, so in tenants **without** this kind of governance policy, the deployment works correctly out of the box with no manual steps at all. This fix is only needed in governed tenants where a management-group policy overrides that setting after the fact.

# Didn't find your problem here?
Please report the issue [here](https://github.com/OfficeDev/microsoft-teams-company-communicator-app/issues/new)
