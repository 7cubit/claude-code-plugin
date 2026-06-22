# Tokylomail — Claude Code plugin

**Email expertise for [tokylomail](https://www.tokylomail.com), on by default.**

One install bundles the tokylomail MCP server and five skills, so Claude Code can
send and track email, set up domains, build templates, verify webhooks, and
follow deliverability and compliance best practices — without you wiring up
anything by hand.

## Install

```text
/plugin marketplace add 7cubit/claude-code-plugin
/plugin install tokylomail@tokylomail
```

You'll be prompted for your **tokylomail API key** at enable time (start with a
sandbox/test key from app.tokylomail.com → **Developers → API Keys**). It's
stored in your system keychain — never written to settings in plaintext.

Prefer the terminal? `claude plugin install tokylomail@tokylomail` after adding
the marketplace.

## What's inside

### MCP server

Bundles [`@tokylomail/mcp-server`](https://www.npmjs.com/package/@tokylomail/mcp-server)
(17 tools) — launched via `npx`, authenticated with your configured key:

- **Email** — `send_email`, `send_template`, `check_delivery`, `search_messages`
- **Domains** — `list_domains`, `add_domain`, `verify_domain`
- **Inbound** — `list_inbound_routes`, `create_inbound_route`
- **Templates** — `list_templates`, `get_template`
- **Mailboxes** — `create_mailbox`, `list_mailboxes`, `read_mailbox`,
  `read_message`, `search_mailbox`, `delete_mailbox`

### Skills (auto-activated)

| Skill | When it fires |
|---|---|
| `tokylomail` | Building against the API/SDKs — auth, sending, idempotency, rate limits, the full endpoint map (incl. suppressions, contacts, analytics, webhooks, API keys via SDK/curl). |
| `react-email` | Authoring email as React components with `@tokylomail/react`. |
| `email-best-practices` | SPF/DKIM/DMARC, domain verification, deliverability, suppression hygiene, CAN-SPAM/GDPR, EU residency. |
| `inbound-agent` | Receiving and safely processing inbound mail; agent inboxes. |
| `tokylomail-cli` | Local webhook forwarding (`listen`), quick sends, CI. |

### Slash commands

- `/tokylomail:quickstart` — scaffold a project and send your first email
- `/tokylomail:setup-domain <domain>` — add → show DNS → verify a sending domain
- `/tokylomail:send-test <to>` — send a test email and confirm delivery
- `/tokylomail:verify-webhook` — generate signature-verification code for your stack
- `/tokylomail:listen` — stream webhook events to your machine

## Configuration

| Option | Required | Notes |
|---|---|---|
| `api_key` | Yes | Sandbox or live key. Keychain-stored (sensitive). |
| `default_from` | No | e.g. `Acme <hello@yourdomain.com>` — used when a send omits the sender. |
| `base_url` | No | Override for self-hosted/regional deployments. Default `https://api.tokylomail.com`. |

These map to the MCP server's `TOKYLOMAIL_API_KEY`, `TOKYLOMAIL_DEFAULT_FROM`,
and `TOKYLOMAIL_BASE_URL` environment variables.

## Publishing prerequisite

This plugin launches the MCP server with `npx -y @tokylomail/mcp-server@latest`,
so the following packages must be published to the **public npm registry** for a
fresh install to resolve:

- `@tokylomail/mcp-server` (and its dependency `tokylomail`)
- `@tokylomail/react`, `@tokylomail/cli`, `create-tokylomail` (used by the React
  and CLI skills and the quickstart command)

Until they're published, the plugin's files are correct but the MCP server and
CLI-backed flows won't run for end users. Publish from `sdks/*` (each has a build
step), then verify with `npm view @tokylomail/mcp-server version`.

## Local development

```bash
# Validate structure
claude plugin validate ./claude-plugin

# Load without installing (skills + /tokylomail:* commands appear in /help)
TOKYLOMAIL_API_KEY=<sandbox-key> claude --plugin-dir ./claude-plugin
```

## Links

- Website — https://www.tokylomail.com
- Dashboard — https://app.tokylomail.com
- API base — https://api.tokylomail.com
- Support — support@tokylomail.com

MIT licensed.
