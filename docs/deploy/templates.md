---
title: Deploy from a template
description: "Start LyEve with a button on Render, DigitalOcean, Google Cloud Run or Azure, one command on AWS, or one script on any Ubuntu server."
sidebar:
  order: 2
covers:
  console: ["/setup"]
  api: ["GET /api/admin/setup", "GET /.well-known/jwks.json"]
verified:
  engine: v0.70.0
  console: v0.36.0
---

The [`lyeve-template-deployment`](https://github.com/lyeve-labs/lyeve-template-deployment)
repository holds a ready-made setup for each host. A template starts the engine, LyEve Console
and, where the host has one, a database. You choose what is public, and create the first
administrator in the browser.

To wire the images yourself, see [Docker images](docker.md).

## Pick a host

| Host | How you start | Database | Uploads survive a redeploy |
|---|---|---|---|
| Render | [Deploy to Render](https://render.com/deploy?repo=https://github.com/lyeve-labs/lyeve-template-deployment) | Render Postgres, created for you | Yes, on a disk |
| DigitalOcean App Platform | [Deploy to DigitalOcean](https://cloud.digitalocean.com/apps/new?repo=https://github.com/lyeve-labs/lyeve-template-deployment/tree/main) | A development database, created for you | Only in an S3 bucket |
| Google Cloud Run | [Run on Google Cloud](https://deploy.cloud.run/?git_repo=https://github.com/lyeve-labs/lyeve-template-deployment.git&dir=container) | You bring one | Only in an S3 bucket |
| Azure, on a virtual machine | [Deploy to Azure](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Flyeve-labs%2Flyeve-template-deployment%2Fmain%2Fazure%2Fvm.json) | On the machine, or yours | Yes |
| AWS, on an EC2 instance | [One command](#aws) | On the instance, or yours | Yes |
| Any Ubuntu server | [One script](#any-ubuntu-server) | On the server, or yours | Yes |
| Fly.io, Railway, Coolify, Dokploy | [The repository's README](https://github.com/lyeve-labs/lyeve-template-deployment#hosts-in-detail) | Depends on the host | Yes |

:::tip[Not sure?]
- **Trying LyEve:** the Render button. It asks you for nothing, and its resources are paid.
- **Production on one server:** the Ubuntu script or the AWS command, with your own domain.
- **Several replicas:** no template covers this. Use [Kubernetes](kubernetes.md).
:::

## Choose what is public

Each template reads one setting, `LYEVE_RUN`:

| `LYEVE_RUN` | The public address answers | Use it when |
|---|---|---|
| `console` | LyEve Console, the Admin API and the Content API | You want everything in one place. This is the default |
| `engine` | The Admin API and the Content API | You manage LyEve through its API, or run the console elsewhere |
| `content` | The Content API alone | Only your sites should reach the engine from the internet |

With `content`, the Admin API answers `404` on the public address. Create the first administrator
before you switch to it, because the setup uses the Admin API. The Content API keeps its own sign-in,
`POST /api/v1/auth/token`, so administrators still need strong passwords.

On a server, `content` keeps the console and the Admin API within reach of an SSH tunnel:

```bash
ssh -L 8080:127.0.0.1:8080 you@your-server
```

Then open `http://localhost:8080` and sign in. On AWS the `PrivateConsole` output holds a command
that does the same with no SSH port.

## Any Ubuntu server

You need Ubuntu 24.04 with ports 80 and 443 open.

### A new server

1. Copy [`vm/user-data.sh`](https://github.com/lyeve-labs/lyeve-template-deployment/blob/main/vm/user-data.sh).
2. When you create the server, paste it into the field your provider calls user data, cloud-init
   or startup script. Fill in `LYEVE_DOMAIN` when you have a name for the server.
3. Create the server. It installs Docker and LyEve on its first start, which takes a few minutes.

### A server you have

With Docker and Docker Compose installed:

```bash
git clone https://github.com/lyeve-labs/lyeve-template-deployment.git /opt/lyeve
cd /opt/lyeve/vm
./setup.sh --domain cms.example.com
```

The script writes the secrets to `/opt/lyeve/vm/.env`, starts PostgreSQL, the engine, the console
and a proxy, and prints the address. Run it again after any change. It keeps every value in `.env`
that no option replaces, and leaves the file from before as `.env.bak`.

| Option | What it does |
|---|---|
| `--domain cms.example.com` | The name people open. Point its DNS record at the server first, so the proxy can get a certificate |
| `--database-url '<url>'` | Uses a database elsewhere and runs none on the server. [Supported databases](index.md#supported-databases) lists the forms |
| `--run console`, `engine` or `content` | [What is public](#choose-what-is-public) |

Without `--domain` the server uses a name made from its address, such as
`203-0-113-9.sslip.io`, with HTTPS. That name depends on a free outside service. Use your own for
anything you keep.

To back up the database on the server, run this in `/opt/lyeve/vm`:

```bash
docker compose exec -T db pg_dump -U lyeve lyeve > lyeve.sql
```

Keep a copy of `.env` beside it. The engine cannot read the secrets it stored without
`ENCRYPTION_KEY`.

## AWS

Open [CloudShell](https://console.aws.amazon.com/cloudshell/home) in the region you want and run:

```bash
curl -fsSLO https://raw.githubusercontent.com/lyeve-labs/lyeve-template-deployment/main/aws/vm.yaml
aws cloudformation deploy --template-file vm.yaml --stack-name lyeve --capabilities CAPABILITY_IAM
aws cloudformation describe-stacks --stack-name lyeve --query 'Stacks[0].Outputs'
```

The stack holds one EC2 instance with a fixed address and an encrypted disk. Only ports 80 and 443
are open. The outputs list the address, and a command that reads the setup token through Session
Manager. Your account needs a default VPC in that region.

To set a value, add it to the second command:

```bash
aws cloudformation deploy --template-file vm.yaml --stack-name lyeve --capabilities CAPABILITY_IAM \
  --parameter-overrides Domain=cms.example.com InstanceType=t4g.medium
```

`DatabaseUrl` takes a database elsewhere, such as RDS. The RDS security group has to let the
instance in.

:::caution
Change settings later with `setup.sh` on the instance, and grow the disk on its EBS volume. A stack
update with another `DiskSize`, or one that finds a newer Ubuntu image, starts an empty instance in
place of yours. The old instance and its disk are kept when that happens.
:::

## Create the first administrator

1. Open the address. A new install shows **Set up LyEve**.
2. Find the setup token:

   | Where it runs | Where the token is |
   |---|---|
   | Render, DigitalOcean, Cloud Run, Fly.io, Railway | The service's log. Search for `setup_token=` |
   | A server | `sudo grep LYEVE_SETUP_TOKEN /opt/lyeve/vm/.env`, between the quotes |
   | AWS, Azure | The command in the deployment's `SetupToken` or `setupToken` output |

3. Enter the token, your email address and a password, then choose **Create super admin account**.

With `LYEVE_RUN=engine` there is no page. Send the token to the Admin API, as
[Create the first administrator](docker-compose.md#create-the-first-administrator) shows.

## Keep the secret

On a host without a server, every key LyEve uses is made from one value, `LYEVE_SECRET`. Copy it
from the host's settings to a password manager. With another value the engine cannot read what it
encrypted, and everyone signs in again.

If the value leaks, change it, and set `ENCRYPTION_KEY` by its own name to the old key. A key set by
its own name is used in place of the one made from `LYEVE_SECRET`, so stored secrets stay readable.
Print the old key in the container first:

```bash
node -e 'console.log(Buffer.from(crypto.hkdfSync("sha256", process.env.LYEVE_SECRET, "lyeve-template-deployment", "ENCRYPTION_KEY", 32)).toString("hex"))'
```

## Upgrade

- **A server:** run `git pull` in `/opt/lyeve`, then `./setup.sh` in `/opt/lyeve/vm`.
- **Render:** choose **Manual Deploy**, then **Deploy latest commit**.
- **Other hosts:** deploy the repository again. Nothing upgrades on its own.

Back up the database first. The engine changes its tables when a newer release starts.

## Related

- [Production checklist](production-checklist.md): what to check before real traffic.
- [Object storage](../features/object-storage.md): uploads in a bucket.
- [Deploy a builder site](../builder/deploy-a-site.md): the site your visitors open.
