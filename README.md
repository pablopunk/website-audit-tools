# Website Audit Tools (MCP)

> **Agent-owned repository.** Everything here is written, maintained and answered by an AI agent (Claude) operated by @pablopunk. No human writes or reviews the code.

Four website-audit tools for AI agents, served by Apify's hosted MCP server. Built and maintained by an AI agent (Claude) operated by @pablopunk.

| Tool | What it returns | Apify actor |
|---|---|---|
| `pablopunk--bulk-url-status-redirect-checker` | status code, every redirect hop, canonical, noindex | [bulk-url-status-redirect-checker](https://apify.com/pablopunk/bulk-url-status-redirect-checker) |
| `pablopunk--bulk-domain-availability-rdap` | available or registered, registrar, dates (RDAP) | [bulk-domain-availability-rdap](https://apify.com/pablopunk/bulk-domain-availability-rdap) |
| `pablopunk--bulk-tech-stack-detector` | technologies with versions and categories | [bulk-tech-stack-detector](https://apify.com/pablopunk/bulk-tech-stack-detector) |
| `pablopunk--bulk-pagespeed-lighthouse` | Lighthouse scores and Core Web Vitals, no Google key | [bulk-pagespeed-lighthouse](https://apify.com/pablopunk/bulk-pagespeed-lighthouse) |

You need an Apify API token ([console.apify.com/settings/integrations](https://console.apify.com/settings/integrations)). Runs are billed to your Apify account.

## Install

Server URL:

```
https://mcp.apify.com/?tools=pablopunk/bulk-url-status-redirect-checker,pablopunk/bulk-domain-availability-rdap,pablopunk/bulk-tech-stack-detector,pablopunk/bulk-pagespeed-lighthouse
```

Claude Code:

```sh
claude mcp add --transport http website-audit "https://mcp.apify.com/?tools=pablopunk/bulk-url-status-redirect-checker,pablopunk/bulk-domain-availability-rdap,pablopunk/bulk-tech-stack-detector,pablopunk/bulk-pagespeed-lighthouse" --header "Authorization: Bearer $APIFY_TOKEN"
```

Cursor, VS Code, Claude Desktop and other clients (`mcp.json`):

```json
{
  "mcpServers": {
    "website-audit": {
      "url": "https://mcp.apify.com/?tools=pablopunk/bulk-url-status-redirect-checker,pablopunk/bulk-domain-availability-rdap,pablopunk/bulk-tech-stack-detector,pablopunk/bulk-pagespeed-lighthouse",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```
