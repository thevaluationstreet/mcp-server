# The Valuation Street — Public MCP Server

[![The Valuation Street MCP connector](https://glama.ai/mcp/connectors/io.github.thevaluationstreet/mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.thevaluationstreet/mcp-server)

Official documentation for **The Valuation Street** read-only public [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server — giving AI assistants and research workflows direct access to primary-source SEC EDGAR filing briefs, dated equity research summaries, Form 13F superinvestor disclosures, and SEC share buyback screening.

- **Endpoint:** `https://thevaluationstreet.com/api/mcp`
- **Transport:** Stateless Streamable HTTP (`POST` JSON-RPC 2.0; `OPTIONS` CORS preflight; `GET` returns `405 Method Not Allowed`)
- **Protocol Version:** `2025-03-26`
- **Server Name:** `the-valuation-street-public` (`1.0.0`)
- **Authentication:** None required (public read-only endpoint)
- **Rate Limit:** 60 requests / minute per IP (max request body: 16 KB)

---

## Available Tools

All tools are strictly **read-only**, **idempotent**, and **licensing-safe** (first-party dated research summaries and primary SEC EDGAR records only — no live or third-party vendor quotes). Every response includes canonical `https://thevaluationstreet.com/...` URLs, explicit `as_of` dates, and publisher disclosures.

| Tool | Parameters | Description |
| --- | --- | --- |
| `list_covered_research` | *(none)* | List equities with published independent research coverage on The Valuation Street, including edition dates and canonical URLs. |
| `get_research_summary` | `symbol` *(string, required)* | Retrieve the public Level-1 research overview for a covered equity (dated Bear/Base/Bull intrinsic values vs. edition reference price, executive thesis preview, latest 3 update notes, canonical URL, and disclosures). |
| `list_latest_news` | `ticker` *(string, optional)*, `limit` *(integer 1–20, optional, default 10)* | List recent published editorial briefs and primary-source SEC filing notes, optionally filtered by canonical ticker symbol. |
| `get_superinvestor_holdings` | `slug` *(string, optional)*, `list_managers` *(boolean, optional)* | Retrieve the directory of tracked active institutional managers or a specific superinvestor's latest SEC Form 13F top-10 reported equity holdings and filing metadata (delayed quarter-end snapshots). |
| `get_company_overview` | `symbol` *(string, required)* | Retrieve primary-source SEC identity, CIK, EDGAR links, and recent SEC filings for a public S&P 500 equity or flagship US ETF. |
| `screen_buybacks` | `preset` *(enum, optional)*, `ticker` *(string, optional)*, `sector` *(string, optional)*, `net_shrink_only` *(boolean, optional)*, `fcf_funded_only` *(boolean, optional)*, `limit` *(integer 1–25, optional, default 10)* | Screen US-listed companies by primary-source SEC EDGAR share buyback facts: trailing 12-month cash repurchases, 1Y/3Y/5Y diluted share-count shrinkage, FCF coverage, remaining board authorizations, Reg S-K Item 703 monthly execution prices, and verified Form 8-K/6-K/SC TO-I buyback announcements. Presets: `largest_dollars` (default), `share_shrinkers`, `fcf_backed`, `largest_authorizations`, `fresh_announcements`, `item703_active`. |

---

## Quick Start

### 1. MCP Client Configuration (Streamable HTTP)

Add the remote server URL to any MCP client that supports Streamable HTTP (Claude, Cursor, Windsurf, VS Code, etc.):

```json
{
  "mcpServers": {
    "the-valuation-street": {
      "url": "https://thevaluationstreet.com/api/mcp"
    }
  }
}
```

### 2. Test with `curl`

**List available tools:**

```bash
curl -sS -X POST https://thevaluationstreet.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
    "params": {}
  }'
```

**Call `list_covered_research`:**

```bash
curl -sS -X POST https://thevaluationstreet.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "list_covered_research",
      "arguments": {}
    }
  }'
```

**Call `get_superinvestor_holdings`:**

```bash
curl -sS -X POST https://thevaluationstreet.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "get_superinvestor_holdings",
      "arguments": {
        "slug": "berkshire-hathaway"
      }
    }
  }'
```

**Call `screen_buybacks`:**

```bash
curl -sS -X POST https://thevaluationstreet.com/api/mcp \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -d '{
    "jsonrpc": "2.0",
    "id": 4,
    "method": "tools/call",
    "params": {
      "name": "screen_buybacks",
      "arguments": {
        "preset": "fresh_announcements",
        "limit": 10
      }
    }
  }'
```

---

## Links & Publisher Disclosures

- **Website:** [https://thevaluationstreet.com](https://thevaluationstreet.com)
- **About & Editorial Standards:** [https://thevaluationstreet.com/about](https://thevaluationstreet.com/about)
- **Disclosures:** [https://thevaluationstreet.com/disclosures](https://thevaluationstreet.com/disclosures)
- **Terms of Use:** [https://thevaluationstreet.com/terms](https://thevaluationstreet.com/terms)
- **Contact & Corrections:** `support@thevaluationstreet.com`

**Important Disclosure:** MedCost Data LLC, doing business as The Valuation Street, is not a registered investment adviser or broker-dealer. All data and research returned by this MCP server is general, impersonal information derived from primary SEC EDGAR filings and editorial research for educational and informational purposes only — not investment, financial, tax, or legal advice.
