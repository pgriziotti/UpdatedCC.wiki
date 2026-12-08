# Configuration reference (App Service settings)

This page documents every App Service **Application Setting** (environment variable) that Company Communicator's Web App reads at startup, what it controls, and its default if not set. These are set either by the ARM/Bicep deployment templates (via `deploy.ps1`/`parameters.json`) or manually afterwards in **Azure Portal → App Service → Configuration**. Changing most of these does **not** require a code redeploy — just a restart of the Web App (Azure Portal does this automatically when you save Configuration changes).

> New in 6.0: the six **selective feature flags** at the bottom of this page (`EnableSendToTeams` through `EnableExportReport`) are covered in detail in [New features in 6.0](New-features-in-6.0).

## Identity & authentication

| Setting | Type | Default | Description |
|---|---|---|---|
| `UserAppId` | string | — (required) | Application (client) ID of the User bot's Azure AD app registration. |
| `UserAppPassword` | string | empty | Client secret (or Key Vault reference) for the User bot app. Empty when `UseCertificate` is `true`. |
| `AuthorAppId` | string | — (required) | Application (client) ID of the Author bot's Azure AD app registration. |
| `AuthorAppPassword` | string | empty | Client secret (or Key Vault reference) for the Author bot app. |
| `GraphAppId` | string | — (required) | Application (client) ID of the Graph app registration used for Microsoft Graph calls. |
| `TenantId` | string | — (required) | Azure AD tenant ID the bot/app registrations belong to. Required because the Azure Bot resources are `msaAppType: SingleTenant` — this value becomes `msaAppTenantId`, and credential building uses it explicitly to avoid the `AADSTS700016` wrong-tenant error. |
| `UseCertificate` | bool | `false` | `true` to authenticate the bot/Graph app registrations with a certificate (stored in Key Vault) instead of a client secret. |
| `AuthorAppCertName` / `UserAppCertName` / `GraphAppCertName` | string | empty | Key Vault certificate names, only used when `UseCertificate` is `true`. |
| `AzureAd:Instance`, `AzureAd:TenantId`, `AzureAd:ClientId`, `AzureAd:ApplicationIdUri`, `AzureAd:ValidIssuers` | string | — | Standard ASP.NET Core Azure AD authentication settings securing the tab's REST API (bearer token validation). `AzureAd:ApplicationIdUri` is also reused as the base URI for read/button-tracking URLs (see `AppBaseUri` below). |
| `DisableCreatorUpnCheck` | bool | `false` | If `true`, skips the "is this user an authorized sender" UPN check entirely — use with caution, normally only for troubleshooting. |
| `AuthorizedCreatorUpns` | string | — | Semicolon-delimited list of UPNs allowed to author/send messages (the `senderUPNList` deployment parameter). |

## Tenant filtering (bot-level)

| Setting | Type | Default | Description |
|---|---|---|---|
| `DisableTenantFilter` | bool | `false` | If `true`, the bot accepts activities from any tenant (not recommended). |
| `AllowedTenants` | string | — | Comma/semicolon-delimited tenant IDs the bot will accept activities from when the filter is enabled (normally just your own `TenantId`). |

## Storage

| Setting | Type | Default | Description |
|---|---|---|---|
| `StorageAccountConnectionString` | string | empty | Only used as a fallback when `UseManagedIdentity` is `false`. In the current 6.0 templates this is intentionally left **empty** — the app authenticates to Table/Blob/Queue storage via Managed Identity instead. |
| `UseManagedIdentity` | bool | `false` | Should always be `true` in this fork's deployments — switches storage access to the Web App's system-assigned Managed Identity (requires the Storage Blob/Table/Queue Data Contributor role assignments the Bicep/ARM templates create). |
| `StorageAccountName` | string | — | Name of the storage account, used together with Managed Identity to build the table/blob endpoints. |

## Messaging & queues

| Setting | Type | Default | Description |
|---|---|---|---|
| `ServiceBusConnection__fullyQualifiedNamespace` / `ServiceBusNamespace` | string | — | Identity-based Service Bus connection (fully-qualified namespace, e.g. `mynamespace.servicebus.windows.net`) — no SAS connection string is used. |
| `ForceCompleteMessageDelayInSeconds` | double | `86400` (24h) | Safety-net delay after which a "data aggregation" queue message is force-completed even if the notification send never finished, to avoid stuck notifications. |

## Proactive app installation & audience

| Setting | Type | Default | Description |
|---|---|---|---|
| `ProactivelyInstallUserApp` | bool | `true` | If `true`, the Prep Function automatically installs the User app for any recipient who doesn't already have it, using the Graph `teamsAppInstallation` API. |
| `UserAppExternalId` | string | `148a66bb-e83d-425a-927d-09f4299a9274` | Must exactly match the `id` field in the User app's Teams manifest — used to look up the app in the tenant's catalog for proactive installation. |
| `MaxNumberOfTeams` | int | `20` | Maximum number of Teams/Rosters/Groups an author can select as recipients for a single notification. |
| `TargetingEnabled` | string (`"true"`/`"false"`) | `false` | Enables "targeting mode": restricts non-master authors to only send to a pre-authorized list of groups (see `MasterAdminUpns`). See [Targeting mode](Targeting-mode) for the full behavior. |
| `MasterAdminUpns` | string | — (required, no default) | Semicolon-delimited list of UPNs treated as "master admins" who bypass targeting-mode group restrictions. See [Targeting mode](Targeting-mode). |

## Images & tracking

| Setting | Type | Default | Description |
|---|---|---|---|
| `ImageUploadBlobStorage` | bool | `false` | If `true`, message images are uploaded to Azure Blob Storage (with a time-limited SAS URL) instead of being embedded as base64 in the Adaptive Card — needed to stay under Teams' card-size limits for larger images. |
| `ImageUploadBlobStorageSasDurationHours` | int | `1` | How long the Blob Storage SAS URL for an uploaded image stays valid. |
| `DisableReadTracking` | bool | `false` | If `true`, disables the read-receipt/button-click tracking mechanism entirely — useful on small (S1) App Service plans where the extra load isn't acceptable. |
| *(derived)* `AppBaseUri` | string | from `AzureAd:ApplicationIdURI` | The base URL used to build tracking links for read-receipts and button clicks (not a setting of its own — computed from `AzureAd:ApplicationIdURI`). |

## Branding & Front Door / hosting

| Setting | Type | Default | Description |
|---|---|---|---|
| `REACT_APP_HEADERTEXT` | string | `Company Communicator` | Header banner text shown in the compose tab. |
| `REACT_APP_HEADERIMAGE` | string | Microsoft logo URL | Header logo image URL shown in the compose tab. |
| `WEBSITE_NODE_DEFAULT_VERSION` | string | `~20` | Node.js version Kudu uses to build the React client app during deployment. |
| `WEBSITE_LOAD_CERTIFICATES` | string | `*` | Required so the Web App process can load certificates from Key Vault when `UseCertificate` is `true`. |
| `DOTNET_ADD_GLOBAL_TOOLS_TO_PATH` | string | `false` | Speeds up/avoids issues in the Kudu `dotnet` build step. |
| `KeyVault:Url` | string | — | URL of the Key Vault instance holding secrets/certificates (`https://<vault-name>.vault.azure.net`). |
| `APPINSIGHTS_INSTRUMENTATIONKEY` | string | Key Vault reference | Application Insights instrumentation key, used for all telemetry (see [Telemetry](Telemetry)). |

## Platform setting discovered during 6.0 operations: `alwaysOn`

Not an App Setting (it's an App Service platform property, `alwaysOn` on the site config), but worth documenting here because it directly affects deployments: with `alwaysOn: false` (the ARM/Bicep default on lower SKUs), an idle Web App can be recycled by the platform while Kudu is in the middle of a long `npm run build` step during a GitHub-triggered deployment, aborting the build thread (`"Thread was being aborted."` in the deployment log) and failing the deployment with no code-level cause. If you see a deployment fail this way with no other error in the log, check `az webapp config show --query alwaysOn` and set it to `true` (`az webapp config set --always-on true`) before retrying — this fork's production environment now runs with `alwaysOn: true` for exactly this reason.

## Selective feature flags (new in 6.0)

| Setting | Type | Default |
|---|---|---|
| `EnableSendToTeams` | bool | `true` |
| `EnableSendToRosters` | bool | `true` |
| `EnableSendToAllUsers` | bool | `true` |
| `EnableSendToGroups` | bool | `true` |
| `EnableSendToCsv` | bool | `true` |
| `EnableExportReport` | bool | `true` |

Full explanation, rationale, and enforcement details in **[New features in 6.0](New-features-in-6.0)**.
