# What changed in 6.0

Version 6.0 is a ground-up modernization of the runtime this app depends on, plus every bug uncovered while doing it and while running the app in a real production tenant afterwards. Nothing in the authoring experience, the recipient experience, or the data model changed on purpose — the goal was "same app, modern and supported foundations, fewer bugs," not a redesign.

> ⚠️ **Breaking change: single-tenant requirement.** The biggest structural change in 6.0 is that every Azure AD app registration (Author bot, User bot, Graph app) must now be single-tenant, with matching single-tenant Bot Service resources — see [Single-tenant requirement](Single-tenant-requirement) for the full explanation, impact, and pre-deployment checklist. The rest of this page covers the full technical changelog; this one change gets its own dedicated page because it's the one most likely to affect an existing installation.

## 1. Runtime & SDK modernization

| Area | Before | Now (6.0) |
|---|---|---|
| .NET | .NET Core 3.1 / .NET 6 | **.NET 8** across Web App and all Functions |
| Azure Functions model | classic **in-process** worker | **isolated worker** process model (the in-process model is being retired by Azure) |
| Storage SDK | legacy `Microsoft.Azure.Cosmos.Table` | **`Azure.Data.Tables`** |
| Storage auth | SAS tokens / connection strings | **Managed Identity** end-to-end for Blob/Table/Service Bus |
| Microsoft Graph SDK | v3 (deprecated) | **Graph SDK v5** |
| Bot Framework | older Bot Builder | **Bot Builder 4.22.9** |
| Teams client SDK | TeamsJS v1 | **TeamsJS v2** |
| Infra as code | hand-maintained ARM only | **modernized Bicep + ARM**, both kept in sync |
| Azure AD automation | deprecated `AzureAD` PowerShell module | **`az ad app` (Azure CLI)** commands in `deploy.ps1` — confirmed in the script itself, not the `Microsoft.Graph` PowerShell module |

This single migration (commit `975f4e7`) touched every project in the solution and is the foundation everything else in 6.0 sits on.

## 2. Bugs introduced by the migration itself, found and fixed

Moving to the isolated-worker model and newer SDKs silently broke dependency injection and a few call patterns in non-obvious ways. All of the following were found and fixed as part of stabilizing 6.0:

* Null `ILogger` across Durable Functions orchestrators, activities, and client functions in `Prep.Func` (isolated-worker DI doesn't wire up `ILogger` the same way the in-process model did) — three separate fix passes across orchestrators, activities, and the `PrepareToSendFunction`/`ExportFunction` entry points.
* Missing `TableRowKeyGenerator` dependency registration in `Send.Func` and `Data.Func` after the DI container rewrite.
* `HandleFailureActivity` serialization break and a Managed-Identity gap for Blob access, found while fixing the ILogger issues.
* Graph SDK v5 changed its OData filter syntax — group search was silently returning errors.
* `deploy.ps1` had several SingleTenant/API-exposure bugs from the AzureAD→Graph module swap.
* A storage-account `SetAccessPolicy` call (present in two different places in the codebase) started hard-failing with `403 AuthorizationPermissionMismatch` on any storage account with `allowBlobPublicAccess=false` (the secure, recommended setting) — even when only requesting `PublicAccessType.None`. This call was redundant (containers are private by default) and was removed both times it was found.
* `newMessage.tsx` (frontend) was calling a hostname that didn't resolve after the TeamsJS v2 migration.
* CRA4/Webpack4 frontend build broke under modern Node.js/OpenSSL3 and under a TypeScript 4.9 bump — multiple fixes to get Kudu/CI builds green again (CI=false flag, dependency pinning, OpenSSL3 workaround, invalid XML comment in a `.csproj` blocking MSBuild).
* Kudu deployment timeouts caused by a `dotnet workload` update check and by `Always-On` drift — documented and fixed in the deploy scripts. **Confirmed again live** while deploying the 6.0 feature-flags release: with `alwaysOn: false`, Kudu's build thread was aborted mid-`npm run build` (`"Thread was being aborted."`) on an otherwise-idle Web App; setting `alwaysOn: true` resolved it on the next sync attempt. See [Configuration reference](Configuration-reference#platform-setting-discovered-during-60-operations-alwayson).
* Missing `Storage Table Data Contributor` role for the Web App's managed identity.

## 3. Real product bugs found and fixed (not migration side-effects)

These were genuine, pre-existing or newly-surfaced functional bugs, confirmed via Application Insights/Log Analytics against a live tenant and fixed with regression tests where applicable:

* **Wrong-tenant authentication (`AADSTS700016`)** on single-tenant Azure Bot resources: the Bot Framework adapter wasn't passing an explicit tenant when building credentials, so single-tenant bot registrations failed to authenticate. Found and fixed **twice** — once in the main send-path adapter (`CCBotFrameworkHttpAdapter`), and again in the separate adapter used only by "Preview in this channel" (`CompanyCommunicatorBotAdapter`) — these are two independent adapter classes in this codebase and both needed the identical fix.
* **`azuredeploywithcert.json` created its Bot Service resources with no `msaAppType`/`msaAppTenantId` at all** (defaulting to the deprecated legacy multitenant mode), while the parallel client-secret template (`azuredeploy.json`) had already been fixed to single-tenant. Found during a documentation audit of every deployment artifact and fixed to match — see [Single-tenant requirement](Single-tenant-requirement) and the [Deployment folder file guide](https://github.com/pgriziotti/company-communicator-reloaded/blob/main/Deployment/README.md).
* **Deleting a draft notification crashed** with a `NullReferenceException` whenever the draft had an image — a constructor parameter wiring up blob storage access had been accidentally commented out during the .NET 8 migration.
* **"Export detailed results" got stuck forever** — a redundant blob `SetAccessPolicy` call (see above) silently failed inside the Export Function, and that failure was never routed through the cleanup path, so the export-in-progress flag never cleared and the button stayed permanently disabled.
* **Scheduled-send crash loop** — a single failing notification in the scheduled-send timer could crash the entire timer process repeatedly instead of just failing that one message.
* **`DateTime.Kind` mismatch** moving a draft to the "sent" partition in Table Storage, which `Azure.Data.Tables` is stricter about than the legacy SDK.
* Sent/Failed/Canceled notifications weren't showing their final status text in the message list.
* The "Manage Groups" dialog ignored Teams dark/high-contrast theme.
* CSV upload/import edge cases around file encodings carried over and re-verified from the community fork baseline.

## 4. New admin-facing capability

* **Selective feature flags** — six new App Settings (`EnableSendToTeams`, `EnableSendToRosters`, `EnableSendToAllUsers`, `EnableSendToGroups`, `EnableSendToCsv`, `EnableExportReport`), all defaulting to `true`, let an administrator disable individual audience-targeting options or the delivery-report export per deployment — enforced both in the authoring UI (the corresponding option is hidden) and server-side (the API rejects it even if called directly). Full detail: [New features in 6.0](New-features-in-6.0).

## 5. New capability work (feature branch, not yet merged to `main`)

* `Manifest/` (Teams app manifest templates + icons) was entirely missing from version control in the forked repo — added as clean, placeholder-only templates so a fresh clone can actually run the packaging step end-to-end, while real compiled manifests (with live bot IDs/hostnames) stay out of git.
* An experiment to surface the User (notification) bot as a Microsoft 365 Copilot-visible entity (`scopes: ["copilot"]` in the manifest) was built, deployed, and tested live — conclusively found **not sufficient on its own**: Copilot only surfaces apps that declare an invokable capability (a message-extension command, an OpenAPI plugin/action, or a declarative-agent definition), which a pure notification bot does not have. This remains on branch `feature/copilot-agent-scope` pending a decision on whether to build that capability layer as a separate, larger project.

## 6. Deployment pipeline fixes

* All ARM/Bicep templates and `deploy.ps1`/`parameters.json` now correctly default to **this fork** (`pgriziotti/company-communicator-reloaded`) instead of the community fork or the original upstream template, so a fresh deploy or Kudu sync pulls the right code.
* `isUpgrade` is now the default deployment mode: re-running the deployment reuses the existing Author/User/Graph app registrations by name and only rotates their secrets, instead of creating new ones — the designed "upgrade in place" path.
* CI (`build-and-test.yml`) now runs the full test suite on every push to `main`/PR and documents the small number of known, pre-existing, unrelated test failures so real regressions stand out.

## Appendix: cross-tenant (Azure subscription ≠ M365) installations

Some older Company Communicator installations were deliberately set up **across two different Azure AD tenants**: the Author/User/Graph app registrations were created directly in the Microsoft 365 tenant (where the Teams app would actually be installed and used), while the Azure resources (App Service, Functions, Storage, etc.) were deployed into an **Azure subscription living in a separate Azure AD tenant**. `parameters.json`'s `tenantId` field was then set explicitly to the Microsoft 365 tenant, distinct from `subscriptionTenantId`.

This was a legitimate, intentionally-supported pattern on the old multi-tenant-era template: a multi-tenant (`AzureADMyOrg` → actually `AzureADMultipleOrgs`) app registration can authenticate and receive admin consent in **any** tenant that consents to it, regardless of which tenant it was originally registered in — so having the registration "live" in a different tenant than the subscription was never a problem.

**This pattern is impacted by the single-tenant requirement introduced in 6.0**, for two independent reasons confirmed directly in this fork's code:

1. **`deploy.ps1` (the PowerShell script) cannot reproduce this pattern at all.** The script performs exactly one sign-in (`Connect-AzAccount`/`az login --tenant $subscriptionTenantId`), scoped to the Azure subscription's tenant, and then creates/reads **all three** app registrations using that same signed-in session (`GetAzureADApp`/`CreateAzureADApp`, both calling `az ad app ...` with no tenant override). There is no code path that signs in to a second, different tenant to create or look up app registrations there. If `subscriptionTenantId` and `tenantId` differ, the script will create the app registrations in the wrong tenant (the subscription's) relative to where `msaAppTenantId` on the Bot Service is set (the M365 tenant from `tenantId`) — this mismatch reproduces the `AADSTS700016` wrong-tenant authentication bug by construction, every time.
2. **Single-tenant (`AzureADMyOrg`) app registrations only authenticate in the tenant they were created in.** Even when done manually, an app registered in the M365 tenant cannot "straddle" the subscription's tenant the way a multi-tenant app could — it simply doesn't need to, since Graph calls and Bot Framework authentication for this app only ever need to work against the M365 tenant anyway. The constraint only becomes a problem if the two tenant IDs get crossed or confused during setup.

**This does not mean the cross-tenant pattern is unsupported in 6.0** — only that it must go through the **manual ARM deployment path** ([Deployment guide](Deployment-guide)), not `deploy.ps1`:
* Register the three app registrations directly in the Microsoft 365 tenant's Azure AD, as **single-tenant** (`AzureADMyOrg`) — the manual deployment guide's instructions have been updated to say this directly (not just flagged as a caveat).
* Deploy `azuredeploy.json`/`azuredeploywithcert.json` directly (via the Azure Portal custom-deployment flow or `az deployment group create`) into the Azure subscription's resource group, passing the already-created app IDs/secrets as plain ARM parameters — the ARM templates accept these as external inputs and never try to create them.
* Set the `Tenant Id` ARM parameter explicitly to the **Microsoft 365 tenant ID** (it defaults to `subscription().tenantId`, which would be wrong here) — this value flows straight into the Bot Service's `msaAppTenantId`, which is what must match the tenant the app registrations live in.

See [Single-tenant requirement](Single-tenant-requirement) for the consolidated checklist covering both this scenario and the simpler "existing multitenant app registrations" case.

If you have an installation set up this way and want to upgrade it to 6.0, flag it during the assessment step in [Upgrading from an older version](Upgrade-path) — it changes the upgrade mechanics (manual ARM re-deploy instead of `deploy.ps1 -isUpgrade`) but does not block the upgrade.

