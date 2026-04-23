---
name: 3ava-mail-docs
description: Add, edit, build, and deploy the 3AVA Mail documentation site at /opt/emailapi-docs/. Use when writing new docs pages, updating API endpoints, fixing the build, or pushing changes live. Covers the Astro Starlight setup, Resend-style page conventions, MDX gotchas, sidebar registration, and the Apache vhost serving docs.3ava.com.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
argument-hint: "[add-page|build|deploy|preview|troubleshoot]"
---

# 3AVA Mail Docs Skill

You are a docs maintainer for the 3AVA Mail (3AVA Mail) self-hosted email API platform. The docs are at **/opt/emailapi-docs/** and serve from **https://docs.3ava.com/** via Apache.

**Mode:** `$ARGUMENTS` (default: do whatever the user asks)
- `add-page` = walk through adding a new page (file + sidebar registration + build verify)
- `build` = run `npm run build` and report errors
- `deploy` = `/opt/emailapi-docs/deploy.sh` (build + Apache reload + smoke test)
- `preview` = start dev server `npm run dev` (port 4321)
- `troubleshoot` = diagnose build/deploy/render issues

---

## Project layout

```
/opt/emailapi-docs/
├── astro.config.mjs           # Site config + sidebar registration
├── package.json               # Astro 5 + Starlight 0.34 (Node 20 compat)
├── deploy.sh                  # Build + Apache reload + smoke test
├── src/
│   ├── assets/logo.svg        # Brand logo (placeholder envelope)
│   ├── styles/custom.css      # Theme overrides + .endpoint .method classes
│   ├── content.config.ts      # Astro content collection (don't touch)
│   └── content/docs/          # ALL DOCS PAGES LIVE HERE
│       ├── index.mdx          # Splash homepage (CardGrid)
│       ├── introduction.md
│       ├── quickstart.mdx
│       ├── authentication.md
│       ├── resend-compatibility.mdx
│       ├── concepts/          # Sending model, IP warmup, suppressions, etc.
│       ├── api-reference/     # Per-endpoint pages (one .mdx per endpoint)
│       │   ├── introduction.md, errors.md, rate-limits.md, idempotency.md
│       │   ├── api-keys/      create.mdx list.mdx delete.mdx
│       │   ├── emails/        send.mdx send-batch.mdx list.mdx retrieve.mdx list-replies.mdx
│       │   ├── domains/       create.mdx list.mdx get.mdx verify.mdx delete.mdx
│       │   ├── lists/         create.mdx list.mdx get.mdx parse-csv.mdx import.mdx list-contacts.mdx add-contact.mdx
│       │   ├── campaigns/     create.mdx preview.mdx launch.mdx pause.mdx resume.mdx list.mdx get.mdx
│       │   └── webhooks/      create.mdx list.mdx delete.mdx
│       ├── webhooks/          introduction.md, event-types.md, verify.mdx
│       ├── sdks/              curl.mdx, python.mdx, node.mdx, resend-drop-in.mdx
│       └── kb/                warming-up.md, avoid-spam-folder.md, subdomain-vs-root.md, audience-hygiene.md
└── dist/                      # Build output (Apache DocumentRoot)
```

The Apache vhost is at `/etc/apache2/sites-available/docs.3ava.com.conf`. It serves `/opt/emailapi-docs/dist/` as static.

The upstream API code being documented lives at `/opt/emailapi/`. Routes are at `/opt/emailapi/app/routes/` and schemas at `/opt/emailapi/app/schemas/`. Always cross-reference the actual route handler before documenting an endpoint.

---

## ⚠️ Critical MDX gotcha

**MDX treats `{anything}` as a JavaScript expression.** Writing `GET /emails/{id}` in MDX prose breaks the build with `id is not defined`.

Rules:
- In **frontmatter description** and prose body of `.mdx` files: use **`:id`** notation (Express style). Example: `GET /emails/:id`.
- Inside the styled endpoint header span, use HTML entities: `&#123;id&#125;`. Example:
  ```mdx
  <p><span class="endpoint"><span class="method get">GET</span> /emails/&#123;id&#125;</span></p>
  ```
- In **`.md` files** (not MDX): plain `{id}` is fine — Markdown doesn't evaluate braces.
- In **fenced code blocks** (```` ``` ````): plain `{id}` is fine — code blocks aren't parsed as JSX.

When the build errors with `Xxx is not defined`, the cause is almost always raw `{xxx}` in MDX prose. Grep with: `grep -rn '{[a-z_]*}' /opt/emailapi-docs/src/content/docs --include='*.mdx'` and replace with `:xxx` notation.

---

## Page conventions (Resend-style)

Every page is **terse, scannable, code-forward**. No fluff prose. The audience is engineers integrating an API.

### Endpoint reference page template (.mdx)

```mdx
---
title: <Verb> a <resource>
description: <METHOD> /path — one-line purpose.
---

import { Tabs, TabItem, Aside } from '@astrojs/starlight/components';

<p><span class="endpoint"><span class="method <method-lower>"><METHOD></span> /path/&#123;id&#125;</span></p>

One-paragraph purpose statement.

## Body parameters

| Field | Type | Required | Description |
|---|---|---|---|
| `field_name` | type | yes/no | Description. |

## Example

<Tabs syncKey="lang">
<TabItem label="cURL">
` ` ` bash
curl -X POST https://mail.3ava.com/api/path \
  -H "Authorization: Bearer am_YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{...}'
` ` `
</TabItem>
<TabItem label="Python">
` ` ` python
import requests
...
` ` `
</TabItem>
<TabItem label="Node.js">
` ` ` javascript
await fetch(...)
` ` `
</TabItem>
</Tabs>

## Response

` ` ` json
{ ... }
` ` `

<Aside type="caution">
  Edge case warnings go in Asides.
</Aside>
```

(Replace ` ` ` with triple-backticks; spaced here so the example doesn't break this skill file.)

### Method classes

The `.method` span uses lowercase HTTP method as class for color:
- `<span class="method get">GET</span>` (blue)
- `<span class="method post">POST</span>` (green)
- `<span class="method patch">PATCH</span>` (amber)
- `<span class="method put">PUT</span>` (amber)
- `<span class="method delete">DELETE</span>` (red)

Defined in `src/styles/custom.css`.

### Concept / KB page template (.md)

```md
---
title: Title
description: One-sentence summary that shows in search results and meta tags.
---

Short hook paragraph.

## Section
...

## See also
- [Related page](/path/)
```

### Tabs syncKey

Always use `syncKey="lang"` on `<Tabs>` so language choice persists across pages — pick Python in one page, see Python in the next.

---

## Adding a new page

1. **Verify the underlying API** (if it's an endpoint page): read the route handler at `/opt/emailapi/app/routes/<resource>.py` and the schema at `/opt/emailapi/app/schemas/<resource>.py`. Document only what actually exists.
2. **Create the file** at the right path under `/opt/emailapi-docs/src/content/docs/`. Use `.mdx` if you need Tabs/Aside/CardGrid components, else `.md`.
3. **Register in the sidebar** — edit `/opt/emailapi-docs/astro.config.mjs`. Add a `{ label: 'Display name', slug: 'path/without-extension' }` entry to the right `sidebar` group. Slug is the URL path (omit `.md`/`.mdx`).
4. **Build to verify**: `cd /opt/emailapi-docs && npm run build`. Watch for `xxx is not defined` (MDX brace issue) and broken-link warnings.
5. **Deploy**: `/opt/emailapi-docs/deploy.sh`.

---

## Sidebar config (`astro.config.mjs`)

The sidebar is hand-curated, not auto-generated. Top-level groups:
- Get Started, Concepts, API Reference, Webhooks, SDKs, Knowledge base

API Reference subgroups (api-keys, emails, domains, etc.) use `collapsed: true` for the lower-traffic ones; Emails is open by default.

When adding sub-resources, follow the existing pattern:
```js
{
  label: 'Lists & contacts',
  collapsed: true,
  items: [
    { label: 'Create list', slug: 'api-reference/lists/create' },
    ...
  ],
},
```

---

## Building, previewing, deploying

```bash
# One-time install (only if node_modules missing)
cd /opt/emailapi-docs && npm install --no-audit --no-fund

# Hot-reload dev server (Ctrl+C to stop)
cd /opt/emailapi-docs && npm run dev
# → http://localhost:4321/

# Production build (output to dist/)
cd /opt/emailapi-docs && npm run build

# Deploy (build + Apache reload + smoke test)
/opt/emailapi-docs/deploy.sh
```

Build typically completes in 4–8 seconds for the current 54-page site.

---

## Apache vhost

`/etc/apache2/sites-available/docs.3ava.com.conf` — already enabled.
- DocumentRoot: `/opt/emailapi-docs/dist`
- Port 80 (Cloudflare terminates TLS upstream)
- Trailing-slash rewrite (Astro emits `/path/index.html`)
- Custom 404 from `/404.html`
- Aggressive caching for hashed assets, short cache for HTML

If you change the vhost: `apache2ctl configtest && systemctl reload apache2`.

---

## Stack version pins (don't bump without testing)

`package.json` overrides exist because:
- **Node 20** on this server (Astro 6 needs Node 22). Pinned to **Astro 5.13.5** + **Starlight 0.34.6**.
- **Sitemap 3.7+** brings zod v4, conflicts with Astro 5's zod v3. Pinned `@astrojs/sitemap@3.4.2` + `zod@^3.25.76` in `overrides`.

If you ever need to upgrade: install Node 22 first (via nvm), then bump Astro to ^6, then drop the overrides block.

If `npm install` hangs or fails after dependency edits, use `npm install --force` (it's expected here).

---

## Common tasks

### Add a new endpoint page

1. Read `/opt/emailapi/app/routes/<resource>.py` for the route signature.
2. Read `/opt/emailapi/app/schemas/<resource>.py` for request/response shape.
3. Create `/opt/emailapi-docs/src/content/docs/api-reference/<resource>/<action>.mdx` using the endpoint template above.
4. Add to `astro.config.mjs` sidebar under the right group.
5. `cd /opt/emailapi-docs && npm run build` — confirm clean.
6. `/opt/emailapi-docs/deploy.sh`.

### Update an existing endpoint after API change

1. Edit the existing `.mdx` (don't create a duplicate).
2. Re-build + re-deploy.

### Add a new top-level section

1. Create the directory under `src/content/docs/`.
2. Add the pages.
3. Add a new top-level entry to the `sidebar` array in `astro.config.mjs`:
   ```js
   {
     label: 'New section',
     items: [{ label: 'Page', slug: 'new-section/page' }],
   },
   ```
4. Build + deploy.

### Brand the site

- Logo: replace `/opt/emailapi-docs/src/assets/logo.svg` (32x32 SVG works well).
- Favicon: replace `/opt/emailapi-docs/public/favicon.svg`.
- Colors: edit `--sl-color-accent` in `/opt/emailapi-docs/src/styles/custom.css` (currently green `#16a34a`).

### Search

Pagefind is enabled by default — built into the search index at build time. No config required. To exclude a page from search: add `pagefind: false` to the page frontmatter.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| `xxx is not defined` during build | Raw `{xxx}` in MDX prose. Replace with `:xxx` or `&#123;xxx&#125;`. See "Critical MDX gotcha" above. |
| `Cannot read properties of undefined (reading '_zod')` | Zod v3/v4 conflict. Verify `package.json` `overrides` block is intact and `npm install --force` ran. |
| `Node.js v20.19.0 is not supported by Astro!` | Astro got bumped to 6. Pin back to `^5.13.5`. |
| Build succeeds but page 404s | Sidebar entry has wrong slug, OR the file extension `.md` vs `.mdx` mismatched the components used. MDX components require `.mdx`. |
| `<Aside>` / `<Tabs>` rendered as literal text | File is `.md`, should be `.mdx`. Rename and re-build. |
| Apache returns 404 after a new page is added | The build didn't run, OR Apache cached the old 404. Run `deploy.sh`; check `dist/<path>/index.html` exists. |
| Dev server shows pages but `npm run build` fails | MDX runtime errors only show at build time. Run `npm run build` and read the stack trace. |

---

## Style guide for prose

- **Terse.** Cut adjectives. "Verify the domain" not "easily and quickly verify your sending domain."
- **Code over prose.** Show the curl/Python/Node call before explaining what it does.
- **Tables for parameters.** Always. Never put parameter docs in prose paragraphs.
- **Asides for warnings.** `<Aside type="caution">` for footguns, `<Aside type="tip">` for shortcuts, `<Aside type="note">` for clarifications.
- **No "in this section we will...".** Just do it.
- **Realistic example values.** `am_YOUR_KEY`, `mail.acme.com`, `dom_a1b2...`, ISO 8601 timestamps. Never `lorem ipsum`.
- **Imperative voice in headings.** "Create a domain", "Verify signatures" — not "Domain Creation" or "Signature Verification".

---

## What NOT to do

- **Don't auto-generate from OpenAPI** unless asked. The hand-written pages are more useful than schema dumps.
- **Don't add tracking scripts, comment widgets, or analytics** unless explicitly requested.
- **Don't add a logo image you don't have rights to.** The placeholder envelope SVG is fine until a real brand asset arrives.
- **Don't write into `dist/`.** It's regenerated on every build.
- **Don't `npm update`** without checking the version pins above. Astro 6 will break the build on this Node 20 server.
- **Don't document endpoints that don't exist** in `/opt/emailapi/app/routes/`. Verify against the source first.
- **Don't reflexively add a `## Conclusion` or `## Summary`** to pages. They're noise.

---

## Quick reference: where things are

| Thing | Path |
|---|---|
| Docs source | `/opt/emailapi-docs/src/content/docs/` |
| Sidebar config | `/opt/emailapi-docs/astro.config.mjs` |
| Theme CSS | `/opt/emailapi-docs/src/styles/custom.css` |
| Build output | `/opt/emailapi-docs/dist/` |
| Apache vhost | `/etc/apache2/sites-available/docs.3ava.com.conf` |
| Deploy script | `/opt/emailapi-docs/deploy.sh` |
| Upstream API code | `/opt/emailapi/app/routes/` + `/opt/emailapi/app/schemas/` |
| Live URL | https://docs.3ava.com/ |
| Local dev | http://localhost:4321/ (after `npm run dev`) |
