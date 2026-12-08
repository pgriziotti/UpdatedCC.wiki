# Manifest package wizard (New-TeamsManifestPackage.ps1)

**New in 6.0.** `Deployment\New-TeamsManifestPackage.ps1` is an interactive, re-runnable PowerShell wizard that builds a ready-to-upload Teams app package (a `.zip` containing `manifest.json` + the color/outline icons) from one of this repo's manifest templates — without needing to re-run the full `deploy.ps1` infrastructure deployment, and **without needing a local clone of this repository at all**.

## Why you'd use this instead of `deploy.ps1`

`deploy.ps1` already generates the two manifest packages (`CC-users.zip`, `CC-authors.zip`) as part of a full deployment or upgrade. This wizard is for the cases where you just need a package **on its own**, without touching any Azure resource:

* You changed your company branding (logo, app name, privacy/terms URLs) and want to re-upload the Teams app with updated details.
* You want to give the app a **different display name** than the default "Company Communicator" (e.g. "Contoso Communicator") for a specific customer/tenant — see step 4 below.
* You want to **bump the manifest version** to force Teams to treat a re-upload as an update (same technique used for the Livello 1 Copilot-scope experiment documented in [What changed in 6.0](What-changed-in-6.0)).
* You're setting up a **second, differently-branded instance** of the app in the same tenant and need a distinct manifest `id` (the wizard can auto-generate a new GUID for you).
* You lost/deleted your compiled package and don't want to re-run the whole deployment just to get it back.
* **You don't have this repo cloned locally** — e.g. a customer's Teams admin who only needs to regenerate a branded package, not touch the infrastructure. Download `New-TeamsManifestPackage.ps1` on its own (from the `Deployment` folder of this repo on GitHub) and run it from anywhere; it fetches everything else it needs.

## How to run it

```powershell
cd Deployment
.\New-TeamsManifestPackage.ps1
```

It's a seven-step wizard, answering a prompt at each step (press Enter to accept the shown default where one exists):

1. **Source manifest** — choose:
   * Download the current **User bot** template from GitHub (`pgriziotti/company-communicator-reloaded`, `main` branch) — the default and recommended option, since it always uses the latest template regardless of whether you have a local clone.
   * Download the current **Author bot** template from GitHub.
   * **Browse for a local file...** — opens a native Windows file-picker dialog, for working from your own local clone or a modified copy.
   * A different path or URL, typed in manually.
2. **Icons** — same three-way choice (GitHub download / file picker / manual path-or-URL), asked independently for the color (192×192) and outline (32×32, transparent) icon.
3. **Placeholder values** — the wizard scans the source file for `<<placeholder>>` tokens and asks you for each one it finds (company name, website/privacy/terms URLs, bot App ID, app domain). It doesn't hardcode the list, so it keeps working even if a future manifest template adds or removes placeholders. Each answer is validated as you type (GUID format for the bot ID, `https://` prefix for URLs, bare hostname for the app domain) and re-prompts immediately on a bad value.
4. **Teams app name** — lets you customize the name end users actually see in Teams (the app bar, app catalog, app details), instead of being stuck with the template's hardcoded default ("Company Communicator" / "Company Communicator (Authors)"). Asks for a short name (max 30 characters, shown in the app bar) and a full name (max 100 characters, shown in app details) — defaults to the current template values if you don't want to change them.
5. **Advanced options (optional)** — change the manifest `id` (with an auto-generate-a-new-GUID option, for the multi-brand scenario) and/or bump the `version`. Both manifest templates start at version `6.0.0` to match this fork's 6.0 baseline.
6. **Output location** — where to write the `.zip`. Defaults to `Deployment\GeneratedManifests\`, which is already excluded by `.gitignore`.
7. **Build** — the wizard merges everything, validates the result is well-formed JSON with no leftover placeholder tokens, packages the icons under the exact filenames the manifest expects, and zips it all up.

## Safety notes

* The generated package contains **real values** (bot App ID, hostname, company info) — exactly like the packages `deploy.ps1` produces. Never commit it to source control. The default output folder (`Deployment\GeneratedManifests\`) is already gitignored for this reason.
* If you change the manifest `id` for a multi-brand install, remember to also set the matching `UserAppExternalId` (App Setting) / `userAppExternalId` (deployment parameter) on **that specific deployment** — otherwise proactive app installation will silently resolve to the wrong Teams app.
* The wizard never modifies the source templates under `Manifest\` — it only reads them (or downloads a fresh copy from GitHub into a local temp cache, leaving the repo's own copy untouched either way).
* Files downloaded from GitHub are cached under your temp folder for the session; re-running the wizard always re-downloads the current `main` branch version, so you're never stuck with a stale cached copy from a previous run.

See [Deployment guide (PowerShell)](Deployment-guide-powershell) for how `deploy.ps1` uses the same underlying mechanics during a full deployment.
