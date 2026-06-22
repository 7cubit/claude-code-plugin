---
name: tokylomail
description: >-
  Build with the tokylomail email API and SDKs. Use whenever the user is sending
  transactional or marketing email, integrating tokylomail, writing code against
  api.tokylomail.com, choosing the Node/Python/Go/React SDK, or working with
  messages, domains, templates, suppressions, contacts, webhooks, analytics, or
  API keys. Covers auth, idempotency, rate limits, error handling, and the full
  endpoint map — including resources not yet exposed as MCP tools.
---

# Building with tokylomail

tokylomail is an EU-resident transactional + marketing email platform. This
plugin bundles the **tokylomail MCP server**, so you can often act directly via
MCP tools (`send_email`, `check_delivery`, …). For anything the MCP server does
not cover, generate code against the REST API using one of the official SDKs.

## Connection facts (always)

- **Base URL:** `https://api.tokylomail.com`
- **Auth header:** `Authorization: Bearer <API_KEY>` on every request.
- **Get a key:** app.tokylomail.com → **Developers → API Keys**. Use a **sandbox
  (test) key** while developing — it routes to a test environment and never
  sends real mail. Never paste a live key into code, logs, or chat; read it from
  an env var (`TOKYLOMAIL_API_KEY`).
- **Content type:** `application/json` for all request bodies.
- **Versioning:** all customer endpoints are under `/v1/`.

## Decision: MCP tool, SDK, or curl?

1. **Prefer the bundled MCP tools** for interactive actions — sending a test
   email, checking delivery, listing/adding/verifying domains, managing inbound
   routes and mailboxes, listing templates. (Full list below.)
2. **Generate SDK code** when the user is building an app or wants something
   committed to their codebase. Match their language.
3. **Use curl** for quick one-offs or languages without an SDK.

### MCP tools bundled by this plugin

`send_email`, `send_template`, `check_delivery`, `search_messages`,
`list_domains`, `add_domain`, `verify_domain`, `list_inbound_routes`,
`create_inbound_route`, `list_templates`, `get_template`, `create_mailbox`,
`list_mailboxes`, `read_mailbox`, `read_message`, `search_mailbox`,
`delete_mailbox`.

**Not yet MCP tools — use an SDK or curl:** suppressions, contacts/audiences,
broadcasts, segments, automations, webhook-endpoint management, analytics, and
API-key CRUD. (The Node/Python/Go SDKs cover webhooks and more; see below.)

## Official SDKs

| Language | Install | Import / construct | Base default |
|---|---|---|---|
| Node / TS | `npm install tokylomail` | `import { Tokylomail } from 'tokylomail'; const c = new Tokylomail(process.env.TOKYLOMAIL_API_KEY)` | `https://api.tokylomail.com` |
| Python | `pip install tokylomail` | `from tokylomail import Tokylomail; c = Tokylomail(api_key=...)` | same |
| Go | `go get github.com/tokylomail/tokylomail-go` | `import tokylomail "github.com/tokylomail/tokylomail-go"; c := tokylomail.New(apiKey)` | same |
| React | `npm install @tokylomail/react @react-email/render react` | wraps the Node SDK, adds a `react` prop → see the `react-email` skill | same |
| CLI | `npm install -g @tokylomail/cli` | `tokylomail listen / send / status` → see the `tokylomail-cli` skill | same |

Scaffold a fresh project in any of TS/Python/Go with `npx create-tokylomail`.

## Sending email

`POST /v1/messages/send` — accepts a single message. Returns `202 Accepted` with
`{ "message_id": "msg_…", "status": "queued" }`.

```bash
curl -X POST https://api.tokylomail.com/v1/messages/send \
  -H "Authorization: Bearer $TOKYLOMAIL_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "from": "Acme <hello@yourdomain.com>",
    "to": "user@example.com",
    "subject": "Welcome",
    "html_body": "<h1>Hi there</h1>",
    "text_body": "Hi there"
  }'
```

```typescript
import { Tokylomail } from 'tokylomail';
const tokylomail = new Tokylomail(process.env.TOKYLOMAIL_API_KEY!);

const { message_id } = await tokylomail.emails.send({
  from: 'hello@yourdomain.com',
  to: 'user@example.com',
  subject: 'Hello from Tokylomail',
  html: '<h1>It works!</h1>',
});
```

```python
from tokylomail import Tokylomail
client = Tokylomail(api_key=os.environ["TOKYLOMAIL_API_KEY"])

result = client.emails.send(
    from_="hello@yourdomain.com",
    to="user@example.com",
    subject="Hello from Tokylomail",
    html="<h1>It works!</h1>",
)
```

### Send-request fields

`from` (required), `to` (required, string or array), `subject` (required), and
one of `html`/`html_body` or `text`/`text_body`. Optional: `cc`, `bcc`,
`reply_to`, `headers` (≤10, no `X-Tokyl` prefix), `metadata` (≤20 keys),
`tags` (≤5), `attachments` (base64 `{ filename, content_type, data }`),
`send_at` (ISO-8601, schedule), `track_opens`, `track_clicks`,
`priority` (`critical` | `default` | `bulk`), `ip_pool`.

> The REST body accepts both `html`/`text` and `html_body`/`text_body`. The
> Node/Python/Go SDKs use `html`/`text`; raw curl examples in the dashboard use
> `html_body`/`text_body`. Both work.

### Other send paths

- **Template:** `POST /v1/messages/send-template` — `{ to, template_slug,
  variables }`. SDK: `emails.sendTemplate(...)`.
- **Batch:** `POST /v1/messages/batch` — `{ messages: [...] }`. SDK:
  `emails.batch({ messages })`. Returns `{ accepted, rejected }`.

## Idempotency, rate limits, errors

- **Idempotency:** pass `Idempotency-Key: <unique>` on sends. A retried key
  returns the original result (and `409` while the first is still in flight).
  Keys are scoped per workspace, 24h TTL. **Always set one on automated sends.**
- **Rate limits:** exceeded → `429 Too Many Requests` with a `Retry-After`
  (seconds) header and `RateLimit-Limit/Remaining/Reset`. Back off and retry.
- **Status codes:** `202` queued, `400` malformed, `401` bad/missing key,
  `402` feature not on plan, `403` insufficient scope / suspended, `404` missing,
  `409` idempotency in flight, `422` validation (`{ "errors": { field: msg } }`),
  `429` rate limited, `5xx` server. The Node SDK throws `TokyloMailError` with
  `.status`.

## Endpoint map (by resource)

| Resource | Endpoints | SDK namespace |
|---|---|---|
| Send | `POST /v1/messages/{send,send-template,batch}` | `emails` |
| Messages / logs | `GET /v1/messages/logs`, `GET /v1/messages/:id`, `GET /v1/messages/logs/:id/timeline`, `DELETE /v1/messages/:id` (cancel), `POST /v1/messages/:id/replay` | `messages` |
| Domains | `GET/POST /v1/domains`, `GET /v1/domains/:domain/dns`, `POST /v1/domains/:id/verify`, `PUT /v1/domains/:domain/tracking`, `DELETE /v1/domains/:id` | `domains` |
| Templates | `GET/POST /v1/templates`, `GET/PUT/DELETE /v1/templates/:slug`, `POST /v1/templates/preview` | `templates` |
| Suppressions | `GET/POST /v1/suppressions`, `DELETE /v1/suppressions/:email`, `POST /v1/suppressions/import` | curl / SDK request |
| Webhooks | `GET/POST /v1/webhooks/endpoints`, `GET/DELETE /v1/webhooks/endpoints/:id`, `POST /v1/webhooks/endpoints/:id/{rotate-secret,ping}`, `GET /v1/webhooks/deliveries`, `POST /v1/webhooks/deliveries/:id/retry` | `webhooks` |
| Inbound | `GET/POST /v1/inbound-routes`, `PUT/DELETE /v1/inbound-routes/:id`, mailboxes under `/v1/mailboxes` | `inbound`, `mailboxes` |
| Contacts / audiences | `GET/POST /v1/contacts`, `POST /v1/contacts/batch`, `/v1/contacts/by-email/:email`, `GET/POST /v1/audiences`, `GET /v1/tags` | curl / SDK request |
| Analytics | `GET /v1/analytics/timeseries`, `/v1/analytics/kpi`, `GET /v1/metrics`, `GET /v1/deliverability` | curl / SDK request |
| API keys | `GET/POST /v1/api-keys`, `POST /v1/api-keys/:id/rotate`, `DELETE /v1/api-keys/:id` | curl / SDK request |

> Some endpoints are plan-gated (analytics, broadcasts, segments, automations,
> custom SMTP, inbound, dedicated IPs). A `402` means the workspace's plan does
> not include that feature.

## API-key scopes

When creating keys, grant the narrowest scope that works:
`send_email`, `read_logs`, `manage_webhooks`, `manage_mailboxes`,
`manage_suppressions`, `manage_api_keys`, `billing`, or `all`. An empty scope
list defaults to `all`; `all` cannot be combined with narrower scopes.

## Related

- Domains, DKIM/SPF/DMARC, deliverability → the `email-best-practices` skill.
- React Email templates → the `react-email` skill.
- Receiving mail / agent inboxes → the `inbound-agent` skill.
- Local webhook testing & CI → the `tokylomail-cli` skill.
- Verifying webhook signatures → run `/tokylomail:verify-webhook`.
