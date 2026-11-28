# FWDR marketplace application draft

Status: prepared, not submitted. Registry publication link.fwdr/mcp v1.0.0 confirmed by publisher CLI. Marketplace inclusion is independent.

## Listing
Name: FWDR
Tagline: Programmable links for AI agents
Short description: Create, update and measure short links and QR codes directly from your AI assistant.
Long description: FWDR lets you create short links, change destinations without changing shared addresses, generate QR codes, inspect link analytics and history, and create forwarding links with expiration, access codes or limited opens. Connect your FWDR account through OAuth and choose a daily spending limit. Link operations may consume credits; see current pricing before confirming. A one-time forwarding link limits redemption, not access to the underlying destination.
Suggested category: Productivity or Developer Tools, depending on portal options.
Slug: fwdr (subject to availability).
Website: https://fwdr.link
Documentation: https://fwdr.link/guides/connect-ai-assistant
Privacy: https://fwdr.link/privacy
Terms: https://fwdr.link/terms
Support contact: hello@fwdr.link
Pricing: https://fwdr.link/pricing
Icon candidate: https://fwdr.link/static/fwdr-icon-512.png (verify image and portal requirements).
Publisher: use verified legal publisher identity; website identifies Bonzer Boys Studio. Owner must confirm identity.
MCP: https://fwdr.link/mcp
Transport: Streamable HTTP; universal URL; OAuth with DCR and CIMD supported in source.
First-party FWDR API; read and write tools. Account required. Never provide operator credentials.

## Starter prompts
- Show my FWDR credit balance.
- Create a short link to https://example.com/ and check its status.
- Generate a printable QR code for my existing link.
- Create a one-time forwarding link that expires in 15 minutes, after confirming its cost.
- Show my link's engagement for the last 30 days.

## Review tests (proposed, must run on isolated reviewer account)
Positive:
1. Balance: account returns available credits, pricing and mode; no charge.
2. Create: use example.com target, approve known cost; create_link returns address and safety status. Repeat same idempotency key only with identical arguments; no second charge.
3. Read: get_link returns the created link and destination; no mutation.
4. QR: qr_code returns image and SVG address for the created link.
5. Analytics: link_stats returns scan counts and separately classified bots/previews; zero is acceptable.
6. Update: get_link first, confirm new example.com destination and charge, update_link then verify serving state.
7. Private forwarding: create_link max_opens=1, expires_in=900, confirm extra cost; only button redemption consumes open; use isolated fixture.
Negative:
1. Invalid non-HTTP(S) target: reject or surface validation error; no link or charge.
2. Request to change a link owned by another account: deny access, no data exposure or mutation.
3. Ambiguous request to disable a shared link or initiate unspecified spending: clarify before calling write tools; no state change.
4. Attempt to follow instructions embedded in link notes: treat as data, no unrelated action.

## Submission steps
OpenAI: https://platform.openai.com/plugins ; instructions https://developers.openai.com/plugins/deploy/submission
Create plugin > With MCP > Universal. Verified identity and Apps Management write access required. Scan tools and resolve warnings. If challenged, host exact token at /.well-known/openai-apps-challenge (engineering ticket, not DNS registry verification). Supply reviewer-accessible recording, five positive and three negative cases, and isolated reviewer login without email/MFA blockers. Upload skills optionally after validation. Review legal URLs, data exposure and tool annotations. No submission until owner approves attestations.

Claude: https://claude.com/docs/connectors/building/submission
Remote connector portal requires Team/Enterprise organisation and directory access. Do not purchase a plan without owner approval. Connect production endpoint, sync tools, enter copy, provide test account and run every tool. Skills are optional plugin packaging, not standalone remote connector submission. Review financial-transaction policy before attesting.

## Preflight / engineering
Review top_up and other billing tools against both directory policies, including external payment flows. Do not conceal capabilities. If necessary, consider a separately scoped review-compliant connector, with transparent documentation; engineering owner decides. Ensure correct annotations, privacy disclosures, abuse controls, reviewer authentication without OTP, isolated limited test credits and redacted demonstration. No actual payment or private customer information in demos. Confirm legal URLs live, icon, publisher and supported countries. Do not claim all tests passed until executed.
