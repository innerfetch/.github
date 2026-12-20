![Innerfetch API](https://innerfetch.com/og.jpg)

# Innerfetch

**B2B data enrichment and company intelligence API** — built from the public web, with REST and MCP endpoints for sales teams and AI agents.

Send a company domain and get structured JSON for firmographics, technographics, open roles, publicly evidenced customers, partner platforms, vendors, competitors, similar companies, people, and work emails — each relationship with the public page that shows it.

## Links

- Website: [https://innerfetch.com](https://innerfetch.com)
- API reference: [https://api.innerfetch.com/docs/](https://api.innerfetch.com/docs/)
- MCP setup guide: [https://innerfetch.com/agents](https://innerfetch.com/agents)
- Pricing: [https://innerfetch.com/pricing](https://innerfetch.com/pricing)
- `llms.txt`: [https://api.innerfetch.com/llms.txt](https://api.innerfetch.com/llms.txt)
- Console: [https://app.innerfetch.com](https://app.innerfetch.com)

## Quick MCP setup

Add the Innerfetch remote MCP server (Streamable HTTP) to Claude Code:

```bash
claude mcp add --transport http innerfetch \
  https://api.innerfetch.com/mcp \
  --header "X-API-Key: $INNERFETCH_API_KEY"
```

## Repositories

- [`innerfetch/innerfetch-mcp`](https://github.com/innerfetch/innerfetch-mcp) — MCP server configuration and Registry manifest (`server.json`)
- [`innerfetch/skills`](https://github.com/innerfetch/skills) — Agent skill (`SKILL.md`) for AI coding assistants and agents
