# Solution overview

## High-level architecture

Company Communicator is composed of one web application and several Azure Functions, all backed by Azure Storage (Tables + Blobs), a Service Bus, Key Vault, and two (or three) Azure AD app registrations. Nothing runs outside Azure; there is no third-party dependency.

```
                         ┌──────────────────────────┐
  Author (Teams tab) ───▶│   App Service (Web App)   │◀─── User (receives messages)
                         │  - React tab (compose UI) │
                         │  - Author Bot endpoint     │
                         │  - User Bot endpoint       │
                         │  - REST API (AAD secured)  │
                         └───────────┬───────────────┘
                                     │ enqueues "company-communicator-prep"
                                     ▼
                         ┌──────────────────────────┐
                         │ Prep Function App (Durable)│
                         │  - stores notification     │
                         │  - resolves recipients      │
                         │  - proactively installs app │
                         │  - fan-out: 1 queue msg/user│
                         └───────────┬───────────────┘
            "company-communicator-   │   "company-communicator-data" queue
             send" queue             │    (ServiceBusTrigger, not a timer)
              ┌──────────────────────┼───────────────────────┐
              ▼                                              ▼
   ┌─────────────────────┐                        ┌───────────────────────┐
   │   Send Function App   │                        │  Data Function App     │
   │  - 1:1 proactive send │                        │  - ServiceBusTrigger    │
   │  - writes delivery row│                        │  - aggregates success/  │
   └─────────────────────┘                        │    failure counts        │
                                                    └───────────────────────┘
   (same Prep Function App,                        (same Data Function App,
    separate durable orchestrator)                   separate TimerTrigger)
              ▼                                              ▼
   ┌─────────────────────┐                        ┌───────────────────────┐
   │  Export Function       │                        │  Clean-up Function      │
   │  - durable orchestrator│                        │  - genuine TimerTrigger │
   │  - zips delivery report│                        │  - purges stale export  │
   │  - delivers via OneDrive consent card          │    staging files/cards   │
   └─────────────────────┘                        └───────────────────────┘
```

> Only **3 Function App resources** are actually deployed (`*-prep-function`, `*-function` [Send], `*-data-function`) — Export shares the Prep Function App with Prepare-to-send, and Clean-up shares the Data Function App with Data aggregation. See the function-by-function breakdown below.

* **App Service**: hosts the React authoring tab and the two Bot Framework messaging endpoints (Author bot, User bot).
* **Service Bus**: decouples "author clicked Send" from the actual delivery fan-out — queues: `company-communicator-prep`, `company-communicator-send`, `company-communicator-data`, `company-communicator-export`.
* **Azure Functions (isolated worker, .NET 8)**: 5 logical functions hosted across **3 deployed Function App resources** — Prepare-to-send + Export (both durable orchestrators) in the **Prep** Function App (`*-prep-function`), Send in the **Send** Function App (`*-function`), and Data aggregation + Clean-up in the **Data** Function App (`*-data-function`).
* **Azure Storage**: Table Storage for notifications, per-recipient delivery status, teams/users/channels caches, export jobs; Blob Storage for message images and staged export zip files.
* **Azure Key Vault**: bot/app secrets and connection strings — nothing sensitive lives in App Service configuration in clear text.
* **Three Azure AD app registrations**: Author bot, User bot (kept separate so Teams admin policies can allow one and block the other), and a Graph app registration (least-privilege, used only for Microsoft Graph calls).
* **Managed Identity**: used wherever Azure supports it (Storage, Service Bus) instead of connection strings/SAS tokens — see [What changed in 6.0](What-changed-in-6.0).

## App Service (Web App)

### Messages tab (author experience)
React single-page app (migrated to **TeamsJS v2**) rendered inside a Teams [task module](https://learn.microsoft.com/microsoftteams/platform/concepts/task-modules/task-modules-overview). Authors create a message (title, summary, full text, image, optional buttons/links), choose an audience, preview it rendered through the real Adaptive Cards SDK (so what you see is exactly what recipients get), schedule or send immediately, and later track delivery counts or export a detailed report. All calls to the backend REST API go through AAD bearer-token auth; the API checks the caller is on the authorized senders list for the tenant.

### User Bot endpoint
Receives Bot Framework activities when a user installs (or removes) the User app:
* `conversationUpdate` — tracks which Teams the app is installed in (populates the team picker) and the Teams conversation id of every user who installed it, which is required for **proactive messaging** (you cannot derive this id from a user's AAD object id or UPN).
* `messageReaction` — captures 👍/❤️/etc. reactions on delivered messages (fork feature, see below) and persists them for reporting.
* Button-click redirect endpoint — every link/button on a sent card is rewritten to go through the app first, so a click can be logged before redirecting to the real destination.

### Author Bot endpoint
Separate registration/endpoint so a tenant can scope Teams app-setup-policies independently for authors vs. recipients:
* `conversationUpdate` — tracks author installs.
* `fileConsentAccept` / `fileConsentDecline` — the mechanism used to deliver the exported CSV report straight to the author's OneDrive without ever exposing it outside the tenant.

## Azure Functions (5 logical functions across 3 Function App resources, all .NET 8 isolated worker)

1. **Prepare-to-send** (durable orchestrator, hosted in the **Prep** Function App `*-prep-function`) — triggered per message on the `company-communicator-prep` queue: stores the notification, resolves the audience (specific Teams, M365/Security/Distribution groups via Graph transitive membership, or "everyone" via `/users/delta` filtered to licensed, non-guest users), proactively installs the User app for any recipient who doesn't have it yet (via Graph `teamsAppInstallation`), fans out one queued message per recipient to the `company-communicator-send` queue, and kicks off the data-aggregation trigger. Tracks notification state (`Queued → Syncing recipients → Installing app → Sending → Sent/Failed`).
2. **Send** (hosted in the **Send** Function App `*-function`) — one invocation per recipient: resolves (or creates) the 1:1 conversation, sends the Adaptive Card, and writes a per-recipient delivery row (success/failure + reason).
3. **Data aggregation** (hosted in the **Data** Function App `*-data-function`; `ServiceBusTrigger` on the `company-communicator-data` queue, not a timer) — rolls up the per-recipient rows into the success/failure counters shown live in the authoring UI as messages land on the queue.
4. **Export** (durable orchestrator, hosted in the **Prep** Function App `*-prep-function`) — reads every delivery row for a notification, builds a CSV (now including read-status, button-click tracking, and reactions — see below), zips it into Blob Storage, and sends a file-consent card so the author can accept delivery straight to their own OneDrive. Nothing is emailed or stored outside the tenant.
5. **Clean-up** (hosted in the **Data** Function App `*-data-function`; genuine `TimerTrigger`) — purges staged export files and unanswered file-consent cards once they age out, so Blob Storage doesn't accumulate orphaned data.

## Data stores

Azure Table Storage holds: `NotificationData` (draft/sent message content + status), `SentNotificationData` (one row per recipient per message: delivery status, read receipt, reaction, button clicks), `TeamData`/`UserData` (installed-app directory used for targeting and proactive messaging), `ChannelData`, `GroupAssociationData` (saved group targeting presets), `ExportData` (export job state), and app configuration. Blob Storage holds message images and the zipped export files staged for OneDrive delivery. See [Data stores](Data-stores) for the full schema.

## Identity & security model

* **Three app registrations** (Author bot, User bot, Graph app) with least-privilege Graph scopes — delegated `GroupMember.Read.All`/`AppCatalog.Read.All` for the tab, application `User.Read.All`/`GroupMember.Read.All`/`TeamsAppInstallation.ReadWriteForUser.All` for the Functions.
* **Managed Identity** end to end for Azure Storage and Service Bus — no SAS tokens or connection strings for first-party Azure resources (see [What changed in 6.0](What-changed-in-6.0) for why this mattered).
* **Single-tenant only, since 6.0** — Azure Bot Service no longer supports creating multitenant bots at all, so every Bot Service resource here uses `msaAppType: SingleTenant`. The credential-building code explicitly passes the tenant to the Bot Framework adapter so these single-tenant Bot resources authenticate correctly (a real wrong-tenant-auth bug found and fixed twice during the 6.0 migration — see [What changed in 6.0](What-changed-in-6.0)). See [Single-tenant requirement](Single-tenant-requirement) for the full breaking-change detail and upgrade checklist.
* **Key Vault** for every secret; nothing sensitive sits in App Service configuration in clear text.
