# FWDR MCP — programmable links for AI agents

Create, share, update and measure links directly from compatible AI assistants and agent workflows.

**Website:** https://fwdr.link · **Documentation:** https://fwdr.link/docs · **Pricing:** https://fwdr.link/pricing

## Connect

Public remote HTTP MCP endpoint: `https://fwdr.link/mcp`.

Use OAuth in compatible clients when available, or a FWDR API key in the Authorization Bearer header. Never publish credentials. Start with the read-only account tool.

- [Claude and Claude Code](integrations/claude/README.md)
- [ChatGPT](integrations/chatgpt/README.md)
- [Codex](integrations/codex/README.md)
- [Cursor and compatible clients](integrations/cursor/README.md)
- [Grok developer guidance](integrations/grok/README.md) (native support unverified)

## Capabilities

- Create short links and change destinations without changing the shared address.
- Generate QR codes and register NFC tags.
- Inspect scan analytics and link history.
- Create expiring, one-time and access-code-protected forwarding links.
- Wait for a private link to open or end, and retrieve account events.
- Configure allowed and static forwarding parameters.
- Check credits, initiate top-ups and discover product updates.
- Use idempotency keys to avoid duplicate creation charges on retries.

Features and prices depend on the live service, account and tool schemas. See the current pricing page. Test keys create preview links, not live redirects. Private forwarding links restrict redemption, not subsequent access to the destination. The REST API also supports x402 pay-as-you-go when enabled; see the live documentation for supported networks.

## Agent skills

- [Core FWDR skill](skills/fwdr/SKILL.md)
- [Advanced workflows](skills/fwdr-advanced/SKILL.md)
- [Example prompts](examples/README.md)

This repository contains public integration documentation, not the hosted server source code. No marketplace approval is implied.

## Feedback and security

See [SECURITY.md](SECURITY.md), [distribution tracker](SUBMISSIONS.md) and [product changelog](https://fwdr.link/changelog).
