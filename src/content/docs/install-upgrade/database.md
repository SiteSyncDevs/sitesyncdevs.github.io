---
title: "Choose where SiteSync stores its data"
description: "SiteSync's built-in database or an external Postgres database: what each means and how to set up Postgres."
products: ["standard", "enterprise-management"]
roles: ["administrator"]
introduced: "1.95.19"
contentType: "task"
lastReviewed: "2026-11-30"
---

SiteSync keeps its sites, devices, device profiles, tag paths and user settings in a database. There are two options.

| | Built-in database (SQLite) | External Postgres |
| --- | --- | --- |
| Setup | None. SiteSync creates it on first start. | A Postgres database and a user that can create tables in it. |
| Where the data is | Files on the gateway | Your database server |
| Backups | Ignition gateway backups include the main database (module 1.95.16 and later, on 8.1 and 8.3). SiteSync's **Database Backups** page can also back it up on a schedule. | Your database team's usual Postgres backups. |
| Good for | A single gateway, or when you don't run Postgres | Organizations that back up and recover databases centrally |

## Use an external Postgres database

1. Create an empty database for SiteSync and a user that can create tables in it.
2. Install the module and import the projects for your edition.
3. In the SiteSync app, go to **Settings › Database**.
4. Turn on **Use an external Postgres database** and enter the connection string:
   `jdbc:postgresql://host:5432/database?user=username&password=password`
5. Save, then restart the gateway. On 8.1 you can restart just the SiteSync module from **Config › Modules** instead. Ignition 8.3 can't restart a single module, so restart the gateway.

On that first start, SiteSync creates its tables, the root site and the standard device profiles in the database. **Settings › Database** shows **Connection successful**, and the gateway log shows `Successfully connected to Postgres database`.

The logging and messages databases stay in SQLite on the gateway, even with Postgres.

:::note
If the database can't be reached when the gateway starts, SiteSync won't load its data. Once the database is back, restart the gateway (on 8.1, restarting the SiteSync module is enough).
:::
