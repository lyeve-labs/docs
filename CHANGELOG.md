# Changelog

All notable changes to the LyEve documentation are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the repository is versioned as
[VERSIONING.md](VERSIONING.md) describes.

## [0.33.0] - 2027-01-01

### Added

- Docker Compose, Docker and Kubernetes: a section on upgrading to engine 0.70. It says to set `LYEVE_CONSOLE_KEY` before the upgrade, because the engine no longer reads `ADMIN_CONSOLE_KEY`, and to go straight to 0.70.1.
- API endpoints: counting the entries of a content type, as a whole or for each value of one field. The AI page lists the two routes that write down a recording.

### Changed

- The console and API tabs on each page name engine v0.70.1, the newest engine release, and the run commands pull its image.
- Build a flow with the assistant: the API steps use the assistant's own route, because engine 0.70.0 removed the two flow routes.
- Scaling, configuration and troubleshooting: what the engine answers when a request waits too long for a database connection, and the reasons load shedding gives. `BACKPRESSURE_POOL_PRESSURE_THRESHOLD` has no effect, and the old names of the console key are not read.
- Data model, API keys and API endpoints: setting a relation needs read access to the content type it points at. An empty value in an optional unique field is stored as `null`, and a filter on a text field with options matches the exact value.
- Roles and permissions, access rules and the console's access page: changing an account's roles ends its sessions. The role name `site_member` is reserved.
- PII masking: the assistants' answers are masked while they stream, and a placeholder is refused in every write, not only in an entry.
- Builder pages: only an admin or a super admin can change a site's preview address and allowed origin, and a registry key reports for one site. The New site drawer offers 41 presets.
- Content delivery, OAuth sign-in and multi-factor authentication: the `404` for a `locale`, the `409` for an account whose erasure is not complete, and the two refusals when the account cannot be read at the second factor.

### Fixed

- gRPC API: the services table names `List` among the methods of the health service, which answers it without a token like `Check` and `Watch`. The page no longer says that a health check is authenticated and scoped to a tenant. It says that only writes and flow runs are checked for data residency, and no longer that reads are.
- GraphQL and gRPC in the console: reflection lists the services only to a client with a valid session token. The page said that anyone who can reach the port can list them.
- API keys, realtime, OAuth sign-in, synthetic monitoring and scaling: nine variables, `API_KEY_PEPPER` among them, are now marked as read from the environment only. The configuration page said that every unmarked variable has a place in `lyeve.yaml`, and these did nothing there. The multi-factor page now says that `lyeve.yaml` can set `MFA_RECENT_SIGN_IN_SECS` too.
- Engine on Render: the page says that all visitors of an engine wired by hand share one rate limit and one set of sign-in attempts, so a stranger's wrong passwords can keep everyone out. It says to leave `TRUSTED_PROXIES` unset there, and points at the template, which passes on each visitor's address.

## [0.32.0] - 2026-12-31

### Fixed

- OAuth sign-in: the provider fields say how to remove a backup provider: send an empty `backup_provider_id` in an update.
- Web application firewall and Security controls: a request whose path and query are over 16 KiB, or whose headers are over 32 KiB, is refused before any rule runs. The firewall page also says what happens to a rule saved before the size limits.
- Email: a template cannot use `range`, `template` or `block`, and one mail renders to at most 2 MiB. The provider webhook reads at most 256 KiB, and with several tenants it belongs on the tenant's own host.
- Configuration reference: the request line and headers are capped at 64 KiB, and production refuses an audit key that is not hexadecimal.
- Rate limiting, the console rate limits page and the rate limit tutorial: a deny entry spares a super admin only until their session token expires, and then refuses the renewal and the sign-in, so allow your own address before you deny a range around it. The pages said a super admin is never refused.

## [0.31.0] - 2026-12-30

### Added

- Deploy from a template: a new page starts the engine and LyEve Console on ten hosts, with a button on Render, DigitalOcean, Google Cloud Run and Azure, one command on AWS, and one script on any Ubuntu server. It says what each choice makes public, where the setup token is, how to keep and change the secret, and how to upgrade. The host pages point at it first.
- Deploy a builder site: a new page puts a site on Vercel, Netlify, Cloudflare Workers or GitHub Pages, from Git with a deploy hook, from GitHub Actions, or by uploading the downloaded site.
- Audit log: the page lists every account and sign-in entry with what it holds, names the events that write no entry, and shows the lookup in the console and with the API.

### Changed

- Rate limiting, the developer guide and Secure your instance: since engine 0.70.0 only a failed sign-in uses one of the five attempts an address gets.
- Email, first-run setup and privacy pages match engine 0.70.0: a send through a server without STARTTLS fails when implicit TLS is off, setup refuses an address that is not a plain one, and a person's own erasure has the checks of their own export. The endpoint reference lists the erasure routes.

### Fixed

- Web application firewall: a tenant's custom rules share a budget that about five short rules fill. The page promised 500 rules. It also says when a changed built-in rule spends from that budget.
- Tenants: the page says what a budget and the meters count, that a budget does not renew, that `period_end` is exclusive, and when storage costs and alerts update.
- Migrate existing content: a private database can be allowed by listing its network in `WAF_ALLOWED_PRIVATE_NETWORKS`.
- Audit log and Answer privacy requests: a legal hold stops an erasure that names the person the way the hold does. The pages now say to place one hold on the person's user id and one on each address.

## [0.30.0] - 2026-12-27

### Added

- PII masking: a clip shows a masking rule tested on sample text before it is saved.

### Changed

- The console and API tabs on each page name console v0.36.0, the newest console release, and the pages its release changed were read again on it. Their screenshots and clips were taken again.
- Flows: the editor opens full screen on a window 768 pixels wide or more. The page says how to leave it, that the console remembers the choice, and that Ctrl+K still opens Go to.
- Media library: files are dragged onto the library itself. The separate drop zone is gone.
- Webhooks: the dead letter queue lists the number of attempts under the status, and its table fits the drawer.
- Logs: the live tail lists the newest line at the bottom and follows new lines until you scroll up.
- Dashboard: each row under Needs attention is a link that names the page it opens.

### Fixed

- Sign-in providers: the pages say that the provider's drawer does not show its default roles, that a new provider saved with the field empty grants the editor role, and that a save keeps the stored roles unless you enter others.
- Users: the page describes the Disabled badge and who can approve a disabled account.

## [0.29.2] - 2026-12-24

### Changed

- The still frame a clip shows before it plays is a WebP image of about 44 KB, where it was a PNG of about 350 KB, so a page loads about 300 KB less for each clip it shows. The frames measure 0.996 SSIM against the PNGs, about the same as the clips themselves.

### Removed

- Four screenshots that no page showed any more.

## [0.29.1] - 2026-12-24

### Changed

- The console and API tabs on each page name console v0.35.2, the newest console release.

### Fixed

- The pages on review definitions describe the stage controls of console v0.35.2: a stage moves by its handle, its menu or Alt with an arrow key, a trash icon removes it, and Add stage adds one. They described up, down and X icons and a New stage button.

## [0.29.0] - 2026-12-24

### Added

- Fifty-two pages outside the tutorial show a short clip of the task they walk through, from defining a first content type to recovering a failed webhook delivery and starting a builder site. Fifteen more places show the tutorial clip of the same task.

### Fixed

- Content history: saving an entry returns to the list of entries, and the steps now open the entry again before choosing History.
- Media and image transforms: an upload is marked Uploaded in the upload list, as the steps now say.

## [0.28.1] - 2026-12-24

### Changed

- Every page that shows a console screen or calls an engine route lists them, with the engine and console release the page was checked on.

### Fixed

- Creating an API key or a server key, setting a password and granting the super admin role ask for your own password or an authentication code, and the steps that do them say so.
- The plugin status and pool health answers are described as an admin gets them and as a super admin gets them, and a debug trace needs a super admin.
- SCIM group reads leave out members when the request asks, and the SCIM page lists the two answers a user change can now get.
- The debug routes table lists the goroutine settings a super admin can change.

## [0.28.0] - 2026-12-24

### Added

- Each tutorial lesson carries short clips of the steps it teaches, beside its stills. A clip plays muted, starts from a poster frame and has a caption that says what happens in it.

### Changed

- Every tutorial still was taken again on engine 0.69.2 and console 0.35.1, and its alt text describes the new image.
- The sign-in link lesson signs in the editor account lesson 16 adds. The account made at setup belongs to no tenant, so it signs in with its password.
- The restore step names the revision the console restored, config sync counts the content types it found unchanged, and the free role ceiling names the lessons that wrote each role's rules.

## [0.27.0] - 2026-12-23

### Added

- The API endpoint reference lists the builder's signed routes and agent routes, the profiling routes, the sign-in routes and the schedule check.
- The change-a-setting guide shows the Configuration page after a save, and the migration guide names the route that lists migration jobs.

### Changed

- Each page whose screen or route changed since engine 0.68.0 and console 0.34.0 was walked through again, in the console and through the API, on engine 0.69.2 and console 0.35.1.
- The SCIM and tenant steps ask for the confirmation console 0.35 shows, the password rules name the common-password refusal, and the plugins page says where a feature's settings address leads.
- The console screenshots were taken again on console 0.35.1, signed in as you@example.com, the account the pages name, and their alt text describes the new images. Where a new capture showed a state a page does not describe, the earlier image stays.

### Fixed

- The SCIM check sends its request to the Content API port.
- The upgrade lesson quotes the version line of the published 0.69.2 image.

## [0.26.1] - 2026-12-23

### Changed

- The pages that say which image to run, and the tabs that show which release a task was written for, name engine 0.69.2.
- The deploy pages for Docker, Docker Compose and Kubernetes carry an upgrade note for engine 0.69.2: it moves relay settings saved from the email feature's settings to the names the relay reads, and they apply after the next restart.

## [0.26.0] - 2026-12-23

### Changed

- The console pages for API keys, users, tenants, SCIM and builder connections show the confirmation console 0.35 asks for before it creates an API key or a server key, changes a SCIM connection, deletes a tenant, makes a super admin or sets another account's password, with each refusal it can show.
- Every API example that creates an API key, deletes a tenant, creates a SCIM connection or sets another account's password sends `current_password`, as engine 0.69 asks, so a copied command no longer answers `403`.
- The console's page finder is called Go to on every page that names it, and its screenshots show the new top bar.
- The schema builder and schema presets pages show that a preset can be pasted as well as chosen as a file.
- The tenant pages say the engine removes a deleted tenant's stored files once the delete commits.
- The pages that said a task has no screen on console 0.34.0 were checked against console 0.35 and name it.
- The deploy pages for Docker, Docker Compose and Kubernetes carry an upgrade note for engine 0.69 and console 0.35.
- The rate limits page shows its refusals as the page describes them.

## [0.25.2] - 2026-12-23

### Changed

- The pages that say which image to run, and the tabs that show which release a task was written for, name console 0.35.1.

## [0.25.1] - 2026-12-23

### Changed

- The pages that say which image to run name engine 0.69.1 and console 0.35.0.

## [0.25.0] - 2026-12-23

### Added

- The flow templates page covers the `cdn-purge-delivery` template, which purges every cached delivery answer from Cloudflare with one purge, and the count of starter flows reads twenty-five.

### Changed

- The schema changes and schema presets pages quote each refusal of a content type or a preset as the full sentence the engine now answers with.
- The content type answers on the getting started, schema changes, content lifecycle and tenants pages show `format_version` after the version.
- The tabs that show which release a task was written for name engine 0.69.1 and console 0.35.0.

## [0.24.0] - 2026-12-22

### Added

- The database user guide shows the warnings engine 0.69.0 logs at start: one when the database user holds rights beyond its own database, and two on MySQL with tenancy on when the user cannot open tenant databases. Each names what it means and the grant that clears it.
- A page for managed PostgreSQL and MySQL on DigitalOcean, connected as a user made for the engine.

### Changed

- The database user guide no longer asks for MySQL server settings before the first start, because no feature needs them from engine 0.69.0.
- The pages that say which image to run name engine 0.69.0.

## [0.23.0] - 2026-12-22

### Added

- A LyEve Console section with a reference page for each area of the console. Each page names every screen, button and field, says who may use it and which license it needs, and shows the screen.
- Builder guides for connecting a site, putting it online, giving it a server key and using every builder screen.
- A tutorial of thirty lessons that follows one travel guide from the first start to production, with screenshots of its steps.
- A guide to users, roles and permissions, from creating an account to granting one content type.
- Pages for signing in from a command-line tool, answering privacy requests and reading content from a frontend.
- Upgrade notes for engine 0.68.0 and console 0.34.0 on the Compose, Docker and Kubernetes pages: the order, the audit key format production now refuses, the header limits, the optional retention settings and the migrations that take time on MySQL and SQL Server.
- The schema routes list the route that reads the entry counts of many content types in one call.

### Changed

- The feature pages cover every control of their screens, and show what an install without a license sees.
- The feature pages describe what engine 0.68.0 does: the AI dashboard's period, masked names in presence, the hourly recommendations recompute, the GraphQL socket limits, the idempotency memory budget, skipped job runs and the firewall's 30-day summary.
- The schema changes page gives the console steps to preview, save and rename a field of a content type that is already saved, and the first content type guide no longer sends readers to the API for the preview.
- A task with no screen in the console names console 0.34.0 as the release that lacks it.

## [0.22.1] - 2026-12-22

### Fixed

- The database user guide has a description short enough to show in full in a search result.

## [0.22.0] - 2026-12-22

### Added

- A new deploy page, Create a database user, says why the engine should not connect as the administrator a host creates. It lists the rights the engine needs on PostgreSQL, MySQL and SQL Server, gives the SQL that creates such a user on each, and shows the query that checks what a user holds.
- The page also lists the MySQL server settings to check before the first start, and the repair when a start ran with the wrong one.
- New database pages for Aiven, a free managed Postgres that does not sleep, and for Azure SQL, a free SQL Server database.
- The deploy overview lists the rights each database needs, and the hosts that cannot run LyEve with the reason: CockroachDB, Nile and Prisma Postgres.
- The production checklist asks for a database user with rights on its own database only.

### Changed

- The Supabase and Neon pages create a user for the engine before they copy the connection string.
- The Railway, Render and Fly pages tell you to connect as that user, and the Render page says how long its free Postgres lasts.
- The console and API tabs name engine 0.68.0 and console 0.34.0.
- The secret scan lists five sample values that the pages show as known, so the history scan passes.

## [0.21.0] - 2026-12-20

### Added

- The start pages show the setup, sign-in and first-steps screens, and the feature, guide and how-to pages show the screens they describe, taken from the current console.
- A page that sends a request shows the answer the engine returns and says where each value in the request comes from.
- Long tasks are split into named steps, with sections for the cases a reader meets, such as a refused request, a value past a ceiling or a key to replace.

### Changed

- Every page is written in shorter sentences. Across the 134 pages, the median reading grade falls from 6.2 to 5.4, and sentences over 30 words fall from 333 to 7.
- The documentation describes console 0.33.1, the 0.33.0 console built on Node 26.15.1, which fixes a critical flaw in JSON parsing. The deploy guides pin `0.33.1`, and each upgrade section says a console on 0.33.0 moves by its image tag alone.

### Fixed

- Every page was rechecked step by step against a running instance of the current release. The steps, labels, messages and answers that differed are corrected on the start, deploy, scaling, feature, guide, how-to, builder, reference, integration, SDK and trust pages.
- The README and the contributing guide give the fork, branch and pull request steps in full, show what the commit check refuses, and name the releases the pages describe.

## [0.20.2] - 2026-12-18

### Fixed

- The tenant quotas walk-through sets a grace period of 0 in the console and API steps, so the tenant is blocked at the first request over its limit, as the page shows. A new quota saved without a grace period gets 24 hours, and the page says so.
- The tenant quotas walk-through names the console's confirmation for a new tenant as it reads, and names console 0.33.0 as the release whose quota form cannot lift a block.
- The tenant quotas page shows the status answer for a tenant with no quota.

## [0.20.1] - 2026-12-17

### Fixed

- The localization page shows how to open a content type to the public resolve route in the console beside the API call. It says the rule takes a super admin in a signed-in session, and that a rule on `*` opens every content type.
- The quick start states the five minutes a cold run takes, names the console's address, waits for a healthy engine with Compose's own wait, and lists what the console path needs.
- The flow guides name the inspector fields the way the flow editor labels them, and quote the sentence the editor shows when a license does not cover a node.

## [0.20.0] - 2026-12-16

### Added

- The documentation describes engine 0.67.0 and console 0.33.0.
- The upgrade notes for Docker, Docker Compose and Kubernetes have a section for engine 0.67.0 and console 0.33.0. Upgrade the engine first. Switch public flows off caller credentials before the upgrade. Flow answers keep the engine's security headers and redirect only to the host they were called at or a host their trigger lists. Testing or publishing a flow that reaches credentials needs an admin session, and `FLOW_EXPRESSION_MEMORY_BYTES` sets the memory flow expressions share.
- A builder page describes the assistant drafting sites, pages, sections and theme changes, and an outside agent building a site as drafts through the builder's agent operations or over MCP.
- The flow guide describes drafting a flow in the console's assistant panel.
- The entry list guide describes search, the status filter, field filters, sort, columns and saved views.

### Changed

- The flow definition reference describes the headers a flow answer keeps, `redirect_hosts`, `require_timestamp` and the expression memory limits. The custom API guide's redirect example lists its host.
- The content guides describe relation writes, the schema limits, **Draft and publish** under **Table settings**, and the API address on a new entry.
- The console pages describe What's new, the user form, the license wording, quota grace and the media upload limit.
- The roles guide no longer names editor as the role of a user created without one.
- The source code page points questions and suggestions at GitHub Discussions and keeps the issue trackers for bugs.
- The deploy guides pin `0.67.0` and `0.33.0`.

## [0.19.0] - 2026-12-14

### Added

- The documentation describes console 0.31.0 beside engine 0.66.0.
- The upgrade notes for Docker, Docker Compose and Kubernetes have a section for console 0.31.0. It runs in front of engine 0.66.0 and adds no setting. Keep the console's engine address on a proxy inside your network. A proxy that sets `X-Frame-Options: DENY`, or a `Content-Security-Policy` with `frame-ancestors 'none'`, on every console response leaves the email template preview empty. A style element a proxy writes into console pages no longer applies, and a webhook saved with a before event never fired, so give it the matching after event.
- The content editing guide says a relation field searches its whole content type as you type, and what a failed search shows.
- The console page says what sign out shows when the engine cannot end the session.

### Changed

- The Kubernetes guide runs a small proxy in the cluster for the console's calls to the engine, because current console releases cannot use the console's own public address for setup or sign-in.
- The webhooks page lists only the `after_` events the console offers.
- The deploy guides pin console `0.31.0`.

## [0.18.0] - 2026-12-14

### Added

- The documentation describes engine 0.66.0 and console 0.30.0.
- The upgrade notes for Docker, Docker Compose and Kubernetes carry engine 0.66.0 and keep console 0.30.0. The engine is built with Go 1.27.5, which fixes six standard library advisories. A configured read replica now serves the reads that tolerate lag, every database query adds a span while tracing is on, the Redis rate limit start line is logged at Info, and builder presets add sample entries.
- The builder's sites page says when a preset makes the content types its lists read and fills them with published sample entries, that anyone can read those entries through delivery, and what happens when the tenant already has a type of that name.

### Changed

- The read replica section names the dashboard's entry counts and last change times among the reads sent to the replica, no longer names the content type list, and says a replica connection closes after an hour or five idle minutes.
- The tracing section says a trace holds a span for each database query, with the first 80 characters of its statement and none of its values.
- The builder's entry list section says a list over a type with a position field shows its entries by position.
- The guides list the viewer role beside editor, admin and super admin, call a content type a content type, and name the New content type button and the template lock badge as the console shows them.
- The flow import dialog's slug field is described.
- The deploy guides pin `0.66.0` and `0.30.0`.

## [0.17.0] - 2026-12-10

### Added

- The documentation describes engine 0.65.0 and console 0.30.0.
- The upgrade notes for Docker, Docker Compose and Kubernetes carry engine 0.65.0 and console 0.30.0: upgrade the engine first, remove `RATE_LIMIT_PER_TENANT`, and expect the first start to index every content entry. A tenant's own rate limit now replaces the global one, and the shared Redis limit refills at the configured rate.
- The rate limiting page has a section on sharing the limits across replicas with `RATE_LIMIT_BACKEND=redis`, and says the tenant limit answer carries `engine_global`, the `RATE_LIMIT_RPS` limit that applies while a tenant has none.
- The PII masking page names `PII_MASK_BUFFER_BYTES`, with its 8 MiB default and its 1 MiB to 64 MiB bounds, and says an answer larger than the buffer is masked as it streams and never sent unmasked.
- The data export page names `DATA_EXPORT_SHARE_LINKS`, off by default.

### Changed

- The rate limiting page says a tenant's own limit replaces `RATE_LIMIT_RPS` and the install-wide global limit, never above `RATE_LIMIT_RPS` and `RATE_LIMIT_BURST`, and that turning on the global limit leaves a tenant's own limit as it was. The configuration reference, the hardening guide and the security controls page say the same.
- Only a GET to the health probes skips the per-address limit, and the pages no longer name HEAD.
- The console's tenant limit page is described as stating the engine limit a tenant runs on without one, which is also the most its own limit can be.
- The trusted devices page says the sign-in guard counts every spelling of one email address as one account, counts a body over 64 KiB on the address, and covers four sign-in routes. MFA verification, email links and passkey sign-in are not counted.
- The content page says the console's entry list filters by field, searches and sorts once it names a content type, and reads up to 50 entries of one type by id in one request.
- The content editing guide says a relation field lists the first 50 entries of the related collection and takes the ID of any other entry.
- The data export page says a finished job's download goes through the signed-in download route on every storage backend, and each download is recorded in the audit log.
- The deploy guides pin `0.65.0` and `0.30.0`.

## [0.16.1] - 2026-12-09

### Changed

- The sign-in, password reset and email link screenshots show the pages as a console with its default settings draws them, with no organization field, and their descriptions no longer name the field.
- The console page says the organization field appears only when the console runs with `SIGN_IN_ORGANIZATION=true`.

## [0.16.0] - 2026-12-08

### Added

- The documentation describes engine 0.64.0 and console 0.29.1.
- The upgrade notes for Docker, Docker Compose and Kubernetes carry engine 0.64.0 and console 0.29.1: upgrade the engine first, and on MySQL stop every earlier engine before the first 0.64.0 engine starts, because the engine's own locks and the leader lock for scheduled jobs take new names. The first start puts back rich text that 0.55 to 0.62 rewrote.
- The rate limiting page has a table of the rate-limit headers and says that the limit nearest to refusing a request writes them, with the values a sign-in route answers.

### Changed

- The flows page points its trigger's rate-limit headers to the rate limiting page.
- The schema changes page says the answer of a read can be sent back as an update, and lists the refusal of a field a definition does not have.
- The trusted devices page says a blocked sign-in carries `Retry-After` and the rate-limit headers.
- The deploy guides pin `0.64.0` and `0.29.1`, and say the old console image name received every release through 0.29.1.

## [0.15.3] - 2026-12-07

### Changed

- Pages name the browser app LyEve Console and the paid unit a capability, as the rest of LyEve does. The section on the console's image is now "The console image", and every link to it follows. Upgrade notes still name the old image for installs that run it.

## [0.15.2] - 2026-12-04

### Changed

- The rate limiting page says the sign-in allowance of 5 attempts per address comes back one attempt every 3 minutes, all 5 after 15 minutes without one, and that a right password counts like a wrong one.

## [0.15.1] - 2026-12-04

### Changed

- The connect AI agents page gives the console 0.29.0 steps beside the API ones: turn the MCP server on, create the agent's key, choose the roles that may connect, and disconnect or allow an agent.
- The data model page says an image in an html rich text value whose address is neither `https` nor a file of the media library keeps only its alt text.

## [0.15.0] - 2026-12-03

### Added

- The documentation describes engine 0.63.2 and admin console 0.29.0.
- The upgrade notes for Docker, Docker Compose and Kubernetes carry engine 0.63.2 and console 0.29.0: go straight to 0.63.2 from 0.62, and create a site's server key and turn on MCP from the console.

### Changed

- The event replay, slow query, first content type and custom API pages quote the console 0.29.0 labels for the error filter, the statement search, the relation target and the stale content type warning.
- The builder forms page creates a site's server key in the console, and the data model page says how a rich text value with no tags is read.
- The deploy guides say the old console image name received every release through 0.29.0.
- The access rules screenshot shows the console 0.29.0 permissions page, with the admin role allowed by default.

## [0.14.0] - 2026-12-01

### Added

- The documentation describes engine 0.63.0 and admin console 0.28.0.
- A runtime settings page shows the CPU threads, memory limit, GC target and database pool the engine runs with, and how a license changes them on every replica.
- A new page shows how to connect an outside AI agent to the engine over the Model Context Protocol, and the AI page describes the free AI tier.
- The builder page explains class names in the builder and in a site's code, and how a site reads refused form posts with its server key.
- The flow reference adds the Fill fields with AI node.

### Changed

- The upgrade notes for Docker, Docker Compose and Kubernetes carry the 0.63.0 changes.
- The API reference documents search and status filters on the admin lists, list filter operators and sort.
- The data model page gives the content type save rules for names and field hints, rich text formats and cleaning, and the populate bounds.
- The GraphQL and gRPC pages describe relation fields, the status filter and the key a to-many relation reads.
- The schema presets page documents the preset import and the caps on saved presets.
- The access rules page describes the admin default on content types.
- The email page describes the template defaults and what a text block keeps.

## [0.13.0] - 2026-11-19

### Changed

- Thirteen page titles name what a reader searches for. Nine lead with their task, such as Install LyEve and Deploy on Kubernetes, and four name their subject: Object storage, Multi-tenancy, TypeScript SDK and Offline license verification. No address changed.
- Every page description opens with a sentence of 120 characters or fewer, which the share card shows, and stays within 155 characters. The installation page names PostgreSQL, MySQL and SQL Server, and the flow templates page no longer counts the templates.
- The contributing guide gives the description rule.

## [0.12.4] - 2026-11-19

### Changed

- The builder publishing, audit log, object storage and security controls pages have shorter descriptions, which fit a search result without being cut. Every page description now fits in 155 characters.

## [0.12.3] - 2026-11-19

### Changed

- The API keys and content delivery feature pages have shorter descriptions, which fit a search result without being cut.
- Five feature pages use the console's current wording: a capability an install lacks is not available on this engine, the SMTP switch is Implicit TLS, and the console asks before it replays a real event.
- The access rules page says where a rule binds an admin, and its screenshot shows the current permissions screen.
- Every page that lists the databases names PostgreSQL 15 to 18, and the installation and deployment pages ask for MySQL 8.0.14 or later.

### Fixed

- The deployment pages say where a new install on PostgreSQL 18 mounts its data volume, and that an existing install keeps its path.
- The content lifecycle page no longer describes a schedule conflict check that never reports a conflict.

## [0.12.2] - 2026-11-15

### Changed

- Pages that mean one content type say content type rather than schema, and the API keys section is now Hold a key to one content type or one endpoint.

### Fixed

- The SCIM page shows how to link a connection to a SAML provider in the console, whose New connection form has a SAML provider field.
- The SAML page describes the console's Start from picker with the Okta, Azure AD and OneLogin templates.
- The settings guide lists every setting with its default, and says a value saved for a setting read at start applies at the next restart. It names the settings the console cannot save.
- The email page names the Implicit TLS switch, which starts off, and its screenshot shows the current form.
- The data protection and PII masking pages name legal holds and the content activity log among the answers a super admin reads in full.
- The data export page says an export stored in S3 downloads through the instance.
- The media page lists the 409, 422 and 503 answers an upload can get from storage.
- The migration guide gives the 400 for a missing content type, the 64 MiB limit of a SQL dump import and the default field mapping.
- The schema page explains the If-None-Match and If-Match headers and their 412 answers, and the getting started note says a stale schema save is refused.
- The tenants page accepts a budget amount sent as a JSON number and names the fields a new cost entry needs.
- The usage page lists every tenant and shows the requests_used count.
- The migration and usage pages name console 0.28.0 where a task is API only.
- The firewall page says a PUT changes only the settings it sends, and what max_violation_body_length keeps.
- The gRPC page names the proto files by their paths and describes their Struct fields.
- The flows pages say a flow the setup account publishes runs past its content nodes.
- The access rules, API keys, request limits, data export, editorial review and webhooks pages, and the guides that use those screens, quote the console's content type labels, such as Every content type, Chosen content types and Target content type.
- The OAuth sign-in page says a new provider starts disabled, in the console and when made from a template with the API.
- The installation and deploy guides say what the engine sets on MySQL itself: the utf8mb4_unicode_ci collation on a new database, and parseTime=true in the URL.

## [0.12.1] - 2026-11-11

### Changed

- The Docker Compose, Docker and Kubernetes guides run engine 0.62.0 and console 0.28.0, and each has an upgrade section for them: the builder that starts on every install and has to be named in a `LYEVE_PLUGINS` list, the assistant where the license includes `ai`, the OpenAPI document every signed-in role may read, one scheduler thread under a CPU limit of one core, a memory limit before a garbage collector target above 1000, and the Go 1.27.4 fix. The 0.61.0 notes stay for an install that moves straight from 0.60.2.
- The old console image name, `ghcr.io/lyeve-labs/lyeve-admin`, is stated as receiving every release through 0.28.0.

## [0.12.0] - 2026-11-11

### Added

- A LyEve Builder section: what the builder is and where it keeps sites and pages, connecting it and approving a builder connection, sites, pages, sections, versions and the theme, publishing and rebuilding a static site, listing content entries and giving each entry a page, and taking form posts into a content type or a flow. The free tier keeps 2 sites per tenant, 10 pages in each and 20 in all, and `builder-pro` lifts all three.
- A Builder feature page and an AI assistant feature page. The assistant page covers what the panel in the console's header needs, what it runs and what it asks you to review first, filling a form, the No AI mark, the tenant's switch, the builder's Assistant tab and the streaming route.
- A public content delivery page: marking a content type for it, what is served, the URL grammar with the `fields` parameter, the cache headers, a CDN in front and purging it with a webhook.

### Changed

- The AI page names the Assistant switch, the `engine_assistant` prompt and transcript kind, the `plugin_assistant` transcript kind and the assistant route. The API reference says that `/api/admin/openapi.json` answers every signed-in role with the operations that role may call.
- The console and API tabs name engine 0.62.0 and console 0.28.0.
- The Docker Compose, Docker and Kubernetes guides run engine 0.61.0 and console 0.27.0, with an upgrade section for them.
- The content pages describe the `fields` parameter and entries without `schema_name`, the data model describes the integer and decimal field types, and the gRPC page describes the read options on List and Get.
- The logs page shows the actor and the route on a request line. The configuration reference describes the memory and CPU overrides, and request profiling lists the goroutine leak profile.

### Fixed

- The quickstart says the setup token is written to standard error, not the log.
- The Kubernetes upgrade to engine 0.58.0 sets the console Deployment to the name and release of that era.

## [0.11.0] - 2026-11-06

### Changed

- The Docker Compose, Docker and Kubernetes guides run engine 0.60.2 and console 0.26.0, and each has an upgrade section for them: the settings the engine refuses at boot, the renamed console signing key, the address header a console behind an https proxy needs, the network list for a self-hosted log sink, the console's new image name and the stricter check of SAML answers in 0.60.2. Engine 0.60.0 and 0.60.1 never published an image, so the guides go straight to 0.60.2.
- Every example and reference row names the console signing key by its new name, `LYEVE_CONSOLE_KEY`.
- The configuration reference lists the new boot refusals, and the latency and goroutine debug routes are marked as super admin only.

## [0.10.4] - 2026-11-06

### Changed

- Seven pages link the blog guide that walks through the same task: webhooks, adding a webhook, bulk import, migrating existing content, Docker Compose, installation and the supported databases.

### Fixed

- The caching page says a publish or an unpublish clears the same cached answers as any other content update. It said they were left until they expired.

## [0.10.3] - 2026-11-04

### Changed

- The eight diagrams drawn for the dark theme fill their background and their boxes with the softer navy the site's cards and panels now use, navy with 2% of a dark blue mixed in instead of 5%. The light theme is unchanged.

## [0.10.2] - 2026-11-04

### Changed

- The eight diagrams drawn for the dark theme fill their background and their boxes with the navy the site's cards and panels now use, instead of gray, so each diagram matches the page around it. The light theme is unchanged.

## [0.10.1] - 2026-11-04

### Changed

- The eight diagrams drawn for the dark theme fill their background and their boxes with the dark gray the site's cards and panels now use, instead of navy, so each diagram matches the page around it. The light theme is unchanged.

## [0.10.0] - 2026-11-04

### Added

- An overview of LyEve Console: what it does, how to sign in, how its sidebar is arranged and what each role can do there. The introduction presents the docs by product.
- Upgrade sections for engine 0.58.0 with console 0.24.0, and for console 0.25.0, in the Docker, Docker Compose and Kubernetes guides. Console 0.25.0 runs from `ghcr.io/lyeve-labs/lyeve-console`, and `ghcr.io/lyeve-labs/lyeve-admin` receives the same releases until console 0.26.0.
- The console's switch for the organization field on the sign-in page, `SIGN_IN_ORGANIZATION`.

### Changed

- The pages call the browser app LyEve Console, and every console section uses the same heading. No page moves.
- The deploy guides pin engine 0.58.0 and console 0.25.0 and name the lyeve-console repository and image. An earlier upgrade command keeps the object names it had.
- Every statement of what the console or the engine does not do yet was checked again against console 0.25.0 and engine 0.58.0. gRPC reflection lists and describes each service, an event stream with no `Origin` is served unless the browser's `Sec-Fetch-Site` header says it came from another site, a `body` search snippet holds text only, and a slow statement with placeholders is explained as a generic plan in a read-only transaction, so nothing runs it.
- The console's field labels, headings, confirmations and empty states are quoted in the console's current words.
- The setup token is printed on standard error.
- The upgrade to engine 0.58.0 asks you to check your mail relay, because with implicit TLS off a send to a relay that offers no STARTTLS fails, and your quota grace periods, because a tenant past a hard limit is blocked only once its grace period has passed.

## [0.9.0] - 2026-11-01

### Added

- Analytics describes a person's own data export in full: the sections a tenant offers, the roles that may export, the proof a super admin can require before an export, the emailed code, the once an hour limit and every refusal. It also lists the erasures that did not finish and how a super admin runs one again.
- Data protection describes the erasure answers (`200`, `207` and `503` with `complete`, `failed` and `errors`), the account locked at the start and anonymized last, the uploaded files an erasure deletes, the addresses and tenants an erasure and an export reach, the rows kept for an address another account holds, the form submission erasure modes, the copies an erasure reaches, and the keyed `subject_ref` in log lines.

### Changed

- The console steps for a new user, tenant member and API key start from the viewer role, and the API example for a new user names its roles, which the engine requires.
- The security controls page lists the account changes, sign-ins and tenant changes the audit log records from engine v0.57.0.
- The webhook guide shows the flat payload a console save sends, and the flow templates say which value carries an entry's publication status.
- Pending migrations open a confirmation dialog in the console, PII masking rules save in the console, profiler exports and audit exports download from the console, and the AI provider priority hint matches the engine's order.
- The sign-in and second-factor lockouts count each attempt before it is checked, and a correct answer gives back only its own attempt.
- Every other statement about what console v0.22.0 or engine v0.56.0 does or lacks was checked against the new releases and names console v0.23.0 or engine v0.57.0.

## [0.8.0] - 2026-11-01

### Added

- The deploy pages carry an upgrade section for engine v0.57.0 and console v0.23.0. On MySQL and SQL Server it says to stop every engine while the first start rebuilds the accounts table, how long that took on a test host, and how to recover a start stopped halfway. It covers the index builds on content tables, the Kubernetes startup probe, the new content event shape, the API changes clients see, the form submissions an erasure deletes, short flow secrets and public search lists.
- The API endpoints page describes the content change stream at `/api/v1/content/{schema}/stream`.
- The schema changes page says how to abandon a content type rename that stopped partway, and lists the rich text repairs a field change starts.
- Backup and restore says how to follow an export, import or restore with `X-Operation-Id`.

### Changed

- The console and API tabs name engine v0.57.0 and console v0.23.0, and the deploy pages pin both images.
- The webhook and message broker pages show the one content event shape: an entry saved in the console carries its fields at the top level of `data` and its status under `_status`, as a Content API write does. They say how a receiver or filter written for the older nested shape reads it. Events carry their time and the instance that raised them from engine v0.57.0.
- A public search matches every field of the listed content types, and the search pages say to list only types whose fields may all be public.
- `published_at` and the content history actions are described as the engine records them for console, Admin API, Content API and release publishes.
- A running engine exchanges its license key again when its token is within seven days of expiry, and keeps an expired token through the seven days of grace.
- Password reset holds the new password to the install's password policy, and the admin token grant for webhook writes names the dead-letter actions it opens.
- A directory never adopts, disables or deletes an account that holds `admin` or `super_admin`.
- Error tracking names the 8,192 character limit on `stack_trace`, the JWKS page names every key file state that falls back to HMAC, and the import plan says when it answers `unchanged`.

## [0.7.1] - 2026-10-31

### Changed

- The deploy pages pin engine v0.56.1, and the console and API tabs name it. The Kubernetes page's 0.55.0 upgrade notes send the reader to the newest upgrade section, so every command there starts the newest release.
- The content lifecycle page's description fits in a search result.

## [0.7.0] - 2026-10-26

### Added

- The content history page is new. Since engine v0.56.0, history is off on a fresh install, each content type turns it on, and it is kept by age and by count. The page covers the settings in the admin console and with the API, the server defaults, retention, legal holds and the activity log of who changed which entry, with the source each write records.
- The configuration page lists the five variables that set content history and the activity log for every tenant.

### Changed

- Every page that names a release names engine v0.56.0 and admin console v0.22.0, and the console and API tabs carry those releases.
- The deploy pages pin the new releases and probe the console at `/readyz`, which answers 503 while the console cannot reach the engine. Before the first start of 0.56.0, they say to back up, choose where content history runs, name the tenant an event prune means and finish second-factor sign-ins in API clients.
- The Kubernetes upgrade to 0.56.0 scales the engine to zero before the new release starts, as the 0.55.0 upgrade does, so plan a short outage.
- The pages that said every save is kept now say revisions are kept when history is on for the content type. A legal hold matches a UUID in either letter case.
- The Content API's token route challenges an account with a second factor the way the console's sign-in does, and a passkey can finish the challenge. A sign-in whose second-factor check cannot be read answers 503 with `AUTH_MFA_STORE_ERROR` and issues no session.
- A refresh token traded again within ten seconds answers the same new token once and then 409, instead of ending the session.
- An event prune with no `tenant_id` prunes the caller's own tenant, and every tenant only with `all_tenants`. A replay of every tenant takes the same flag, and a tenant admin's replay and prune reach only their own tenant.
- Request capture keeps a successful request's response body only when a capture rule chose the request. A diff says in `body_compared` whether it compared the response bodies.
- Reading an OAuth provider template without a base URL answers 409, and the public sign-in steps answer 503, where both answered 500.
- Subject export and erasure answer 422 for an identifier that is not an email address, an account id or an IP address.
- Saving a feature's settings answers 422 for a key its schema does not declare.
- `PROFILER_NO_HEAP_EXPORT` also refuses the heap and allocs profiles under the standard pprof URLs, and an allowed export there is logged with the account that took it.
- The migrate command takes `--table` to mark a migration applied in a feature that ships one version in two migration sets.

### Fixed

- The email pages said email ignores `LYEVE_OUTBOUND_ALLOW_CGNAT`. With it set, an SMTP relay or API provider host in 100.64.0.0/10 is accepted without an `SMTP_ALLOWED_PRIVATE_NETWORKS` entry.

## [0.6.2] - 2026-10-24

### Fixed

- The tenants page and the localization page each create a content type no other page creates, `ticket` and `news`. Their old names, `note` and `article`, are also created by the schema changes page and the blog's Strapi migration guide. A reader who followed both pages met a refused rename or a list where the tenants page promised a 404, or lost an imported definition.

## [0.6.1] - 2026-10-24

### Changed

- The source code page limits the admin console's MIT entry to its public source, and names the plugin license agreement on lyeve.com as the terms for license verification, for the visual flow and schema editors and for any other LyEve code in the images whose source is not public. The license file the admin image ships for the editors is described as a summary of that agreement.

## [0.6.0] - 2026-10-23

### Added

- Every page that shows a task offers two ways to follow it: in the admin console or with the engine's API. The site shows them as two tabs labeled with the releases the steps describe, admin console v0.21.0 and engine v0.55.0, and a task only one of them can do says which. Every step on both paths was run against those releases, the licensed parts on a licensed install.
- `versions.json` at the root names the engine and console releases the pages describe, and the contributing guide says how to write a task with both paths.
- The AI page shows how to suggest alt text for an image, from the media drawer or with the API.
- The paid parts of free pages offer the console steps beside the API calls too, run on a licensed install: among them a review stage that needs two approvals, a provider for any HTTP mail API, tenant captcha settings, and a webhook's retries and dead letters.

### Changed

- The deploy and configuration pages say that a restart ends every session once its access token expires, unless `CACHE_DRIVER=redis` and `REDIS_URL` point at a Redis. A volume that keeps the signing key is not enough on its own.
- The realtime page no longer offers a browser example for server-sent events, which the engine refuses from the instance's own address. A browser uses the WebSocket, and a server uses the event stream.
- The CI gate in the guide to schema and flows as code signs in from stored secrets, because the plan route takes no API key and a session token lasts 15 minutes.

### Fixed

- The search page says a snippet is HTML with its text escaped and each match in mark tags, and every other field of a hit is plain text.
- The data export page says to keep names and email addresses out of an export's S3 key, which outlives an erasure.
- Getting started: setup asks for the password twice, the console does not fill in a content type's machine name, and only the API turns on drafts and publishing.
- An MFA code cannot be used twice at sign-in, the example password meets the default policy, and a new sign-in provider starts with Enabled on in the console.
- The custom API guide publishes its flow from a tenant account, because the first administrator belongs to no tenant and its flow stopped at the first content read.
- The download of an export sent to S3, the tenant the quota lists show, the units of the quota form and how public search types are chosen are corrected.
- A SAML sign-in through a form post completes, a directory sending the SCIM media type is accepted, a streamed audit entry can take about 30 seconds, and the audit log example filters on an action that is recorded.
- The security controls page names the events the audit trail records on engine v0.55.0 and the account and sign-in events it does not.
- Deleting a tenant removes its media records and leaves the stored files in the storage backend. A capability name cannot be withheld from a tenant, and a move between tenants needs the content types in place first.
- A tenant with no API key reads its usage, a legal hold keeps an audit prune from removing the entries it covers, and the object storage page names the headers a direct upload must send.
- Saved firewall settings survive a restart, the firewall skips the `sql` field of a backup validate or import, and two content types that refer to each other import in one apply.
- Slow query analysis lists requests with no tenant and shows the statements with the highest average time since the statistics were last reset, and installing the PostgreSQL extension needs a restart.
- The AI settings sit under Settings > Configuration, the common gRPC command line client cannot call the content services, a NATS server without TLS needs `NATS_TLS=false`, and on engine v0.55.0 a broker message carries the zero time.
- The event replay prune names the tenant, because a super admin's prune that names none clears every tenant's events.
- The two-factor page no longer says a passkey can finish a password sign-in. A password sign-in asks for an authenticator code, so an account whose only factor is a passkey cannot sign in to the console, and the page says to add an authenticator app first.
- A webhook update replaces the whole webhook, so a field left out is cleared, and a retry policy set with the API wins over the webhook's own retry numbers.
- On a review stage that needs several approvals, only an assignee may approve.
- The console's New user form keeps editor ticked beside any role you tick, so the pages that create an account with another role say to untick it.

## [0.5.0] - 2026-10-20

### Added

- Eight pages carry a diagram beside the text it explains: how the quickstart stack routes requests, which API a caller uses, how an entry moves between draft, published and archived, how a flow runs, what happens to a webhook delivery, how a request picks its tenant, what replicas share, and how a service verifies a token. Each one follows the site's light or dark theme and says where a step needs a license.

### Fixed

- The tenants page said an `X-Tenant-ID` header from anyone but a super admin is ignored. An admin token that names another tenant is refused with a 403.
- The webhooks page gives the 30 seconds a retry or a replay has to answer, and says that replaying or dismissing a dead letter needs `webhook-pro`.
- The scaling page names the response cache, says that a job saved on another replica reaches the schedule within about a second only with replication, and says that broker delivery is at least once.
- The token validation page said a service stops accepting tokens signed with the old key as soon as the key is rotated. A service keeps accepting such a token until it expires or the service fetches the key set again.

## [0.4.0] - 2026-10-20

### Added

- The pages describe engine 0.55.0 and console 0.21.0: draft and access rules on every content transport, proof before a second factor is added or removed, accounts a tenant's identity provider creates and how long they may sign in without it, audit chain checks with scheduled retention, backup schedules, webhook retries, caching, and the outbound address guard with the setting that opens the shared address space to outbound requests.
- The command reference covers `lyeve migrate mark-applied`.
- A super admin with no tenant picked can search, tail and measure the logs, and the pages say where a super admin's read of personal data is filed and that subject export and erasure audit entries go under no tenant.
- Request capture replay goes only to the engine's own API or admin listener and does not follow redirects, so credentials reach no other host. A super admin's replay of a capture that belongs to no tenant answers 422.
- The feature pages list the new refusals and limits: bulk import into another tenant when the database pool holds fewer than four connections, a storage key with a `.` segment, a probe that names a header twice or sends the mask, `$env` in a flow expression, a closed region as the default, and a SCIM deprovision action other than disable or delete. They also cover flow datasource secret updates and secret headers, the MFA verify 409, the limit of 32 GraphQL subscriptions, the object key each audit retention archive is written under, the pricing link on a free ceiling refusal, and that an update never changes an entry's status.

### Changed

- The deployment guides pin engine 0.55.0 and console 0.21.0 and upgrade the engine first, because console 0.21.0 needs engine 0.55.0 or later. The Compose and Kubernetes steps start the engine and wait for it before they move the console, and the upgrade notes list the changes API clients see and the new error alerts.
- The Kubernetes guide routes with the Gateway API instead of an Ingress controller that Kubernetes retired in March 2026. It names what the routing layer must provide: a request body limit of at least 68 MiB, a read timeout long enough for a large backup import, and one console replica unless the gateway keeps each browser on one replica.
- The Kubernetes guide runs one console replica, because two replicas with no session affinity sign users out when both renew the same session at once. Cookie affinity at the gateway allows more.

### Fixed

- The security page called the reason for a second factor reset optional. The reset requires one.
- The configuration reference, the media settings and the tenant backup guide said the general body limits apply to every route. A route that sets its own limit keeps it, so bulk import accepts close to 68 MiB and tenant backup import up to 500 MiB, and a chunked request is cut off at the same size as any other.
- The content lifecycle errors table lists the 404 answers for scheduling an entry that does not exist.
- The PII masking page names its one exception: SCIM provisioning answers are left as written, so an identity provider reads back the people it provisioned, and those reads are not in the access log.
- The message broker status table says what the connected field means for each backend. For Kafka it says whether a broker answered within two seconds, and NATS and RabbitMQ keep the old meaning.

## [0.3.3] - 2026-10-15

### Fixed

- Links to the pricing, contact and plugin license pages named each address without its trailing slash, so every one went through a permanent redirect. They now name the address the site serves.
- The flow catalog reference page showed a second top-level heading under its title. It is now a section heading.
- The analytics, API keys, data protection and security controls pages carried descriptions longer than a search result shows. They are shorter and keep the same facts.

## [0.3.2] - 2026-10-14

### Added

- The Docker deployment page describes release candidates: the image tag each one carries, that a candidate never moves the latest or minor tag, how to run one, and that a database which ran a candidate cannot go back to an earlier release.

### Fixed

- The installation and deployment pages gave a MySQL connection URL that starts the engine but fails the first setup request. The URL now carries `parseTime=true`, and a new section says the database needs the `utf8mb4_unicode_ci` collation, which a stock MySQL server or container does not give it.
- The pages said any MySQL from version 8 works. They now name the tested versions, 8.0 and 8.4, and say that MySQL 9 is not supported yet.

## [0.3.1] - 2026-10-12

### Fixed

- The roles and permissions guide said access rules do not apply to API keys. A key is judged by the roles it carries, so a key with no role reads no content, and the guide says so. The troubleshooting table names the 403 a key with no role meets, and how to fix it.

### Changed

- Page titles are written in sentence case, so the sidebar, the page headings and the search results read the same way as the rest of the site. "Your First Content Type" is now "Your first content type", and an ampersand in a title is now "and".

## [0.3.0] - 2026-10-12

### Added

- The API key pages describe scopes that hold a key to one content type or one endpoint, the route that lists every scope an instance offers, and hourly and daily request limits beside the monthly one.
- The backup guide says how archives are encrypted with AWS KMS, where the credentials come from, and which permissions the key needs.

### Fixed

- The API key pages said a key's list of content types was not enforced. A key is refused every content type outside its list, and the pages now say so and warn that GraphQL does not honor the list yet.
- The free hosting guides tell the host's start apart from the engine's in a cold start, and name the log line that measures the engine's share.
- The data export page says an S3 export lands under the tenant's own prefix, and lists the answer for a key that tries to leave it.
- The bulk import page states each size limit and the answer it gives.
- The source code page put content types, entries, draft and publish and revisions under the MIT engine. They come from free features that ship as commercial software, and the page now lists them there.
- The deploy overview said the admin console's source is not published. It is public, and the console runs as its own service on any host that runs containers.

## [0.2.0] - 2026-10-11

### Added

- Every feature page with a screen in the admin console says where it is, what it shows and how to use it there, with a screenshot.

### Fixed

- The API key pages said access rules and a key's list of content types do not limit a key. A key's roles go through the same access rules as a person's, field masks included, and a key is refused every content type outside its list. The walkthrough now gives its key a role with a read rule first.

## [0.1.0] - 2026-10-11

### Added

- The LyEve documentation, published at lyeve.com/docs: getting started, the concepts, a usage
  guide for every feature, how-to recipes, integrations, the client libraries, deployment and
  scaling, the reference and the trust pages.
- A `redirects` file that keeps every old documentation address answering.
- How to report a mistake with an issue, or fix it with a pull request into `dev`.
