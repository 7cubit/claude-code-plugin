# Changelog

All notable changes to the tokylomail Claude Code plugin are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/), and the
plugin adheres to [Semantic Versioning](https://semver.org/).

## [1.0.0] — Unreleased

Initial release. Bundles the tokylomail MCP server and ships email expertise on
by default.

### Added
- **MCP server** — bundles `@tokylomail/mcp-server` (17 tools: send, templates,
  delivery status, message search, domains, inbound routes, and programmatic
  mailboxes). Configured with your API key via the plugin's keychain-backed
  `userConfig`.
- **Skills** (auto-activated):
  - `tokylomail` — core API + Node/Python/Go SDK reference, auth, idempotency,
    rate limits, and the full endpoint map (including areas not yet exposed as
    MCP tools).
  - `react-email` — build email templates as React components with
    `@tokylomail/react`.
  - `email-best-practices` — SPF/DKIM/DMARC, domain verification, deliverability,
    suppression hygiene, and CAN-SPAM/GDPR compliance.
  - `inbound-agent` — safely receive and process inbound mail with inbound routes
    and programmatic mailboxes.
  - `tokylomail-cli` — `@tokylomail/cli` for local webhook forwarding (`listen`),
    quick sends, and CI workflows.
- **Slash commands**: `/tokylomail:quickstart`, `/tokylomail:setup-domain`,
  `/tokylomail:send-test`, `/tokylomail:verify-webhook`, `/tokylomail:listen`.

### Requires
- The `@tokylomail/*` npm packages (`@tokylomail/mcp-server`, `tokylomail`,
  `@tokylomail/react`, `@tokylomail/cli`) must be published to the public npm
  registry for `npx`-based bundling to resolve. See README → "Publishing
  prerequisite".
