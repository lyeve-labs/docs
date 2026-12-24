---
title: A/B testing
description: "Run A/B tests with weighted variants and record exposures and conversions from your app. Read per-variant results with significance."
sidebar:
  order: 1
covers:
  console: ["/admin/experiments"]
  api:
    - "DELETE /api/admin/ab/experiments/{id}"
    - "DELETE /api/admin/ab/experiments/{id}/metrics/{mid}"
    - "DELETE /api/admin/ab/experiments/{id}/variants/{vid}"
    - "GET /api/admin/ab/experiments"
    - "GET /api/admin/ab/experiments/{id}"
    - "GET /api/admin/ab/experiments/{id}/metrics"
    - "GET /api/admin/ab/experiments/{id}/results"
    - "GET /api/admin/ab/experiments/{id}/variants"
    - "POST /api/admin/ab/experiments"
    - "POST /api/admin/ab/experiments/{id}/metrics"
    - "POST /api/admin/ab/experiments/{id}/pause"
    - "POST /api/admin/ab/experiments/{id}/resume"
    - "POST /api/admin/ab/experiments/{id}/start"
    - "POST /api/admin/ab/experiments/{id}/stop"
    - "POST /api/admin/ab/experiments/{id}/variants"
    - "POST /api/v1/ab/convert"
    - "POST /api/v1/ab/expose"
    - "PUT /api/admin/ab/experiments/{id}"
    - "PUT /api/admin/ab/experiments/{id}/variants/{vid}"
verified:
  engine: v0.69.2
  console: v0.35.2
---

> **Requires** a license with the `ab-testing` feature. See [pricing](https://lyeve.com/pricing/).

An experiment splits your signed-in users between variants and measures which one converts
better. Your app asks LyEve which variant a user sees, shows it, and reports when the user does
the thing you measure. The results give each variant's conversion rate and a p-value against
the control. An experiment can also stop on its own once a winner is clear.

:::tip[Best for]
- **Testing a call to action.** Show half your users a green sign-up button and measure which
  color gets more sign-ups.
- **Comparing two layouts or headlines.** Keep each version's settings in the variant's
  `config` and let your front end render from it.
- **Trying a price or an offer.** Record revenue as the metric and compare the variants.
- **Rolling out with a safety net.** Start a change on a small share of traffic, watch the
  results, and pause it if it does worse.
:::

:::note[Use something else when]
- You want readers to see entries chosen from their own activity.
  [Recommendations](recommendations.md) builds similar, trending and personal lists.
:::

## How it works

| Part | What it is |
|---|---|
| Experiment | The test, with a status, a significance threshold and a minimum sample size. |
| Variant | One version, with a share of traffic, a `config` your app reads, and at most one marked as the control. |
| Control | The variant every other variant is compared against. Without one, no result is significant. |
| Metric | The event you count, such as `signup`. Results use the experiment's first metric. |
| Exposure | A user shown a variant. The same user always gets the same variant of an experiment. |
| Conversion | A user who did the metric's event after their exposure. |

Assignment is keyed on the user id in the caller's token, never on anything in the request
body. Each share of traffic is above 0 and at most 100, and the shares together cannot
exceed 100. A total below 100 does not hold anyone out. The remainder goes to the variant
created last, as [the shares warning](#what-the-shares-warning-means) explains.

## Try it

For the console steps, you are signed in to LyEve Console as an `admin` or `super_admin`.
For the API steps, you need a session token for such an account in `TOKEN`. The
[quickstart](../getting-started/quickstart.md) shows how to get one.

In steps 4 and 5 your app calls LyEve as the end user. In a real app that is the signed-in
user's own token. To try it here, the same `TOKEN` stands in for that user.

**1. Create the experiment.**

<div class="paths">
<div data-path="console">

Open **Delivery > Experiments** and choose **New experiment**. Enter `signup-button` in
**Name** and `500` in **Minimum exposures**. Turn on **Stop automatically once significant**,
and choose **Create**. The list shows the experiment with the status **Draft**. Open it from
there. The experiment's id is the last part of the page's address.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/ab/experiments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "signup-button", "min_sample_size": 500, "auto_stop_enabled": true}'
```

The answer is `201` with the experiment:

```json
{"id":"353b91ea","tenant_id":"default","name":"signup-button","status":"draft","traffic_split":null,"auto_stop_enabled":true,"significance_threshold":0.95,"min_sample_size":500,"created_at":"2026-12-21T10:35:23.619786521Z","updated_at":"2026-12-21T10:35:23.619786521Z"}
```

The ids in these answers are shortened to their first eight characters. Save the full `id`
in `EXP`, for example `EXP=353b91ea-f505-4fbb-ad59-ca323f54cf48`. The later steps use it.

</div>
</div>

**Confidence level** in the console is `significance_threshold` in the API. `0.95` means a
p-value below 0.05. **Minimum exposures** is `min_sample_size`: exposures across all variants
together.

**2. Add a control and a challenger.**

<div class="paths">
<div data-path="console">

On the experiment's page, choose **New variant**. Enter `control` in **Name**, `50` in **Share
of traffic, as a percentage** and `{"color":"blue"}` in **Config the application reads**.
**This is the control** is already on for the first variant, so leave it on and choose
**Create**. Add a second variant named `green` the same way, with `{"color":"green"}`. The
drawer fills in `50`, the share still free, and leaves **This is the control** off.
**What is different about it** is an optional note that the variants table shows under the
name.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/ab/experiments/$EXP/variants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "control", "traffic_percentage": 50, "is_control": true, "config": "{\"color\":\"blue\"}"}'

curl -X POST http://localhost:3001/api/admin/ab/experiments/$EXP/variants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "green", "traffic_percentage": 50, "config": "{\"color\":\"green\"}"}'
```

Each answers `201` with the variant. `config` is a string, so your app parses it itself:

```json
{"id":"b94bdac7","experiment_id":"353b91ea","name":"control","config":"{\"color\":\"blue\"}","traffic_percentage":50,"is_control":true,"created_at":"2026-12-21T10:35:31.574741239Z"}
```

</div>
</div>

**3. Add the metric and start the experiment.**

<div class="paths">
<div data-path="console">

Choose **New metric**. Enter `Signed up` in **Name** and `signup` in **Event name**. Keep
**conversion** as the **Type**, and choose **Create**. **What it means** is an optional note
the metrics table shows under the name. Then go back to **Experiments** and
choose **Start** on the experiment's row. Its status changes to **Running**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/ab/experiments/$EXP/metrics \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Signed up", "event_name": "signup", "metric_type": "conversion"}'

curl -X POST http://localhost:3001/api/admin/ab/experiments/$EXP/start \
  -H "Authorization: Bearer $TOKEN"
```

The metric answers `201`. The start answers `200` with the experiment, now
`"status": "running"` with a `start_at` time.

</div>
</div>

**4. From your app, ask which variant the user sees.** Exposures and conversions are API
only, because your app sends them with the user's own token:

```bash
curl -X POST http://localhost:3002/api/v1/ab/expose \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"experiment_id\": \"$EXP\"}"
```

The answer is `200`:

```json
{"exposure_id":"7e040877","is_control":false,"variant":"green","variant_id":"776a4fe7"}
```

`variant` is the name of the variant to show. Read its `config` from step 2 to render it.
Which variant a user gets depends on the user id and the experiment, so yours may be
`control`.
Asking again for the same user returns the same exposure and the same variant.

**5. When the user signs up, report it.** `event_name` is the metric's **Event name** from
step 3, spelled exactly. An event no metric of the experiment tracks answers `400` and counts
nothing. `value` is optional, a number such as the revenue of an order:

```bash
curl -X POST http://localhost:3002/api/v1/ab/convert \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"experiment_id\": \"$EXP\", \"event_name\": \"signup\"}"
```

The answer is `201` with the conversion:

```json
{"id":"6847819c","experiment_id":"353b91ea","variant_id":"776a4fe7","user_id":"447c1aec","metric_id":"40909c9e","value":0,"tenant_id":"default","converted_at":"2026-12-21T10:35:31.621117325Z"}
```

Reporting it again for the same user records nothing new. It answers `201` with the same
conversion.

**6. Read the results.**

<div class="paths">
<div data-path="console">

Open the experiment. **Results** opens with one sentence on what the numbers support so far,
such as **Not conclusive yet. The difference so far could be chance.** Below the
**Minimum exposures** you set, a second notice says how many exposures the experiment has
and that no result counts as significant until it reaches that number. **Exposures**,
**Variants** and **Metrics** count what the experiment holds.

The table lists each variant with how many users were **Exposed** and **Converted** and its
**Rate**. **Confidence** shows the variant's p-value against the control, such as
`p = 1.000`. It shows **Not calculated** until both the variant and the control have
exposures. Once a result is significant, the leading variant carries an **Ahead** badge.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/ab/experiments/$EXP/results \
  -H "Authorization: Bearer $TOKEN"
```

The answer is `200` with each variant's exposures and conversions. The next section shows it
and explains each field.

</div>
</div>

![The signup-button experiment's page after one exposure and one conversion: the Not conclusive yet notice, the notice that it has 1 of the 500 exposures it needs, and a results table with Exposed, Converted, Rate and Confidence for control and green.](images/features-ab-testing-results.png)

You see it worked when the variant your user was given shows `1` under **Exposed** and `1`
under **Converted**.

## Read the results

This is the answer after steps 1 to 5, where the one user was given `green` and converted.
The ids are shortened:

```json
{
  "experiment_id": "353b91ea",
  "status": "running",
  "variants": [
    {"variant_id": "b94bdac7", "variant_name": "control", "is_control": true,
     "sample_size": 0, "conversions": 0, "conversion_rate": 0},
    {"variant_id": "776a4fe7", "variant_name": "green", "is_control": false,
     "sample_size": 1, "conversions": 1, "conversion_rate": 1}
  ],
  "significant": false,
  "sample_sizes": {"776a4fe7": 1, "b94bdac7": 0}
}
```

- `sample_size` counts the users exposed to the variant, and `conversions` those who converted.
  `conversion_rate` is the second divided by the first.
- `p_value` is two-tailed against the control. The control's own is `1`. A variant has none
  until both it and the control have exposures, so neither variant has one here.
- A result is `significant` once the exposures across all variants reach `min_sample_size` and
  every challenger's p-value clears the threshold.
- `winner` names the variant with the highest conversion rate, which can be the control. It
  appears only once the result is significant, so it is absent above.
- `sample_sizes` repeats each variant's exposures, keyed by variant id.
- Results count the experiment's first metric, the oldest one. Until the experiment has a
  metric, `variants` is empty.

## Run an experiment

A new experiment starts as `draft`. **Delivery > Experiments** lists every experiment with
its status and the exposures it needs. Type in **Name or description** to keep the
experiments whose name or description contains the text.

![The Experiments page with five experiments: signup-button and two others running, one paused and one still a draft. Each row shows the question it tests, the exposures it needs and the moves its status allows.](images/ab-testing.png)

In the console, each row offers the moves its status allows:

- A draft has **Start**.
- A running experiment has **Pause** and **Stop**.
- A paused one has **Resume** and **Stop**.

**Stop** asks to confirm, because a stopped experiment cannot start again. Over the API, move
it with the routes below:

| Route | Moves it to | From |
|---|---|---|
| `.../start` or `.../resume` | `running` | `draft` or `paused` |
| `.../pause` | `paused` | `running` |
| `.../stop` | `stopped` | `running` or `paused` |

A running experiment with auto-stop on moves to `completed` the first time its results are
read and found significant. Opening the experiment in the console reads them too. `stopped`
and `completed` are final. Any other move, including one to the status the experiment already
has, answers `409`, such as `experiment cannot be stopped from its current status`.

Users can be exposed only while the experiment is `running`. A conversion is still recorded
while it is paused or stopped, for a user exposed earlier.

These settings go on create or update:

| Field | Meaning | Default |
|-------|---------|---------|
| `name` | Required. | |
| `description` | Free text. The console calls it **What it is testing**. | empty |
| `significance_threshold` | The confidence level a result needs, between 0 and 1. `0.95` means a p-value below 0.05. The console accepts 0.5 to 0.999. | `0.95` |
| `min_sample_size` | Exposures, across all variants together, before a result can be significant. At least 1. | `1000`, and `100` in the console's form |
| `auto_stop_enabled` | Complete the experiment once its results are significant. | `false` |

Metric types are `conversion`, `count`, `revenue` and `custom`.

## Change or copy an experiment

Each row on **Delivery > Experiments** has three icon buttons. **Edit** and **Duplicate**
show only while the experiment is not stopped or completed.

- **Edit signup-button** opens the same fields as **New experiment**. Change them and choose
  **Save**. The status, the variants and the results stay as they are.
- **Duplicate signup-button** opens **New experiment** filled from that experiment. The name
  ends in `(copy)`, such as `signup-button (copy)`, and **Stop automatically once
  significant** starts off. Choose **Create** to save the copy as a new draft. Its variants, metrics and results are not
  copied, so add them on the copy's page.
- **Delete signup-button** asks to confirm. It deletes the experiment with its variants,
  metrics, exposures and conversions.

Duplicate is a console action only. Over the API, edit an experiment with a `PUT` that
carries only the fields to change. A field left out keeps its value:

```bash
curl -X PUT http://localhost:3001/api/admin/ab/experiments/$EXP \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"description": "Does a green sign-up button get more sign-ups than the blue one?"}'
```

The answer is `200` with the experiment. It is still `"status": "running"`, with the new
`description` and the same `min_sample_size` of `500`. The API accepts an edit in any
status, a stopped or completed experiment included.

## Remove a variant or a metric

On the experiment's page, each row of **Variants** and **Metrics** has a remove button, such
as **Remove green**. It asks to confirm and then deletes the row. Over the API, send `DELETE`
to the variant's or the metric's route.

Removing a variant also deletes the exposures and conversions recorded for it, although the
confirmation says they are kept. The variant drops out of **Results**, and **Exposures**
falls by the users it held. A user who was in it is given one of the remaining variants the
next time your app asks. To end a test without losing its numbers, stop the experiment
instead.

Removing a metric deletes the conversions recorded for it. Results always count the oldest
metric left. So removing the first metric moves **Results** to the next one, and removing
the last one empties the results table.

That is how PostgreSQL and MySQL behave. On SQL Server, removing a variant that has
exposures is refused, so the variant and its numbers stay. Removing a metric there keeps its
conversions stored, but **Results** no longer counts them.

## What the shares warning means

The engine refuses a variant that would take the shares above 100. A total below 100 is
allowed, and then **Variants** shows a warning such as **The shares add up to 50%, not 100%.
Traffic is still split, but not in the proportions written here.** It appears after removing
a variant, or when the shares were entered short.

Traffic still reaches every user. The users past the written shares all go to the variant
created last. With `control` at 50 and `green` at 30, `green` receives half the traffic,
not 30 percent. To clear the warning, add a variant or change the shares so they come
to 100. The console has no edit for a variant. Over the API, a `PUT` on the variant
replaces it, so send its `name`, `description`, `traffic_percentage`, `config` and
`is_control` together.

## Settings

A/B testing has no settings of its own. If you set `LYEVE_PLUGINS` to choose which features
start, include `ab-testing` in it. See [licensing and tiers](../concepts/licensing-and-tiers.md).

## Routes

The admin routes take an `admin` of the tenant with a signed-in session, on the Admin API.
The two client routes take any signed-in user, on the Content API.
An [admin token](../how-to/admin-tokens.md) cannot call either.

<details>
<summary>Experiments, variants, metrics and results</summary>

| Method | Path | Purpose |
|--------|------|---------|
| `GET` | `/api/admin/ab/experiments` | List experiments (`limit` default 50, max 500, `offset`), as `{"data", "total_count", "limit", "offset"}`. `q` keeps the experiments whose name or description contains it, without regard to case, and one over 200 characters answers `400`. |
| `POST` | `/api/admin/ab/experiments` | Create an experiment. |
| `GET` | `/api/admin/ab/experiments/{id}` | Get an experiment. |
| `PUT` | `/api/admin/ab/experiments/{id}` | Update an experiment. |
| `DELETE` | `/api/admin/ab/experiments/{id}` | Delete an experiment. |
| `POST` | `/api/admin/ab/experiments/{id}/start` | Move to `running`. |
| `POST` | `/api/admin/ab/experiments/{id}/pause` | Move to `paused`. |
| `POST` | `/api/admin/ab/experiments/{id}/resume` | Move to `running`. |
| `POST` | `/api/admin/ab/experiments/{id}/stop` | Move to `stopped`. |
| `GET` | `/api/admin/ab/experiments/{id}/variants` | List variants. |
| `POST` | `/api/admin/ab/experiments/{id}/variants` | Create a variant. |
| `PUT` | `/api/admin/ab/experiments/{id}/variants/{vid}` | Update a variant. |
| `DELETE` | `/api/admin/ab/experiments/{id}/variants/{vid}` | Delete a variant. |
| `GET` | `/api/admin/ab/experiments/{id}/metrics` | List metrics. |
| `POST` | `/api/admin/ab/experiments/{id}/metrics` | Create a metric. |
| `DELETE` | `/api/admin/ab/experiments/{id}/metrics/{mid}` | Delete a metric. |
| `GET` | `/api/admin/ab/experiments/{id}/results` | Per-variant results and significance. |
| `POST` | `/api/v1/ab/expose` | Assign the caller a variant and record the exposure. |
| `POST` | `/api/v1/ab/convert` | Record a metric event for an exposed caller. |

</details>

## Limits and errors

Each user can call `expose` and `convert` 10 times a second, with bursts of 20. Past that the
answer is `429` with a `Retry-After` header and
`{"error": "rate limit exceeded", "message": "too many requests, slow down"}`.

Without a license that carries `ab-testing`, the routes answer `404`. A license that lapses
while the instance runs makes them answer `402` `payment_required`.

Every other error carries its message in `error`, such as
`{"code": "conflict", "error": "experiment is not running"}`.

<details>
<summary>Every error these routes return</summary>

| Status | Message | Cause |
|--------|---------|-------|
| `400` | `name is required`, `variant name is required`, `metric name is required` | A required name is missing. |
| `400` | `invalid JSON` | The body cannot be read. |
| `400` | `invalid experiment_id` | `experiment_id` on `expose` or `convert` is not a UUID. |
| `400` | `traffic_percentage must be between 0 and 100` | A share of 0 or less, or above 100. |
| `400` | `traffic_percentage total would exceed 100% for this experiment` | The variants would add up to more than 100. |
| `400` | `invalid metric_type` | Not one of the four metric types. |
| `400` | `experiment_id is required`, `event_name is required` | Missing field on `expose` or `convert`, or a metric without `event_name`. |
| `400` | `no metric found for event "<name>"` | `convert` named an event no metric of the experiment tracks. |
| `400` | `q is longer than 200 characters` | The list search is too long. |
| `400` | `{"error": "...", "fields": [...]}` | A setting out of range, such as `significance_threshold` above 1. |
| `401` | `authentication required` | `expose` or `convert` called without a user token. |
| `402` | `payment_required` | The license lapsed while the instance ran. |
| `404` | `experiment not found`, `failed to update experiment`, `failed to compute results` | Wrong id on an admin route, or an experiment of another tenant. |
| `404` | `variant not found`, `metric not found` | Wrong variant or metric id. |
| `404` | `failed to assign variant` | Wrong experiment id on `expose`. |
| `409` | `experiment already has a control variant` | A second control was added. |
| `409` | `experiment is not running` | `expose` on a draft, paused, stopped or completed experiment. |
| `409` | `user not exposed to experiment` | `convert` before `expose` for that user. |
| `409` | `experiment cannot be started from its current status`, and the same with `stopped`, `paused` or `resumed` | The move is not allowed from the current status. |
| `409` | `experiment status changed concurrently, retry the request` | Another request changed the status at the same moment. Retry. |

</details>

Exposures and conversions are stored per user id. They are removed with the tenant when it is
deleted. A privacy erasure request replaces the user's id in them, so the counts stay and the
person is no longer named.

## Related

- [Recommendations](recommendations.md): entries picked from each reader's activity.
- [Analytics](analytics.md): views and visitors.
