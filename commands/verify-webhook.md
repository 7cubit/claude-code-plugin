---
description: Generate code to verify a tokylomail webhook signature (HMAC-SHA256).
argument-hint: "[language: node|python|go|php|ruby]"
---

Produce a correct, copy-pasteable webhook **signature verification** handler for
the user's stack. Target language (optional): **$ARGUMENTS** — if empty, infer
from the current project or ask.

## The signing scheme (authoritative — do not guess)

tokylomail signs each webhook delivery with three headers:

- `X-Tokyl-Timestamp` — Unix seconds, as a string.
- `X-Tokyl-Token` — an opaque random nonce, unique per delivery.
- `X-Tokyl-Signature` — `lowercase_hex( HMAC_SHA256(key, timestamp + token) )`.

Critical details:

- The **signing material is `timestamp + token` concatenated with no
  delimiter** — the JSON body is NOT part of the signature.
- The endpoint's **signing secret is a 64-character lowercase hex string**. The
  HMAC **key is the 32 raw bytes obtained by hex-decoding that secret**, not the
  hex string itself. Get the secret from the create-endpoint response
  (`endpoint.secret`) or by rotating it (`POST /v1/webhooks/endpoints/:id/rotate-secret`).
- Compare in **constant time**. Reject if the computed hex ≠ `X-Tokyl-Signature`.
- Recommended: also **reject stale timestamps** (e.g. older than ~5 minutes) to
  blunt replay, and track seen tokens if you need exactly-once handling.

This matches Mailgun's classic timestamp+token scheme, so existing Mailgun
verification helpers port over by swapping the header names.

## Generate the handler

Write a framework-appropriate endpoint that:
1. reads the three `X-Tokyl-*` headers,
2. hex-decodes the secret to bytes and computes `HMAC_SHA256(key, ts + token)`,
3. constant-time compares to the signature header,
4. (optional) enforces the timestamp freshness window,
5. returns `2xx` only after the signature is validated, then processes the body.

Reference (Node, `node:crypto`):

```js
import crypto from 'node:crypto';

function verify(req, signingSecret) {
  const ts  = req.headers['x-tokyl-timestamp'];
  const tok = req.headers['x-tokyl-token'];
  const sig = req.headers['x-tokyl-signature'];
  const key = Buffer.from(signingSecret, 'hex');           // 64 hex -> 32 bytes
  const expected = crypto.createHmac('sha256', key)
    .update(ts + tok).digest('hex');                       // ts + token, no delimiter
  const ok = expected.length === String(sig).length &&
    crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(String(sig)));
  if (!ok) throw new Error('invalid signature');
  // optional: reject if (Date.now()/1000 - Number(ts)) > 300
}
```

Then adapt to the requested language (use its standard HMAC + a constant-time
compare). Webhook event types to handle: `email.delivered`, `email.bounced`,
`email.complained`, `email.opened`, `email.clicked` (the bounce/complaint feed
also surfaces `bounce` / `complaint`). Pipe bounces and complaints into your
suppression handling — see the `email-best-practices` skill.
