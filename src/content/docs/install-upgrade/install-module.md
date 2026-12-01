---
title: "Install the module"
description: "Install the SiteSync module on your Ignition gateway. The same steps apply to Standard and Enterprise."
products: ["standard", "enterprise-management"]
roles: ["administrator"]
introduced: "1.0.0"
contentType: "task"
lastReviewed: "2026-11-20"
---

Installing the SiteSync module is the same for both editions. The edition is set by the Perspective projects you import afterward, not by the module.

Use the module build for your Ignition version. An 8.1 module doesn't run on 8.3, and an 8.3 module doesn't run on 8.1.

## Ignition 8.3

1. Open the gateway web page and go to **Platform › Modules**.
2. Install the SiteSync `.modl`.
3. If the gateway asks, trust the module's certificate, then accept the module license.
4. Restart the gateway when asked. Ignition 8.3 installs and upgrades modules on a restart.
5. Confirm SiteSync shows as **Running** on **Platform › Modules**.

## Ignition 8.1

1. Open the gateway web page and go to **Config › Modules**.
2. Choose **Install or Upgrade a Module…**, select the SiteSync `.modl`, and accept the module license.
3. Confirm SiteSync shows as **Running** in the module list.

## Next step

[Choose where SiteSync stores its data](/install-upgrade/database/), then import the Perspective projects for your edition:

- **Standard** → [Import the Perspective project](/install-upgrade/standard/import-perspective/).
- **Enterprise** → [Import Enterprise Management](/install-upgrade/enterprise/import-enterprise-management/), then the [Field App](/install-upgrade/enterprise/import-field-app/).
