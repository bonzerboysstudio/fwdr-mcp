# Claude
In Claude settings, add a custom connector with URL https://fwdr.link/mcp and complete FWDR sign-in and consent if OAuth is available.
For Claude Code, with a FWDR API key stored securely in your environment:
```sh
claude mcp add --transport http fwdr https://fwdr.link/mcp --header "Authorization: Bearer $FWDR_API_KEY"
```
Install the optional skill from ../../skills/fwdr/SKILL.md using your client's skill installation mechanism. Never commit credentials. See https://fwdr.link/docs.
