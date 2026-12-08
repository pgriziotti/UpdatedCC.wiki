# Upgrading from an older version

If you already have a Company Communicator installation running on the older stack (.NET Core 3.1/.NET 6, classic in-process Azure Functions, legacy Graph/Bot Builder SDKs — whether from the original Microsoft template or from Cristiano's community fork), that installation is not broken today, but it is running on components Azure is actively retiring. At some point a routine Azure-side change (a Functions runtime deprecation, a storage SDK removal, an Azure AD module sunset) will break it with no warning.

## We are actively building the upgrade path — and looking for the first real-world pilots

This fork already proves the destination is reachable: a real production tenant has been running on the fully modernized 6.0 stack described in [What changed in 6.0](What-changed-in-6.0), with the in-place upgrade mechanics (`isUpgrade` mode in `deploy.ps1`, reusing existing app registrations and rotating only secrets) already built and exercised.

What we **haven't** done yet is validate that same path end-to-end starting from a genuinely different, independently-installed old environment — different tenant, different historical customizations, different data shape in Table Storage. That's the next milestone, and it's exactly the kind of thing that's much safer (and much faster) to work through with a real second installation as the test case, rather than purely in the abstract.

**If you have an older Company Communicator installation and have been wondering how/when to move it forward, let's do it together** — as a shared investment: you bring the real environment and the real data, we bring the modernization work already done here and the hands-on migration effort. Worst case, we learn exactly what's different about your install and harden the upgrade path for the next person; best case, your installation comes out the other side modernized, with your historical message/delivery data intact.

## What a joint migration would realistically involve

1. **Assessment** — inventory your current version, customizations, and data volume (notifications, recipients, groups) so we know what the upgrade needs to carry over.
   > **Check this first — single-tenant requirement:** 6.0 requires single-tenant Azure AD app registrations and single-tenant Bot Service resources (Azure Bot Service no longer supports multitenant bot creation). If your existing Author/User/Graph app registrations show "multitenant"/"any organizational directory" under Supported account types, they need to be switched to single-tenant **before** upgrading. Full detail, impact, and a pre-deployment checklist: [Single-tenant requirement](Single-tenant-requirement).
   >
   > **Also check:** is your Azure subscription in the same Azure AD tenant as the Microsoft 365/Teams tenant where the app is installed? Some older installations were deliberately set up **across two different tenants** (app registrations created directly in the M365 tenant, Azure resources deployed in a separate subscription tenant). This pattern still works in 6.0, but it **cannot** be upgraded with `deploy.ps1 -isUpgrade` — it requires the manual ARM re-deploy path instead, documented step by step in [Manual in-place migration to 6.0](Manual-migration-to-6.0). Flag both of these during assessment so we scope the right upgrade mechanics from day one.
2. **Non-destructive dry run** — `az deployment group what-if` against your resource group, plus a deployment-slot rehearsal where possible, before touching anything live.
3. **In-place deploy with `isUpgrade: true`** — reuses your existing Author/User/Graph app registrations (only client secrets are rotated), repoints the Bicep/ARM templates and `deploy.ps1` at this fork, and redeploys the Web App and Functions onto the current .NET 8 / isolated-worker stack.
4. **Data continuity check** — your existing Table Storage data (notifications, delivery history, groups, team/user cache) stays in place; we verify the new `Azure.Data.Tables`-based code reads it correctly (this is exactly the kind of SDK-behavior gap — e.g. the `DateTime.Kind` strictness difference — that this project already found and fixed once).
5. **Post-deploy verification** — send/preview/export/delete flows re-tested against your tenant, Bot authentication confirmed single-tenant end-to-end (see [Single-tenant requirement](Single-tenant-requirement) if you hit `AADSTS700016`), health checks green.
6. **Rollback plan** — nothing is deleted; the old Web App/Function code is simply replaced, and app registrations/storage/Bot resources are preserved throughout, so there is a clear path back if something doesn't fit.

## Migration guides for individual older versions have been retired

Earlier wiki revisions carried separate step-by-step guides for jumping between v2→v3→v4→v5. Those guides described a different kind of change (schema/feature migrations within the old .NET 6 stack) and are no longer the relevant path forward — the real work now is the runtime modernization described above, which supersedes them. They've been removed from this wiki to avoid pointing anyone at an outdated, partial path. If your installation predates v5, the assessment step above is still the right place to start; the specifics will simply be folded into that conversation rather than a generic published guide.

**Interested in piloting your migration with us?** Reach out and let's scope the assessment step first — no commitment beyond that initial look at your environment.
