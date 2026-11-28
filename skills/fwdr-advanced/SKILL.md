---
name: fwdr-advanced
description: Automate FWDR private-link events, parameterised redirects, QR channels and NFC workflows.
---
# Advanced FWDR workflows
Follow the core fwdr skill and live MCP schemas.
- Use static_params for fixed values and allowed_params for explicitly permitted visitor variables. Avoid sensitive data in URLs.
- For private links, wait_for_open supports a bounded timeout of 1–50 seconds. list_events supports cursor-based retrieval of link.opened and link.ended events. Do not poll indefinitely; deduplicate by event ID.
- qr_code supports channel and optional point. Use the returned printable address.
- register_nfc_tag requires a 14-hex UID and link; it replaces existing tag settings. Confirm changes and use the returned NFC URL for writing. Do not invent chip programming instructions.
- If renew_link is advertised, check current pricing and obtain approval before renewing.
- Use link_stats to distinguish human scans from bots and previews; do not infer individual identity.
