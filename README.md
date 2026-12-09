# The Valuation Street — Official MCP Server & Claude Plugin

[![The Valuation Street MCP connector](https://glama.ai/mcp/connectors/io.github.thevaluationstreet/mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.thevaluationstreet/mcp-server)

Official documentation, MCP server manifests, and **Claude Plugin bundle** for **The Valuation Street** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers — giving AI assistants (**Claude**, **ChatGPT**, **Google Gemini / Antigravity**, **Cursor**, **VS Code**) direct access to independent equity research, full 15-year Street Sheets and 72-metric equity screening across 3,000+ US-listed equities, primary-source SEC EDGAR filings, U.S. Treasury and NY Fed macro rates, share buyback analytics, Form 13F superinvestor intelligence, and your signed-in Valuation Street watchlists.

- **Claude Connectors Directory:** [The Valuation Street on Claude](https://claude.ai/directory/connectors/the-valuation-street)
- **Official MCP Registry:** `io.github.thevaluationstreet/mcp-server` (`v1.2.0`)
- **Manage Connected Agents:** [thevaluationstreet.com/account/integrations](https://thevaluationstreet.com/account/integrations)

---

## Paired Claude Plugin Bundle (`v1.2.0`)

This repository ships a paired **Claude Plugin** (`.claude-plugin/plugin.json` + `.mcp.json` + core research skill + 6 slash commands) alongside the remote MCP connector at `https://thevaluationstreet.com/api/mcp/pro`. Because the plugin references the exact same authenticated MCP URL, Claude pairs the plugin with the live Valuation Street connector so you get **one unified set of 15 tools** (zero duplicate tools) plus guided institutional workflows across **claude.ai**, **Claude Desktop / Cowork**, and **Claude Code**.

### Bundled Skill
- **`valuation-street-research` (`skills/valuation-street-research/SKILL.md`):** Teaches Claude how to route across all 15 tools, apply Street Sheets screener filter units accurately (USD scale metrics in billions, percentages as plain numbers), cross-check independent research chapters against primary SEC filings and Form 13F moves, confirm before any watchlist write, and preserve canonical Valuation Street URLs, `as_of` dates, price-basis labels, and Publisher's Exclusion disclosures.

### Bundled Slash Commands (`commands/`)
| Command | Purpose |
| --- | --- |
| `/stock-brief <TICKER>` | Institutional single-stock tear-sheet combining independent research (when covered), 10–15Y Street Sheets financials, EOD multiples vs. 5Y/10Y medians, consensus FY1/FY2 EPS, Form 4/13D-13G ownership, SEC segments, and recent 8-K/6-K earnings releases. |
| `/screen-ideas [preset or criteria]` | Cross-sectional 72-metric / 25-preset equity screen with screen medians, clickable `/sheets?...` URL, and compact deep-dive snapshots on the top 2–3 matches. |
| `/superinvestor <manager or slug>` | Full Form 13F portfolio snapshot, largest QoQ `NEW` / `INCREASED` / `DECREASED` / `EXITED` moves, concentration metrics, and Valuation Street fundamental context on top additions. |
| `/buybacks-check [ticker or sector]` | SEC-verified share buyback quality audit separating FCF-funded share-count shrinkers from SBC-offset or debt-funded repurchases, with Item 703 execution prices and remaining authorizations. |
| `/macro-pulse` | Primary-source U.S. Treasury par & real (TIPS) yield curves, 2s10s / 3m10y spreads, 5Y/10Y inflation breakevens, NY Fed SOFR/EFFR/OBFR rates, and OFR financial stress & liquidity indicators. |
| `/watchlist-review` | Personalized briefing of recent news, SEC earnings releases, and Form 13F filing alerts across your saved Valuation Street watchlist and 13F workspace, with explicit confirmation before any watchlist edit. |

### Authentication & Data-Handling Transparency
- **Remote endpoint:** All authenticated plugin and connector tool calls go directly to `https://thevaluationstreet.com/api/mcp/pro` over HTTPS (stateless Streamable HTTP JSON-RPC 2.0). No local executables, shell scripts, or third-party relays are bundled.
- **OAuth 2.1 + PKCE (`S256`):** Sign in with your Valuation Street account and approve least-privilege `pro:*` scopes (`pro:research:read`, `pro:filings:read`, `pro:13f:read`, `pro:account:read`, `pro:account:write`). Only the tool arguments needed to fulfill your prompt (such as ticker symbols, screener filters, manager slugs, or confirmed watchlist edits) are sent to `thevaluationstreet.com`.
- **Session control & privacy:** The Valuation Street does not sell reader data or serve third-party ad tracking through MCP. You can inspect connected AI agents and revoke any OAuth session in one click at [thevaluationstreet.com/account/integrations](https://thevaluationstreet.com/account/integrations).

---

## Two Endpoints (Choose Authenticated or Anonymous)

| Surface | Endpoint | Authentication | Rate Limit / Tier | What You Get |
| --- | --- | --- | --- | --- |
| **Authenticated Reader MCP** *(Recommended)* | `https://thevaluationstreet.com/api/mcp/pro` | **OAuth 2.1 + PKCE (`S256`)** via RFC 9728 / RFC 8414 / DCR / CIMD | **Free (USD 0/mo)** · 300 calls/day (UTC) · 60 req/min burst | **All 15 tools:** full first-party research chapters (`get_research_module`), full web-parity 15-year Street Sheets (`get_street_sheet`) & 72-metric / 25-preset equity screener (`screen_street_sheets` with EOD closes, valuation multiples, and consensus estimates), full covered-universe SEC profiles/segments/earnings releases, U.S. Treasury & NY Fed macro rates, share buybacks, full non-truncated Form 13F superinvestor holdings & QoQ changes, and personal watchlists & 13F workspace. Manage & revoke anytime at `https://thevaluationstreet.com/account/integrations`. |
| **Anonymous Public MCP** *(Permanently Open)* | `https://thevaluationstreet.com/api/mcp` | None required | **Free** · 60 req/min per IP | **9 read-only public tools:** Level-1 research summaries, editorial & SEC filing briefs, top-10 13F holdings, SEC company/ETF identities, share buybacks, U.S. Treasury & NY Fed macro rates, flagship SEC profiles/segments, and SEC 8-K/6-K earnings releases. |

- **Transport:** Stateless Streamable HTTP (`POST` JSON-RPC 2.0; `OPTIONS` CORS preflight; `GET` returns `405` once authenticated; zero persistent SSE sockets).
- **Protocol Version:** `2025-03-26`
- **OAuth 2.1 Discovery:**
  - Protected Resource Metadata (RFC 9728): `https://thevaluationstreet.com/.well-known/oauth-protected-resource/api/mcp/pro`
  - Authorization Server Metadata (RFC 8414): `https://thevaluationstreet.com/.well-known/oauth-authorization-server`
  - Dynamic Client Registration (RFC 7591): `https://thevaluationstreet.com/api/oauth/register`
  - Client ID Metadata Documents (CIMD): Enabled (`client_id_metadata_document_supported: true`)

---

## Available Tools (15 Authenticated / 9 Public)

No live or intraday market quotes are served. Street Sheets (`get_street_sheet`, `screen_street_sheets`) match the website's end-of-day closes, derived valuation ratios, split-restated SEC financials, and consensus estimates; research summaries use dated edition reference prices; and SEC filings, macro rates, buybacks, and Form 13F tools return primary public disclosures. Every response includes canonical `https://thevaluationstreet.com/...` URLs, explicit `as_of` dates, and Publisher's Exclusion disclosures.

| Tool | Scope (`pro:*`) | Public `/api/mcp` | Authenticated `/api/mcp/pro` | Description |
| --- | --- | :---: | :---: | --- |
| `list_covered_research` | `pro:research:read` | Yes | Yes | List covered equities with published independent research, edition versions, available chapter modules, and canonical URLs. |
| `get_research_summary` | `pro:research:read` | Yes | Yes | Dated Bear/Base/Bull intrinsic values vs. edition reference price, scenario assumptions & falsifiers, executive thesis preview, and recent update notes. |
| `get_research_module` | `pro:research:read` | — | **Yes** | Read a complete published first-party research chapter (`primer`, `moat_competition`, `thesis`, `earnings_quality`, `cyclicality`, `forecast_valuation`, `management_capital_allocation`, `risks_catalysts`, `latest_developments`) as structured Markdown. |
| `list_latest_news` | `pro:research:read` | Yes | Yes | Recent published editorial briefs and primary-source SEC filing notes, optionally filtered by ticker. |
| `get_company_overview` | `pro:filings:read` | Yes | Yes | Primary-source SEC identity, CIK, EDGAR links, and recent SEC filings for covered US equities and flagship US ETFs. |
| `screen_buybacks` | `pro:filings:read` | Yes | Yes | Screen US companies by SEC EDGAR share buyback facts (TTM cash repurchases, 1Y/3Y/5Y share shrinkage, FCF coverage, remaining authorizations, Item 703 average execution prices, Form 8-K/6-K/SC TO-I announcements). |
| `get_macro_rates` | `pro:filings:read` | Yes | Yes | Primary-source U.S. Treasury par & real (TIPS) yield curves, 2s10s/3m10y spreads, 5Y/10Y TIPS breakevens, NY Fed SOFR/EFFR/OBFR reference rates, and OFR/NY Fed financial stress & liquidity indicators. |
| `get_company_segments_and_profile` | `pro:filings:read` | Flagship | **Full Universe** | Primary-source SEC Item 1 business profile (Form 10-K/20-F), XBRL dimensional revenue segments (operating & geographic), and structured footnotes (debt, leases, taxes, commitments, R&D). |
| `get_earnings_releases` | `pro:filings:read` | Flagship | **Full Universe** | Recent primary-source SEC Form 8-K (Item 2.02/7.01) and Form 6-K earnings press releases & exhibits (`EX-99.1`/`EX-99.2`) with optional cleaned excerpt of the latest release. |
| `get_street_sheet` | `pro:filings:read` | — | **Yes** | Full Valuation Street Street Sheet for any covered US equity (parity with `/equity/<symbol>/sheet`): end-of-day close, market cap, trailing & 5Y/10Y median P/E, dividend yield, beta, 52-week range, 15Y calendar price highs/lows, up to 15 fiscal years of split-restated financials, quarterly revenue & EPS, capital structure, Form 4 insider summary, Schedule 13D/13G >5% owners, and consensus FY1/FY2 EPS & forward P/E. |
| `screen_street_sheets` | `pro:filings:read` | — | **Yes** | Full web-parity equity screener (`/sheets`) across all 72 metrics (size & EOD price, valuation & 5Y/10Y P/E bands, profitability/ROIC/margins, growth, dividends/buybacks, balance sheet, risk/technicals, 13F smart money/analysts), 25 curated presets, 8 institutional view templates, market-cap size bands, buyback quality tiers, SEC SIC sectors, and SPY/QQQ/DIA holdings universes. |
| `get_superinvestor_holdings` | `pro:13f:read` | Top-10 | **Full + QoQ** | Tracked superinvestor directory and SEC Form 13F holdings — full position lists (up to 250/call), quarter-over-quarter changes (`NEW`, `INCREASED`, `DECREASED`, `EXITED`), and filing history on `/api/mcp/pro`. |
| `get_my_watchlists` | `pro:account:read` | — | **Yes** | Read the signed-in reader's personal Valuation Street watchlist (saved equities, ETFs, superinvestors, and notes). |
| `manage_my_watchlist` | `pro:account:write` | — | **Yes** | Add, annotate, or remove equities, ETFs, or superinvestors on the signed-in reader's own personal watchlist. |
| `get_my_13f_workspace` | `pro:account:read` | — | **Yes** | Read the signed-in reader's followed superinvestors, 13F filing inbox alerts, and saved 13F research collections. |

---

## Quick Start

### Claude (Web, Desktop & Claude Code)
Install directly from the official [Claude Connectors Directory](https://claude.ai/directory/connectors/the-valuation-street), load this repository as a Claude Plugin (`claude --plugin-dir .` in Claude Code or via **Plugins** in `claude.ai`), or add manually:
1. Open **Settings → Connectors → Add custom connector**.
2. Enter Name: `The Valuation Street` and Remote MCP Server URL: `https://thevaluationstreet.com/api/mcp/pro`.
3. Click **Connect** and approve scopes on `thevaluationstreet.com`.

### ChatGPT (Apps & Connectors)
1. Open **Settings → Apps & Connectors → Create Connector** (Developer Mode).
2. Enter MCP Server URL: `https://thevaluationstreet.com/api/mcp/pro` and select **OAuth**.
3. Sign in and approve scopes when prompted.

### Google Gemini / Antigravity
Install this repository as an Antigravity plugin via `plugin.json` + `mcp_config.json`, or add directly to `mcp_config.json`:

```json
{
  "mcpServers": {
    "the-valuation-street": {
      "url": "https://thevaluationstreet.com/api/mcp/pro"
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

**Important Disclosure:** MedCost Data LLC, doing business as The Valuation Street, is not a registered investment adviser or broker-dealer. All data and research returned by these MCP servers and plugin workflows is general, impersonal information derived from primary SEC EDGAR filings, public-domain U.S. Treasury / Federal Reserve / OFR datasets, end-of-day closes, and editorial research for educational and informational purposes only — not investment, financial, tax, or legal advice.
