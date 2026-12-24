---
title: Content history and storage settings
description: Every control on the Content history and Storage settings screens, and which role can use each one.
sidebar:
  order: 10
covers:
  console: ["/admin/settings/content-history", "/admin/settings/storage"]
verified:
  engine: v0.69.2
  console: v0.35.2
---

Two settings screens decide what the instance keeps. **Content history** sets
which content types keep earlier versions, for how long, and whether the
activity log runs. **Storage** sets where uploaded files are written. Both
are included free on every install. Both sit under **Settings** in the
sidebar and on the Settings page, in the **Data and compliance** group.

| Screen | Super admin | Admin | Editor, viewer or a custom role |
|---|---|---|---|
| **Content history** | Every control | Every control | No. It reads **Your role cannot open content history.** |
| **Storage** | Every control | Reads and tests only. There is no sidebar entry, so type `/admin/settings/storage`. | No. It reads **Your role cannot open storage.** |

## Content history

**Settings** > **Content history**. An admin or a super admin can open it.
The settings apply to the tenant you are signed in to.

The screen has three sections. **History** and **Activity** share one
**Save** button. **Storage** acts at once, with no **Save**.

When an environment variable fixes a setting, a banner names it, such as
`CONTENT_HISTORY=off`. The control it fixes is grayed out.

### History and Activity

| Control | What it does | Who can use it |
|---|---|---|
| **Keep versions for** | **Off**, **All types** or **Selected types**. A version is stored when an entry changes. A save that changes nothing stores none. | Admin, super admin |
| **Content types that keep history** | Shows under **Selected types**. Tick each type that keeps versions. | Admin, super admin |
| **Keep each version for** | **Forever**, or **A number of days** with a **Days** field from 1 to 36500. It offers 30 first. | Admin, super admin |
| **Keep at most, per entry** | **Unlimited**, or **A number of versions** with a **Versions** field from 1 to 100000. It offers 50 first. | Admin, super admin |
| **Record who changed which entry** | **On** or **Off** for the activity log. It works with history on or off. | Admin, super admin |
| **Keep activity for** | **Forever**, or **A number of days** with a **Days** field. It offers 90 first. | Admin, super admin |
| **Content activity** | A link to the activity log, described in [Content activity](content.md#content-activity). | Admin, super admin |
| **Save** | Saves only the controls you changed. A toast reads **Content history settings saved.** The time of the last change shows beside it. | Admin, super admin |

Retention runs once a day. It never removes an entry's newest version, a
version a release or a scheduled change still needs, or anything under a
legal hold. Turning history off deletes no stored version.

A note appears when versions may outlive 30 days on a license without the
`content-pro` feature. Those versions are kept, but reading them needs that
feature. See [How far back you can read](../features/content-history.md#how-far-back-you-can-read).

### Storage

![The Storage section of Content history: Stored, As full copies, Versions and Earlier revisions, then Prune now, then Author chosen under Content type beside Delete history.](images/console-content-settings-history.png)

Four figures describe what history holds in this tenant:

- **Stored** is the space the versions take, and how much less that is than full copies. It reads 0.0% when the versions take more space than full copies.
- **As full copies** is the size if every version were stored in full.
- **Versions** counts the stored versions and gives the date of the oldest.
- **Earlier revisions** counts versions kept in the older format. Retention removes them too.

| Control | What it does | Who can use it |
|---|---|---|
| **Prune now** | Runs retention for this tenant at once. It reports what went, such as **Removed 0 versions, 0 earlier revisions and 0 activity rows.** A long run continues in the background. | Admin, super admin |
| **Content type** | Picks the type whose history **Delete history** removes. | Admin, super admin |
| **Delete history** | Asks **Delete every version of** the type, then deletes them. Its entries stay as they are. A toast counts what went, such as **3 versions of Settings memo deleted.** A version under a legal hold stays, and a warning counts it. | Admin, super admin |

Deleted versions cannot be recovered. To walk these tasks, see
[Prune now](../features/content-history.md#prune-now) and
[Delete one content type's history](../features/content-history.md#delete-one-content-types-history).

## Storage

**Settings** > **Storage**. A super admin finds it in the sidebar. An admin
opens it by address and reads **Only a super admin can add, change or delete
a provider. An administrator can test one.**

![Storage as an admin: the line New uploads go to Archive uploads, the How storage works card, and one Amazon S3 row with the Receiving uploads badge, the Ready state and only the Test button.](images/console-content-settings-storage.png)

A provider is one place files are written, such as a bucket. With no
provider, the screen reads **No providers yet**. The tenant's uploads then go
to the default tenant's providers, or to a directory on the engine host when
the default tenant has none. The **How storage works** card explains the
choice of provider in full.

A line under the title names the provider that receives new uploads:
**New uploads go to** and its name. That row carries the **Receiving
uploads** badge. When no provider can take an upload, the screen reads **No
provider can receive uploads** instead.

Each row shows the provider's name and type, then these columns:

| Column | What it shows |
|---|---|
| **Writes to** | The bucket or container, with its region when it has one. A provider with no bucket shows its endpoint or directory. |
| **State** | **Ready**, **Disabled**, **Serving unsigned URLs** or **Credentials cannot be decrypted**. |
| **Priority** | The provider's priority number. The lowest number receives uploads first. |

**Ready** means the provider is enabled and its keys can be read. It does
not mean the store accepted them, so press **Test** before you rely on it.
A warning above the table names any provider whose keys cannot be decrypted
or that hands out unsigned links.

| Control | What it does | Who can use it |
|---|---|---|
| **New provider** | Opens the **New provider** drawer. | Super admin |
| **Test** (plug icon) | Asks the store whether it accepts the stored keys. A pass shows a toast, such as **Archive uploads passed the test.** A failure reads **The provider test failed:** and the store's reason. | Admin, super admin |
| **Edit** (pencil icon) | Opens the provider in the drawer. The key fields start empty, and an empty one keeps the stored key. | Super admin |
| **Duplicate** (copy icon) | Opens a copy in the **New provider** drawer, named with **(copy)**. The keys stay empty and **Enabled** is off. | Super admin |
| **Delete** (trash icon) | Asks **Delete provider** and its name, then deletes it. Files stored there stay, but this engine can no longer read them. | Super admin |

### The provider drawer

| Control | What it does | Who can use it |
|---|---|---|
| **Type** | **Amazon S3**, **Google Cloud Storage**, **Azure Blob Storage**, **MinIO** or **Local directory**. Choose **Amazon S3** for any S3-compatible service too. | Super admin |
| **Name** | The name the table shows. | Super admin |
| Fields for the type | Where and how to write files. The table below lists them. | Super admin |
| **Priority** | A whole number from 0. The lowest number receives uploads first. | Super admin |
| **Use TLS** | Amazon S3 and MinIO only. Talks to the endpoint over HTTPS. It starts on. | Super admin |
| **Path-style addresses** | Amazon S3 and MinIO only. Needed by MinIO and stores that serve no bucket subdomains. | Super admin |
| **Unsigned public URLs** | Local directory only. Serves files at the public base URL with no signature and no expiry. Use it only when a CDN serves the directory. | Super admin |
| **Enabled** | A disabled provider receives nothing and keeps its settings. | Super admin |
| **Create** or **Save** | **Create** adds a new provider. **Save** stores an edit. | Super admin |
| **Cancel** | Closes the drawer without saving. | Super admin |

Each type asks for its own fields. A field marked with an asterisk in the
drawer is required.

| Type | Required fields | Optional fields |
|---|---|---|
| **Amazon S3** | **Bucket**, **Region**, **Access key ID**, **Secret access key** | **Endpoint**, for an S3-compatible store. **CDN base URL**. |
| **Google Cloud Storage** | **Bucket**, **Service account key** (the JSON key) | **CDN base URL** |
| **Azure Blob Storage** | **Container**, **Storage account name**, **Account key** | **Endpoint**, for a custom domain. **CDN base URL**. |
| **MinIO** | **Endpoint**, **Bucket**, **Region**, **Access key**, **Secret key** | **CDN base URL** |
| **Local directory** | **Directory**, on the engine host | **Public base URL** |

The keys are stored encrypted and never shown again. The drawer has no field
for a cost weight, which only the API sets, and an edit keeps the stored one.
A provider with a cost weight receives uploads before any without one,
lowest weight first.

To add and test a provider step by step, see
[Try it](../features/object-storage.md#try-it). Every field in the API is in
[Providers](../features/object-storage.md#providers).
