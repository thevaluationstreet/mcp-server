---
name: valuation-street-research
description: Guide institutional equity research, 15-year Street Sheets, 72-metric stock screening, primary SEC filings and buybacks, U.S. Treasury macro rates, Form 13F superinvestor tracking, and personal watchlist workflows using The Valuation Street MCP tools with strict primary-source citations and Publisher's Exclusion compliance.
---

# The Valuation Street Research Playbook

Use this playbook whenever the user asks about public equities, valuation multiples, financial statements, stock screening, SEC EDGAR filings, share buybacks, U.S. Treasury or NY Fed macro rates, Form 13F superinvestor portfolios, or their personal Valuation Street watchlist and 13F workspace.

## 1. Tool Selection & Routing Matrix (15 Authenticated Tools)

All 15 tools are served by the paired remote MCP server (`https://thevaluationstreet.com/api/mcp/pro`, OAuth 2.1). Always pick the most specific primary-source tool first instead of guessing or relying on stale training memory.

### Independent First-Party Research (`pro:research:read`)
- **`list_covered_research`**: Call first whenever you are unsure whether a ticker has full independent research coverage, to check edition versions, valuation dates, available chapters, and canonical URLs.
- **`get_research_summary(symbol)`**: Pulls dated Bear/Base/Bull intrinsic values against the edition reference price, scenario assumptions and falsifiers, sector KPIs, executive thesis preview, and recent update notes.
- **`get_research_module(symbol, module_id)`**: Reads a complete published research chapter as structured Markdown. Valid `module_id` values:
  - `primer`
  - `moat_competition`
  - `thesis`
  - `earnings_quality`
  - `cyclicality`
  - `forecast_valuation`
  - `management_capital_allocation`
  - `risks_catalysts`
  - `latest_developments`
- **`list_latest_news(ticker?, limit?)`**: Returns recent published editorial briefs and primary-source SEC filing notes (`limit` 1 to 30, default 15).

### Full 15-Year Street Sheets & 72-Metric Screener (`pro:filings:read`)
- **`get_street_sheet(symbol, years?, include_quarterly?, include_ownership?, include_estimates?)`**: Full web-parity Street Sheet for any covered US-listed equity (`years` 1 to 15, default 10): end-of-day close, market cap, trailing P/E, 5Y/10Y median P/E, dividend yield, beta, 52-week range, 15-year calendar price highs/lows, split-restated annual financials, quarterly revenue and diluted EPS, capital structure, Form 4 insider activity (30d/90d), Schedule 13D/13G >5% beneficial owners, and consensus FY1/FY2 EPS and forward P/E.
- **`screen_street_sheets(...)`**: Cross-sectional screener across all 72 metrics, 25 curated presets, and 8 institutional view templates:
  - Call with `list_metrics: true` whenever you are unsure of an exact metric key, preset ID, sector slug, or filter unit.
  - **Mandatory filter unit rules:**
    - USD scale metrics (`mcap`, `ev`, `adv20`) are filtered in **billions** (for example, `min: 10` means at least USD 10B).
    - Percentage metrics are plain numbers (for example, `min: 15` means at least 15 percent).
  - **`universe`**: `all` (default), `sp500` (SPY holdings), `ndx` (QQQ holdings), `dji` (DIA holdings).
  - **`size`**: `mega` (> USD 200B), `large` (USD 10B to 200B), `mid` (USD 2B to 10B), `small` (USD 300M to 2B), `micro` (< USD 300M).
  - **`view`**: `overview`, `valuation`, `quality`, `growth`, `capital`, `balance`, `smartmoney`, `technicals`.
  - **`buyback_tier`**: `cannibal`, `active`, `sbc_offset`, `leveraged`, `dormant`.
  - **`filters`**: Up to 10 objects `{ metric, min?, max? }`; `columns`: up to 15 custom metric keys; `limit`: 1 to 50 (default 20).

### Primary SEC Filings, Buybacks & Macro (`pro:filings:read`)
- **`get_company_overview(symbol)`**: SEC identity, CIK, EDGAR links, and recent SEC filings for covered US-listed equities and flagship US ETFs.
- **`get_company_segments_and_profile(symbol)`**: SEC Item 1 business profile (Form 10-K/20-F), XBRL dimensional operating and geographic revenue segments, and structured footnotes (debt, leases, taxes, commitments, R&D).
- **`get_earnings_releases(symbol, limit?, include_excerpt?)`**: Recent Form 8-K (Item 2.02/7.01) and Form 6-K earnings press releases and exhibits (`EX-99.1`/`EX-99.2`) with optional cleaned excerpt (`limit` 1 to 25, default 10).
- **`screen_buybacks(preset?, ticker?, sector?, net_shrink_only?, fcf_funded_only?, limit?)`**: Primary-source SEC share buyback analytics (TTM cash repurchases, 1Y/3Y/5Y share shrinkage, FCF coverage, remaining authorizations, Item 703 average execution prices, Form 8-K/6-K/SC TO-I announcements). Valid `preset` values: `largest_dollars`, `share_shrinkers`, `fcf_backed`, `largest_authorizations`, `fresh_announcements`, `item703_active`.
- **`get_macro_rates(include_curve?, include_stress?)`**: Public-domain U.S. Treasury par and real (TIPS) yield curves, 2s10s and 3m10y spreads, 5Y/10Y inflation breakevens, NY Fed SOFR/EFFR/OBFR reference rates, and OFR financial stress and reserve/RRP liquidity indicators.

### Form 13F Superinvestor Intelligence (`pro:13f:read`)
- **`get_superinvestor_holdings(slug?, period?, list_managers?, include_changes?, limit?)`**: Call with `list_managers: true` whenever the manager slug is uncertain; pass `slug` and `include_changes: true` (default) for full position lists (up to 250 per call) and quarter-over-quarter `NEW`, `INCREASED`, `DECREASED`, and `EXITED` moves. Optional `period` uses `YYYY-MM-DD` quarter-end dates.

### Personal Reader Workspace (`pro:account:read` & `pro:account:write`)
- **`get_my_watchlists()`**: Reads the signed-in reader's saved equities, ETFs, superinvestors, and personal notes.
- **`get_my_13f_workspace(unread_only?, inbox_limit?)`**: Reads followed superinvestors, recent 13F filing inbox alerts, and saved 13F collections.
- **`manage_my_watchlist(action, entity_type, entity_key, note?)`**: Adds (`action: "add"`) or removes (`action: "remove"`) an `equity`, `etf`, or `superinvestor`. **Always obtain explicit user confirmation before calling `manage_my_watchlist`**, clearly stating the exact action, entity, and note.

## 2. Recommended Multi-Tool Workflows

1. **Single-Company Deep Dive:** Call `list_covered_research` (or `get_research_summary` if already known covered) + `get_street_sheet(symbol, years: 10)` in parallel. When first-party research exists, load targeted `get_research_module` chapters (`thesis`, `forecast_valuation`, `risks_catalysts`) rather than dumping every chapter. Layer `get_company_segments_and_profile`, `get_earnings_releases`, and `list_latest_news(ticker)` for primary-source depth.
2. **Idea Generation & Peer Screening:** If the user describes custom criteria, call `screen_street_sheets(list_metrics: true)` first if any metric key or preset ID is uncertain; run `screen_street_sheets` with the appropriate `preset`, `view`, `universe`, or `filters`; then call `get_street_sheet` (and `get_research_summary` when covered) on the top 2 to 3 candidates.
3. **Capital Allocation & Buyback Quality:** Combine `screen_buybacks(net_shrink_only: true, fcf_funded_only: true)` with `get_street_sheet` to separate genuine FCF-funded share-count shrinkers (`cannibal` / `active`) from SBC-offset or debt-funded repurchases.
4. **Superinvestor Cross-Check:** Resolve the manager via `get_superinvestor_holdings(list_managers: true)` if needed, pull `get_superinvestor_holdings(slug, include_changes: true)`, and cross-reference top `NEW` or `INCREASED` holdings with `get_research_summary` or `get_street_sheet`. Always disclose the Form 13F quarter-end filing lag (up to 45 days after quarter-end, long equity/13F-reportable positions only).

## 3. Compliance, Provenance & Citation Guardrails

Follow these non-negotiable standards on every response:
- **Canonical Links & Dates:** Include the canonical `https://thevaluationstreet.com/...` URLs and explicit `as_of` / filing / report-period dates returned by each tool.
- **Exact Price Basis Labeling:**
  - Label Street Sheet prices and multiples as **end-of-day closes** (never live or intraday quotes).
  - Label independent research valuations as **dated edition reference prices**.
  - Label Form 13F values as **quarter-end SEC Form 13F disclosures** (delayed, long-only reportable securities).
- **Impersonal Research Only (Publisher's Exclusion):** MedCost Data LLC, doing business as The Valuation Street, is not a registered investment adviser or broker-dealer. Present all figures, valuation scenarios, and screening outputs as impersonal, primary-source educational and informational research — never personalized buy, sell, or hold recommendations or portfolio allocation advice.
- **Fail Closed on Missing Data:** Never fabricate metrics, extrapolate missing fiscal years, or substitute unverified web figures when a tool returns `null` or reports an unfiled period; state the exact gap and `as_of` date transparently.
