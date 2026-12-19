# The Valuation Street — Official MCP Server & AI Plugins

[![The Valuation Street MCP connector](https://glama.ai/mcp/connectors/io.github.thevaluationstreet/mcp-server/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.thevaluationstreet/mcp-server)

Official documentation, MCP server manifests, and **plugin bundles** for **The Valuation Street** [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers — giving AI assistants (**Claude**, **ChatGPT & Codex**, **Google Gemini / Antigravity**, **Cursor**, **VS Code**) direct access to independent equity research, weekly newsletter Letters, full 15-year Street Sheets and 80-metric / 29-preset equity screening across 5,144+ US & international equities (plus 1,446 ETFs), 7-axis Quantitative Analysis scorecards, primary-source SEC EDGAR filings, U.S. Treasury and NY Fed macro rates, share buyback analytics, Form 13F superinvestor intelligence, Watchlists v2, portable Desktop One (D1) strategy drafts, and optional opt-in Portfolio Tracker tools.

- **ChatGPT & Codex Plugins Directory:** [The Valuation Street on ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b144eed51548191a8b502ce6d576f49)
- **Claude Connectors Directory:** [The Valuation Street on Claude](https://claude.ai/directory/connectors/the-valuation-street)
- **Official MCP Registry:** `io.github.thevaluationstreet/mcp-server` (`v1.6.0`)
- **Manage Connected Agents:** [thevaluationstreet.com/account/integrations](https://thevaluationstreet.com/account/integrations)

---

## Paired Claude Plugin Bundle (`v1.6.0`)

This repository ships a paired **Claude Plugin** (`.claude-plugin/plugin.json` + `.mcp.json` + core research skill + 6 slash commands) alongside the remote MCP connector at `https://thevaluationstreet.com/api/mcp/pro`. Because the plugin references the exact same authenticated MCP URL, Claude pairs the plugin with the live Valuation Street connector so you get **one unified set of 20 default-scope tools** (plus **3 optional opt-in Portfolio Tracker tools** if granted on sign-in — zero duplicate tools) plus guided institutional workflows across **claude.ai**, **Claude Desktop / Cowork**, and **Claude Code**.

### Bundled Skill
- **`valuation-street-research` (`skills/valuation-street-research/SKILL.md`):** Teaches assistants how to route across all 20 default-scope tools (and the 3 optional opt-in Portfolio Tracker tools), apply Street Sheets screener filter unit rules accurately (USD scale metrics in billions, percentages as plain numbers), cross-check independent research chapters and weekly Letters against primary SEC filings and Form 13F moves, confirm before any watchlist or portfolio write, and preserve canonical Valuation Street URLs, `as_of` dates, price-basis labels, and Publisher's Exclusion disclosures.

### Bundled Slash Commands (`commands/`)
| Command | Purpose |
| --- | --- |
| `/stock-brief <TICKER>` | Institutional single-stock tear-sheet combining independent research (when covered), 10–15Y Street Sheets financials, EOD multiples vs. 5Y/10Y medians, consensus FY1/FY2 EPS, Form 4/13D-13G ownership, SEC segments, and recent 8-K/6-K earnings releases. |
| `/screen-ideas [preset or criteria]` | Cross-sectional 80-metric / 29-preset equity screen with screen medians, clickable `/sheets?...` URL, and compact deep-dive snapshots on the top 2–3 matches. |
| `/superinvestor <manager or slug>` | Full Form 13F portfolio snapshot, largest QoQ `NEW` / `INCREASED` / `DECREASED` / `EXITED` moves, concentration metrics, and Valuation Street fundamental context on top additions. |
| `/buybacks-check [ticker or sector]` | SEC-verified share buyback quality audit separating FCF-funded share-count shrinkers from SBC-offset or debt-funded repurchases, with Item 703 execution prices and remaining authorizations. |
| `/macro-pulse` | Primary-source U.S. Treasury par & real (TIPS) yield curves, 2s10s / 3m10y spreads, 5Y/10Y inflation breakevens, NY Fed SOFR/EFFR/OBFR rates, and OFR financial stress & liquidity indicators. |
| `/watchlist-review` | Personalized briefing of recent news, SEC earnings releases, and Form 13F filing alerts across your saved Valuation Street watchlist and 13F workspace, with explicit confirmation before any watchlist edit. |

### Authentication & Data-Handling Transparency
- **Remote endpoint:** All authenticated plugin and connector tool calls go directly to `https://thevaluationstreet.com/api/mcp/pro` over HTTPS (stateless Streamable HTTP JSON-RPC 2.0). No local executables, shell scripts, or third-party relays are bundled.
- **OAuth 2.1 + PKCE (`S256`):** Sign in with your Valuation Street account and approve least-privilege `pro:*` scopes. Default reader scopes (`pro:research:read`, `pro:filings:read`, `pro:13f:read`, `pro:account:read`, `pro:account:write`) unlock **20 tools**. Portfolio Tracker scopes (`pro:portfolio:read`, `pro:portfolio:write`) are strictly **opt-in** on `thevaluationstreet.com/oauth/authorize` and unlock the 3 additional portfolio tools.
- **Session control & privacy:** The Valuation Street does not sell reader data or serve third-party ad tracking through MCP. You can inspect connected AI agents and revoke any OAuth session in one click at [thevaluationstreet.com/account/integrations](https://thevaluationstreet.com/account/integrations).

---

## Two Endpoints (Choose Authenticated or Anonymous)

| Surface | Endpoint | Authentication | Rate Limit / Tier | What You Get |
| --- | --- | --- | --- | --- |
| **Authenticated Reader MCP** *(Recommended)* | `https://thevaluationstreet.com/api/mcp/pro` | **OAuth 2.1 + PKCE (`S256`)** via RFC 9728 / RFC 8414 / DCR / CIMD | **Free (USD 0/mo)** · 300 calls/day (UTC) · 60 req/min burst | **23 total tools (20 default-scope + 3 opt-in portfolio):** full first-party research chapters (`get_research_module`), weekly Letters (`/newsletters`, `list_letters`, `get_letter`), full web-parity 15-year Street Sheets (`get_street_sheet`) & 80-metric / 29-preset equity screener (`screen_street_sheets`), 7-axis Quantitative Analysis scorecards (`get_quant_scorecard`), full covered-universe SEC profiles/segments/earnings releases, U.S. Treasury & NY Fed macro rates, share buybacks, full non-truncated Form 13F superinvestor holdings & QoQ changes, Watchlists v2 (`manage_my_watchlist`), portable D1 strategy drafts (`draft_strategy_rule`, `draft_strategy_review`), and optional opt-in Portfolio Tracker tools (`get_my_portfolio_summary`, `manage_my_portfolio`, `review_paper_proposal`). Manage & revoke anytime at `https://thevaluationstreet.com/account/integrations`. |
| **Anonymous Public MCP** *(Permanently Open)* | `https://thevaluationstreet.com/api/mcp` | None required | **Free** · 60 req/min per IP | **11 read-only public tools:** Level-1 research summaries, editorial & SEC filing briefs, weekly newsletter Letters (`list_letters`, `get_letter`), top-10 13F holdings, SEC company/ETF identities, share buybacks, U.S. Treasury & NY Fed macro rates, flagship SEC profiles/segments, and SEC 8-K/6-K earnings releases. |

- **Transport:** Stateless Streamable HTTP (`POST` JSON-RPC 2.0; `OPTIONS` CORS preflight; `GET` returns `405` once authenticated; zero persistent SSE sockets).
- **Protocol Version:** `2025-03-26`
- **OAuth 2.1 Discovery:**
  - Protected Resource Metadata (RFC 9728): `https://thevaluationstreet.com/.well-known/oauth-protected-resource/api/mcp/pro`
  - Authorization Server Metadata (RFC 8414): `https://thevaluationstreet.com/.well-known/oauth-authorization-server`
  - Dynamic Client Registration (RFC 7591): `https://thevaluationstreet.com/api/oauth/register`
  - Client ID Metadata Documents (CIMD): Enabled (`client_id_metadata_document_supported: true`)

---

## Available Tools (23 Authenticated: 20 Default + 3 Opt-In / 11 Public)

No live or intraday market quotes are served. Street Sheets (`get_street_sheet`, `screen_street_sheets`), Quantitative Analysis scorecards (`get_quant_scorecard`), and Portfolio Tracker summaries (`get_my_portfolio_summary`) match the website's end-of-day closes, derived valuation ratios, split-restated SEC financials, and consensus estimates; research summaries use dated edition reference prices; and SEC filings, macro rates, buybacks, and Form 13F tools return primary public disclosures. Every response includes canonical `https://thevaluationstreet.com/...` URLs, explicit `as_of` dates, and Publisher's Exclusion disclosures.

| Tool | Scope (`pro:*`) | Public `/api/mcp` | Authenticated `/api/mcp/pro` | Description |
| --- | --- | :---: | :---: | --- |
| `list_covered_research` | `pro:research:read` | Yes | Yes | List covered equities with published independent research, edition versions, available chapter modules, and canonical URLs. |
| `get_research_summary` | `pro:research:read` | Yes | Yes | Dated Bear/Base/Bull intrinsic values vs. edition reference price, scenario assumptions & falsifiers, executive thesis preview, and recent update notes. |
| `get_research_module` | `pro:research:read` | — | **Yes** | Read a complete published first-party research chapter (`primer`, `moat_competition`, `thesis`, `earnings_quality`, `cyclicality`, `forecast_valuation`, `management_capital_allocation`, `risks_catalysts`, `latest_developments`) as structured Markdown. |
| `list_latest_news` | `pro:research:read` | Yes | Yes | Recent published editorial briefs and primary-source SEC filing notes, optionally filtered by ticker. |
| `list_letters` | `pro:research:read` | Yes | Yes | List published weekly newsletter issues (Letters at `/newsletters`), newest first, with titles, dates, excerpts, canonical URLs, and studio AI audio URLs when available. |
| `get_letter` | `pro:research:read` | Yes | Yes | Read a full published newsletter issue by canonical `slug` (omit to retrieve the latest issue). |
| `draft_strategy_rule` | `pro:research:read` | — | **Yes** | Format user-selected valuation or quality-growth criteria into a portable draft for Desktop One (D1) preview. |
| `draft_strategy_review` | `pro:research:read` | — | **Yes** | Format an evidence-linked `tvs.strategy-review-proposal.v1` proposal with a dated SEC filing, news brief, edition, or macro trigger, expiry session, and measurable reversal condition. |
| `get_company_overview` | `pro:filings:read` | Yes | Yes | Primary-source SEC identity, CIK, EDGAR links, and recent SEC filings for covered US equities and flagship US ETFs. |
| `screen_buybacks` | `pro:filings:read` | Yes | Yes | Screen US companies by SEC EDGAR share buyback facts (TTM cash repurchases, 1Y/3Y/5Y share shrinkage, FCF coverage, remaining authorizations, Item 703 average execution prices, Form 8-K/6-K/SC TO-I announcements). |
| `get_macro_rates` | `pro:filings:read` | Yes | Yes | Primary-source U.S. Treasury par & real (TIPS) yield curves, 2s10s/3m10y spreads, 5Y/10Y TIPS breakevens, NY Fed SOFR/EFFR/OBFR reference rates, and OFR/NY Fed financial stress & liquidity indicators. |
| `get_company_segments_and_profile` | `pro:filings:read` | Flagship | **Full Universe** | Primary-source SEC Item 1 business profile (Form 10-K/20-F), XBRL dimensional revenue segments (operating & geographic), and structured footnotes (debt, leases, taxes, commitments, R&D). |
| `get_earnings_releases` | `pro:filings:read` | Flagship | **Full Universe** | Recent primary-source SEC Form 8-K (Item 2.02/7.01) and Form 6-K earnings press releases & exhibits (`EX-99.1`/`EX-99.2`) with optional cleaned excerpt of the latest release. |
| `get_quant_scorecard` | `pro:filings:read` | — | **Yes** | Clean-room 7-axis Quantitative Analysis scorecard (Quality, Profitability, Growth, Stability, Balance Sheet, Valuation, Catalyst & Flow), adaptive SIC peer percentiles (P25/median/P75), Treasury-spread & solvency anchors, and SEC-grounded sector KPIs (omits restricted consensus estimates; EOD closes only). |
| `get_street_sheet` | `pro:filings:read` | — | **Yes** | Full Valuation Street Street Sheet for any covered equity (5,144+ US & international equities; parity with `/equity/<symbol>/sheet`): end-of-day close, market cap, trailing & 5Y/10Y median P/E, dividend yield, beta, 52-week range, 15Y calendar price highs/lows, up to 15 fiscal years of split-restated financials, quarterly revenue & EPS, capital structure, Form 4 insider summary, Schedule 13D/13G >5% owners, and consensus FY1/FY2 EPS & forward P/E. |
| `screen_street_sheets` | `pro:filings:read` | — | **Yes** | Full web-parity equity screener (`/sheets`) across all 80 metrics (size & EOD price, valuation & 5Y/10Y P/E bands, profitability/ROIC/margins, growth, dividends/buybacks, balance sheet, risk/technicals, 13F smart money/analysts), 29 curated presets, 8 institutional view templates, market-cap size bands, buyback quality tiers, SEC SIC sectors, and SPY/QQQ/DIA holdings universes. |
| `get_superinvestor_holdings` | `pro:13f:read` | Top-10 | **Full + QoQ** | Tracked superinvestor directory and SEC Form 13F holdings — full position lists (up to 250/call), quarter-over-quarter changes (`NEW`, `INCREASED`, `DECREASED`, `EXITED`), and filing history on `/api/mcp/pro`. |
| `get_my_watchlists` | `pro:account:read` | — | **Yes** | Read the signed-in reader's personal Valuation Street Watchlists v2 lists, saved equities, ETFs, superinvestors, and notes. |
| `manage_my_watchlist` | `pro:account:write` | — | **Yes** | Inspect named Watchlists v2 lists or 30-day trash, add/update entries (notes, bear case, price targets, intrinsic value, desired MoS, review date, tags), remove entries, or restore soft-deleted entries. |
| `get_my_13f_workspace` | `pro:account:read` | — | **Yes** | Read the signed-in reader's followed superinvestors, 13F filing inbox alerts, and saved 13F research collections. |
| `get_my_portfolio_summary` | `pro:portfolio:read` *(opt-in)* | — | **Opt-In** | Read-only summary of personal Portfolio Tracker accounts, consolidated holdings, weights, optional tax lots (`include_lots`), and recent transactions (`include_transactions`) using end-of-day closes. |
| `review_paper_proposal` | `pro:portfolio:read` *(opt-in)* | — | **Opt-In** | Check format, quantities, and expiry of a reader-supplied D1 simulation share list (no broker access or execution). |
| `manage_my_portfolio` | `pro:portfolio:write` *(opt-in)* | — | **Opt-In** | Record or void transactions, manage tax lots/positions/accounts/groups, and preview/commit broker CSV or batch imports in the reader's personal Portfolio Tracker ledger (permanent account deletion disabled over MCP). |

---

## Quick Start

### ChatGPT & Codex (Official Plugins Directory)
Install directly from the official [ChatGPT Plugins Directory](https://chatgpt.com/plugins/plugin_asdk_app_6b144eed51548191a8b502ce6d576f49):
1. Click **Connect** and sign in with your Valuation Street account.
2. Approve the requested OAuth 2.1 scopes (optionally enable Portfolio Tracker scopes on the consent screen if you want portfolio access).

*(Developer Mode fallback: **Settings → Apps & Connectors → Create Connector** with URL `https://thevaluationstreet.com/api/mcp/pro` and **OAuth**.)*

### Claude (Web, Desktop & Claude Code)
Install directly from the official [Claude Connectors Directory](https://claude.ai/directory/connectors/the-valuation-street), load this repository as a Claude Plugin (`claude --plugin-dir .` in Claude Code or via **Plugins** in `claude.ai`), or add manually:
1. Open **Settings → Connectors → Add custom connector**.
2. Enter Name: `The Valuation Street` and Remote MCP Server URL: `https://thevaluationstreet.com/api/mcp/pro`.
3. Click **Connect** and approve scopes on `thevaluationstreet.com`.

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
curl -sS -X POST https://thevaluationstreet.com/api/mcp   -H "Content-Type: application/json"   -H "MCP-Protocol-Version: 2025-03-26"   -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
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
