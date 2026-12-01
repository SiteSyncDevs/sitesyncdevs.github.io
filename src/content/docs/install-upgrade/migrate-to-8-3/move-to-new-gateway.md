---
title: "Move to a new 8.3 gateway"
description: "Move SiteSync to a new Ignition 8.3 server by restoring an 8.1 gateway backup, when an upgrade in place isn't possible."
products: ["standard", "enterprise-management", "field-app"]
roles: ["administrator"]
introduced: "1.95.19"
contentType: "task"
lastReviewed: "2026-11-30"
---

Use this path only when 8.3 has to run on a new server or VM. The 8.1 gateway keeps running until the new one is checked, so you can switch back.

Compared with [upgrading in place](/install-upgrade/migrate-to-8-3/upgrade-in-place/):

- **SiteSync's audit history doesn't come across.** Gateway backups don't include audit events, so the new gateway starts a new audit log.
- **Database audit profiles can fail** on the new gateway. See [Audit profiles](/install-upgrade/migrate-to-8-3/before-you-start/#audit-profiles).

:::note[Before you begin]
Finish [Before you start](/install-upgrade/migrate-to-8-3/before-you-start/), including the backups. The 8.1 gateway must run SiteSync module 1.95.16 or later, so that its gateway backup carries SiteSync's data.
:::

## Steps

1. **Install Ignition 8.3** on the new server.
2. **Restore the 8.1 gateway backup**, as described in Inductive's [Installing and Upgrading Ignition](https://www.docs.inductiveautomation.com/docs/8.3/getting-started/installing-and-upgrading). On Ignition 8.3.8 and later you can choose the backup in the installer's **Restore from Backup** option. The restore runs Inductive's 8.3 upgrade check on projects and tags, and brings SiteSync's main database with it.
3. **Install the SiteSync 8.3 module**: **Platform › Modules › Install or Upgrade a Module**, choose the `.modl`, accept its certificate and license, and restart the gateway when asked.
4. **Check SiteSync started with your data.** The gateway log shows `SiteSync storage: moved`, `Module database already populated` and `SiteSync ... module startup successful`. With Postgres, it shows `Successfully connected to Postgres database`. The SiteSync app should list your sites and devices before you go on.
5. **Import the 8.3 SiteSync projects** over the restored ones, keeping the same names:
   - **Standard:** the Standard project.
   - **Enterprise:** SiteSync Source first, then Enterprise Management, then Field App.
6. **Restart the gateway**, then open a SiteSync page to check the projects load.
7. Run [Check the move](/install-upgrade/migrate-to-8-3/check-the-move/).
8. **Run SiteSync on one gateway at a time.** Both would connect to the same network servers and MQTT brokers and, with Postgres, the same database. Stop SiteSync on the 8.1 gateway before the new one goes live.

:::caution[If SiteSync started with an empty database]
If the log shows `Processing provisioning template` instead of `Module database already populated`, SiteSync didn't find the 8.1 data and set up a new, empty database. This usually means the gateway backup was taken on a module older than 1.95.16. Don't add devices. Restore the SiteSync backup zip from the 8.1 gateway:

1. Go to **Platform › SiteSync › Database Backups** and find **Restore a Backup**. Ignition's own **Backup/Restore** page only takes `.gwbk` files.
2. Upload the zip. The page warns that it comes from a different gateway and an older SiteSync version; both are expected when moving.
3. Leave **Main database** selected, type the file name to confirm, and stage the restore.
4. Restart the gateway. The log shows `SiteSync restore: Restored SiteSyncDataV4.db` and then `Module database already populated`. The empty database is kept in a `pre-restore-<date>` folder.

If you don't have a SiteSync backup zip, upgrade the module on the 8.1 gateway, take new backups and start this page again.
:::
