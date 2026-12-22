# SyncForge Cloud MCP Tools (EntityStack + AccessFix)

Zero-retainer, pay-per-event remote MCP tools hosted on Apify for **Claude Desktop**, **Cursor**, and **n8n**. Zero external API keys required.

## Included MCP Tools

1. **EntityStack** ([Apify Store](https://apify.com/syncforgecloud/entitystack-lei-tech-intel)) - B2B company intelligence: official GLEIF ISO-17442 LEI parent hierarchies, live MX/SPF/DMARC security posture, Certificate Transparency tech stacks, and 2025-2026 SEC EDGAR triggers ($0/mo retainer, up to $0.14/company).
2. **AccessFix** ([Apify Store](https://apify.com/syncforgecloud/accessfix-eaa-wcag-auditor-mcp)) - WCAG 2.2 Level A/AA accessibility auditor across 25 rules for live URLs or raw HTML, returning copy-paste HTML/CSS fix patches and a Markdown report ($0/mo retainer, pay-per-event: $0.09/page, $0.49/report, $0.09/fix patch).

## Quick Setup: Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "syncforge-apify-mcp": {
      "url": "https://mcp.apify.com/?actors=syncforgecloud/entitystack-lei-tech-intel,syncforgecloud/accessfix-eaa-wcag-auditor-mcp",
      "headers": {
        "Authorization": "Bearer ${env:APIFY_TOKEN}"
      }
    }
  }
}
```

## Quick Setup: Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "syncforge-apify-mcp": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mcp.apify.com/?actors=syncforgecloud/entitystack-lei-tech-intel,syncforgecloud/accessfix-eaa-wcag-auditor-mcp",
        "--header",
        "Authorization:Bearer YOUR_APIFY_TOKEN"
      ]
    }
  }
}
```

## Links
- EntityStack on Apify: https://apify.com/syncforgecloud/entitystack-lei-tech-intel
- AccessFix on Apify: https://apify.com/syncforgecloud/accessfix-eaa-wcag-auditor-mcp
- Documentation & Support: https://syncforgecloud.com
