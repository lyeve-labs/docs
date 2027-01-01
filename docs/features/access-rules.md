---
title: Access rules
description: Decide which role may create, read, update or delete each content type, flow and review. Hide fields a role should not read.
sidebar:
  order: 77
covers:
  console: ["/admin/settings/permissions"]
  api: ["DELETE /api/admin/permissions/{id}", "GET /api/admin/permissions", "GET /api/admin/permissions/limits", "POST /api/admin/permissions"]
verified:
  engine: v0.70.1
  console: v0.36.0
---

> **Included free** on every install, with rules for up to three roles. More roles need a license with the `rbac-pro` feature. See [pricing](https://lyeve.com/pricing/).

A role is a name an account or an API key carries, such as `editor`. An
access rule says what one role may do with one resource. It names the role,
the resource, the actions allowed, and the fields removed from what that role
reads.

Rules apply to people who sign in, in LyEve Console or with a session token.
They also apply to API keys, through the roles each key carries.
[Where rules apply](#where-rules-apply) lists the screens and routes that
follow them, and the two features that do not.

:::tip[Best for]
- **Editors who must not delete.** Give `editor` `read` and `update` on
  `articles` and nothing else.
- **Hiding a sensitive field.** A `support` role reads customer records without
  ever receiving `internal_notes`.
- **Locking one content type.** An empty rule on `payroll` shuts a role out of
  it while a `*` rule still opens everything else.
- **Who may publish a flow.** Let a role edit flows but keep `activate`, which
  publishes and runs them, for admins.
:::

:::note[Use something else when]
- You want to limit a program further than its roles. An
  [API key](api-keys.md) also carries scopes and a list of content types.
- You want to know what each role can do before any rule exists. See
  [roles and permissions](../guides/user/roles-and-permissions.md).
:::

## In the console

Open **Access > Permissions**. Only a super admin sees this page.

The table has one row per role. A badge beside the role says where it
stands:

- **Exempt** on `super_admin`, which no rule limits.
- **Allowed by default** on `admin` while no rule names it.
- **No rules** on a role that is denied everything.
- **1 rule**, **2 rules** and so on, counting the rules the role holds.

Expand a role to see its rules. **Every content type** is the `*` rule. Below
it comes one row per content type or flow the role has a rule for. A filled
dot marks an action the rule allows. **Field mask** lists the fields the role
does not read.

- **New role** adds a role. It starts with one rule on **Every content type**
  that allows nothing. The role counts toward the
  [role ceiling](#the-role-ceiling) at once. At the ceiling the page shows
  **3 of 3 roles** and hides **New role**.
- The plus button on a role's row adds a rule. The pencil edits a rule, and the
  trash button removes it. The rule form has a checkbox per action and a
  **Field mask** box for comma-separated field names.
- **Show resources with no rule** also lists the content types and flows a
  role has no rule for.

The **Resource** list offers content types and flows. A rule on a review is
written with the Engine API.

![Access > Permissions with a reader role whose rule on post allows Read and masks body, and a support role that reads every content type and also updates author.](images/access-rules.png)

## How it works

A rule is four fields:

```json
{
  "role": "editor",
  "schema_name": "articles",
  "actions": ["read", "update"],
  "field_mask": ["internal_notes"]
}
```

| Field | Meaning |
|---|---|
| `role` | The role the rule applies to. Required. |
| `schema_name` | The resource. Required. |
| `actions` | What the role may do: `create`, `read`, `update`, `delete`, and `activate` on flows and reviews. |
| `field_mask` | Fields removed from what this role reads. |

The resource is one of:

| Resource | Written as |
|---|---|
| One content type | Its machine name, such as `articles` |
| Every content type | `*` |
| Flows | `flows` for every flow in the tenant, or `flow:<slug>` for one |
| Reviews | `reviews` for every review definition, or `review:<slug>` for one |

On a flow, `activate` publishes, disables, rolls back, runs, tests and invokes
it. On a review, it moves an entry through the review. On a content type it is
refused with `422`.

### How rules combine

- **Specific beats general.** A rule for `articles` replaces the `*` rule for
  that content type. A rule for `flow:<slug>` replaces the `flows` rule for
  that flow. The `*` rule never applies to flows or reviews.
- **An empty action list denies.** A rule for `articles` with no actions blocks
  that role on articles, even when the `*` rule allows it everywhere else.
- **Field masks add up.** When a specific and a general rule both apply, both
  masks apply. A user holding two roles has every field hidden that either
  role hides.

Three answers are fixed:

- A super admin is allowed everything and reads every field.
- An admin is allowed every action on every content type, flow and review,
  and reads every field, until a rule names `admin` on that resource. A rule
  on `*` names `admin` on every content type. From then on the rule decides:
  only its actions are allowed, an empty rule denies, and its field mask
  applies.
- Any other role with no rule is refused.

The admin default hides no field and lifts none. A user holding `admin` and
`support` still has every field hidden that `support` hides.

A fresh install has no rules. Admins and super admins read and write every
content type. Every other role reads none until you write rules for it.

## Where rules apply

Each of these asks the rules about the caller's roles. Each leaves out the
fields the caller's masks hide.

- **The Content API**, over REST, GraphQL and gRPC.
- **The content screens in LyEve Console.** Only admins and super admins open
  them, so a rule that names `admin` is what limits them there. Each content
  route asks for its content type and action, and answers `403` when the rules
  refuse it. A hidden field is left out of entries, lists, revisions and the
  activity feed. A filter, a sort or a search on it answers `403`.
- **Search in the console.** Hits come only from content types the role may
  read. A search with text also leaves out a content type that hides any field
  from the role, because the index cannot tell which field a word matched.
- **Realtime events.** A stream leaves out events about a content type the
  caller may not read.
- **Data export.** An export that names a content type the role may not read
  is refused. One that names none exports the content types the role may
  read. A scheduled export runs as the account that saved it last, with that
  account's roles read again at each run.
- **Translations.** Each route asks about the entry's content type. The
  translation of a hidden field is neither served nor written.
- **Bulk import.** An import needs `create` on its content type, and `update`
  in upsert mode. A rollback needs `delete`. A mapped column or an upsert key
  on a hidden field is refused.
- **Trending recommendations.** The list holds only entries of content types
  the caller may read. It leaves out a title or slug the mask hides.
- **[Flows](flows.md).** A flow's content nodes and its content event triggers
  act as the account that published the flow, under that account's rules and
  field masks. Its roles are read when the run reaches them, so a publisher
  demoted since the publish grants less.

An API key with the `admin` or `super_admin` role answers to its role and not
to its scopes. It reaches every content type its role reaches, within the
key's own list of content types. See [API keys](api-keys.md).

Two features act on entries without asking the rules:

- **Webhooks.** A webhook sends the whole entry to its address, whatever the
  rules say about the content type or its fields. Only the webhook's own field
  lists trim what it sends, as
  [webhooks](webhooks.md#what-your-endpoint-receives) describes. Reading the
  delivery history and the dead letters does apply the reader's rules.
- **Reviews.** A review stage lets its required role move an entry through
  that stage, including the publish or unpublish the review makes. The caller
  needs no `update` rule on the entry's content type. It needs `activate` on
  the [review](editorial-review.md), and the stage's role to approve, reject
  or request changes.

Rules for the reserved role `@anonymous` decide what a visitor who is not
signed in may read. The public routes of [localization](localization.md) read
them, and so does a [public search](search.md#limit-what-a-public-search-matches)
whose rule takes its source from access rules. Such a rule:

- belongs to the tenant it was written in,
- takes a content type or `*`, and only the `read` action,
- cannot mask `title`, which a visitor always reads,
- may carry `row_condition`, a field name mapped to the values an entry must
  hold to be shown. It takes at most 8 fields and 20 values a field.

## Try it

This gives a `viewer` role the titles of the `post` content type from the
[quickstart](../getting-started/quickstart.md), with the body hidden. It then
creates an account that holds only that role. `viewer` has no rights of its
own on the engine, and it is one of the four roles the console's user form
offers. Sign in as a super admin first.

<div class="paths">
<div data-path="console">

1. Open **Access > Permissions**. If the page shows **3 of 3 roles**, the
   instance is at its [role ceiling](#the-role-ceiling) and takes no new role.
2. Choose **New role**. Enter `viewer` in **Role name** and choose **Create**.
   The `viewer` row appears with the badge **1 rule**. That rule is on
   **Every content type** and allows nothing.
3. Choose the plus button on the `viewer` row. The form
   **Rule for viewer on a new resource** opens.
4. In **Resource**, pick `post`. Under the actions, tick **Read**.
5. Enter `body` in **Field mask** and choose **Create**. The `viewer` row now
   says **2 rules**.

   ![A viewer role is created and given a rule that reads post with the body field masked.](./media/access-rules-field-mask.mp4)

6. Open **Access > Users** and choose **New user**. Enter
   `viewer@example.com` in **Email** and `Viewer-Account-2026` in
   **Password**.
7. Under **Roles**, **Viewer** is ticked already. Leave it as the only ticked
   role and choose **Create**. The account appears in the list with the role
   `viewer`.

</div>
<div data-path="api">

You need a super admin token in `TOKEN`. The quickstart shows how to get one.

1. Check how many roles may still hold rules:

   ```bash
   curl http://localhost:3001/api/admin/permissions/limits \
     -H "Authorization: Bearer $TOKEN"
   ```

   A fresh install without `rbac-pro` answers:

   ```json
   {"roles":{"limit":3,"current":0}}
   ```

   `limit` is the role ceiling, and `0` means no ceiling, as on a license with
   `rbac-pro`. `current` counts the roles that already hold a rule.

2. Write the rule:

   ```bash
   curl -X POST http://localhost:3001/api/admin/permissions \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"role": "viewer", "schema_name": "post", "actions": ["read"], "field_mask": ["body"]}'
   ```

   ```json
   {"id":"0caf2dfb-3127-4c1b-bfbc-40f350258cec","role":"viewer","schema_name":"post","actions":["read"],"field_mask":["body"],"created_at":"2026-12-18T08:54:33.174821Z","tenant_id":""}
   ```

   The answer is `200`. `id` names the rule for a later delete. An empty
   `tenant_id` means the rule applies in every tenant. Sending a rule for the
   same role and resource again replaces it.

3. Create an account that holds only the `viewer` role:

   ```bash
   curl -X POST http://localhost:3001/api/admin/users \
     -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"email": "viewer@example.com", "password": "Viewer-Account-2026", "roles": ["viewer"]}'
   ```

   The answer is `201` with the new user:

   ```json
   {"created_at":"2026-12-18T08:54:33.23003Z","disabled":false,"email":"viewer@example.com","id":"988de1fa-29b2-4ba2-8117-c8344909d203","roles":["viewer"],"tenant_id":"default","tenant_local":false}
   ```

</div>
</div>

Then read posts as that account. Reading content is a Content API call, so
both paths end here.

1. Sign in as the account:

   ```bash
   curl -X POST http://localhost:3001/api/admin/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email": "viewer@example.com", "password": "Viewer-Account-2026"}'
   ```

   The response carries the account's session token in `token`. It also
   carries `refresh_token`, `csrf_token` and the `user`.

2. Copy `token` into `VIEWER_TOKEN`, then read:

   ```bash
   curl http://localhost:3002/api/v1/content/post \
     -H "Authorization: Bearer $VIEWER_TOKEN"
   ```

   Every entry comes back with `title` and without `body`:

   ```json
   [{"id":"504b0a4a-27e0-4547-a72d-31607134fda2","data":{"title":"Hello, LyEve"},"created_at":"2026-12-17T14:47:21.577827Z","updated_at":"2026-12-17T14:47:21.577827Z"}]
   ```

A role that no rule names, other than `admin` and `super_admin`, gets `403`
with `permission denied` instead.

## Shut a role out of one content type

Write a rule for that content type with no actions. It overrides any `*` rule
for the same role.

<div class="paths">
<div data-path="console">

1. On **Access > Permissions**, choose the plus button on the role's row.
2. Pick the content type in **Resource** and leave every action clear. The
   form warns **This rule blocks** the role, and says the role is denied every
   action on that content type.
3. Choose **Create**.

</div>
<div data-path="api">

Send the rule with an empty `actions` list to `POST /api/admin/permissions`:

```json
{ "role": "editor", "schema_name": "payroll", "actions": [] }
```

</div>
</div>

The empty rule needs a `*` rule or another grant to override, and for `admin`
the default is one. On a role with none, the console says **This rule would
do nothing** and keeps **Create** off.

To open it again, delete the rule or write it again with the actions you want.

## Rules and tenants

A rule on a flow or review belongs to the tenant it was written in, and so
does every rule for `@anonymous`. Any other content type rule or `*` rule
applies in every tenant.

Renaming a flow keeps its access. Deleting a flow deletes its rules, so a new
flow with the same slug starts with none. Deleting a tenant deletes the rules
it wrote.

## When a change takes effect

A change applies at once on the replica that saved it. Other replicas apply it
when they are told of the change, or at the latest after `CACHE_TTL`. See
[scaling](../scaling/index.md) for running more than one replica.

Changing the roles an account holds is different. It ends the account's
sessions, and the new roles apply from the next sign-in.

## Settings

| Variable | What it does | Default |
|---|---|---|
| `CACHE_TTL` | How long a replica keeps rules it has read. `0s` reads them on every request. | `60s` |

Access rules run on every install. If you set `LYEVE_PLUGINS`, include
`permissions` in it. See [licensing and tiers](../concepts/licensing-and-tiers.md).

## The role ceiling

Without `rbac-pro`, the rules a tenant sees may name three different roles. A
license without `rbac-pro` does not raise that number. A rule for a fourth
role answers `402`:

```json
{"cap":"rbac.roles","current":3,"error":"cap_exceeded","limit":3,"upgrade_url":"https://app.lyeve.com/pricing?skus=plugin-rbac-pro&utm_campaign=rbac.roles&utm_medium=product&utm_source=admin"}
```

Editing a rule for a role that already has one is always allowed, because it
adds no role. An install already past the ceiling keeps every role it has.
Rules for `@anonymous` never count.

## Routes

Every route needs a super admin with a signed-in session. An admin token is
refused with `403 This route needs a signed-in session.`

<details>
<summary>Rule routes</summary>

| Method | Path | Result |
|---|---|---|
| `GET` | `/api/admin/permissions` | Every rule your tenant sees. `[]` when there are none. |
| `POST` | `/api/admin/permissions` | Creates the rule for that role and resource, or replaces it. `200`. |
| `DELETE` | `/api/admin/permissions/{id}` | `204`, or `404 permission not found`. |
| `GET` | `/api/admin/permissions/limits` | The role ceiling and how many roles hold rules. |

</details>

## Errors

| Status | Message | Cause |
|---|---|---|
| `403` | `permission denied` | A content request from a role no rule allows, on the Content API or a console content route. |
| `402` | `cap_exceeded` | A new role would pass the role ceiling. |
| `422` | `invalid action: <action>` | The action is unknown, or `activate` on a content type. |

<details>
<summary>Every error the rule routes return</summary>

| Status | Message | Cause |
|---|---|---|
| `400` | `invalid request body` | The body is not JSON. |
| `400` | `invalid id` | The id in the path is not a UUID. |
| `402` | `cap_exceeded` | A new role would pass the role ceiling. |
| `403` | `This route needs a signed-in session.` | An admin token called a rule route. |
| `404` | `permission not found` | No rule has that id in your tenant. |
| `422` | `role and schema_name are required` | A required field is empty. |
| `422` | `invalid resource: a content type name, *, flows, flow:<slug>, reviews or review:<slug>` | The name is not a valid content type name, or `flow:` or `review:` has no slug or a slug that is not valid. |
| `422` | `invalid action: <action>` | The action is unknown, or `activate` on a content type. |
| `422` | `role names holding @ are reserved` | A new role's name holds `@`. |
| `422` | `row_condition is accepted only on the @anonymous role` | The rule sends `row_condition` for another role. |
| `400` | `rules for @anonymous belong to one tenant, and this request has none` | A rule for `@anonymous` sent with no tenant. |
| `422` | `the @anonymous role takes a content type name or *` | A rule for `@anonymous` on a flow or review. |
| `422` | `the @anonymous role may only read` | A rule for `@anonymous` with an action other than `read`. |
| `422` | `the @anonymous role always reads the title, so its field_mask cannot name it` | The mask of a rule for `@anonymous` names `title`. |
| `422` | A message that starts `row_condition` | The condition has more than 8 fields, a field with no values or more than 20, or a name or value over 255 characters. |
| `503` | `database error` or `failed to save permission` | The database did not answer. |

</details>

## Related

- [Roles and permissions](../guides/user/roles-and-permissions.md): what each
  role may do before any rule.
- [Flows](flows.md#who-may-do-what): which flow route needs which action.
- [API keys](api-keys.md): what a key's scopes and content types add to its roles.
- [Editorial review](editorial-review.md): the review definitions a rule can
  name.
