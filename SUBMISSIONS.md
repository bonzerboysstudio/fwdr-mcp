# Distribution tracker

Updated 2 December 2026.

Status labels distinguish submission, approval, and verified public availability. No paid placement.

## P0 — Claude Directory launch

- [x] Source, content and listing submission; OAuth with CIMD; 21 tools (12 read, 9 write).
- [x] Human-readable title annotations and declarative tool descriptions; server-side approval gates for credit-consuming create, renew and applicable retarget operations.
- [x] Submitted and approved on 2 December 2026 (publisher portal confirms approval).
- [ ] Publish the approved connector and verify public directory/install URL. Do not edit the approved draft before publication.
- [ ] Verify fresh OAuth and read-only account query from an independent installation; record public URL.
- [ ] Update website, docs, connect guide, README and changelog with verified listing link; establish usage baseline.

## P0 — OpenAI marketplace

- [x] Verified publisher identity and domain ownership.
- [x] Plugin package and reviewer access prepared; OAuth connection fixed.
- [x] Tool scan findings addressed; submission reported complete by publisher.
- [ ] Await review; no approval confirmed.
- [ ] Verify submitted skills remain compatible with latest approval gates; respond to reviewer requests and rescan only if required.
- [ ] Verify public listing after approval and publication.

## P0 — Grok / Cursor distribution (next submission work)

- [ ] Verify current xAI submission form and supported destinations (Grok Bot, Cursor, consumer Grok availability).
- [ ] Retest fresh production OAuth in each relevant client; verify Cursor callback and latest protocol compatibility.
- [ ] Reuse existing branding, listing copy, public endpoint, docs and test cases. Supply isolated reviewer access if required.
- [ ] Submit and track decision; record verified public URLs only.

## Registry and directory hygiene

- [x] Public integration repository and skills.
- [x] Validate server.json against official MCP Registry.
- [x] Verify fwdr.link namespace via DNS Ed25519 authentication.
- [x] Publish link.fwdr/mcp version 1.0.0 (publisher CLI reported success).
- [ ] Verify live registry version independently; repository manifest is at 1.0.1, publication of that version not yet confirmed.
- [x] Glama listing observed; overall A grade previously reported.
- [x] Enable anonymous tool discovery while requiring authentication for tool execution; production deployment verified.
- [x] MCPtry indexing and MCPBeat liveness checks successful in production logs after discovery enabled.
- [ ] Verify refreshed public tool catalogues, health, titles and ranking on Glama, MCPtry and MCPBeat.
- [ ] Check PulseMCP ingestion (direct submissions previously paused).
- [ ] Assess Smithery directory and MCP.so only if free submission is available.

## Client compatibility

- [x] Claude and ChatGPT previously tested by owner; fresh ChatGPT staging OAuth also verified after discovery change.
- [x] Grok OAuth previously verified in production logs and balance query.
- [x] OpenAI Codex MCP requests observed succeeding after protocol fallback.
- [ ] Fresh production client smoke tests after latest deployment, including Cursor and newer MCP protocol versions.

## P1 — Plugin bundles and organic distribution

- [ ] Verify Grok Build marketplace requirements; prepare public GitHub plugin submission.
- [ ] Prepare optional Claude plugin bundle linking the approved connector and reusable skills, without disturbing its listing.
- [x] Shared marketplace listing copy and proposed tests: [draft](submissions/marketplace-draft.md) (historical preparation; current status is this tracker).
- [ ] Verify existing reviewer/marketing video assets and finish public launch video if needed.
- [ ] Product Hunt and organic social launch after verified marketplace links are available.

Official registry: https://registry.modelcontextprotocol.io/
Endpoint: https://fwdr.link/mcp
Claude approval confirmed by publisher portal; public availability pending verification. OpenAI approval not confirmed.
