---
title: "14. Experiments, analytics and recommendations"
description: "Test two layouts of a trip page, read how the API is used, send tracked events to an analytics service, and see what readers are recommended."
sidebar:
  order: 14
covers:
  console:
    - "/admin/experiments"
    - "/admin/experiments/[id]"
    - "/admin/analytics"
    - "/admin/analytics-destinations"
    - "/admin/settings/recommendations"
  api:
    - "POST /api/admin/ab/experiments"
    - "POST /api/admin/ab/experiments/{id}/variants"
    - "POST /api/admin/ab/experiments/{id}/metrics"
    - "POST /api/admin/ab/experiments/{id}/start"
    - "POST /api/v1/ab/expose"
    - "POST /api/v1/ab/convert"
    - "GET /api/admin/ab/experiments/{id}/results"
    - "GET /api/admin/apianalytics/metrics/summary"
    - "POST /api/admin/analytics/providers"
    - "POST /api/v1/recommendations/behavior"
    - "POST /api/admin/recommendations/refresh"
verified:
  engine: v0.69.2
  console: v0.35.1
---

In this lesson you split the readers of a trip page between two layouts. Then you see which
layout leads more of them to save a trip. After that you read how your API is used, forward
events to an analytics service, and look at what readers are recommended.

You need the published trips from [lesson 4](write-and-publish.md). The API steps need the
session token from [lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15
minutes, so sign in again when a call answers `401`.

## Create an experiment on a trip page

> **Requires** a license with the `ab-testing` feature.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **Experiments** and choose **New experiment**.
2. Enter `trip-page-layout` in **Name**. In **What it is testing**, write the question it
   answers, such as "Does a map-first trip page lead more readers to save a trip?"
3. Keep `0.95` in **Confidence level**. Enter `500` in **Minimum exposures**, which starts
   at `100`.
4. Turn on **Stop automatically once significant**. It starts off.
5. Choose **Create**. The list shows `trip-page-layout` as **Draft**, with a **Start** button
   on its row.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/ab/experiments \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "trip-page-layout", "min_sample_size": 500, "auto_stop_enabled": true}'
```

The answer is `201`. It carries `"status": "draft"` and `"significance_threshold": 0.95`.
Save its `id` as `EXP`.

</div>
</div>

**Confidence level** is how sure a result has to be before it counts. `0.95` means a p-value
below 0.05. **Minimum exposures** counts readers across all variants. Below it, no result
counts as significant.

On an install without the feature, **Experiments** shows a card titled **Experiments** that
says it is not included in your license.

![The Experiments page on a free install, with the Experiments card that says Not included in your license.](./images/experiments-and-analytics-experiments-free.png)

## Add the layouts and what counts as a win

Each layout is a variant. The metric names the event your application sends when a reader
saves a trip.

<div class="paths">
<div data-path="console">

1. In the list, choose `trip-page-layout` to open its page.
2. Choose **New variant**. Enter `map-first` in **Name** and `50` in
   **Share of traffic, as a percentage**. Enter `{"layout":"map"}` in
   **Config the application reads**.
3. Leave **This is the control** on. The first variant starts as the control. Choose
   **Create**. The page warns that the shares add up to 50%, not 100%.
4. Choose **New variant** again. Enter `photos-first` in **Name** and `{"layout":"photos"}`
   in **Config the application reads**. The share starts at the `50` still free, and
   **This is the control** starts off. Choose **Create**. The warning goes away.
5. Choose **New metric**. Enter `Saved a trip` in **Name** and `trip_saved` in
   **Event name**. Keep **conversion** as the **Type**, and choose **Create**.
6. Choose **Experiments** above the title to go back to the list. Choose **Start** on the
   row. Its status turns to **Running**, and the row offers **Pause** and **Stop**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/ab/experiments/$EXP/variants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "map-first", "traffic_percentage": 50, "is_control": true, "config": "{\"layout\":\"map\"}"}'

curl -X POST http://localhost:3001/api/admin/ab/experiments/$EXP/variants \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "photos-first", "traffic_percentage": 50, "config": "{\"layout\":\"photos\"}"}'

curl -X POST http://localhost:3001/api/admin/ab/experiments/$EXP/metrics \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "Saved a trip", "event_name": "trip_saved", "metric_type": "conversion"}'

curl -X POST http://localhost:3001/api/admin/ab/experiments/$EXP/start \
  -H "Authorization: Bearer $TOKEN"
```

Each variant and the metric answer `201`. The start answers `200` with
`"status": "running"`.

</div>
</div>

![Adding the two variants and the metric on the experiment page, then starting it from the list.](./media/experiments-and-analytics-variants.mp4)

![The Experiments page searched for trip-page-layout, which is running and needs 500 exposures.](./images/experiments-and-analytics-experiments-licensed.png)

## Show a layout and count a conversion

Your trip page does this with the reader's own token, so it is API only. Ask which layout
this reader sees:

```bash
curl -X POST http://localhost:3002/api/v1/ab/expose \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"experiment_id\": \"$EXP\"}"
```

The answer names the `variant`, such as `"variant": "photos-first"`, and says whether it is
the control. Your page draws that layout. A reader who asks again gets the same variant and
the same `exposure_id`. A call with no token answers `401`.

When the reader saves a trip, report it:

```bash
curl -X POST http://localhost:3002/api/v1/ab/convert \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"experiment_id\": \"$EXP\", \"event_name\": \"trip_saved\"}"
```

The answer is `201` with the variant the conversion counts for. A reader converts once per
metric, so a second call counts nothing new.

The `event_name` has to match the metric's **Event name** exactly. Any other name answers
`400` with `no metric found for event "<name>"` and counts nothing. The console shows no error
for it, so check the answer in your application.

## Read the results

<div class="paths">
<div data-path="console">

Open the experiment. Under **Results**, a sentence gives the verdict, such as "Not conclusive
yet. The difference so far could be chance." The tiles count **Exposures**, **Variants** and
**Metrics**. The table lists each variant with how many readers were **Exposed** and
**Converted**, its **Rate** and its **Confidence**.

While the exposures are below **Minimum exposures**, a warning says how many the experiment
has and how many it needs. Until then, no result counts as significant, whatever the p-value
says.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/ab/experiments/$EXP/results \
  -H "Authorization: Bearer $TOKEN"
```

The answer lists each variant with its `sample_size`, `conversions` and `conversion_rate`.
`"significant": false` holds until the experiment reaches its minimum exposures.

</div>
</div>

![The trip-page-layout page after one reader saw map-first and saved a trip, with the verdict, the warning about too few exposures and the results table.](./images/experiments-and-analytics-results.png)

A stopped experiment cannot be started again, so the console asks before **Stop**. Pause it
instead if you mean to come back to it.

## Read how your API is used

> **Requires** a license with the `apianalytics` feature.

<div class="paths">
<div data-path="console">

Open **Insight** > **API analytics**. It always shows the last 24 hours of the Content API
and the Admin API.

| Part | What it shows |
|---|---|
| The top row | **Total requests**, **Server errors** and **Client errors** as shares, and the **P50 latency**, **P95 latency** and **P99 latency** |
| **Responses** | Requests split into 2xx, 4xx and 5xx, with how many endpoints served them |
| **Where the errors are** | Up to three busy paths that return errors, when there are any |
| **Top endpoints** | The twenty busiest paths, with requests, error rate, P95, max P99 and average size |
| **HTTP methods** and **Top user agents** | Requests grouped by method and by client |
| **Anomalies** | Hours whose volume, latency or error rate left the expected range |

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/apianalytics/metrics/summary \
  -H "Authorization: Bearer $TOKEN"
```

The answer counts `total_requests`, `total_2xx`, `total_4xx` and `total_5xx`. It also gives
the latencies in milliseconds, such as `avg_latency_p95_ms`.

</div>
</div>

![The API analytics page over the last 24 hours, with the totals, the responses bar and the top endpoints.](./images/experiments-and-analytics-api-analytics.png)

## Forward events to an analytics service

> **Included free** on every install, with the Google Analytics 4, Mixpanel, Plausible and
> Segment destinations. Retries, sending a delivery again, and the PostHog, Amplitude and
> Signed webhook destinations need a license with the `analytics-pro` feature.

<div class="paths">
<div data-path="console">

1. Open **Insight** > **Analytics destinations** and choose **New destination**.
2. Enter `trips-ga4` in **Name**. Keep **Google Analytics 4** as the **Type**.
3. Under **Settings**, fill in **Measurement id** and **API secret** from your Google
   Analytics property. **Endpoint** is optional.
4. Leave **On** on and choose **Create**.

**Destinations** lists `trips-ga4` as **Google Analytics 4**, **On**, with **One attempt**.
Saved settings are never shown again. Edit the destination to replace them.

**Deliveries owed** lists the events a destination refused, with the attempts, the next
attempt and the last error. **Send this delivery again** on a row retries that delivery now.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/analytics/providers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "trips-ga4", "type": "ga4", "enabled": true, "config": {"measurement_id": "G-XXXXXXX", "api_secret": "<secret>"}}'
```

The answer is `201`. Its `config` reads `{"redacted": true}`, because a secret is never
returned. A second destination named `trips-ga4` answers `409`.

</div>
</div>

![Opening New destination, picking Google Analytics 4, filling in its settings and creating it.](./media/experiments-and-analytics-destination.mp4)

Saving a destination needs `ENCRYPTION_KEY` on the engine, because its secrets are encrypted
at rest.

## See what readers are recommended

> **Requires** a license with the `recommendations` feature.

Your application records what each reader does with a trip. Recording is API only, because
it runs with the reader's own token. Put a trip's id in `TRIP`:

```bash
curl -X POST http://localhost:3002/api/v1/recommendations/behavior \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"content_id\": \"$TRIP\", \"action\": \"like\"}"
```

The answer is `201` with the recorded `action`. The `action` is `view`, `like`, `bookmark` or
`share`, and any other answers `400`. A call with no token answers `401`. An entry of a type
the reader may not read also answers `201`, but nothing is recorded for it.

The lists are not live. They change when the scores recompute, once a day on their own or
when a super admin recomputes them. Only a super admin can generate a feed for a named reader.

<div class="paths">
<div data-path="console">

1. Open **Settings** > **Recommendations** and choose **Recompute**. The page reports how long
   it took and what it computed, such as "Recomputed in 3.0 ms: 1 similarity pairs, 2
   trending items and 0 feeds."
2. **Trending now** lists the entries with the most activity this week, with their score
   and views.
3. Under **What one reader would see**, type an email in **Find a reader** and pick the
   account. **User id** fills in. Choose **Generate**. The list shows each entry with why it
   was picked and its score. With one reader, it says "No recommendations for this reader".

**The split** shows how many readers get the recommended feed and how many get a random
baseline. A reader joins a group the first time a request signed in as them asks for it.
Until then it says "No readers assigned yet". **Copy the calls** copies the four calls your
application makes.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/recommendations/refresh \
  -H "Authorization: Bearer $TOKEN"
```

The answer counts what it computed, such as
`{"similarity_pairs_computed":1,"trending_items_computed":2,"feeds_generated":0,"duration_ms":4}`.

</div>
</div>

![Recomputing, then generating one reader's feed from their email address.](./media/experiments-and-analytics-recommendations.mp4)

## Next

[15. Connected editors](connected-editors.md) connects the builder to your instance. For
depth, read [A/B testing](../features/ab-testing.md),
[API analytics](../features/api-analytics.md), [Analytics](../features/analytics.md) and
[Recommendations](../features/recommendations.md).
