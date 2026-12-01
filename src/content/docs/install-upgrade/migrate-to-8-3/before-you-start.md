---
title: "Before you start"
description: "Bring the 8.1 gateway up to date, check the Ignition items that hold up an 8.3 move, and back up SiteSync."
products: ["standard", "enterprise-management", "field-app"]
roles: ["administrator"]
introduced: "1.95.19"
contentType: "task"
lastReviewed: "2026-11-30"
---

Do these on the 8.1 gateway before you run the 8.3 installer.

## 1. Bring the 8.1 gateway up to date

1. **Upgrade Ignition to the latest 8.1 release.** Inductive strongly advises this before going to 8.3.
2. **Upgrade the SiteSync module to the latest 8.1 build.** Check the version under **Config › Modules**. Module 1.95.16 and later keep SiteSync's main database in a folder that Ignition's gateway backups include, and add the **Database Backups** page. On an earlier module, a gateway backup doesn't carry SiteSync's data.
3. **Check SiteSync started** on the new module. **Config › SiteSync › Database Backups** shows where each database is and whether gateway backups include it.

## 2. Check the Ignition items that hold up a move

Inductive's [8.1 to 8.3 Upgrade Guide](https://www.docs.inductiveautomation.com/docs/8.3/getting-started/installing-and-upgrading/ignition-8-upgrade-guide/81to83-upgrade-guide) lists everything. The ones that most often hold up a SiteSync gateway:

- **License.** Your Ignition license must be 8.3-ready. If it isn't, contact your Inductive Automation sales representative. After the upgrade, reactivate it under **Platform › System › Licensing**.
- **Duplicate usernames.** 8.3 doesn't allow the same username twice in an Internal or AD/Internal Hybrid user source. Remove duplicates first.
- **Other modules.** Check every third-party module with its vendor for an 8.3 build.
- **Redundant pairs and the Gateway Network.** Follow Inductive's order: upgrade the backup node first, and upgrade any central gateway that stores data for others before its remote gateways.
- **Gateway webpage permissions.** 8.1 permissions don't carry over. Plan to reassign them on 8.3.

### Audit profiles

8.3 uses lowercase names for audit tables and columns: `AUDIT_EVENTS` and `AUDIT_EVENTS_ID` in 8.1 are `audit_events` and `audit_events_id` in 8.3. A gateway upgraded with the installer keeps the 8.1 names and works. A **new** 8.3 install that connects to a database already holding 8.1 audit tables can fail with SQL errors.

This only affects **Database** audit profiles. SiteSync's `SiteSyncAudit` profile is Internal unless you changed it. Check under **Config › Security › Auditing**. If any profile is a Database type, use the installer, not a new server.

### Docker gateways

In 8.3 the MariaDB, MSSQL and PostgreSQL JDBC drivers are modules. If your container sets `GATEWAY_MODULES_ENABLED`, add the driver modules your database connections need, using their [module identifiers](https://www.docs.inductiveautomation.com/docs/8.3/platform/advanced-deployments/docker-image#module-identifiers-table). Without them, those connections don't start. SiteSync's own Postgres connection doesn't need them: the module has its own driver.

To upgrade a Docker gateway in place, start the 8.3 image on the same data volume. It detects the 8.1 volume and upgrades it.

## 3. Get the SiteSync 8.3 files

Ask us for the 8.3 package for your version. It contains:

- the SiteSync module for Ignition 8.3 (`.modl`), version 1.95.19 or later
- the 8.3 project files: Standard, or SiteSync Source, Enterprise Management and Field App
- release notes for anything specific to your version

## 4. Back up

Take all of these and keep them off the gateway until the move is checked.

1. **A SiteSync backup.** On **Config › SiteSync › Database Backups**, choose **Back up now**, then download the zip. With Postgres, the zip holds the logging and messages databases only.
2. **A gateway backup** (`.gwbk`): **Config › System › Backup/Restore**. With module 1.95.16 and later it includes SiteSync's main database.
3. **Exports of the SiteSync projects**, as a copy of any changes you've made to them.
4. **The SiteSync module file** you're running now, so you can roll back.
5. **Your Postgres database**, if SiteSync uses one: a full backup from your database team (for example `pg_dump -Fc`).

:::caution[Rolling back]
Inductive doesn't support downgrading. To roll back, reinstall Ignition 8.1, restore your 8.1 gateway backup and reinstall the 8.1 SiteSync module. With Postgres, the 8.1 module can keep using the same database, because the 8.3 module's changes to it only add.
:::

## Next step

[Upgrade in place](/install-upgrade/migrate-to-8-3/upgrade-in-place/), or [Move to a new 8.3 gateway](/install-upgrade/migrate-to-8-3/move-to-new-gateway/) if 8.3 runs on a different server.
