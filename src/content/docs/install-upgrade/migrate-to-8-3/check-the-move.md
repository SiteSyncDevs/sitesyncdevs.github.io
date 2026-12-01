---
title: "Check the move"
description: "Confirm SiteSync is working on Ignition 8.3 after moving from 8.1."
products: ["standard", "enterprise-management", "field-app"]
roles: ["administrator"]
introduced: "1.95.19"
contentType: "task"
lastReviewed: "2026-11-30"
---

Start with Inductive's system health checks in the [8.1 to 8.3 Upgrade Guide](https://www.docs.inductiveautomation.com/docs/8.3/getting-started/installing-and-upgrading/ignition-8-upgrade-guide/81to83-upgrade-guide): diagnostics, logs, historical data and projects. Then check SiteSync.

## Checks

1. **Module.** **Platform › Modules** shows SiteSync **Running**, with the 8.3 version you installed.
2. **Database.** In the SiteSync app, **Settings › Database** shows where the data is. With Postgres, it shows **Connection successful**.
3. **Data.** Sites, device profiles and the device list match the 8.1 gateway: the same sites, and the same number of devices on each.
4. **A device.** Open a device and check its site, profile, tag path and location.
5. **Live data.** A device that reports regularly shows current values and an updated **Last Seen**.
6. **Connections.** Each network server and broker connection shows as connected.
7. **Audit log.** **Settings › Audit Log** in Enterprise Management records a new change. After an upgrade in place, it also shows entries from before the move.
8. **Sign-in and roles.** Users can sign in, and the right users can edit. 8.1 gateway webpage permissions don't carry over to 8.3, so reassign them if needed.
9. **Database connections.** On Docker gateways that set `GATEWAY_MODULES_ENABLED`, each Ignition database connection is running. See [Docker gateways](/install-upgrade/migrate-to-8-3/before-you-start/#docker-gateways).

## If something's wrong

- **The projects show "View Not Found".** Restart the gateway after importing the projects.
- **No devices, or an empty site list.** SiteSync didn't find the 8.1 data. See the caution at the end of [Move to a new 8.3 gateway](/install-upgrade/migrate-to-8-3/move-to-new-gateway/).
- **SiteSync shows as quarantined or disabled.** Its certificate or license wasn't accepted. Accept them on **Platform › Modules** and restart the gateway.
- **Postgres doesn't connect.** Check the new server can reach the database host and port, then restart the SiteSync module.

Contact [support@sitesync.cloud](mailto:support@sitesync.cloud) with the gateway log if a check fails.
