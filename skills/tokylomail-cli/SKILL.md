---
name: tokylomail-cli
description: >-
  Use the tokylomail CLI (@tokylomail/cli) for terminal and CI workflows —
  forwarding webhooks to localhost during development, quick one-off sends, and
  checking a message's delivery status. Use when the user wants to test webhooks
  locally (like `stripe listen`), send mail from a shell script, or run
  tokylomail in CI.
---

# tokylomail CLI (`@tokylomail/cli`)

A dependency-light terminal client. Install globally, or run ad-hoc with `npx`.

```bash
npm install -g @tokylomail/cli   # provides the `tokylomail` command
# or: npx @tokylomail/cli <command>
```

All commands read **`TOKYLOMAIL_API_KEY`** from the environment.
`TOKYLOMAIL_DEFAULT_FROM` (default sender for `send`) and `TOKYLOMAIL_API_BASE`
(override base URL) are optional.

## Commands

### `listen` — forward webhooks to your machine

```bash
tokylomail listen [--port <n>]
```

Starts a local HTTP server, opens a public tunnel to it, **registers a temporary
webhook endpoint** with tokylomail for `email.delivered`, `email.bounced`,
`email.complained`, `email.opened`, and `email.clicked`, then prints each event
live in a table with the full JSON payload. On `Ctrl-C` it deletes the temporary
endpoint and closes the tunnel. This is the `stripe listen` / `resend listen`
equivalent — the fastest way to see and debug events without deploying.

> The tunnel relies on `localtunnel`. If it fails to load, reinstall the CLI
> (`npm install -g @tokylomail/cli`).

### `send` — quick one-off send

```bash
tokylomail send \
  --to user@example.com \
  --from "Acme <hello@mail.yourco.com>" \
  --subject "Hello" \
  --html "<h1>Hi there</h1>"
```

`--to` is required; `--from` is required unless `TOKYLOMAIL_DEFAULT_FROM` is set;
provide `--html` and/or `--text`. The CLI attaches a random `Idempotency-Key`
automatically and prints the returned `message_id` and `status`.

### `status` — check delivery

```bash
tokylomail status msg_01HZ...
```

Prints the message's status (color-coded), recipient, subject, created time, and
provider message ID.

## CI usage

- Set `TOKYLOMAIL_API_KEY` as a CI secret (never echo it).
- Use a **sandbox key** in CI so test runs never send real mail.
- `tokylomail send` exits non-zero on API error, so it fails the job naturally;
  gate it behind a branch/condition if a step must actually deliver.
- For richer automation in CI, prefer a small script using the Node/Python/Go
  SDK over shelling out to the CLI.
