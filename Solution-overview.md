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
                                     │ enqueues "prepare-to-send"
                                     ▼
                         ┌──────────────────────────┐
                         │ Prep Function (Durable)   │
                         │  - stores notification     │
                         │  - resolves recipients      │
                         │  - proactively installs app │
                         │  - fan-out: 1 queue msg/user│
                         └───────────┬───────────────┘
                     "send" queue    │        "data aggregation" trigger
              ┌──────────────────────┼───────────────────────┐
              ▼                                              ▼
   ┌─────────────────────┐                        ┌───────────────────────┐
   │   Send Function       │                        │  Data Function          │
   │  - 1:1 proactive send │                        │  - polls every ~20s     │
   │  - writes delivery row│                        │  - aggregates success/  │
   └─────────────────────┘                        │    failure counts        │
                                                    └───────────────────────┘
              ┌──────────────────────────────────────────────┐
              ▼                                              ▼
   ┌─────────────────────┐                        ┌───────────────────────┐
   │  Export Function       │                        │  Clean-up Function      │
   │  - durable orchestrator│                        │  - timer trigger        │
   │  - zips delivery report│                        │  - purges stale export  │
   │  - delivers via OneDrive consent card          │    staging files/cards   │
   └─────────────────────┘                        └───────────────────────┘
```

* **App Service**: hosts the React authoring tab and the two Bot Framework messaging endpoints (Author bot, User bot).
* **Service Bus**: decouples "author clicked Send" from the actual delivery fan-out — queues: `prepare-to-send`, `send`, `data`, `export`.
* **Azure Functions (isolated worker, .NET 8)**: five functions — Prepare-to-send (durable orchestrator), Send, Data aggregation (timer), Export (durable orchestrator), Clean-up (timer).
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

## Azure Functions (five functions, all .NET 8 isolated worker)

1. **Prepare-to-send** (durable orchestrator) — triggered per message on the `prepare-to-send` queue: stores the notification, resolves the audience (specific Teams, M365/Security/Distribution groups via Graph transitive membership, or "everyone" via `/users/delta` filtered to licensed, non-guest users), proactively installs the User app for any recipient who doesn't have it yet (via Graph `teamsAppInstallation`), fans out one queued message per recipient to the `send` queue, and kicks off the data-aggregation trigger. Tracks notification state (`Queued → Syncing recipients → Installing app → Sending → Sent/Failed`).
2. **Send** — one invocation per recipient: resolves (or creates) the 1:1 conversation, sends the Adaptive Card, and writes a per-recipient delivery row (success/failure + reason).
3. **Data aggregation** — timer-polls every ~20 seconds while a notification is actively sending; rolls up the per-recipient rows into the success/failure counters shown live in the authoring UI.
4. **Export** (durable orchestrator) — reads every delivery row for a notification, builds a CSV (now including read-status, button-click tracking, and reactions — see below), zips it into Blob Storage, and sends a file-consent card so the author can accept delivery straight to their own OneDrive. Nothing is emailed or stored outside the tenant.
5. **Clean-up** — timer trigger that purges staged export files and unanswered file-consent cards once they age out, so Blob Storage doesn't accumulate orphaned data.

## Data stores

Azure Table Storage holds: `NotificationData` (draft/sent message content + status), `SentNotificationData` (one row per recipient per message: delivery status, read receipt, reaction, button clicks), `TeamData`/`UserData` (installed-app directory used for targeting and proactive messaging), `ChannelData`, `GroupAssociationData` (saved group targeting presets), `ExportData` (export job state), and app configuration. Blob Storage holds message images and the zipped export files staged for OneDrive delivery. See [Data stores](Data-stores) for the full schema.

## Identity & security model

* **Three app registrations** (Author bot, User bot, Graph app) with least-privilege Graph scopes — delegated `GroupMember.Read.All`/`AppCatalog.Read.All` for the tab, application `User.Read.All`/`GroupMember.Read.All`/`TeamsAppInstallation.ReadWriteForUser.All` for the Functions.
* **Managed Identity** end to end for Azure Storage and Service Bus — no SAS tokens or connection strings for first-party Azure resources (see [What changed in 6.0](What-changed-in-6.0) for why this mattered).
* **Single-tenant or multi-tenant** bot registrations are both supported; the credential-building code explicitly passes the tenant to the Bot Framework adapter so single-tenant Azure Bot resources authenticate correctly (this was a real bug fixed in 6.0 — see below).
* **Key Vault** for every secret; nothing sensitive sits in App Service configuration in clear text.
