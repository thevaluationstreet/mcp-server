---
name: stock-brief
description: Produce an institutional single-stock tear-sheet combining independent research (when covered), 7-axis Quantitative Analysis scorecard, 10 to 15 years of Street Sheets financials, EOD valuation multiples, consensus estimates, insider and 13D/13G ownership, SEC segments, and recent earnings releases.
---

# Stock Brief

Build a concise, institutional-grade tear-sheet for the equity ticker requested by the user. If no ticker was supplied, ask the user for a single ticker symbol before calling tools.

## Tool Sequence

1. **Check independent research & pull full context in parallel:**
   - Call `list_covered_research` to check whether the ticker has published independent Valuation Street research.
   - Call `get_street_sheet(symbol: "<TICKER>", years: 10, include_quarterly: true, include_ownership: true, include_estimates: true)`.
   - Call `get_quant_scorecard(symbol: "<TICKER>", include_peer_rows: false)` for the clean-room 7-axis Quantitative Analysis scorecard and adaptive SIC peer percentiles.
   - Call `get_company_segments_and_profile(symbol: "<TICKER>")`.
   - Call `get_earnings_releases(symbol: "<TICKER>", limit: 5, include_excerpt: true)`.
   - Call `list_latest_news(ticker: "<TICKER>", limit: 8)`.
2. **If the ticker is covered in `list_covered_research`:**
   - Call `get_research_summary(symbol: "<TICKER>")`.
   - Load the highest-signal modules via `get_research_module(symbol: "<TICKER>", module_id: ...)` for `thesis`, `forecast_valuation`, and `risks_catalysts` (and `latest_developments` if present).

## Output Structure

Present a clean, structured brief with exact units, `as_of` dates, and canonical `https://thevaluationstreet.com/...` links:

1. **Header & Price Basis:** Company name, ticker, sector/exchange, end-of-day closing price (explicitly labeled as an **end-of-day close**, never live/intraday), market cap, enterprise value, 52-week range, beta, and `as_of` date.
2. **Independent Research Summary *(when covered)*:** Dated Bear/Base/Bull intrinsic values vs. the **dated edition reference price**, edition date/version, core thesis summary, key scenario assumptions, and primary falsifiers.
3. **7-Axis Quant Scorecard:** Composite score, archetype, 7 axis scores (Quality, Profitability, Growth, Stability, Balance Sheet, Valuation, Catalyst & Flow), SIC peer percentiles, and filing dates. Note that Quant omits restricted third-party consensus estimates.
4. **Valuation & Consensus Snapshot:** Trailing P/E vs. 5Y and 10Y median P/E, EV/EBITDA, FCF yield, dividend yield, and consensus FY1/FY2 EPS & forward P/E (when available).
5. **Financial Trajectory (10Y Annual + Recent Quarters):** Compact table of revenue, operating/net margins, diluted EPS, free cash flow, ROIC/ROE, and share-count trend from split-restated SEC filings, plus balance-sheet leverage/liquidity highlights.
6. **Business Mix, Ownership & Catalysts:** Key operating/geographic revenue segments, Form 4 insider open-market activity (30d/90d), Schedule 13D/13G >5% beneficial owners, highlights from the latest 8-K/6-K earnings release, and recent editorial/SEC filing notes.
7. **Canonical Links & Impersonal Disclosure:** Link to the canonical Valuation Street equity/sheet/quant/research pages returned by the tools and include a one-line Publisher's Exclusion notice stating this is impersonal informational research from primary SEC disclosures and EOD data — not personalized investment advice.
