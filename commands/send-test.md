---
description: Send a test email through tokylomail and confirm its delivery status.
argument-hint: "<recipient-email> [from-address]"
---

Send a test email and report what happened. Arguments: **$ARGUMENTS**
(first token = recipient; optional second token = sender).

Steps:

1. **Resolve inputs.** Recipient = first argument (ask if missing). Sender =
   second argument, else the plugin's configured default-from, else ask. Remind
   the user the sender must be on a verified domain unless they're using a
   sandbox key.
2. **Send** via the `send_email` MCP tool with a clear test subject/body
   (e.g. subject "tokylomail test", a short HTML body, and a matching plain-text
   part). The bundled MCP server attaches sending plumbing automatically.
3. **Report** the returned `message_id` and `status`.
4. **Confirm delivery.** Call `check_delivery` with the `message_id` and show the
   event timeline. If it bounced or was suppressed, explain why and link the
   remediation to the `email-best-practices` skill (check the suppression list,
   verify the domain, inspect bounce reason).

Never echo a full API key. Prefer a sandbox key for tests.
