---
title: Database on Azure SQL
description: "Connect the engine to an Azure SQL Database on the free offer, with a contained user of its own. Know how a running engine spends the monthly allowance."
sidebar:
  order: 12
---

Azure SQL Database has a free offer that runs SQL Server's engine as a managed service. The
engine connects to it like any SQL Server, as a user that lives inside its database.

:::tip[Best for]
- **A free SQL Server database** for a demo or staging engine, for as long as the
  subscription lasts.
:::

:::caution[What you give up]
Each free database gets 100,000 vCore seconds, 32 GB of data and 32 GB of backup storage a
month. The database pauses after 15 minutes of inactivity, and open connections keep it
from pausing. A running engine keeps its connections open, so the database stays awake and
spends its allowance while the engine runs.
:::

## Before you start

- An Azure subscription. One subscription can hold up to 10 free databases.
- A free Azure SQL database. In the Azure SQL hub, choose **Start free** under
  **Create a database**. Keep the default that pauses the database when the monthly
  allowance runs out. The other choice bills the overage at standard rates, and you cannot
  switch back from it.
- The logical server's admin login and password, which you chose when you created the
  server. Azure creates that login with full rights on every database on the server.
- `sqlcmd`, or another SQL Server client.

## Open the firewall

The logical server refuses connections from addresses outside its firewall rules. Add a
rule for the public address your engine connects from, and one for your own machine while
you run the setup below. With the Azure CLI:

```bash
az sql server firewall-rule create --name lyeve-engine --server <server-name> --resource-group <resource-group> --start-ip-address <engine-ip> --end-ip-address <engine-ip>
```

The Azure portal does the same on the server's **Networking** page.

## Create the app user

Connect to the database itself, not to `master`, as the server's admin login:

```bash
sqlcmd -S <server-name>.database.windows.net -d <database-name> -U <admin-login>
```

Then create a user inside the database and make it the database's owner. Azure enforces
password complexity, so use a password that mixes upper case, lower case and digits:

```sql
CREATE USER lyeve WITH PASSWORD = '<a-strong-password>';
ALTER ROLE db_owner ADD MEMBER lyeve;
GO
```

This user has no login in `master`, so it reaches this database only.
[Create a database user](database-user.md) explains the rights and how to check them.

## Check read committed snapshot isolation

The engine needs read committed snapshot isolation before it takes traffic, and it never
turns it on itself. Check it in the same session:

```sql
SELECT is_read_committed_snapshot_on FROM sys.databases WHERE name = DB_NAME();
GO
```

`1` means it is on. If it reads `0`, turn it on:

```sql
ALTER DATABASE CURRENT SET READ_COMMITTED_SNAPSHOT ON;
GO
```

A user inside one database cannot read the server's other databases, so the engine may log
`could not read the snapshot isolation setting` at each start. The query above is the check
that counts.

## Get the connection string

The engine reads a `sqlserver://` URL. Name the database, because the user lives inside it,
and ask for an encrypted connection:

```text
DATABASE_URL=sqlserver://lyeve:<a-strong-password>@<server-name>.database.windows.net:1433?database=<database-name>&encrypt=true
```

URL-encode any character such as `@`, `:` or `/` in the password. Set the string on the
engine through your host's secret store.

## Connection limits

`DATABASE_MAX_CONNECTIONS` caps the engine's pool, and its default is `25`. A small pool such
as `5` is enough for a demo. Any open connection keeps the database awake, whatever the pool
size.

To let the database pause, stop the engine. Track what is left of the month's allowance on
the database's **Overview** page in the Azure portal, under **Free monthly vCore amount**.

## Verify

1. Start the engine with `DATABASE_URL` set.
2. Ask the Admin API whether setup is needed:

   ```bash
   curl https://<admin-api-url>/api/admin/setup
   ```

   A new install answers:

   ```json
   {"setup_required":true,"token_source":"log"}
   ```

   The answer means the engine connected as `lyeve` and created its tables.

## Next

- [Create a database user](database-user.md): the rights the engine needs on each database.
- [Supported databases](index.md#supported-databases): the URL form for each database.
- [Production checklist](production-checklist.md): every setting to confirm before go-live.
