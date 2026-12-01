# The Valuation Street — Official MCP Server

[![The Valuation Street MCP connector](https://glama.ai/mcp/connectors/io.github.thevaluationstreet/mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.thevaluationstreet/mcp-server)

Official documentation and plugin manifest for **The Valuation Street** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers — giving AI assistants (**Claude**, **ChatGPT**, **Google Gemini / Antigravity**, **Cursor**, **VS Code**) direct access to independent equity research, primary-source SEC EDGAR filings, share buyback analytics, Form 13F superinvestor intelligence, and your signed-in Valuation Street watchlists.

---

## Two Endpoints (Choose Authenticated or Anonymous)

| Surface | Endpoint | Authentication | Rate Limit / Tier | What You Get |
| --- | --- | --- | --- | --- |
| **Authenticated Reader MCP** *(Recommended)* | `https://thevaluationstreet.com/api/mcp/pro` | **OAuth 2.1 + PKCE (`S256`)** via RFC 9728 / RFC 8414 / DCR / CIMD | **Free ($0/mo)** · 300 calls/day (UTC) · 60 req/min burst | All 10 tools: full first-party research chapters (`get_research_module`), full non-truncated Form 13F superinvestor holdings & QoQ changes, SEC filings & buybacks, and personal watchlists & 13F workspace. Manage & revoke anytime at `https://thevaluationstreet.com/account/integrations`. |
| **Anonymous Public MCP** *(Permanently Open)* | `https://thevaluationstreet.com/api/mcp` | None required | **Free** · 60 req/min per IP | 6 read-only public tools: Level-1 research summaries, editorial & SEC filing briefs, top-10 13F holdings, SEC company/ETF identities, and share buybacks. |

- **Transport:** Stateless Streamable HTTP (`POST` JSON-RPC 2.0; `OPTIONS` CORS preflight; `GET` returns `405` once authenticated; zero persistent SSE sockets).
- **Protocol Version:** `2025-03-26`
- **OAuth 2.1 Discovery:**
  - Protected Resource Metadata (RFC 9728): `https://thevaluationstreet.com/.well-known/oauth-protected-resource/api/mcp/pro`
  - Authorization Server Metadata (RFC 8414): `https://thevaluationstreet.com/.well-known/oauth-authorization-server`
  - Dynamic Client Registration (RFC 7591): `https://thevaluationstreet.com/api/oauth/register`
  - Client ID Metadata Documents (CIMD): Enabled (`client_id_metadata_document_supported: true`)

---

## Available Tools

All tools are strictly **licensing-safe** (first-party publisher research, primary SEC EDGAR records, Form 13F disclosures, and the caller's own watchlists/workspace — zero live or third-party vendor market quotes). Every response includes canonical `https://thevaluationstreet.com/...` URLs, explicit `as_of` dates, and Publisher's Exclusion disclosures.

| Tool | Scope (`pro:*`) | Public `/api/mcp` | Authenticated `/api/mcp/pro` | Description |
| --- | --- | :---: | :---: | --- |
| `list_covered_research` | `pro:research:read` | Yes | Yes | List covered equities with published independent research, edition versions, available chapter modules, and canonical URLs. |
| `get_research_summary` | `pro:research:read` | Yes | Yes | Dated Bear/Base/Bull intrinsic values vs. edition reference price, scenario assumptions & falsifiers, executive thesis preview, and recent update notes. |
| `get_research_module` | `pro:research:read` | — | **Yes** | Read a complete published first-party research chapter (`primer`, `moat_competition`, `thesis`, `earnings_quality`, `cyclicality`, `forecast_valuation`, `management_capital_allocation`, `risks_catalysts`, `latest_developments`) as structured Markdown. |
| `list_latest_news` | `pro:research:read` | Yes | Yes | Recent published editorial briefs and primary-source SEC filing notes, optionally filtered by ticker. |
| `get_company_overview` | `pro:filings:read` | Yes | Yes | Primary-source SEC identity, CIK, EDGAR links, and recent SEC filings for covered US equities and flagship US ETFs. |
| `screen_buybacks` | `pro:filings:read` | Yes | Yes | Screen US companies by SEC EDGAR share buyback facts (TTM cash repurchases, 1Y/3Y/5Y share shrinkage, FCF coverage, remaining authorizations, Item 703 average execution prices, Form 8-K/6-K/SC TO-I announcements). |
| `get_superinvestor_holdings` | `pro:13f:read` | Top-10 | **Full + QoQ** | Tracked superinvestor directory and SEC Form 13F holdings — full position lists (up to 250/call), quarter-over-quarter changes (`NEW`, `INCREASED`, `DECREASED`, `EXITED`), and filing history on `/api/mcp/pro`. |
| `get_my_watchlists` | `pro:account:read` | — | **Yes** | Read the signed-in reader's personal Valuation Street watchlist (saved equities, ETFs, superinvestors, and notes). |
| `manage_my_watchlist` | `pro:account:write` | — | **Yes** | Add, annotate, or remove equities, ETFs, or superinvestors on the signed-in reader's own personal watchlist. |
| `get_my_13f_workspace` | `pro:account:read` | — | **Yes** | Read the signed-in reader's followed superinvestors, 13F filing inbox alerts, and saved 13F research collections. |

---

## Quick Start

### Claude (Web & Desktop)
1. Open **Settings → Connectors → Add custom connector**.
2. Enter Name: `The Valuation Street` and Remote MCP Server URL: `https://thevaluationstreet.com/api/mcp/pro`.
3. Click **Connect** and approve scopes on `thevaluationstreet.com`.

### ChatGPT (Apps & Connectors)
1. Open **Settings → Apps & Connectors → Create Connector** (Developer Mode).
2. Enter MCP Server URL: `https://thevaluationstreet.com/api/mcp/pro` and select **OAuth**.
3. Sign in and approve scopes when prompted.

### Google Gemini / Antigravity
Add to `mcp_config.json` (or install this repository as an Antigravity plugin via `plugin.json` + `mcp_config.json`):

```json
{
  "mcpServers": {
    "the-valuation-street": {
      "serverUrl": "https://thevaluationstreet.com/api/mcp/pro"
    }
  }
}
```

### Cursor / Generic Streamable HTTP Clients

Authenticated Reader MCP (OAuth 2.1):
```json
{
  "mcpServers": {
    "the-valuation-street": {
      "url": "https://thevaluationstreet.com/api/mcp/pro"
    }
  }
}
```

Anonymous Public MCP (zero sign-in):
```json
{
  "mcpServers": {
    "the-valuation-street-public": {
      "url": "https://thevaluationstreet.com/api/mcp"
    }
  }
}
```

### Verify with `curl` (Anonymous Public Endpoint)

```bash
curl -sS -X POST https://thevaluationstreet.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Links, Session Revocation & Disclosures

- **Website:** [https://thevaluationstreet.com](https://thevaluationstreet.com)
- **Manage Connected AI Agents & 1-Click Revoke:** [https://thevaluationstreet.com/account/integrations](https://thevaluationstreet.com/account/integrations)
- **About & Editorial Standards:** [https://thevaluationstreet.com/about](https://thevaluationstreet.com/about)
- **Privacy Notice:** [https://thevaluationstreet.com/privacy](https://thevaluationstreet.com/privacy)
- **Terms of Use:** [https://thevaluationstreet.com/terms](https://thevaluationstreet.com/terms)
- **Disclosures:** [https://thevaluationstreet.com/disclosures](https://thevaluationstreet.com/disclosures)
- **Contact & Corrections:** `support@thevaluationstreet.com`

**Important Disclosure:** MedCost Data LLC, doing business as The Valuation Street, is not a registered investment adviser or broker-dealer. All data and research returned by these MCP servers is general, impersonal information derived from primary SEC EDGAR filings and editorial research for educational and informational purposes only — not investment, financial, tax, or legal advice.
