---
title: "16. Users, roles and permissions"
description: "Create accounts for the people in your tenant, change their roles and passwords, and write a role that reads trips and nothing else."
sidebar:
  order: 16
covers:
  console:
    - "/admin/users"
    - "/admin/settings/permissions"
  api:
    - "GET /api/admin/users"
    - "POST /api/admin/users"
    - "PUT /api/admin/users/{id}/roles"
    - "PUT /api/admin/users/{id}/password"
    - "DELETE /api/admin/users/{id}"
    - "GET /api/admin/permissions/limits"
    - "POST /api/admin/permissions"
verified:
  engine: v0.70.1
  console: v0.36.0
---

So far you have worked mostly alone as a super admin. In this lesson you add a colleague and
change what they may do. Then you make a role of your own that reads trips and nothing else.
Both screens take the `super_admin` role.

You need the `trip` content type from [lesson 3](model-content.md). The API steps need the
session token from [lesson 1](run-lyeve.md)'s sign-in in `TOKEN`. That token lasts 15
minutes, so sign in again when a call answers `401`.

[Users, roles and permissions](../guides/user/roles-and-permissions.md) says what each
built-in role may do.

## Create an account

> **Included free** on every install. A free install allows three accounts that hold `admin`
> or `super_admin`. Viewers, editors and custom roles take no such place.

<div class="paths">
<div data-path="console">

1. Open **Access** > **Users** and choose **New user**.
2. Enter `sam@example.com` in **Email** and `Editor-Account-2026` in **Password**. No email
   is sent, so you pass the password on yourself. The password policy asks for at least 12
   characters, with upper case, lower case and a digit, and refuses common passwords.
3. On an engine with several tenants, pick the **Tenant** the account signs in to.
4. Under **Roles**, **Viewer** starts ticked. Clear it, tick **Editor** and choose
   **Create**.

The console says "Created sam@example.com. They sign in at" and names your console's sign-in
address. The list shows the account with the `editor` badge.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/users \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"email": "sam@example.com", "password": "Editor-Account-2026", "roles": ["editor"]}'
```

The answer is `201` with the new account: `id`, `email`, `roles`, `tenant_id` and
`created_at`. Copy its `id` into `USER_ID`. A password under 12 characters answers `422`
with "Password must be at least 12 characters." An address that already has an account
answers `409`.

To find the account later, filter the list by address and role:

```bash
curl "http://localhost:3001/api/admin/users?q=sam&role=editor" \
  -H "Authorization: Bearer $TOKEN"
```

The answer is a list of accounts. `q` matches part of the address, and `role` keeps the
accounts that hold that role.

</div>
</div>

![Opening New user, entering the email and password, ticking Editor and creating the account.](./media/users-and-roles-new-user.mp4)

Each role under **Roles** carries a line that says what it allows:

- **Viewer** reads entries through the API, only where a permission rule allows it.
- **Editor** also writes entries through the API, only where a rule allows it.
- **Admin** opens **Content** and **Media** and edits every content type, unless a rule
  limits admins.
- **Super admin** does everything an admin does, and manages users and permissions.

A custom role is listed after these four once a rule names it. Only an admin or a super
admin can open **Content** and **Media**, so a person who edits entries in the console needs
**Admin**.

The list has these controls:

| Control | What it does |
|---|---|
| **Search users** | Narrows the list to addresses that contain what you type |
| **All**, **viewer**, **editor**, **admin**, **super_admin** | Narrows the list to one role |
| **Edit roles**, the pencil | Changes the account's roles. Saving a change signs the person out of every session |
| **Set password**, the key | Sets a new password. Saving signs the person out of every session |
| **Delete**, the bin | Deletes the account, after a question |

## Change a role and a password

<div class="paths">
<div data-path="console">

1. On the row for `sam@example.com`, choose the pencil. Clear **Editor**, tick **Admin** and
   choose **Save**. The console says "Updated roles for sam@example.com".
2. Choose the key. Enter `Admin-Account-2026` in **New password** and keep **Remove this
   account's passkeys** ticked.
3. Enter your own sign-in password in **Your password**, which confirms it is you. With
   two-factor authentication on your account, the field reads **Authentication code** and
   takes the current code from your authenticator app. Choose **Set password**.
4. The console says "Password set for sam@example.com. Their sessions have ended."

A password the policy refuses stays in the drawer with the reason under **New password**,
such as "Password must be at least 12 characters." A wrong answer in **Your password** shows
"That password is not right." under that field. Ticking **Super admin** for an account that
lacks it adds the same field to the roles drawer.

</div>
<div data-path="api">

```bash
curl -X PUT http://localhost:3001/api/admin/users/$USER_ID/roles \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"roles": ["admin"]}'

curl -X PUT http://localhost:3001/api/admin/users/$USER_ID/password \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"password": "Admin-Account-2026", "current_password": "<your password>"}'
```

`password` is the new password, and `current_password` is your own, which confirms it is you.
With two-factor authentication, send the current code from your authenticator app as
`mfa_code` instead. Without either, the answer is `403` with "password is required to confirm
this change." Granting `super_admin` to an account that lacks it asks for the same field, and
the roles call here grants `admin`, so it needs none.

The roles you send replace the account's roles. Both calls answer `200` with the account. The
password answer also carries `passkeys_removed`, the number of passkeys it removed. Send
`"remove_passkeys": false` to keep them. A password that fails the policy answers `422`.
Every session the person held ends.

</div>
</div>

![The Edit sam@example.com drawer with Admin ticked, the four built-in roles and the custom role trip-reader, each with its line.](./images/users-and-roles-edit-roles.png)

## Make a role that reads trips and nothing else

> **Included free** on every install, with rules for up to three roles. More roles need a
> license with the `rbac-pro` feature.

A rule says what a role may do with one content type or flow. A role with no rule for a
content type is denied it. In [lesson 10](api-access.md), you opened `trip` and `trip_stop`
to the built-in `viewer` role. Here you make `trip-reader`, which reads trips and nothing
else.

<div class="paths">
<div data-path="console">

1. Open **Access** > **Permissions**.
2. Choose **New role**, enter `trip-reader` in **Role name** and choose **Create**. The
   `trip-reader` row appears with **1 rule**, an **Every content type** rule that allows
   nothing.
3. Choose **Add a content type rule for trip-reader**, the plus button on its row. In
   **Resource**, pick `trip`.
4. Tick **Read**. To hide a field from this role, enter its name in **Field mask**.
5. Choose **Create**. The row now says **2 rules**, and `trip` shows a dot under **Read**.

</div>
<div data-path="api">

```bash
curl http://localhost:3001/api/admin/permissions/limits \
  -H "Authorization: Bearer $TOKEN"

curl -X POST http://localhost:3001/api/admin/permissions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "trip-reader", "schema_name": "trip", "actions": ["read"]}'
```

The limits answer names the ceiling in `roles.limit` and how many roles hold a rule in
`roles.current`. A free install answers a `limit` of `3`. A `limit` of `0` means no ceiling,
which a license with `rbac-pro` gives. The rule answers `200` with its `id`, `role`,
`schema_name`, `actions` and `field_mask`. Sending a rule for the same role and resource
again replaces it.

A role name that holds `@` answers `422`. So does `activate` on a content type, because that
action belongs to flows.

</div>
</div>

![Creating the trip-reader role, adding a rule on trip and ticking Read.](./media/users-and-roles-rule.mp4)

A rule with no action and no field mask changes nothing, and the form warns "This rule would
do nothing", because it still counts toward the role ceiling. **Show resources with no rule**
lists the content types and flows a role reaches only through its wildcard rule.

On a free install, `viewer` and `editor` already hold rules from lessons 10 and 15. So
`trip-reader` is the third role, and the page now says **3 of 3 roles** and offers no
**New role**. Your existing roles keep working. With `rbac-pro` there is no ceiling.

![Permissions on a free install: the notice reads 3 of 3 roles, says the ceiling is 3, and no New role is offered.](./images/users-and-roles-permissions-free.png)

![Permissions with a license, filtered to trip: New role is offered, trip-reader reads trip and nothing else, and viewer reads trip and trip_stop.](./images/users-and-roles-permissions-licensed.png)

## Check the rule as that person

Create an account that holds only `trip-reader`, as in the first section. Use
`kai@example.com` with the password `Trip-Reader-2026x`, clear **Viewer** and tick
**trip-reader**. Then get its token as in [lesson 10](api-access.md):

```bash
curl -X POST http://localhost:3002/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"email": "kai@example.com", "password": "Trip-Reader-2026x"}'
```

Copy `token` from the answer into `READER_TOKEN`, and read trips on the Content API:

```bash
curl http://localhost:3002/api/v1/content/trip \
  -H "Authorization: Bearer $READER_TOKEN"
```

The trips come back. The same token on `/api/v1/content/trip_stop` answers `403` with
"permission denied", because `trip-reader` has no rule there. Creating a trip with it answers
`403` too.

## Delete the check account

<div class="paths">
<div data-path="console">

1. On **Access** > **Users**, choose the bin on the row for `kai@example.com`.
2. The question reads "Delete user kai@example.com?" Choose **Delete**.
3. The console says "kai@example.com deleted."

</div>
<div data-path="api">

```bash
curl -X DELETE http://localhost:3001/api/admin/users/$READER_ID \
  -H "Authorization: Bearer $TOKEN"
```

`READER_ID` is the `id` from the account's create answer. The answer is `204` with no body.

</div>
</div>

The person's sessions end at once, and their audit trail is kept. A request with
`READER_TOKEN` now answers `401` with "session invalidated". Deleting an account cannot be
undone.

## Next

[17. Sign-in, SSO and provisioning](sign-in-and-sso.md) lets people sign in with the account
they already have. For depth, read [Access rules](../features/access-rules.md) and
[Users, roles and permissions](../guides/user/roles-and-permissions.md).
