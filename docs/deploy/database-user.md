---
title: Create a database user for LyEve
description: "Give the engine a database user that owns its own database and nothing else. The rights it needs on PostgreSQL, MySQL and SQL Server, the SQL that creates it, and how to check it."
sidebar:
  order: 3
---

The engine connects to its database as one user, the one named in `DATABASE_URL`. Give it a
user of its own that holds rights on its own database and nothing more. This page shows the
rights the engine needs on each database, the SQL that creates that user, and how to check
what a user holds.

Database setup happens on your database server, not in LyEve. Run each block below in a SQL
client connected as your server's administrator, such as `psql`, `mysql` or `sqlcmd`, or in
your host's SQL editor.

## Why not the admin user

A database host hands you an administrator when you create a server: `postgres` on
PostgreSQL, `root` on MySQL, the server admin login on SQL Server, or a host's own name for
it. That user can read and change every database on the server, create other users and
change server settings.

The engine needs none of that. A user of its own limits what a leaked `DATABASE_URL`, a
mistaken query or a compromised host can reach to the engine's own database. Other
databases on the same server stay out of reach, and so do the server's users and settings.

The engine runs in production mode unless `APP_ENV` is set to `development`. In production
mode it refuses to start as `postgres` on PostgreSQL, `root` on MySQL or `sa` on SQL Server.
It checks the name only. An administrator under another name, such as a host's own admin
user, starts without a word. A user created with this page is the fix in both cases.

## The rights the engine needs

| Database | The engine's user needs | Why |
|---|---|---|
| PostgreSQL | To own its database, or CREATE on the database and on the `public` schema | The engine creates its tables, functions and triggers when it starts. It creates one PostgreSQL schema for each tenant you add. |
| MySQL | ALL on its own database, which includes CREATE ROUTINE, ALTER ROUTINE and TRIGGER. With tenants, also ALL on the databases named `tenant_` and the slug. | The engine creates its tables and a stored procedure when it starts. A request for a tenant opens that tenant's database. |
| SQL Server | `db_owner` of its own database | The engine creates its tables when it starts, and the search feature creates a full-text catalog. |

To work in its own database, none of them needs a superuser, a server role or a global
privilege. The one exception is cloning and importing tenants on SQL Server, described under
[If you use multiple tenants](#if-you-use-multiple-tenants).

Two grants are optional, and they feed diagnostics only. Without them the engine cannot
count the connections other users hold on the server, and everything else works:

- PostgreSQL: membership in `pg_read_all_stats`.
- SQL Server: the VIEW SERVER STATE permission.

## Create the user

Each block creates a database named `lyeve` and a user named `lyeve`. Replace
`<a-strong-password>` with a long random value that mixes upper case, lower case and digits,
because SQL Server refuses a simpler one. This command prints such a value, and its
characters need no URL-encoding in `DATABASE_URL`:

```bash
openssl rand -base64 24 | tr '+/' '-_'
```

If you pick a password of your own that holds a character such as `@`, `:` or `/`,
URL-encode it in `DATABASE_URL`.

### PostgreSQL

Connected as the administrator:

```sql
CREATE ROLE lyeve WITH LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE PASSWORD '<a-strong-password>';
GRANT lyeve TO CURRENT_USER;
CREATE DATABASE lyeve OWNER lyeve;
```

The owner of a database holds every right the engine needs in it, the `public` schema
included, on PostgreSQL 15 and later. The second line lets an administrator that is not a
superuser, as on most managed hosts, hand the new database to the role. Without it, such an
administrator gets `must be able to SET ROLE "lyeve"`.

Some hosts give you one database and no right to create another. There, grant the role
CREATE on that database and on its `public` schema instead. Replace `postgres` with the
database's name:

```sql
CREATE ROLE lyeve WITH LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE PASSWORD '<a-strong-password>';
GRANT CREATE ON DATABASE postgres TO lyeve;
GRANT USAGE, CREATE ON SCHEMA public TO lyeve;
```

Then connect the engine as that role:

```text
DATABASE_URL=postgres://lyeve:<a-strong-password>@<host>:5432/lyeve?sslmode=require
```

### MySQL

#### Check two server settings first

Two MySQL settings decide whether some features can start. Check them as the administrator
before the engine's first start, and change them then:

```sql
SELECT @@log_bin, @@log_bin_trust_function_creators, @@sql_require_primary_key;
```

- **`log_bin_trust_function_creators`.** The [search feature](../features/search.md) creates
  triggers. While binary logging is on, which is the default on MySQL 8 and reads `1` in
  `@@log_bin`, MySQL refuses a trigger from a user without the SUPER privilege. The search
  feature then fails to start with MySQL error 1419. The engine's user should not hold SUPER,
  so if you use search, set this server setting instead, or set it in your host's parameter
  settings:

  ```sql
  SET PERSIST log_bin_trust_function_creators = 1;
  ```

  Without the search feature, leave it as it is.
- **`sql_require_primary_key`.** Some managed MySQL hosts turn it on, which refuses a table
  without a primary key. The current release creates some tables without one. With the
  setting on, the [analytics feature](../features/analytics.md), the
  [GraphQL API](../features/graphql-api.md) and the
  [web application firewall](../features/web-application-firewall.md) fail to start with
  MySQL error 3750, and so does a copy into such a server with the
  [database migrator](../features/tenants.md). The engine itself starts, and the `plugins`
  check of `/readyz` fails. A host that requires the setting is not supported yet, unless
  the host lets you turn it off. `0` means the engine can run there.

#### After a start with the wrong setting

MySQL commits each change to a table's structure as soon as it runs. A feature whose setup
failed therefore leaves its migration recorded as started. Correcting the setting is not
enough on its own: the next start refuses that feature, and the engine logs an error that
names the table, the version and two repairs:

```text
plugin migrate: <table> records <version> as started and never completed. The script failed partway on a database that commits DDL as it goes, so the schema holds part of it. Finish or undo the script by hand, then either mark it applied with <command> or remove the claim with DELETE FROM <table> WHERE version = '<version>' to run it again
```

Each setup these two settings stop runs again from its start without harm, so take the
second repair. Connected as the engine's user, run the `DELETE` statement exactly as the
error prints it. Then start the engine again, and the feature finishes its setup.

#### Create the user

Connected as the administrator:

```sql
CREATE DATABASE lyeve;
CREATE USER 'lyeve'@'%' IDENTIFIED BY '<a-strong-password>';
GRANT ALL PRIVILEGES ON lyeve.* TO 'lyeve'@'%';
GRANT ALL PRIVILEGES ON `tenant\_%`.* TO 'lyeve'@'%';
```

The last line covers the databases of the tenants you add. Keep the backslash: it makes the
underscore a plain character, where MySQL would otherwise read it as a wildcard. MySQL marks
wildcards in database grants as deprecated. With `partial_revokes` on, it reads `%` as a
plain character too, so this grant covers no tenant database, and you grant ALL on each
tenant's database by name instead. `'%'` lets the user connect from any address. Name the
engine's address or network in its place when you know it.

Then connect the engine as that user:

```text
DATABASE_URL=mysql://lyeve:<a-strong-password>@tcp(<host>:3306)/lyeve
```

The engine gives the empty database the `utf8mb4_unicode_ci` collation on its first start.

### SQL Server

Connected to `master` as the server administrator:

```sql
CREATE LOGIN lyeve WITH PASSWORD = '<a-strong-password>';
CREATE DATABASE lyeve;
ALTER DATABASE lyeve SET READ_COMMITTED_SNAPSHOT ON;
ALTER DATABASE model SET READ_COMMITTED_SNAPSHOT ON;
GO
USE lyeve;
CREATE USER lyeve FOR LOGIN lyeve;
ALTER ROLE db_owner ADD MEMBER lyeve;
GO
```

The third line turns on read committed snapshot isolation. The engine needs it before it
takes traffic, and it never turns it on itself. The fourth line turns it on in `model`, the
template for each new database, which tenant databases inherit. While either is off, the
engine logs the `ALTER DATABASE` statement that turns it on.

Then connect the engine as that login:

```text
DATABASE_URL=sqlserver://lyeve:<a-strong-password>@<host>:1433?database=lyeve
```

On Azure SQL Database, create a user inside the database in place of a login. See
[Database on Azure SQL](database-azure-sql.md).

### The optional diagnostics grants

PostgreSQL, as the administrator:

```sql
GRANT pg_read_all_stats TO lyeve;
```

SQL Server, in `master` as the server administrator:

```sql
GRANT VIEW SERVER STATE TO lyeve;
```

## Check what the user holds

Connect as the engine's user and run the query for your database.

PostgreSQL:

```sql
SELECT rolsuper, rolcreaterole, rolcreatedb,
       has_database_privilege(current_database(), 'CREATE') AS create_on_database,
       has_schema_privilege('public', 'CREATE') AS create_on_public
FROM pg_roles WHERE rolname = current_user;
```

The engine's user reads `f`, `f`, `f`, `t`, `t`.

MySQL:

```sql
SHOW GRANTS FOR CURRENT_USER();
```

The engine's user shows three lines:

```text
GRANT USAGE ON *.* TO `lyeve`@`%`
GRANT ALL PRIVILEGES ON `lyeve`.* TO `lyeve`@`%`
GRANT ALL PRIVILEGES ON `tenant\_%`.* TO `lyeve`@`%`
```

`USAGE` means no privilege. Any other privilege listed on `*.*`, such as SUPER or CREATE
USER, is a right beyond its own database.

SQL Server:

```sql
SELECT IS_SRVROLEMEMBER('sysadmin') AS sysadmin,
       HAS_PERMS_BY_NAME(NULL, NULL, 'CONTROL SERVER') AS control_server,
       IS_ROLEMEMBER('db_owner') AS db_owner;
```

The engine's user reads `0`, `0`, `1`.

## If you use multiple tenants

[Multi-tenancy](../features/tenants.md) adds tenants beside the `default` one, and each
database keeps them differently:

- **PostgreSQL:** each tenant gets its own PostgreSQL schema in the engine's database, named
  `tenant_` and its slug. The owner of the database, or a user with CREATE on it, creates
  them. No other grant is needed.
- **MySQL:** a request for a tenant opens the database named `tenant_` and its slug. Without
  the grant on `` `tenant\_%`.* ``, MySQL answers access denied, and every tenant but
  `default` fails.
- **SQL Server:** cloning a tenant and importing one each create a database. For those two,
  add the login to the `dbcreator` server role, or grant it CREATE ANY DATABASE in `master`.
  Each new database inherits read committed snapshot isolation from `model`, which the block
  above turned on:

  ```sql
  ALTER SERVER ROLE dbcreator ADD MEMBER lyeve;
  ```

  A user in `dbcreator` can create databases on the server, so grant it only when you clone
  or import tenants.

## Next

- [Database on Supabase](database-supabase.md), [Neon](database-neon.md),
  [Aiven](database-aiven.md) and [Azure SQL](database-azure-sql.md): the steps on each host.
- [Production checklist](production-checklist.md): every setting to confirm before go-live.
- [Configuration](../reference/configuration.md): `DATABASE_URL` and every other setting.
