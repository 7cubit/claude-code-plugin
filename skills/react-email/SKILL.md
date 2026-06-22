---
name: react-email
description: >-
  Build tokylomail email templates as React components and send them with
  @tokylomail/react. Use when the user wants to author HTML email in JSX/TSX,
  use React Email components, render a React element to an email body, or pass a
  `react` prop to emails.send. Covers install, the WelcomeEmail-style component
  pattern, and combining react with attachments/metadata/idempotency.
---

# React email with `@tokylomail/react`

`@tokylomail/react` wraps the base `tokylomail` Node SDK and adds a `react` prop
to `emails.send()`. You pass a React element; it is rendered server-side via
`@react-email/render` into the HTML body and sent — no browser, no manual render
step.

## Install

```bash
npm install @tokylomail/react @react-email/render react react-dom
```

`react` and `@react-email/render` are **peer dependencies** — install them
alongside. Build the components themselves with `@react-email/components`.

## Send a React component

```tsx
import { Tokylomail } from '@tokylomail/react';

const client = new Tokylomail(process.env.TOKYLOMAIL_API_KEY!);

await client.emails.send({
  from: 'hello@yourdomain.com',
  to: 'user@example.com',
  subject: 'Welcome!',
  react: <WelcomeEmail firstName="Jane" />,
});
```

The constructor signature is identical to the base SDK (`new Tokylomail(apiKey)`
or `new Tokylomail({ apiKey, baseUrl })`). Every other namespace — `domains`,
`templates`, `webhooks`, `messages`, `inbound` — is inherited unchanged.

## Author a component

```tsx
import {
  Html, Head, Body, Container, Text, Link, Preview,
} from '@react-email/components';

export function WelcomeEmail({ firstName }: { firstName: string }) {
  return (
    <Html lang="en">
      <Head />
      <Preview>Welcome to Tokylomail, {firstName}</Preview>
      <Body style={{ fontFamily: 'sans-serif', backgroundColor: '#f5f5f4' }}>
        <Container style={{ maxWidth: '600px', margin: '0 auto', padding: '40px 24px' }}>
          <Text style={{ fontSize: '24px', fontWeight: 600, color: '#181714' }}>
            Hi {firstName},
          </Text>
          <Text style={{ fontSize: '14px', color: '#52514c', lineHeight: '20px' }}>
            Your account is ready. Send your first email to get started.
          </Text>
          <Link href="https://app.tokylomail.com" style={{ color: '#4F46E5', fontWeight: 500 }}>
            Open dashboard
          </Link>
        </Container>
      </Body>
    </Html>
  );
}
```

> Inline styles, a `<Preview>` line, a ≤600px container, and a plain-text
> fallback all help deliverability. Use the `email-best-practices` skill for the
> full checklist.

## Combine with base-SDK options

The `react` prop coexists with every standard `emails.send()` field:

```tsx
await client.emails.send({
  from: 'billing@yourdomain.com',
  to: 'customer@example.com',
  subject: 'Your invoice is ready',
  react: <InvoiceEmail invoiceId="INV-0042" total="$120.00" />,
  text: 'Your invoice INV-0042 for $120.00 is ready.', // plain-text fallback
  attachments: [{ filename: 'invoice-0042.pdf', content_type: 'application/pdf', data: base64Pdf }],
  metadata: { invoice_id: 'INV-0042', customer_id: 'cust_abc123' },
  tags: ['billing', 'invoice'],
  idempotency_key: 'invoice-0042-send', // safe to retry
});
```

## Precedence & passthroughs

- If both `react` and `html` are given, **`react` wins** and `html` is ignored.
  `html`-only behaves exactly like the base SDK.
- `sendTemplate` and `batch` are unchanged passthroughs to the base SDK.

For server-stored templates (Handlebars-style `{{var}}` substitution) instead of
JSX, use `templates.create` + `emails.sendTemplate` from the core `tokylomail`
skill.
