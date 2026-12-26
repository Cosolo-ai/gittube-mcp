# Install GitTube MCP

GitTube is a hosted remote MCP server over Streamable HTTP with OAuth 2.1 browser sign-in. No API key or local install is required.

- **Endpoint:** `https://gittube.ai/mcp`
- **Transport:** Streamable HTTP (`http`)
- **Authentication:** OAuth 2.1 + PKCE `S256`

## Claude Code
```bash
claude mcp add --transport http gittube https://gittube.ai/mcp
```

## Cursor / VS Code / Windsurf / Claude Desktop (`mcp.json`)
```json
{
  "mcpServers": {
    "gittube": {
      "url": "https://gittube.ai/mcp"
    }
  }
}
```

## Verify setup
After connecting and signing in via the browser prompt, call `gittube_discover` or `gittube_proof` to inspect live breakout signals and t+14d graded receipts.
