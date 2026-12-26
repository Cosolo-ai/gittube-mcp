# GitTube — Rising GitHub Projects MCP Server

> Alerts on GitHub projects that are taking off — each call graded in public 14 days later.

- **Endpoint:** `https://gittube.ai/mcp` (Remote Streamable HTTP, OAuth 2.1 + PKCE `S256` + DCR/CIMD)
- **Website & Docs:** https://gittube.ai/mcp · **Changelog:** https://gittube.ai/changelog · **Privacy:** https://gittube.ai/privacy · **Terms:** https://gittube.ai/terms · **Support:** contact@gittube.ai
- **Publisher:** Prems AI Inc., Montréal, Québec, Canada

---

## One-click install

[![Add to Cursor](https://img.shields.io/badge/Add_to-Cursor-000)](cursor://anysphere.cursor-deeplink/mcp/install?name=gittube&config=eyJ1cmwiOiJodHRwczovL2dpdHR1YmUuYWkvbWNwIn0=)
[![Add to VS Code](https://img.shields.io/badge/Add_to-VS_Code-007ACC)](vscode:mcp/install?%7B%22name%22%3A%22gittube%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fgittube.ai%2Fmcp%22%7D)
[![Add to Replit](https://img.shields.io/badge/Add_to-Replit-F26207)](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6IkdpdFR1YmUiLCJiYXNlVXJsIjoiaHR0cHM6Ly9naXR0dWJlLmFpL21jcCJ9)

**Goose:** `goose://extension?type=streamable_http&url=https%3A//gittube.ai/mcp&id=gittube&name=GitTube&description=Rising%20GitHub%20projects%20graded%20in%20public`

---

## Install by client

### Claude Code
```bash
claude mcp add --transport http gittube https://gittube.ai/mcp
```

### Cursor / Claude Desktop / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "gittube": {
      "url": "https://gittube.ai/mcp"
    }
  }
}
```

### Codex CLI
```bash
codex mcp add gittube --url https://gittube.ai/mcp
```

### Gemini CLI
```bash
gemini extensions install https://github.com/Cosolo-ai/gittube-mcp
```

---

## 16 annotated tools (12 read-only, zero destructive tools)

| Tool | Access | What it does |
|---|---|---|
| `gittube_explain` | Read-only | Explain tiers, grading rules, and pricing |
| `gittube_account` | Read-only | Account plan, credits, ledger, and profile |
| `gittube_upgrade` | Read-only | Pricing ladder, human-in-browser Stripe Checkout & portal |
| `gittube_discover` | Read-only | Trending repos, breakout alerts, attention, and Baby Unicorns |
| `gittube_signal` | Read-only | Single-repo signal, license, usage, and badge |
| `gittube_trajectory` | Read-only | Historical 1–365d star, score, and attention archive |
| `gittube_verify` | Read-only | Verify repository star-growth authenticity |
| `gittube_search` | Read-only | Search cross-platform developer discussions |
| `gittube_pulse` | Read-only | Market pulse and heating topic/language niches |
| `gittube_founders` | Read-only | Early founders and major-lab insiders on breakout repos |
| `gittube_brief` | Read-only | Timed Opportunity Briefs |
| `gittube_proof` | Read-only | Verified t+14d track record and hashed receipts |
| `gittube_connect` | Writes | Alert delivery, builder profile, and CRM sync |
| `gittube_watch` | Writes | Manage repo watchlists, stack radar, and play claims |
| `gittube_people` | Writes | Follow early-mover builders and count active companies |
| `gittube_feedback` | Writes | Report a bug, request a feature, or flag a tool gap |

---

*This repository holds only the public MCP manifest and install documentation. GitTube is proprietary SaaS operated by Prems AI Inc.; no application source code is published here.*
