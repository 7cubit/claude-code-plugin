---
description: Scaffold a tokylomail project and send your first email in ~60 seconds.
argument-hint: "[language: node|python|go]"
---

Help the user go from zero to a sent email with tokylomail.

Requested language (optional): **$ARGUMENTS** — if empty, ask which of
Node/TypeScript, Python, or Go they want, defaulting to the language of the
current project if obvious.

Steps:

1. **Confirm prerequisites.** They need a tokylomail API key
   (app.tokylomail.com → Developers → API Keys). Recommend a **sandbox/test
   key** for the first run. Have them export it: `export TOKYLOMAIL_API_KEY=…`.
   Never print the key back.
2. **Scaffold.** Run `npx create-tokylomail` and pick the chosen language. It
   generates a minimal project (`send.ts` / `send.py` / `main.go`), a `.env`,
   and install instructions. Alternatively, if they already have a project, just
   add the SDK (`npm install tokylomail`, `pip install tokylomail`, or
   `go get github.com/tokylomail/tokylomail-go`).
3. **Set the sender.** A `from` address must be on a verified domain. If they
   don't have one yet, point them at `/tokylomail:setup-domain`; for a pure test
   send they can use the sandbox key without a verified domain.
4. **Send.** Either invoke the bundled `send_email` MCP tool, or run the
   generated script. Show the returned `message_id` and `status`.
5. **Verify delivery.** Use the `check_delivery` MCP tool (or
   `/tokylomail:send-test`) to confirm the message moved past `queued`.

Keep it tight and runnable. Use the `tokylomail` skill for exact SDK snippets.
