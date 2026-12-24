---
title: "19. Jobs and features"
description: "Call an address on a schedule, get told when the job fails, and see which features run on your engine and what each one serves."
sidebar:
  order: 19
covers:
  console:
    - "/admin/jobs"
    - "/admin/plugins"
    - "/admin/plugins/[name]"
  api:
    - "POST /api/admin/cron/jobs"
    - "POST /api/admin/cron/jobs/{id}/trigger"
    - "GET /api/admin/jobs"
    - "GET /api/admin/plugins/status"
    - "GET /api/admin/plugins/running"
verified:
  engine: v0.69.2
  console: v0.35.1
---

Some work has to happen on a clock, such as rebuilding the trip pages of your site every
night. In this lesson you schedule that call and get told when it fails. Then you look at
which features run on your engine. That is where you find out why a screen from an earlier
lesson is locked.

Sign in as a super admin. The API steps need the session token from
[lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15 minutes, so sign in again
when a call answers `401`.

## Call an address every night

> **Included free** on every install, with email alerts for a failing job. Slack, Discord,
> PagerDuty and webhook alerts need a license with the `alerts-pro` feature.

Only a super admin sees **Scheduled jobs** in the menu.

<div class="paths">
<div data-path="console">

1. Open **Operations** > **Scheduled jobs** and choose **New job**.
2. Enter `rebuild-trip-pages` in **Name** and what it does in **Description**.
3. Enter `0 2 * * *` in **Cron schedule**, which runs at 02:00 every day.
4. Enter your site's rebuild address in **Endpoint URL**, and `{"scope": "trip"}` in
   **JSON payload (optional)**.
5. Keep **Enabled** on.
6. Under **Failure alerts**, enter your address in **Email** and `3` in
   **Alert after this many failures in a row**.
7. Choose **Create**.

The drawer closes, and the job shows in the list as **Enabled**, with **Never** under
**Last run**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/cron/jobs \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "rebuild-trip-pages",
        "description": "Rebuilds the trip pages of the site",
        "schedule": "0 2 * * *",
        "endpoint": "https://build.example.com/hooks/rebuild",
        "payload": {"scope": "trip"},
        "alerts": {"email": ["you@example.com"], "failure_threshold": 3}
      }'
```

The answer is `201` with the job, and `"enabled": true`. Copy its `id` into `JOB_ID`.

</div>
</div>

![Opening New job, entering the schedule and the endpoint, setting an email alert and creating the job.](./media/jobs-and-features-new-job.mp4)

A name is unique in your tenant, so a second job named `rebuild-trip-pages` answers `409`. A
schedule that is not a cron expression answers `422`, such as
`invalid cron expression: expected exactly 5 fields`.

Each run sends a POST with the payload to the endpoint. The engine refuses to call a private
or loopback address, such as `localhost`, so that run fails. Use an address the engine reaches
over the internet.

The list shows each job's **Name**, **Schedule**, **Endpoint**, **Status** and **Last run**.
**Search jobs** finds a job by its name, description, schedule or endpoint. **All**, **Enabled** and
**Disabled** narrow the list by status. Both cover every job, not only the page on screen.

The pencil on a row opens **Edit rebuild-trip-pages**, and **Save** keeps the change.
Where PII masking runs, **Email** opens with each address shown as `[redacted-email]`.
Type the addresses again before you choose **Save**, or the save is refused with
`invalid alert channels`. The
trash can asks **Delete rebuild-trip-pages?** first. Deleting stops its schedule and deletes
its run history.

An HTTPS webhook alert gets a signing secret when you save the job. **Alert signing secret**
shows it once, so copy it to the receiver before you choose **Close**.

Without `alerts-pro`, the Slack, Discord, HTTPS webhook and PagerDuty fields still take a
value, but **Create** or **Save** is refused with a notice that your license does not include
it. A channel you set while you held the license keeps sending.

## Run a job now

This is an API task. The console has no button to run a job outside its schedule.

```bash
curl -X POST http://localhost:3001/api/admin/cron/jobs/$JOB_ID/trigger \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `202` with `{"message":"job triggered"}`. Once the run finishes, **Last run**
shows its time, with a green mark for a run that worked and a red one for a run that failed.
The run history holds the details:

```bash
curl http://localhost:3001/api/admin/cron/jobs/$JOB_ID/history \
  -H "Authorization: Bearer $TOKEN"
```

Each run carries its `status` (`ok` or `error`), the `status_code` the endpoint answered and
an `error_message` when it failed. With the example address, the run fails with `"status":
"error"`, `"status_code": 0` and a message that the name does not resolve.

![Scheduled jobs narrowed to rebuild-trip-pages: its schedule, its endpoint, Enabled, and a last run marked failed.](./images/jobs-and-features-jobs.png)

## See which features run

> **Included free** on every install.

Every screen in the console belongs to a feature. A feature that is not running for your
tenant shows a locked card or no screen at all. An admin and a super admin see **Plugins** in
the menu.

<div class="paths">
<div data-path="console">

1. Open **Operations** > **Plugins**. The line under the title counts the features running,
   and the list groups them by category.
2. Each row shows its state: **Running**, **Failed**, **Not included in your license**,
   **Not started** or **Not in this build**.
3. Narrow the list with **Search plugins**, the category list (**All categories**) and the
   state boxes.
4. On a feature your license lacks, **View the license** or
   **How to get a license that includes it** shows where to change that.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/plugins/status \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists every feature under `plugins`. Each one carries `compiled`, `entitled`,
`requested`, `active` and its `phase`, such as `running`, and a `reason` when it is off.
An admin's answer is narrower. It has no top-level `entitled` list, no feature carries its
`version` or the error it stopped with, and every `requested` reads `false`.
`GET /api/admin/plugins/running` answers any signed-in role. Its `plugins` lists the features
serving your tenant, and `withheld` lists the ones that run but are withheld from it.

</div>
</div>

When a feature is in this build and enabled but did not start, a notice at the top says so.
Its routes answer `404` until it starts. **Show them** narrows the list to those features.

![The Plugins page on a free install, with paid features marked Not included in your license.](./images/jobs-and-features-plugins-free.png)

![The Plugins page on a licensed install, with every feature running.](./images/jobs-and-features-plugins-licensed.png)

**Manage license**, at the top of the page, opens the license screen, which
[lesson 26](customize-the-console.md) covers.

## See what one feature serves

This is a console task. Over the API, the `routes` in each entry of the status answer list
the same routes.

1. On **Operations** > **Plugins**, open a feature, such as **Cron engine**, which runs the
   scheduled jobs.
2. The top lists its **Name**, **Category**, **State** and **Running since**.
3. **What it serves** lists each route with its **Method**, **Path** and
   **Who can call it**: **Anyone**, **Signed-in users**, **Admins** or **Super admins**.
4. For a super admin, **Requests** shows **Requests sampled**, **Average**, **Slowest** and
   **Allocated**. The figures come from the profiler's recent sample, across every tenant.
   **Open the profiler** opens the full figures.
5. **Settings**, for a super admin, opens the feature's settings in the engine configuration.

A feature that is not running shows **Not running** in place of its routes. **Plugins**, above
the title, takes you back to the list.

![The Cron engine page: Running since, and its routes with who can call each one.](./images/jobs-and-features-plugin-detail.png)

## Next

[20. Rate limits](rate-limits.md) caps how fast callers reach your engine. For depth, read
[Scheduled jobs](../features/scheduled-jobs.md), [Alerts](../features/alerts.md) and
[Licensing and tiers](../concepts/licensing-and-tiers.md#check-what-is-running).
