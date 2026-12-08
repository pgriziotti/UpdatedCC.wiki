# Teams Company Communicator Reloaded — 6.0<br>Modernized Edition

![Company Communicator Reloaded](images/company-communicator-reloaded-banner.png)

**This fork (`pgriziotti/company-communicator-reloaded`) is a from-scratch infrastructure and runtime modernization of the community Company Communicator template originally maintained by [cristianoag](https://github.com/cristianoag/microsoft-teams-apps-company-communicator).**

Company Communicator is a custom Teams app that lets corporate communications teams create and send targeted messages to large numbers of employees, right inside Microsoft Teams — reaching people where they already collaborate. Typical scenarios: company-wide announcements, HR/onboarding campaigns, safety/compliance broadcasts, executive updates, learning & development nudges.

Authors compose a message once (title, image, text, optional buttons), pick an audience (specific Teams, M365/security/distribution groups, or "everyone in the tenant"), preview it as an Adaptive Card, and send. The app then tracks delivery, reads, reactions, and button clicks, and lets authors export a detailed delivery report.

> ⚠️ **Breaking change in 6.0 — single-tenant requirement.** This version requires every Azure AD app registration (Author bot, User bot, Graph app) to be **single-tenant**, and deploys **single-tenant** Azure Bot Service resources to match — Azure Bot Service no longer supports creating multitenant bots. If you're upgrading an older installation, or your app registrations currently show "multitenant"/"any organizational directory", **read [Single-tenant requirement](Single-tenant-requirement) before deploying**. Most installations need zero changes; a few specific setups do.

## Why this fork exists

The original template (and the community fork it is based on) was built on **.NET Core 3.1 / .NET 6**, the classic (`in-process`) Azure Functions model, deprecated Graph SDK v3 / Bot Builder packages, and SAS-based storage connection strings. Those dependencies are now end-of-life or actively being retired by Azure, which means a vanilla install of the old version is on a clock: it will eventually stop deploying, stop authenticating, or stop being supported outright.

**Version 6.0 is a full modernization pass** that keeps 100% of the original product behavior and UI, while rebuilding the entire technical foundation underneath it so the app keeps working as Azure retires the old stack — and fixes a long list of real bugs discovered along the way (see [What changed in 6.0](What-changed-in-6.0)). On top of that, 6.0 also ships genuinely new admin-facing capability: **selective feature flags** to disable individual audience-targeting options or the export report per-deployment — see [New features in 6.0](New-features-in-6.0).

## Start here

* [Solution overview — architecture deep dive](Solution-overview)
* [Key features](Key-features)
* [What changed in 6.0](What-changed-in-6.0)
* [New features in 6.0](New-features-in-6.0)
* [Targeting mode (multi-channel delegated sending)](Targeting-mode)
* [Single-tenant requirement (breaking change)](Single-tenant-requirement)
* [Configuration reference](Configuration-reference)
* [Upgrading from an older version](Upgrade-path)
* [Manual in-place migration to 6.0 (same tenant, keeping history)](Manual-migration-to-6.0)
* [Data stores](Data-stores)
* [Known limitations](Known-limitations)
* [Deployment guide (ARM, recommended)](Deployment-guide)
* [Deployment guide (PowerShell)](Deployment-guide-powershell)
* [Manifest package wizard](Manifest-package-wizard)
* [Troubleshooting](Troubleshooting)
* [Release notes](Release-notes)
* [Scaling Company Communicator](Scale-app)
* [Extending Company Communicator](Taking-it-further)
* [Frequently Asked Questions](Frequently-Asked-Questions-(FAQ))

## Credits

This project builds directly on the excellent work of the Microsoft **OfficeDev** Company Communicator team and of **[Cristiano Gomes (cristianoag)](https://github.com/cristianoag/microsoft-teams-apps-company-communicator)**, whose community fork added several features (reaction tracking, button-click tracking, multi-group targeting, richer CSV exports) on top of the original Microsoft template. This fork picks up from Cristiano's v5.31 baseline and carries it forward onto a modern, supported Azure runtime.
