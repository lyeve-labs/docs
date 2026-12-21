---
title: Tutorial
description: "Learn LyEve from the first start to production in thirty lessons, building a small travel guide on the engine and LyEve Console as you go."
sidebar:
  order: 0
verified:
  engine: v0.68.0
  console: v0.34.0
---

This tutorial walks LyEve Console and the engine routes behind it, in the order you meet them.
You build one small project as you go: a travel guide with trips and the stops along each one.
Each lesson starts where the last one ended, so read them in order the first time.

Every lesson was checked against engine v0.68.0 and LyEve Console 0.34.0. Its steps, labels and the
answers it quotes come from those releases.

A task you can do in both places shows two tabs. **Console** takes the steps in LyEve Console,
and **Engine API** takes the same steps with `curl`. Pick the one you want, and the choice
follows you from page to page. A task only one of them can do says which. Where a screen moves,
a short clip shows it.

Most of LyEve is free. A section that needs a license says so at its top. Where a screen looks
different without one, the lesson shows both. [Licensing and
tiers](../concepts/licensing-and-tiers.md) explains how a license is applied.

## Start

| Lesson | What you do |
|---|---|
| [1. Run the engine and the console](run-lyeve.md) | Start the engine, the console and PostgreSQL on your computer, create the first super admin and sign in |
| [2. Find your way and secure your account](find-your-way.md) | Read the dashboard, add an authenticator app, trust a device, approve a command-line sign-in and reset a password |

## Content

| Lesson | What you do |
|---|---|
| [3. Model your content](model-content.md) | Create the `trip` and `trip_stop` content types, preview the database change, link them and turn on drafts |
| [4. Write and publish](write-and-publish.md) | Write trips and stops, publish them, restore an earlier version and discuss an entry |
| [5. Media](media.md) | Upload a photo, describe and publish it, use it as a cover, crop it and choose where files are stored |
| [6. Reviews and releases](reviews-and-releases.md) | Send a trip through review and publish several entries together in a release |
| [7. Search](search.md) | Search the guide, see what readers search for, add synonyms and let visitors search trips |
| [8. Languages and activity](languages-and-activity.md) | Add a language, translate a trip and see who changed what |
| [9. Import, export and config sync](import-and-export.md) | Load trips from a CSV file, export the guide on a schedule and move its setup to another engine |

## Delivery

| Lesson | What you do |
|---|---|
| [10. API access and keys](api-access.md) | Give an app a token, a website an API key and a deploy script an admin token, then try a route in the API reference |
| [11. GraphQL, gRPC, streams and realtime](graphql-and-streams.md) | Query trips over GraphQL, check the gRPC listener and watch content events arrive on a stream |
| [12. Webhooks, events and email](webhooks-and-email.md) | Send trip changes to another service, take in payloads, replay events and send email |
| [13. Flows](flows.md) | Build an endpoint that lists trips on the flow canvas, test it, publish it and call it |
| [14. Experiments, analytics and recommendations](experiments-and-analytics.md) | Test two layouts of a trip page, read how the API is used, forward events and see recommendations |
| [15. Connected editors](connected-editors.md) | Turn the builder on, open trips to it and approve the browser that edits your pages |

## Access

| Lesson | What you do |
|---|---|
| [16. Users, roles and permissions](users-and-roles.md) | Create accounts, change roles and write a role that reads trips and nothing else |
| [17. Sign-in, SSO and provisioning](sign-in-and-sso.md) | Check the security controls, add OpenID Connect and SAML sign-in, provision accounts with SCIM and set the captcha |
| [18. Privacy, compliance and the audit log](privacy-and-audit.md) | Export or erase one person's data, mask personal data, place a tenant in a region and read the audit log |

## Operations

| Lesson | What you do |
|---|---|
| [19. Jobs and features](jobs-and-features.md) | Call an address on a schedule, get told when it fails and see which features run |
| [20. Rate limits](rate-limits.md) | Change the global limit, limit the trip routes, block an address and see what was refused |
| [21. AI](ai.md) | Connect a model provider, set a prompt, summarize a trip, read its transcript and let an agent read your trips |
| [22. Tenants and costs](tenants-and-costs.md) | Give a partner agency a tenant, choose what it may use, set a quota and track what it costs |
| [23. Logs, errors and alerts](logs-and-errors.md) | Find a request in the log, follow the live log, triage a failure and choose where alerts go |
| [24. Performance](performance.md) | Find the slowest endpoints, capture a flame graph, check the heap and cache public reads |
| [25. Captures, synthetic checks and telemetry](captures-and-telemetry.md) | Replay captured requests, check the site on a schedule and send metrics to a collector |
| [26. Customize the console](customize-the-console.md) | Change a setting, apply a license and give a tenant's console its own name, menu, dashboard and pages |

## The engine

| Lesson | What you do |
|---|---|
| [27. Configure and deploy the engine](configure-and-deploy.md) | Pick a host and a database, set what the engine needs to start and run both images on a server |
| [28. Back up, upgrade and scale](backup-and-upgrade.md) | Back up and test a restore, export one tenant, upgrade in the right order and add replicas |
| [29. The CLI and the SDK](cli-and-sdk.md) | Run the commands the server binary answers, then read trips from TypeScript or any language over HTTP |
| [30. Run it in production](production.md) | Work through the checklist, harden the instance, point the probes and watch it |

## Next

Start with [1. Run the engine and the console](run-lyeve.md). To look up a feature rather than
learn the product in order, go to [Features](../features/index.md).
