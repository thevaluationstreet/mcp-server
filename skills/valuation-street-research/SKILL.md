---
name: valuation-street-research
description: Guide institutional equity research, weekly newsletter Letters, 7-axis Quantitative Analysis scorecards, 15-year Street Sheets, 80-metric / 29-preset stock screening across 5,144+ US & international equities, primary SEC filings and buybacks, U.S. Treasury macro rates, Form 13F superinvestor tracking, Watchlists v2, and portable D1 strategy drafts using The Valuation Street MCP tools with strict primary-source citations and Publisher's Exclusion compliance.
---

# The Valuation Street Research Playbook (v1.6.0)

Use this playbook whenever the user asks about public equities, valuation multiples, financial statements, 7-axis quantitative scorecards, stock screening, weekly newsletter Letters, SEC EDGAR filings, share buybacks, U.S. Treasury or NY Fed macro rates, Form 13F superinvestor portfolios, personal Valuation Street watchlists, or portable Desktop One (D1) strategy drafts.

## 1. Tool Selection & Routing Matrix (20 Default-Scope Tools + 3 Opt-In Portfolio Tools)

All 23 tools are served by the remote MCP server (`https://thevaluationstreet.com/api/mcp/pro`, OAuth 2.1). Always pick the most specific primary-source tool first instead of guessing or relying on stale training memory.

### Independent First-Party Research, Letters & News (`pro:research:read`)
- **`list_covered_research`**: Call first whenever you are unsure whether a ticker has full independent research coverage, to check edition versions, valuation dates, available chapters, and canonical URLs.
- **`get_research_summary(symbol)`**: Pulls dated Bear/Base/Bull intrinsic values against the edition reference price, scenario assumptions and falsifiers, sector KPIs, executive thesis preview, and recent update notes.
- **`get_research_module(symbol, module_id)`**: Reads a complete published research chapter as structured Markdown. Valid `module_id` values: `primer`, `moat_competition`, `thesis`, `earnings_quality`, `cyclicality`, `forecast_valuation`, `management_capital_allocation`, `risks_catalysts`, `latest_developments`.
- **`list_latest_news(ticker?, limit?)`**: Returns recent published editorial briefs and primary-source SEC filing notes (`limit` 1 to 30, default 15).
- **`list_letters(limit?, offset?)`**: Lists published weekly newsletter issues (Letters at `/newsletters`), newest first, including titles, dates, excerpts, canonical URLs, and studio AI audio URLs when available.
- **`get_letter(slug?)`**: Reads a full newsletter issue by canonical slug from `list_letters` (omit `slug` for the latest issue).

### Portable Desktop One (D1) Strategy Drafts (`pro:research:read`)
- **`draft_strategy_rule(...)`**: Formats user-selected valuation or quality-growth criteria into a portable draft for D1 preview. Discount is a percentage below TVS Base, growth is annualized sales per diluted share, and margin trend is a change in percentage points. D1 calculates matches after import.
- **`draft_strategy_review(...)`**: Formats an evidence-linked `tvs.strategy-review-proposal.v1` proposal separating `thesis_change`, `portfolio_drift`, `market_stress`, and `objective_change` with a dated SEC filing, news brief, edition, or macro trigger, expiry session, and measurable reversal condition — without reading account balances, live quotes, or sending orders.

### Quantitative Analysis, 15-Year Street Sheets & 80-Metric Screener (`pro:filings:read`)
- **`get_quant_scorecard(symbol, include_peer_rows?)`**: Clean-room 7-axis Quantitative Analysis scorecard for any covered equity: composite score and archetype, 7 axis scores (Quality, Profitability, Growth, Stability, Balance Sheet, Valuation, Catalyst & Flow), adaptive SIC peer percentiles (P25, median, P75), absolute U.S. Treasury-spread and solvency anchors, SEC-grounded sector KPIs, and filing dates. Omits restricted third-party consensus estimates and uses end-of-day closes (no live or intraday quotes).
- **`get_street_sheet(symbol, years?, include_quarterly?, include_ownership?, include_estimates?)`**: Full web-parity Street Sheet for any covered equity across **5,144+ US & international equities** (`years` 1 to 15, default 10): end-of-day close, market cap, trailing P/E, 5Y/10Y median P/E, dividend yield, beta, 52-week range, 15-year calendar price highs/lows, split-restated annual financials, quarterly revenue and diluted EPS, capital structure, Form 4 insider activity (30d/90d), Schedule 13D/13G >5% beneficial owners, and consensus FY1/FY2 EPS and forward P/E.
- **`screen_street_sheets(...)`**: Cross-sectional screener across all **80 metrics**, **29 curated presets** (including `quant-quality-value`, `quality-multiple-dislocations`, `cash-backed-shareholder-yield`, and `buyback-dry-powder`), and **8 institutional view templates**:
  - Call with `list_metrics: true` whenever unsure of an exact metric key, preset ID, sector slug, or filter unit.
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

### Personal Reader Workspace & Watchlists v2 (`pro:account:read` & `pro:account:write`)
- **`get_my_watchlists()`**: Reads the signed-in reader's Watchlists v2 lists, saved equities, ETFs, superinvestors, and personal notes.
- **`get_my_13f_workspace(unread_only?, inbox_limit?)`**: Reads followed superinvestors, recent 13F filing inbox alerts, and saved 13F research collections.
- **`manage_my_watchlist(action, ...)`**: Supports `action`: `'lists'`, `'add'`, `'remove'`, `'trash'`, or `'restore'` across named Watchlists v2 lists (including `list_id`, `list_name`, `note`, `bear_case`, `target_low`, `target_high`, `intrinsic_value`, `desired_mos_pct`, `review_on`, `tags`, and `trash_ids`). **Always obtain explicit user confirmation before calling `manage_my_watchlist` with `'add'`, `'remove'`, or `'restore'`**, clearly stating the exact action, target list, entity, and fields.

### Optional Opt-In Portfolio Tracker Tools (`pro:portfolio:read` & `pro:portfolio:write`)
These 3 tools are **not** included in the 5 default reader scopes and only appear when the reader explicitly opts in on `thevaluationstreet.com/oauth/authorize`:
- **`get_my_portfolio_summary`** (`pro:portfolio:read`): Read-only personal Portfolio Tracker accounts, consolidated holdings, weights, tax lots (`include_lots`), and recent transactions (`include_transactions`) using end-of-day closes.
- **`review_paper_proposal`** (`pro:portfolio:read`): Format/quantity/expiry check of a reader-supplied D1 simulation share list (no broker access or execution).
- **`manage_my_portfolio`** (`pro:portfolio:write`): Personal record-keeping ledger edits (transactions, tax lots, accounts, groups, and CSV/batch import preview/commit). **Always confirm explicitly with the user before any write action**, and run `import_preview` before `import_commit`. Permanent account deletion is disabled over MCP.

## 2. Recommended Multi-Tool Workflows

1. **Single-Company Deep Dive:** Call `list_covered_research` (or `get_research_summary` if already known covered), `get_street_sheet(symbol, years: 10)`, and `get_quant_scorecard(symbol)` in parallel. When first-party research exists, load targeted `get_research_module` chapters (`thesis`, `forecast_valuation`, `risks_catalysts`) rather than dumping every chapter. Layer `get_company_segments_and_profile`, `get_earnings_releases`, and `list_latest_news(ticker)` for primary-source depth.
2. **Idea Generation & Peer Screening:** Call `screen_street_sheets(list_metrics: true)` first if any metric key or preset ID is uncertain; run `screen_street_sheets` with the appropriate `preset`, `view`, `universe`, or `filters`; then call `get_street_sheet` and `get_quant_scorecard` (plus `get_research_summary` when covered) on the top 2 to 3 candidates.
3. **Capital Allocation & Buyback Quality:** Combine `screen_buybacks(net_shrink_only: true, fcf_funded_only: true)` with `get_street_sheet` to separate genuine FCF-funded share-count shrinkers (`cannibal` / `active`) from SBC-offset or debt-funded repurchases.
4. **Superinvestor Cross-Check:** Resolve the manager via `get_superinvestor_holdings(list_managers: true)` if needed, pull `get_superinvestor_holdings(slug, include_changes: true)`, and cross-reference top `NEW` or `INCREASED` holdings with `get_research_summary`, `get_quant_scorecard`, or `get_street_sheet`. Always disclose the Form 13F quarter-end filing lag (up to 45 days after quarter-end, long equity/13F-reportable positions only).
5. **Newsletter & Macro Context:** Pair `list_letters` / `get_letter` with `get_macro_rates` when grounding macro themes in recent Valuation Street Letters (`/newsletters`) and primary Treasury/NY Fed/OFR curves.

## 3. Compliance, Provenance & Citation Guardrails

Follow these non-negotiable standards on every response:
- **Canonical Links & Dates:** Include the canonical `https://thevaluationstreet.com/...` URLs and explicit `as_of` / filing / report-period dates returned by each tool.
- **Exact Price Basis Labeling:**
  - Label Street Sheet, Quant Scorecard, and Portfolio Tracker prices and multiples as **end-of-day closes** (never live or intraday quotes).
  - Label independent research valuations as **dated edition reference prices**.
  - Label Form 13F values as **quarter-end SEC Form 13F disclosures** (delayed, long-only reportable securities).
- **Impersonal Research Only (Publisher's Exclusion):** MedCost Data LLC, doing business as The Valuation Street, is not a registered investment adviser or broker-dealer. Present all figures, valuation scenarios, screening outputs, scorecards, and strategy drafts as impersonal, primary-source educational and informational research — never personalized buy, sell, or hold recommendations or portfolio allocation advice. Never simulate brokerage execution.
- **Fail Closed on Missing Data:** Never fabricate metrics, extrapolate missing fiscal years, or substitute unverified web figures when a tool returns `null` or reports an unfiled period; state the exact gap and `as_of` date transparently.
