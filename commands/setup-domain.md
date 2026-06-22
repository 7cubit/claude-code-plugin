---
description: Add a tokylomail sending domain, show its DNS records, and verify it.
argument-hint: "<domain> (e.g. mail.yourco.com)"
---

Walk the user through standing up a verified sending domain for: **$ARGUMENTS**

If no domain was provided, ask for one and recommend a **subdomain**
(`mail.` / `send.`) so sending reputation is isolated from their root domain.

Steps:

1. **Add the domain** — use the `add_domain` MCP tool (or
   `POST /v1/domains { "domain_name": "$ARGUMENTS" }`). Capture the returned
   domain `id`.
2. **Show the DNS records to publish** — from the `add_domain` response or
   `GET /v1/domains/$ARGUMENTS/dns`. Present them as a clear table
   (type · name · value · purpose). Expect:
   - **DKIM** — two `CNAME` records (signs every message).
   - **SPF** — a `TXT` record. Warn them to **merge** it into any existing SPF
     record (never publish two SPF records).
   - **Tracking (optional)** — offer `PUT /v1/domains/$ARGUMENTS/tracking` to set
     an open/click tracking CNAME.
3. **Have them add the records** at their DNS provider, then **verify** with the
   `verify_domain` MCP tool (or `POST /v1/domains/:id/verify`). Note propagation
   is typically 5–30 min and the platform also re-checks on a poller.
4. **Recommend DMARC** — publish `_dmarc.$ARGUMENTS` `TXT`
   `v=DMARC1; p=none; rua=mailto:dmarc@…` starting in monitor mode.

For the deliverability rationale and warm-up guidance, defer to the
`email-best-practices` skill. Do not invent record values — read them from the
API response.
