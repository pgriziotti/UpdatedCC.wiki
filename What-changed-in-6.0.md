# What changed in 6.0

Version 6.0 is a ground-up modernization of the runtime this app depends on, plus every bug uncovered while doing it and while running the app in a real production tenant afterwards. Nothing in the authoring experience, the recipient experience, or the data model changed on purpose — the goal was "same app, modern and supported foundations, fewer bugs," not a redesign.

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
* Kudu deployment timeouts caused by a `dotnet workload` update check and by `Always-On` drift — documented and fixed in the deploy scripts.
* Missing `Storage Table Data Contributor` role for the Web App's managed identity.

## 3. Real product bugs found and fixed (not migration side-effects)

These were genuine, pre-existing or newly-surfaced functional bugs, confirmed via Application Insights/Log Analytics against a live tenant and fixed with regression tests where applicable:

* **Wrong-tenant authentication (`AADSTS700016`)** on single-tenant Azure Bot resources: the Bot Framework adapter wasn't passing an explicit tenant when building credentials, so single-tenant bot registrations failed to authenticate. Found and fixed **twice** — once in the main send-path adapter (`CCBotFrameworkHttpAdapter`), and again in the separate adapter used only by "Preview in this channel" (`CompanyCommunicatorBotAdapter`) — these are two independent adapter classes in this codebase and both needed the identical fix.
* **Deleting a draft notification crashed** with a `NullReferenceException` whenever the draft had an image — a constructor parameter wiring up blob storage access had been accidentally commented out during the .NET 8 migration.
* **"Export detailed results" got stuck forever** — a redundant blob `SetAccessPolicy` call (see above) silently failed inside the Export Function, and that failure was never routed through the cleanup path, so the export-in-progress flag never cleared and the button stayed permanently disabled.
* **Scheduled-send crash loop** — a single failing notification in the scheduled-send timer could crash the entire timer process repeatedly instead of just failing that one message.
* **`DateTime.Kind` mismatch** moving a draft to the "sent" partition in Table Storage, which `Azure.Data.Tables` is stricter about than the legacy SDK.
* Sent/Failed/Canceled notifications weren't showing their final status text in the message list.
* The "Manage Groups" dialog ignored Teams dark/high-contrast theme.
* CSV upload/import edge cases around file encodings carried over and re-verified from the community fork baseline.

## 4. New capability work (feature branch, not yet merged to `main`)

* `Manifest/` (Teams app manifest templates + icons) was entirely missing from version control in the forked repo — added as clean, placeholder-only templates so a fresh clone can actually run the packaging step end-to-end, while real compiled manifests (with live bot IDs/hostnames) stay out of git.
* An experiment to surface the User (notification) bot as a Microsoft 365 Copilot-visible entity (`scopes: ["copilot"]` in the manifest) was built, deployed, and tested live — conclusively found **not sufficient on its own**: Copilot only surfaces apps that declare an invokable capability (a message-extension command, an OpenAPI plugin/action, or a declarative-agent definition), which a pure notification bot does not have. This remains on branch `feature/copilot-agent-scope` pending a decision on whether to build that capability layer as a separate, larger project.

## 5. Deployment pipeline fixes

* All ARM/Bicep templates and `deploy.ps1`/`parameters.json` now correctly default to **this fork** (`pgriziotti/UpdatedCC`) instead of the community fork or the original upstream template, so a fresh deploy or Kudu sync pulls the right code.
* `isUpgrade` is now the default deployment mode: re-running the deployment reuses the existing Author/User/Graph app registrations by name and only rotates their secrets, instead of creating new ones — the designed "upgrade in place" path.
* CI (`build-and-test.yml`) now runs the full test suite on every push to `main`/PR and documents the small number of known, pre-existing, unrelated test failures so real regressions stand out.
