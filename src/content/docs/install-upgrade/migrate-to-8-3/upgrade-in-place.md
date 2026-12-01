---
title: "Upgrade in place"
description: "Upgrade a SiteSync gateway from Ignition 8.1 to 8.3 on the same server with the Ignition installer. The recommended path."
products: ["standard", "enterprise-management", "field-app"]
roles: ["administrator"]
introduced: "1.95.19"
contentType: "task"
lastReviewed: "2026-11-30"
---

This is the recommended path. SiteSync's data and audit history stay on the server, and the 8.3 module picks them up on its first start.

:::note[Before you begin]
Finish [Before you start](/install-upgrade/migrate-to-8-3/before-you-start/), including the backups.
:::

## Steps

1. **Run the Ignition 8.3 installer** on the server, over the 8.1 install, as described in Inductive's [Installing and Upgrading Ignition](https://www.docs.inductiveautomation.com/docs/8.3/getting-started/installing-and-upgrading). On Docker, start the 8.3 image on the same data volume instead.
2. **Finish the upgrade** and start the gateway. Reactivate the Ignition license if asked.
3. **Install the SiteSync 8.3 module**: **Platform › Modules › Install or Upgrade a Module**, choose the `.modl`, accept its certificate and license, and restart the gateway when asked. 8.3 only starts a newly installed module after a restart.
4. **Check SiteSync started with your data.** The gateway log shows:
   - `SiteSync storage: moved` for the built-in database, as it copies it into the 8.3 folder
   - `Module database already populated`
   - `SiteSync ... module startup successful`

   With Postgres, it shows `Successfully connected to Postgres database` instead of the move.
5. **Import the 8.3 SiteSync projects** over the existing ones, keeping the same names:
   - **Standard:** the Standard project.
   - **Enterprise:** SiteSync Source first, then Enterprise Management, then Field App.
6. **Restart the gateway**, then open a SiteSync page to check the projects load.
7. Run [Check the move](/install-upgrade/migrate-to-8-3/check-the-move/).

:::caution[Project changes]
Importing the new projects replaces the old ones. Reapply any changes you made to the SiteSync projects, using your exports.
:::
