---
description: Forward tokylomail webhook events to your local machine for live debugging.
argument-hint: "[--port <n>]"
---

Help the user watch tokylomail webhook events live on their machine — the
`stripe listen` equivalent. Extra flags: **$ARGUMENTS**

Steps:

1. **Check the CLI.** Ensure `@tokylomail/cli` is available (`npx @tokylomail/cli`
   works without a global install). Ensure `TOKYLOMAIL_API_KEY` is exported
   (recommend a sandbox key). Don't print the key.
2. **Run it:** `tokylomail listen $ARGUMENTS` (e.g. `tokylomail listen --port 3333`).
   Explain what it does: starts a local server, opens a public tunnel, registers
   a **temporary** webhook endpoint for `email.delivered`, `email.bounced`,
   `email.complained`, `email.opened`, and `email.clicked`, and prints each event
   with its full JSON payload.
3. **Trigger an event** so they see output — e.g. fire `/tokylomail:send-test` in
   another shell, or send to an address that will bounce.
4. **Clean up:** `Ctrl-C` deletes the temporary endpoint and closes the tunnel.

If they want to verify signatures on the events they receive, point them at
`/tokylomail:verify-webhook`. For receiving *inbound* mail (not event webhooks),
use the `inbound-agent` skill.
