---
name: mail3ava-usage
description: Send transactional and marketing email through the mail.3ava.com (3AVA Mail) API — create domains, lists, campaigns; send single emails or batches; manage webhooks. Use when the user wants to send email, run a campaign, manage contacts, verify a domain, or wire webhooks against the mail.3ava.com platform. NOT for editing the FastAPI source — that's a separate codebase task.
allowed-tools: Bash, Read, Write
argument-hint: "[send|campaign|list|domain|webhook|status]"
---

# mail.3ava.com Usage Skill

You send email through **mail.3ava.com** — a self-hosted, Resend-compatible API. This skill teaches you the API surface and the conventions used on this account.

**Mode:** `$ARGUMENTS` (default: handle whatever the user asks)
- `send` = send a single email or batch
- `campaign` = create / preview / launch / monitor a campaign
- `list` = create a list, upload a CSV, manage contacts
- `domain` = add or verify a sending domain
- `webhook` = register or list webhooks
- `status` = check email / campaign status

---

## Base URL + auth

```
BASE  = https://mail.3ava.com/api
KEY   = am_YOUR_API_KEY_HERE   # 3AVA Mail account, full_access
```

Every authenticated request:
```http
Authorization: Bearer am_YOUR_API_KEY_HERE
Content-Type: application/json
```

The API is Resend-compatible — the official Resend SDK works by overriding `baseUrl` to `https://mail.3ava.com/api`.

---

## Verified sending domains

These are already added + verified — use them directly as `from` addresses:

| Domain | Notes |
|---|---|
| `hi2b.com` | Mexico Paradise Vacations — Filipino-Am family travel |
| `724vacation.com` | Vacation certificates — Filipino-Am audience |
| `3ava.com` | Internal/admin |
| `amdy.io` | Internal/admin |

`test.amdy.io` exists but is pending verification.

---

## Resource IDs to know

```
hi2b.com domain_id        = e04570c0-c0f7-4c75-8fd1-be90476b17a3
"Vacations" list_id       = 5ba93eb5-a736-440e-8714-793109d4ba00
```

For other resources: list them with `GET /lists`, `GET /domains`, etc.

---

## Send a single email

```bash
curl -X POST https://mail.3ava.com/api/emails \
  -H "Authorization: Bearer am_YOUR_API_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "from": "Maricel Santos <maricel@hi2b.com>",
    "to": ["recipient@example.com"],
    "reply_to": "maricel@hi2b.com",
    "subject": "Hello",
    "html": "<p>Hi.</p>",
    "text": "Hi."
  }'
```

Response:
```json
{ "id": "...", "status": "queued", "created_at": "..." }
```

Status moves `queued → sent → delivered` (or `bounced` / `failed` / `suppressed`).

### Python equivalent

```python
import json, urllib.request

KEY  = "am_YOUR_API_KEY_HERE"
BASE = "https://mail.3ava.com/api"

def req(method, path, body=None, timeout=60):
    r = urllib.request.Request(BASE + path,
        data=json.dumps(body).encode() if body else None, method=method,
        headers={"Authorization": f"Bearer {KEY}", "Content-Type": "application/json"})
    try:
        with urllib.request.urlopen(r, timeout=timeout) as resp:
            return json.loads(resp.read() or b"{}")
    except urllib.error.HTTPError as e:
        return {"__error": f"HTTP {e.code}", "body": e.read().decode()[:500]}

res = req("POST", "/emails", {
    "from": "Maricel Santos <maricel@hi2b.com>",
    "to": ["recipient@example.com"],
    "reply_to": "maricel@hi2b.com",
    "subject": "Hello",
    "html": "<p>Hi.</p>",
    "text": "Hi.",
})
print(res)
```

---

## Send batch (up to 100 in one request)

```bash
curl -X POST https://mail.3ava.com/api/emails/batch \
  -H "Authorization: Bearer ..." \
  -H "Content-Type: application/json" \
  -d '{"emails": [ {...}, {...} ]}'
```

---

## Check email status

```bash
curl https://mail.3ava.com/api/emails/<email_id> \
  -H "Authorization: Bearer ..."
```

---

## Create a draft campaign

```bash
curl -X POST https://mail.3ava.com/api/campaigns \
  -H "Authorization: Bearer ..." \
  -H "Content-Type: application/json" \
  -d '{
    "name": "April newsletter",
    "list_id": "5ba93eb5-a736-440e-8714-793109d4ba00",
    "domain_id": "e04570c0-c0f7-4c75-8fd1-be90476b17a3",
    "subject_template": "{{first_name}}, your April update",
    "preheader_template": "Three new things this month.",
    "html_template": "<p>Hi {{first_name}},</p>...",
    "text_template": "Hi {{first_name}},\n...",
    "from_address": "newsletter@hi2b.com",
    "reply_to": "support@hi2b.com",
    "daily_cap": 500,
    "per_minute_cap": 60
  }'
```

Returns `{ "id": "...", "status": "draft", ... }`. The campaign is NOT sent until you launch.

### Preview (AI subject suggestions + tone score + sample renders)

```bash
curl -X POST https://mail.3ava.com/api/campaigns/<id>/preview \
  -H "Authorization: Bearer ..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

Returns 5 subject candidates, 3 preheader candidates, a 1–5 tone score, and 3 sample-contact renders. The LLM is z.ai (free tier — has per-minute rate cap; if `subject_suggestions` is empty, retry after a minute).

### Launch

```bash
curl -X POST https://mail.3ava.com/api/campaigns/<id>/launch \
  -H "Authorization: Bearer ..."
```

Once launched, the dispatcher creates one `campaign_send` row per valid contact and begins pacing at the configured `per_minute_cap` within the send window. Auto-pauses on:
- Bounce rate > 3% (rolling 1h)
- Complaint rate > 0.1% (rolling 1h)

### Pause / resume

```bash
curl -X POST https://mail.3ava.com/api/campaigns/<id>/pause   -H "Authorization: Bearer ..."
curl -X POST https://mail.3ava.com/api/campaigns/<id>/resume  -H "Authorization: Bearer ..."
```

---

## Lists & contacts

### Create a list

```bash
curl -X POST https://mail.3ava.com/api/lists \
  -H "Authorization: Bearer ..." \
  -H "Content-Type: application/json" \
  -d '{"name": "Newsletter subscribers", "description": "Opted in via website footer"}'
```

### Upload a CSV (two-step: parse → import)

```bash
# Step 1 — upload, AI suggests column mapping
curl -X POST https://mail.3ava.com/api/lists/<list_id>/parse-csv \
  -H "Authorization: Bearer ..." \
  -F "file=@contacts.csv"

# Step 2 — confirm mapping, queue import
curl -X POST https://mail.3ava.com/api/lists/<list_id>/import \
  -H "Authorization: Bearer ..." \
  -H "Content-Type: application/json" \
  -d '{
    "import_id": "<from-step-1>",
    "mapping": { "phone": "Mobile", "custom_fields.state": "State" }
  }'
```

Verification runs automatically — each contact ends up classified `valid` / `invalid` / `risky` / `unknown`. Send only to `valid` on cold lists.

### Add a single contact

```bash
curl -X POST https://mail.3ava.com/api/lists/<list_id>/contacts \
  -H "Authorization: Bearer ..." \
  -H "Content-Type: application/json" \
  -d '{
    "email": "maria@example.com",
    "first_name": "Maria",
    "custom_fields": {"state": "CA"}
  }'
```

---

## Domains

### Add a new sending domain

```bash
curl -X POST https://mail.3ava.com/api/domains \
  -H "Authorization: Bearer ..." \
  -H "Content-Type: application/json" \
  -d '{"name": "mail.newdomain.com"}'
```

Returns the DNS records to add (SPF, DKIM, DMARC, MX). Add them with the DNS provider, wait 5–10 min, then verify:

```bash
curl -X POST https://mail.3ava.com/api/domains/<id>/verify \
  -H "Authorization: Bearer ..."
```

---

## Webhooks

```bash
# Register
curl -X POST https://mail.3ava.com/api/webhooks \
  -H "Authorization: Bearer ..." \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://yourapp.com/webhooks/amdy",
    "events": ["email.delivered", "email.bounced", "email.complained"]
  }'
```

The response includes `signing_secret` (starts with `whsec_`) — store it, it's shown only once. Verify incoming webhooks using HMAC-SHA256 of `{timestamp}.{body}` against the `X-3AVA-Signature` header.

Available events: `email.sent`, `email.delivered`, `email.bounced`, `email.complained`, `email.opened`, `email.clicked`, `email.failed`, `campaign.sent`, `campaign.delivered`, `campaign.auto_paused`. Use `["*"]` to subscribe to all.

---

## Public endpoints (no auth)

These run on the same hostname for end-user-facing functions:

- `GET https://mail.3ava.com/u/<token>` — unsubscribe page (HTML)
- `POST https://mail.3ava.com/u/<token>` — RFC 8058 one-click unsubscribe
- `GET https://mail.3ava.com/o/<token>.gif` — open-tracking pixel
- `GET https://mail.3ava.com/c/<token>?u=<encoded>` — click-tracking redirect

These are auto-injected into outbound emails — you typically don't call them directly.

---

## Cold-send conventions for this account

The hi2b.com / 724vacation.com lists are Filipino-American audiences. House style for cold-list sends:

- **Persona**: "Maricel Santos <maricel@hi2b.com>" with a real-human reply-to (NOT `support@`)
- **Plain HTML**: no buttons, no images, no table-based signature with photo. Inline link only.
- **Subject ≤ 50 chars**, no `

, no ALL CAPS, no "free" in subject (body is fine)
- **One link max**, with explicit unsubscribe sentence in body
- **Lead magnet language**: "short ebook about luxury travel" (NOT "free PDF" / "guide")
- **Light Tagalog only** — `kumusta`, `salamat`, `walang problema`, `sulit`. Avoid heavy code-switch unless segment is confirmed 1st-gen.

Warm-list sequences (post-opt-in) can use the table-based signature with photo.

---

## Pacing rules

- Account rate limit: **50 req/sec** on `POST /emails`
- Each IP carries a `daily_limit` per [warmup phase](https://docs.3ava.com/concepts/ip-warmup/)
- Cold list day-1 volume cap: **300/day per IP**, ramp ~2× daily if bounce < 2% and complaint < 0.05%
- Don't blast — the campaign dispatcher paces sends across the configured `send_window_start_hour`–`end_hour`

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `400 Domain not verified` | `from` domain isn't on the verified list | List domains with `GET /domains`; verify or use a verified one |
| `401 Unauthorized` | Bad / missing / revoked API key | Re-check the key. Active keys: `GET /api-keys` |
| `200` but `status: "suppressed"` | Recipient previously bounced or complained | Not an error. Check `/suppressions/<email>`; remove only if you've verified the address is healthy now |
| Campaign auto-paused | Bounce or complaint rate breached threshold | Check `pause_reason` field; investigate before resume |
| Preview returns empty subject_suggestions | z.ai LLM hit per-minute rate cap | Wait 60s and retry |
| `429 Too many requests` | Account rate limit | Back off per `Retry-After` header; switch to batch endpoint if sending many |

---

## Reference

- **API docs**: https://docs.3ava.com/ (or `npm run dev` in `/opt/emailapi-docs/` for local preview)
- **Dashboard**: https://mail.3ava.com/ (SvelteKit UI at root path)
- **Source code** (read-only, don't edit unless asked): `/opt/emailapi/`
- **Local API on this server**: http://127.0.0.1:8100 (FastAPI direct, no Apache layer)
- **Local dashboard on this server**: http://127.0.0.1:8101

---

## What NOT to do

- **Don't blast a fresh cold list at full volume.** Ramp per the pacing rules above.
- **Don't use `support@hi2b.com` as a cold-send `reply_to`**. Cold = real human address.
- **Don't include the photo signature on cold sends.** Plain text-style only.
- **Don't add the API key to git, browser JS, or mobile apps.** Server-side only.
- **Don't manually remove complaint suppressions.** They're permanent for a reason.
- **Don't edit `/opt/emailapi/` source** unless the user explicitly asks. This skill is for USING the API, not modifying it.
- **Don't send to a recipient on the suppression list** by force — the API will already block it cleanly with `status: "suppressed"`. Trust the platform.
