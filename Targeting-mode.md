# Targeting mode (multi-channel delegated sending)

Targeting mode lets a single Company Communicator deployment be safely shared across **multiple Teams channels**, each with its own restricted, centrally-managed set of target audiences — instead of every author in the tenant being able to send to any group/team/user. It is part of the inherited multi-group-targeting capability from the community fork baseline (not a 6.0-specific feature), controlled by two app settings:

* **`TargetingEnabled`** (default `false`) — turns targeting mode on or off for the whole deployment.
* **`MasterAdminUpns`** (semicolon-delimited list of UPNs, **required** — the ARM template has no default for this field even if you leave targeting mode off) — the users who administer targeting mode.

## What changes when targeting mode is on

* The compose tab is scoped to the **Teams channel it's opened from**. A regular author only sees drafts, scheduled messages, and sent messages that belong to **that channel** — not the whole tenant's message history.
* A new **"Manage Groups"** button appears, but **only for users listed in `MasterAdminUpns`**. Regular authors never see it.
* Through "Manage Groups", a master admin:
  * Sets a display **title and image** for that specific channel's compose experience.
  * Searches and attaches one or more Microsoft 365/Security/Distribution **groups** as the pre-approved target audience(s) for that channel (`GroupAssociationData` in Table Storage — see [Data stores](Data-stores)).
* Regular authors in that channel can then only draft/send messages to the groups a master admin has pre-approved for their channel — they cannot pick an arbitrary group, team, or "everyone" audience themselves.

## What stays the same when targeting mode is off (the default)

Every author sees every draft/sent/scheduled message across the whole deployment (not scoped to a channel), and can freely pick from any of the normal audience-targeting options (subject to the [selective feature flags](New-features-in-6.0), which are a separate, independent mechanism). This is the behavior of every deployment that doesn't explicitly set `TargetingEnabled` to `true`.

## Typical use case

A single Company Communicator deployment shared by several business units or regional teams, each with its own Teams channel, where a small number of central administrators (`MasterAdminUpns`) control which company-wide groups each business unit's channel is allowed to message — without needing a separate Azure deployment per business unit.

## Where to configure it

* **Fresh deployment**: set `TargetingEnabled`/`MasterAdminUpns` in `Deployment/parameters.json` before running `deploy.ps1` ([Deployment guide (PowerShell)](Deployment-guide-powershell)), or as ARM template parameters in the manual deployment ([Deployment guide](Deployment-guide)).
* **Existing deployment**: both are also plain App Service settings — see [Configuration reference](Configuration-reference) — changeable at any time from the Azure Portal, with a restart of the Web App afterwards.
