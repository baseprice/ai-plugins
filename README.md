# BasePrice AI Plugins & MCP Connector

Official AI plugin bundle for **[BasePrice](https://baseprice.io)** — connecting **Claude**, **ChatGPT**, **Gemini CLI**, **Google Antigravity**, and **Cursor** to BasePrice's Remote MCP server (`https://app.baseprice.io/mcp`).

Analyze global App Store & Google Play pricing, audit price drift, simulate PPP strategies (Big Mac, Netflix, World Bank PPP, GDP-Adjusted), benchmark competitors, review RevenueCat metrics, draft localized price updates, and optionally publish live with 2-step confirmation.

## What's Included

- **Remote MCP Connector (`baseprice-mcp`):** Connects directly to `https://app.baseprice.io/mcp` using OAuth 2.1 (PKCE `S256`, RFC 9728 / RFC 8414, DCR / CIMD) or Personal Access Tokens (`bp_live_...`).
- **Agent Skill (`skills/baseprice-pricing/SKILL.md`):** Guides AI assistants through BasePrice's 16 tools, Apple price tier / Google Play rounding semantics, PPP simulation, drift audits, and 2-step live publishing guardrails.
- **Cross-Platform Manifests:**
  - `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` + `.mcp.json` (Claude.ai, Claude Desktop, Claude Code)
  - `gemini-extension.json` (Gemini CLI)
  - `plugin.json` + `mcp_config.json` (Google Antigravity)

> **Requirements:** AI Connectors (MCP) require a BasePrice **Pro**, **Growth**, or **Scale** plan. Competitor Intelligence and RevenueCat Intelligence tools require **Growth** or **Scale**.

---

## Installation

### Claude.ai & Claude Desktop (OAuth 2.1 — 1 Click)
1. Open **Claude** → **Settings** → **Connectors** → **Add custom connector**.
2. Name it **BasePrice** and paste `https://app.baseprice.io/mcp`.
3. Click **Connect** and sign in on the BasePrice OAuth consent screen.

### Claude Code
Install directly as a plugin marketplace:
```bash
/plugin marketplace add baseprice/ai-plugins
/plugin install baseprice-io@baseprice
```
Or add the remote MCP server directly:
```bash
claude mcp add --transport http baseprice https://app.baseprice.io/mcp
```

### ChatGPT (OAuth 2.1 — Custom MCP Connector)
1. Open **ChatGPT** → **Settings** → **Apps & Connectors** (with Custom Connectors / Developer Mode enabled).
2. Add MCP Server URL `https://app.baseprice.io/mcp` with **OAuth** authentication and authorize your BasePrice account.

### Gemini CLI
Install this repository as a Gemini CLI extension:
```bash
gemini extensions install https://github.com/baseprice/ai-plugins
```
Or register the remote MCP server directly:
```bash
gemini mcp add --transport http baseprice https://app.baseprice.io/mcp
```

### Cursor / Windsurf / Generic MCP Clients (Bearer Token)
Create a Personal Access Token (`bp_live_...`) in **BasePrice → Settings → AI Connectors (MCP)** (`https://app.baseprice.io/settings`), then add:

```json
{
  "mcpServers": {
    "baseprice-mcp": {
      "url": "https://app.baseprice.io/mcp",
      "headers": {
        "Authorization": "Bearer bp_live_YOUR_TOKEN"
      }
    }
  }
}
```

---

## Safety & Permission Model

BasePrice separates **drafting** from **live publishing**:

- **Read-only (`pricing:read`):** Inspect projects, prices, simulations, drift, competitors, and RevenueCat metrics.
- **Read + Drafts & Sync (`pricing:read`, `pricing:write_draft`, `sync:trigger` — Recommended):** Also draft localized price updates and trigger store syncs, returning a BasePrice review URL so you publish manually.
- **Full Access (`+ pricing:publish` — Opt-in):** Unlocks 2-step live publishing (`prepare_publish` → `execute_publish` with >50% drop / >2× spike outlier checks) and promotional `create_price_schedule`. Requires **both** the `pricing:publish` scope and enabling **Allow AI agents to publish live prices & schedules** in BasePrice Settings (off by default).

AI connectors can **never** access App Store Connect / Google Play / RevenueCat private keys, delete projects or products, or modify billing.

---

## Links

- **Website:** https://baseprice.io
- **MCP Documentation:** https://baseprice.io/docs/getting-started/ai-connectors-mcp
- **Settings & Token Management:** https://app.baseprice.io/settings
- **Privacy Policy:** https://baseprice.io/privacy
- **Terms of Service:** https://baseprice.io/terms
- **Support:** hello@baseprice.io

## License

MIT — see [LICENSE](./LICENSE).
