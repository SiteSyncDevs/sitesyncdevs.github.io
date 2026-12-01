---
title: "Plan the move to Ignition 8.3"
description: "The recommended way to move a SiteSync LoRaWAN gateway from Ignition 8.1 to 8.3, and what happens to SiteSync's data on the way."
products: ["standard", "enterprise-management", "field-app"]
roles: ["administrator"]
introduced: "1.95.19"
contentType: "concept"
lastReviewed: "2026-11-30"
---

Moving a SiteSync gateway from Ignition 8.1 to 8.3 is an Ignition upgrade first. Inductive Automation's [8.1 to 8.3 Upgrade Guide](https://www.docs.inductiveautomation.com/docs/8.3/getting-started/installing-and-upgrading/ignition-8-upgrade-guide/81to83-upgrade-guide) covers the gateway itself, and you should read it before you start. These pages cover what SiteSync adds on top: the module, its data and its projects.

## The recommended path

1. **Bring the 8.1 gateway up to date.** Upgrade Ignition to the latest 8.1 release, then upgrade the SiteSync module to the latest 8.1 build. From module 1.95.16, SiteSync keeps its main database where Ignition's gateway backups include it.
2. **Back up.** A gateway backup, SiteSync's own backup, your project exports and, if you use one, your Postgres database.
3. **Run the Ignition 8.3 installer over the 8.1 install.** This is Inductive's recommended approach, and the one we recommend for SiteSync.
4. **Install the SiteSync 8.3 module**, then import the 8.3 SiteSync projects.
5. **Check the move** before anyone relies on it.

Do the whole move on a development or test gateway first, as Inductive advises.

## Why the installer

The installer upgrades the gateway where it stands, so nothing has to be carried across:

| | Upgrade in place (installer) | Move to a new 8.3 server |
| --- | --- | --- |
| SiteSync's devices, sites and profiles | Stay on the server. The 8.3 module moves them into its own folder on first start. | Come across in the 8.1 gateway backup (module 1.95.16 and later). |
| SiteSync's audit history | Kept. | **Not kept.** Gateway backups don't include audit events. |
| Audit profiles that write to a database | Keep working. | Can fail: 8.3 uses lowercase audit table and column names (see [Before you start](/install-upgrade/migrate-to-8-3/before-you-start/#audit-profiles)). |
| Rolling back | Reinstall 8.1 and restore your backups. | Switch back to the 8.1 server, which you leave untouched. |

Use [Move to a new 8.3 gateway](/install-upgrade/migrate-to-8-3/move-to-new-gateway/) only when 8.3 must run on a different server or VM. Don't build a fresh 8.3 gateway and import the SiteSync projects and tags by hand: Inductive discourages it, because only the installer or a gateway backup restore runs the 8.3 upgrade check, and SiteSync's data wouldn't come with it.

## Where SiteSync's data lives

SiteSync keeps its devices, sites, profiles and tag paths in one of two places. **Settings › Database** in the SiteSync app shows which one you use (**Connections › External Database** on older versions).

### SiteSync's built-in database (SQLite)

The data is in SQLite files on the gateway:

| Database | Ignition 8.1 | Ignition 8.3 |
| --- | --- | --- |
| Main data (`SiteSyncDataV4.db`) | `data/modules/com.syncautomation.LoraWANDecoder` (module 1.95.16 and later), or `data/sitesync` (earlier modules) | `data/config/local/com.syncautomation.LoraWANDecoder` |
| Logs and messages | `data/sitesync` | `data/var/com.syncautomation.LoraWANDecoder` |

On its first start on 8.3, the module finds the 8.1 database, copies it into the 8.3 folder, checks the copy and then uses it. The gateway log shows `SiteSync storage: moved` and then `Module database already populated`. The original file stays where it was, with a `MOVED-TO.txt` note beside it.

Ignition's gateway backups include the main database from module 1.95.16 on 8.1, because it's in `data/modules`. On earlier modules it's in `data/sitesync`, which gateway backups leave out. That's why the first step is to upgrade the 8.1 module.

The logs and messages databases are left out of gateway backups to keep them small. SiteSync rebuilds them if they're missing.

### An external Postgres database

The data is in your Postgres database. Only the connection settings live on the gateway, in `data/projects/SiteSync-Db/external.db.txt`, and gateway backups include them. After the move, SiteSync connects to the same database with the same settings.

The module adds any tables and columns it needs on its first start. These changes only add: existing tables and data aren't removed or rewritten.

SiteSync connects to Postgres with a driver built into the module. It doesn't use Ignition's database connections or JDBC driver modules.

### The audit log

SiteSync records changes in Ignition's audit log, in an audit profile named `SiteSyncAudit`. SiteSync creates it as an **Internal** profile, stored by the gateway itself. You can switch it to a **Database** profile under **Security › Auditing** (8.1: **Config › Security › Auditing**); SiteSync keeps working either way.

Internal audit events are not in gateway backups on 8.1 or 8.3. An upgrade in place keeps them. A move to a new server starts a new, empty audit log.

## Next step

[Before you start](/install-upgrade/migrate-to-8-3/before-you-start/)
