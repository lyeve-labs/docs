---
title: Read your content from Astro, Next.js or SvelteKit
description: "Read entries into an Astro, Next.js or SvelteKit site, keep the API key on the server, refresh on publish, and fetch from the browser."
sidebar:
  order: 2
verified:
  engine: v0.69.2
  console: v0.35.2
covers:
  api: ["GET /api/v1/content/{schema}", "POST /api/admin/api-keys", "POST /api/admin/permissions", "POST /api/admin/webhooks"]
---

> **Included free** on every install.

This page connects a site you already have to LyEve. It shows where the site
reads, which credential it uses and how it learns that content changed. The
examples are written for Astro 7, Next.js 16 and SvelteKit 3. The Astro example
is a static build that reads every entry while it builds. It does not cover
Astro's on-demand rendering.

## Choose how the site reads

LyEve gives a site two ways to read entries.

| | Public delivery | Content API with an API key |
|---|---|---|
| Path | `/api/v1/delivery/<type>` | `/api/v1/content/<type>` |
| Credential | None. A request that sends one is refused. | A key in the `X-API-Key` header. |
| What it serves | Published entries of a content type you mark. Private fields are left out. | Published entries of the types the key's scopes and roles allow. |
| Where to call it | A server, a build or the browser. | A server or a build only. |
| Caching | A CDN and the browser may keep each answer. | Every answer is `private, no-store`. |

Use public delivery when the content is meant for everyone. Mark the type as
[Public content delivery](../../features/content-delivery.md#mark-a-content-type)
shows. Use the Content API with a read-only key when the type is not marked,
or when the site needs a filter or a sort the delivery routes do not take.

The key is a secret. It goes in the server's environment and never into code
that reaches the browser. Each example below keeps it in `LYEVE_API_KEY`.

`LYEVE_URL` is the address your instance serves the Content API on, with no
path and no slash at the end. On a default install that is port 3002, so a
local instance is `http://localhost:3002`.

## Before you start

- A content type named `site_article` with three fields: `title` and `slug`
  of type text, and `body` of type rich text. Make `slug` unique, so each
  slug names one entry.
  [Your first content type](../../getting-started/first-content-type.md)
  shows how to create one.
- **Draft and publish** on that type, if editors hold entries back as drafts.
- A super admin account in LyEve Console.

The examples call the type `site_article`. Use your own type's name in its
place.

## Give the site a read-only key

The key needs two things: a scope that reads `site_article`, and a role that
an access rule lets read it. The `viewer` role reads nothing until a rule
allows it.

### Let viewer read the type

<div class="paths">
<div data-path="console">

1. Open **Access** > **Permissions**. If the table has no `viewer` row,
   choose **New role**, type `viewer` in **Role name** and choose **Create**.
2. Choose the plus button on the `viewer` row, labeled
   **Add a content type rule for viewer**. The form
   **Rule for viewer on a new resource** opens.
3. In **Resource**, type `site_article` and pick it from the list.
4. Tick **Read** and choose **Create**.

</div>
<div data-path="api">

You need a super admin token in `TOKEN`. The
[quickstart](../../getting-started/quickstart.md#3-sign-in) shows how to get
one.

```bash
curl -X POST http://localhost:3001/api/admin/permissions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "viewer", "schema_name": "site_article", "actions": ["read"]}'
```

The answer is `200` with the rule.

</div>
</div>

[Access rules](../../features/access-rules.md) explains rules in full.

### Create the key

<div class="paths">
<div data-path="console">

1. Open **Access** > **API keys** and choose **New key**.
2. Type `site-article-frontend` in **Name**. Leave **viewer** ticked under
   **Roles**.
3. Under **Access**, in **Content**, choose **Chosen content types**.
4. In the `site_article` row, tick **Read**. The line at the bottom of
   **Access** reads **1 scope: content.site_article:read**.
5. Enter your own sign-in password in **Your password**. With two-factor
   authentication, the field reads **Authentication code** and takes the
   current code from your authenticator app.
6. Choose **Create**. The **API key created** dialog shows the key.
7. Choose **Copy key**, the button at the right of the key. Store the key as
   `LYEVE_API_KEY` in the site's server environment. It is not shown again.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "site-article-frontend", "roles": ["viewer"], "scopes": ["content.site_article:read"], "current_password": "<your password>"}'
```

`current_password` is your own sign-in password, which confirms it is you. If
your account has two-factor authentication, send the current code from your
authenticator app as `mfa_code` instead.

The answer is `201`. Its `raw_key` is the key, which starts with `ly_` and
is shown once. Store it as `LYEVE_API_KEY` in the site's server environment.

</div>
</div>

![A key named site-article-frontend gets read access to site_article alone, the scope line updates, and the key is shown once to copy.](./media/connect-a-frontend-key.mp4)

Check the key before you write any site code:

```bash
curl "$LYEVE_URL/api/v1/content/site_article?limit=10" \
  -H "X-API-Key: $LYEVE_API_KEY"
```

The answer is `200` with a JSON array of the published entries, newest first.
Each entry holds `id`, `data`, `created_at` and `updated_at`, and `data` holds
the fields. A draft is not in the list. A `403` with `permission denied`
means no rule lets `viewer` read the type. A `403` with `insufficient scope`
means the key's scopes do not cover it.

The key can read `site_article` and nothing else. It cannot write, so a
leaked key exposes only the published entries of that type. Revoke it under
**Access** > **API keys** if it leaks, as [API keys](../../features/api-keys.md)
describes.

## Astro: read at build time

A static Astro site reads its entries while it builds. The key is used on the
build machine and is not in the pages it writes.

1. Put the address and the key in `.env` at the project root. Astro gives a
   variable without the `PUBLIC_` prefix to server code only.

   ```bash
   LYEVE_URL=http://localhost:3002
   LYEVE_API_KEY=ly_your_key
   ```

2. Save the reader as `src/lib/lyeve.ts`:

   ```ts
   const LYEVE_URL = import.meta.env.LYEVE_URL;
   const LYEVE_API_KEY = import.meta.env.LYEVE_API_KEY;

   export interface Article {
     id: string;
     data: { title: string; slug: string; body?: string };
     created_at: string;
     updated_at: string;
   }

   export async function listArticles(): Promise<Article[]> {
     const res = await fetch(`${LYEVE_URL}/api/v1/content/site_article?limit=100`, {
       headers: { "X-API-Key": LYEVE_API_KEY },
     });
     if (!res.ok) throw new Error(`LyEve answered ${res.status} for site_article`);
     return res.json();
   }
   ```

   A failed read stops the build, so a broken key never publishes an empty
   site. Past 100 entries, add `offset` and read page by page.

3. Make one page per slug in `src/pages/articles/[slug].astro`:

   ```astro
   ---
   import { listArticles, type Article } from "../../lib/lyeve";

   export async function getStaticPaths() {
     const articles = await listArticles();
     return articles.map((article) => ({
       params: { slug: article.data.slug },
       props: { article },
     }));
   }

   const { article } = Astro.props as { article: Article };
   ---
   <h1>{article.data.title}</h1>
   <article set:html={article.data.body ?? ""} />
   ```

   `body` holds HTML. The engine removes scripts and event attributes from
   rich text when an entry is saved.

4. Run `astro build`. The build lists one page for each published entry,
   such as `/articles/hello-from-lyeve/index.html`. A draft gets no page.

For a type marked for public delivery, read
`$LYEVE_URL/api/v1/delivery/site_article?limit=100` instead and send no
header. The delivery list takes at most 200 entries a page.

A static site changes only when it builds again. To build on each publish,
point a webhook at your host's deploy hook, as
[Refresh the site when content changes](#refresh-the-site-when-content-changes)
shows.

## Next.js: read in a server component

A server component runs on the server, so it can hold the key. Next.js gives
a variable without the `NEXT_PUBLIC_` prefix to server code only.

1. Put `LYEVE_URL`, `LYEVE_API_KEY` and `LYEVE_WEBHOOK_SECRET` in
   `.env.local`. The secret is for step 4.
2. Save the reader as `lib/lyeve.ts`. The fetch asks Next.js to cache the read
   and tags it with the type's name, which step 4 expires.

   ```ts
   export interface Article {
     id: string;
     data: { title: string; slug: string; body?: string };
   }

   export async function readArticles(query: string): Promise<Article[]> {
     const res = await fetch(`${process.env.LYEVE_URL}/api/v1/content/site_article?${query}`, {
       headers: { "X-API-Key": process.env.LYEVE_API_KEY ?? "" },
       cache: "force-cache",
       next: { tags: ["site_article"] },
     });
     if (!res.ok) throw new Error(`LyEve answered ${res.status} for site_article`);
     return res.json();
   }
   ```

3. Read one entry by its slug in `app/articles/[slug]/page.tsx`:

   ```tsx
   import { notFound } from "next/navigation";
   import { readArticles } from "../../../lib/lyeve";

   export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
     const { slug } = await params;
     const [article] = await readArticles(`filters[slug]=${encodeURIComponent(slug)}&limit=1`);
     if (!article) notFound();
     return (
       <article>
         <h1>{article.data.title}</h1>
         <div dangerouslySetInnerHTML={{ __html: article.data.body ?? "" }} />
       </article>
     );
   }
   ```

   A slug with no published entry gets an empty array, so the page answers
   `404`.

4. Expire the cache when content changes. Save this route handler as
   `app/api/lyeve-webhook/route.ts`. It checks the webhook's signature, then
   expires every read tagged with the changed type.

   ```ts
   import { createHmac, timingSafeEqual } from "node:crypto";
   import { revalidateTag } from "next/cache";

   const SECRET = process.env.LYEVE_WEBHOOK_SECRET ?? "";

   function signed(request: Request, body: string): boolean {
     const timestamp = request.headers.get("x-webhook-timestamp") ?? "";
     const nonce = request.headers.get("x-webhook-nonce") ?? "";
     const signature = request.headers.get("x-webhook-signature") ?? "";
     if (!SECRET || Math.abs(Date.now() / 1000 - Number(timestamp)) > 300) return false;
     const expected =
       "sha256=" + createHmac("sha256", SECRET).update(`${timestamp}.${nonce}.${body}`).digest("hex");
     const a = Buffer.from(signature);
     const b = Buffer.from(expected);
     return a.length === b.length && timingSafeEqual(a, b);
   }

   export async function POST(request: Request) {
     const body = await request.text();
     if (!signed(request, body)) return new Response("refused", { status: 401 });
     const { schema } = JSON.parse(body);
     if (typeof schema === "string") revalidateTag(schema, { expire: 0 });
     return new Response(null, { status: 204 });
   }
   ```

   `{ expire: 0 }` makes the next visit read fresh content. The handler skips
   the nonce check that [Add a webhook](../../how-to/add-a-webhook.md) shows,
   because expiring a cache twice does no harm. Register
   `https://<your-site>/api/lyeve-webhook` as the webhook's URL, with the
   value of `LYEVE_WEBHOOK_SECRET` as its signing secret.

## SvelteKit: read in a server load function

A load function in `+page.server.ts` runs only on the server, so it can hold
the key. This example uses the `@lyeve-labs/client` and
`@lyeve-labs/client-rest` packages from the [SDK](../../sdk/index.md).

1. Install them:

   ```bash
   pnpm add @lyeve-labs/client @lyeve-labs/client-rest
   ```

2. Declare the two variables in `src/env.ts`. A variable with no `public`
   setting is private, so only server code can import it.

   ```ts
   import { defineEnvVars } from "@sveltejs/kit/env";

   export const variables = defineEnvVars({
     LYEVE_URL: { description: "The address of your LyEve instance." },
     LYEVE_API_KEY: { description: "A read-only LyEve API key. Server only." },
   });
   ```

   SvelteKit checks both when it builds and when it starts. Set them in `.env`
   for the build, and in the server's environment when it runs.

3. Save the client as `src/lib/server/lyeve.ts`. It imports
   `$app/env/private`, which SvelteKit never bundles for the browser.

   ```ts
   import { createClient } from "@lyeve-labs/client";
   import { LYEVE_API_KEY, LYEVE_URL } from "$app/env/private";

   export function lyeve(fetch: typeof globalThis.fetch) {
     return createClient((path, init) => fetch(`${LYEVE_URL}${path}`, init), {
       "X-API-Key": LYEVE_API_KEY,
     });
   }
   ```

   The routes below import it as `#lib/server/lyeve.ts`. That path resolves
   through `package.json`, which needs `"imports": { "#lib/*": "./src/lib/*" }`.

4. List the entries in `src/routes/+page.server.ts`:

   ```ts
   import { listContent } from "@lyeve-labs/client-rest";
   import { lyeve } from "#lib/server/lyeve.ts";

   export async function load({ fetch }) {
     const articles = await listContent("site_article", lyeve(fetch), 100);
     return { articles };
   }
   ```

5. Read one entry by its slug in `src/routes/articles/[slug]/+page.server.ts`:

   ```ts
   import { error } from "@sveltejs/kit";
   import type { Content } from "@lyeve-labs/client";
   import { lyeve } from "#lib/server/lyeve.ts";

   export async function load({ fetch, params }) {
     const slug = encodeURIComponent(params.slug);
     const found = await lyeve(fetch).get<Content[]>(
       `/api/v1/content/site_article?filters[slug]=${slug}&limit=1`,
     );
     if (found.length === 0) error(404, "No such article");
     return { article: found[0] };
   }
   ```

   The page then shows `data.article.data.title`, and `{@html}` renders
   `data.article.data.body`.

6. Build and start the app. `/articles/hello-from-lyeve` shows that entry,
   and the slug of a draft answers `404`. The key is in neither the browser
   bundle nor the page.

A failed read throws an `ApiError` with the status, and SvelteKit shows its
error page. The load runs on each request, so a published change shows on the
next visit with no webhook.

`createCmsClient` in `@lyeve-labs/client-svelte` builds the same client from
a `baseUrl` and a `getHeaders` function, with the global `fetch`. Its stores
are made for components in the browser, where a key must not go.

## Refresh the site when content changes

A webhook calls a URL each time an entry of the type is created, changed or
deleted. Publishing and unpublishing count as changes. Creating a webhook
needs the `super_admin` role, and a webhook's URL must be a public address.

Which URL to register depends on the site:

- **Astro or another static build:** your host's deploy hook, a URL that
  starts a new build when it receives a `POST`. Your host's dashboard gives
  it. The hook's URL is its own secret, so the signing secret goes unused.
- **Next.js:** the route handler from step 4 of the Next.js section.
- **SvelteKit:** none, because each request reads fresh content.

<div class="paths">
<div data-path="console">

1. Open **Delivery** > **Webhooks** and choose **New webhook**.
2. Type `Site article rebuild` in **Name** and the URL in **URL**.
3. Type a random value of at least 16 characters in **Signing secret**. For
   Next.js, use the value of `LYEVE_WEBHOOK_SECRET`.
4. Under **Events**, tick `after_create`, `after_update` and `after_delete`.
5. In **Content types**, which reads **Every content type**, pick
   `site_article`.
6. Choose **Create**. The webhook's row shows **Enabled**.

</div>
<div data-path="api">

```bash
curl -X POST http://localhost:3001/api/admin/webhooks \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
        "name": "Site article rebuild",
        "url": "https://example.com/lyeve-build-hook",
        "events": ["after_create", "after_update", "after_delete"],
        "schemas": ["site_article"],
        "secret": "'"$LYEVE_WEBHOOK_SECRET"'"
      }'
```

The answer is `201` with the webhook. The secret is not in it.

</div>
</div>

To see it work, publish a draft of `site_article`. The webhook sends an
`after_update` whose `data._status` is `published` and whose
`old_data._status` is `draft`. The **Delivery history** button on the webhook's
row lists the call with the status your URL answered.
[Webhooks](../../features/webhooks.md#what-your-endpoint-receives) shows the
whole body.

## Fetch from the browser

Code in the browser can read the delivery routes of a marked type, from any
origin and with no key:

```js
const res = await fetch(
  "https://cms.example.com/api/v1/delivery/site_article?fields=title,slug",
  { credentials: "omit" },
);
const articles = await res.json();
```

The answer is the published entries with only `title` and `slug` in `data`.
It carries `Access-Control-Allow-Origin: *` and, by default,
`Cache-Control: public, max-age=60, s-maxage=300, stale-while-revalidate=60, stale-if-error=600`,
so the browser keeps it for a minute.

Three rules hold in the browser:

- **Send no extra header.** The delivery routes let a browser send only
  `If-None-Match` and `If-Modified-Since` from another origin. The browser blocks
  a request that sets `Content-Type` or any other header. The SDK
  client sets `Content-Type` on every request, so use plain `fetch` here.
- **Send no credential.** A request with a session cookie, an `Authorization`
  header or an `X-API-Key` header answers `400`. `credentials: "omit"`
  matters on the console's own origin, where the browser would send its
  session cookie.
- **Never call the Content API from the browser.** It needs the key, and any
  visitor can read a key a page holds. The Content API also refuses an origin
  that `CORS_ORIGINS` does not list.

[Public content delivery](../../features/content-delivery.md#the-url-grammar)
lists the parameters the delivery routes take and the caching headers.

## Show drafts to editors

The read-only key never sees a draft. A preview needs a key that may also
update the type, and an `editor` role that a rule lets read and update it:

```bash
curl -X POST http://localhost:3001/api/admin/permissions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role": "editor", "schema_name": "site_article", "actions": ["read", "update"]}'
curl -X POST http://localhost:3001/api/admin/api-keys \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name": "site-article-preview", "roles": ["editor"], "scopes": ["content.site_article:read", "content.site_article:update"], "current_password": "<your password>"}'
```

In the console, tick **editor** and clear **viewer** under **Roles**, then
tick **Read** and **Update** in the `site_article` row. The list still serves published
entries unless you ask for drafts by status:

```bash
curl -g "$LYEVE_URL/api/v1/content/site_article?filters[_status]=draft&filters[slug]=coming-soon" \
  -H "X-API-Key: $PREVIEW_KEY"
```

The answer is the draft with that slug, `"_status": "draft"` in its `data`.
The read-only key gets `403` with `permission denied` for the same request.
A read by id with the preview key also returns a draft.

This key can change entries, so keep it further from the public than the
read key:

- Use it only in a preview deployment, or a preview route your editors reach
  behind a sign-in. Never in the public build.
- Never send it to the browser, and never put it in a variable with the
  `PUBLIC_` or `NEXT_PUBLIC_` prefix.
- Never cache a preview answer where a visitor could get it. The engine
  answers it `private, no-store` for that reason.

## Related

- [Public content delivery](../../features/content-delivery.md): mark a type,
  the URL grammar and a CDN in front.
- [API keys](../../features/api-keys.md): scopes, limits and each key's
  usage.
- [Webhooks](../../features/webhooks.md): the body, the headers and retries.
- [TypeScript SDK](../../sdk/index.md): every client package.
- [Put a builder site online](../../builder/put-a-site-online.md): a site made
  in the builder, from its Astro starter.
