# Key features

## For message authors
* **Rich message authoring inside Teams** — compose title, image, body text and up to six call-to-action buttons/links, directly in a Teams task module, with a true Adaptive Card live preview (what you design is pixel-exact what recipients receive).
* **Five audience-targeting modes**:
  * Post to the **general channel** of one or more Teams.
  * Send as a **1:1 proactive chat** to every member of one or more Teams.
  * Send to **everyone** in the tenant who has the app installed.
  * Send to one or more **Microsoft 365 groups, Security groups or Distribution lists** (resolved via Graph transitive membership), with saved/reusable group-association presets (see [Targeting mode](Targeting-mode) for the delegated, per-channel variant of this).
  * Send to a **list of users from an uploaded file** — despite the "CSV" name, just upload a plain text file with **one user's UPN/email per line** (not literal comma-separated columns); each line is resolved to a user via Microsoft Graph. See [Known limitations](Known-limitations) for a size-cap quirk on this option.
* **Schedule for later** or send immediately; drafts can be saved, edited, previewed "for real" in a channel, and deleted.
* **Live delivery dashboard** — success/failure counters update roughly every 20 seconds while a send is in progress, with final status (Sent/Failed/Canceled) persisted on the message list.
* **Detailed delivery export** — one click produces a CSV with per-recipient delivery status, **read receipts**, **button-click tracking** (which link each person clicked, and when), and **message reactions** — delivered straight to the author's own OneDrive via a Teams file-consent card, never leaving the tenant.
* **Localization** — the authoring UI and the system-generated cards (sent/failed banners, etc.) are fully localized; 6.0 adds **Italian (it-IT)** to the supported locales.

## For recipients
* Messages simply appear as Adaptive Cards in a 1:1 chat or channel from the "Company Communicator" bot — no extra app to learn, no additional sign-in.
* Reactions and button clicks are captured transparently and feed back into the author's reporting, without any extra step for the recipient.

## For IT / the tenant
* **Entirely self-hosted in your own Azure subscription** — no data, message content, or telemetry ever leaves your tenant's resource group.
* **Two separate bot registrations** (Author / User) so Teams admin app-setup policies can be scoped independently — e.g. restrict who can author messages while making the recipient experience available org-wide.
* **Targeting mode** — optionally share one deployment across multiple Teams channels, each restricted by a designated set of master admins to its own pre-approved target groups. See [Targeting mode](Targeting-mode).
* **Selective feature flags (new in 6.0)** — independently disable any of the five audience-targeting modes or the delivery-report export, per deployment, via a simple App Setting (`true` by default on every option, so nothing changes unless you turn something off). Enforced both in the UI and server-side. See [New features in 6.0](New-features-in-6.0).
* **Manifest package wizard (new in 6.0)** — an interactive PowerShell wizard (`New-TeamsManifestPackage.ps1`) regenerates a ready-to-upload Teams app package on its own, for re-branding, version bumps, or multi-brand deployments, without re-running the full infrastructure deployment. See [Manifest package wizard](Manifest-package-wizard).
* **One-command deploy/upgrade** via `deploy.ps1` (ARM/Bicep + PowerShell), including an explicit **in-place upgrade mode** that reuses existing app registrations and just rotates secrets, so upgrading does not mean re-provisioning your tenant from scratch.
* **Built for the current Azure baseline**: .NET 8, Azure Functions isolated worker model, Managed Identity-first storage/service bus access, modern Graph SDK — see [What changed in 6.0](What-changed-in-6.0).
* **Cost-efficient by design** — Consumption-plan Functions, a single small App Service, and pay-as-you-go storage; see [Cost estimate](Cost-estimate).

## What makes this fork different from the stock Microsoft template
Two layers of improvement sit on top of the original OfficeDev template:

1. **Cristiano Gomes' community features** (inherited baseline, v5.31): message-reaction tracking, button-click tracking, richer CSV exports (read-status + button-tracking + reactions columns), multi-group targeting associations, image-expansion support in Adaptive Cards, and various resilience fixes for small (S1) App Service plans.
2. **This fork's modernization + bug-fix pass (6.0)**: a complete migration to a currently-supported Azure/.NET runtime, plus roughly two dozen concrete bugs found and fixed along the way — many of which were silently breaking core flows (sending to a channel, deleting a draft, exporting a report, scheduled sends) on the old stack. Full list in [What changed in 6.0](What-changed-in-6.0).
