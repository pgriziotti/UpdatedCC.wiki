# New features in 6.0

This page documents the newest additions to Company Communicator, on top of everything already covered in [What changed in 6.0](What-changed-in-6.0) (the runtime/infrastructure modernization and bug fixes). These are genuinely new, admin-facing capabilities.

## Selective feature flags: disable individual audience options and the export report

**The problem this solves:** not every organization wants every audience-targeting option available to every author, and not every organization wants the delivery-report export feature exposed at all (for example, to keep message distribution auditable only through a central team, or to reduce the compliance surface of what authors can export). Previously, the only way to restrict this was to tell people "please don't use that option" — nothing was actually enforced.

**What's new:** six independent on/off switches, configurable per-deployment as App Service settings, each defaulting to **enabled (`true`)** so existing installations behave exactly as before unless an administrator explicitly turns one off.

| Setting | Controls |
|---|---|
| `EnableSendToTeams` | "Send to the General channel of specific teams" |
| `EnableSendToRosters` | "Send in chat to members of the following teams" |
| `EnableSendToAllUsers` | "Send in chat to everyone" |
| `EnableSendToGroups` | "Send in chat to members of M365 groups, Distribution groups or Security groups" |
| `EnableSendToCsv` | "Send in chat to a list of users provided in a CSV file" |
| `EnableExportReport` | The "Export detailed results" button on sent notifications |

### How to turn one off

In the Azure Portal, go to your Web App → **Configuration** → **Application settings**, add the setting (e.g. `EnableSendToAllUsers` = `false`), and save (this triggers an automatic restart — no redeploy needed). Via `az` CLI:

```powershell
az webapp config appsettings set --name <your-web-app-name> --resource-group <your-resource-group> --settings EnableSendToAllUsers=false
```

Full settings reference (including these six): [Configuration reference](Configuration-reference).

### What happens when an option is disabled

* **In the authoring UI**, the corresponding radio-button option on the "Choose how you want to send your message" screen is **hidden entirely** — not just greyed out — so authors aren't confused by an option they can't use.
* **On the server**, the same restriction is enforced independently of the UI: creating or updating a draft notification that targets a disabled audience channel is rejected with a clear error message, so the restriction can't be bypassed by calling the REST API directly.
* For `EnableExportReport`, disabling it both hides the "Export detailed results" button for every sent notification and makes the underlying export API return `403 Forbidden` if called directly.
* All six flags are also returned from `/api/settings`, so any future UI or integration can inspect which features are currently enabled.

### Backward compatibility guarantee

If a setting is **not present at all** in your App Service configuration — which is the case for every existing installation upgrading to 6.0 — the corresponding feature behaves exactly as it always has (enabled). You only need to touch these settings if you actively want to restrict something; doing nothing changes nothing.

## Manifest package wizard: regenerate a Teams app package on its own

**The problem this solves:** the Teams app package (manifest + icons) is normally only generated as a side effect of running the full `deploy.ps1` infrastructure deployment. If you just want to update branding, bump the version to push a Teams update, or build a second manifest for a differently-branded instance in the same tenant, there was no way to do that without re-running the whole deployment.

**What's new:** `Deployment\New-TeamsManifestPackage.ps1`, a standalone, re-runnable interactive wizard. Run it, answer six short steps (source manifest, icons, placeholder values, optional `id`/version overrides, output location), and it produces a ready-to-upload `.zip` — the same `manifest.json` + icons layout `deploy.ps1` produces, built with the same placeholder-substitution mechanics, but without touching any Azure resource.

Full walkthrough: [Manifest package wizard](Manifest-package-wizard).

## What's next

These flags currently restrict *audience channels* and the *export report*. If you have other parts of the authoring experience you'd like to be able to selectively disable per-deployment (for example: scheduling, buttons/links, specific locales), that's a natural extension of this same mechanism — let us know and we can scope it the same way: a new App Setting, defaulting to enabled, enforced both in the UI and on the server.
