---
name: screen-ideas
description: Screen 5,144+ US and international equities across 80 Street Sheets metrics and 29 curated presets (including Quant presets), returning a ranked table with screen medians, a clickable Valuation Street screener URL, and compact deep-dive snapshots on the top matches.
---

# Screen Ideas

Run an institutional equity screen matching the user's preset or natural-language criteria across **5,144+ US & international equities**, **80 metrics**, and **29 curated presets**. If no criteria were supplied, ask whether they prefer a curated preset (such as `cheap-profitable`, `quant-quality-value`, `quality-multiple-dislocations`, `cash-backed-shareholder-yield`, `buyback-dry-powder`, `quality-compounders`, `historically-cheap`, `cash-cannibals`, or `fortress-balance`) or custom filters.

## Tool Sequence

1. **Verify keys/presets when needed:** If the user asks for custom criteria, sectors, or metrics whose exact key is uncertain, call `screen_street_sheets(list_metrics: true)` first to inspect all **80 metrics**, **29 presets**, **8 view templates**, size bands, buyback tiers, universes, and SEC SIC sector slugs.
2. **Run the screen:** Call `screen_street_sheets` with the matching `preset`, `universe` (`all`, `sp500`, `ndx`, `dji`), `sector`, `size` (`mega`, `large`, `mid`, `small`, `micro`), `has_research`, `buyback_tier`, `filters`, `view` (`overview`, `valuation`, `quality`, `growth`, `capital`, `balance`, `smartmoney`, `technicals`), `sort_by`, `sort_dir`, and `limit` (default 15 to 20).
   - **Unit check before calling:** USD scale metrics (`mcap`, `ev`, `adv20`) are filtered in **billions** (e.g., `min: 10` for USD 10B), and percentage metrics are plain numbers (e.g., `min: 15` for 15 percent).
3. **Deep-dive the top 2 to 3 matches:** Call `get_street_sheet(symbol, years: 10, include_quarterly: false, include_ownership: true, include_estimates: true)` and `get_quant_scorecard(symbol)` for the top 2 to 3 results, plus `get_research_summary(symbol)` for any match flagged as having independent Valuation Street research.

## Output Structure

1. **Screen Definition & Link:** Restate the exact applied preset/filters, universe, total match count, `as_of` date, and the clickable `https://thevaluationstreet.com/sheets?...` URL returned by the tool.
2. **Ranked Results Table:** Show ticker, company name, sector, end-of-day price/market cap, and the key metrics for the selected view, along with screen medians/percentiles when returned.
3. **Top 2 to 3 Candidate Snapshots:** Concise bullet synthesis for the leading matches highlighting multi-year financial quality, 7-axis Quant composite score/archetype, valuation vs. 5Y/10Y median P/E, balance sheet, insider/13D activity, and dated Bear/Base/Bull valuation (if covered by independent research).
4. **Price Basis & Disclosure:** Note that all prices/multiples reflect **end-of-day closes** (no live/intraday quotes) and that screening outputs are impersonal informational research — not personalized investment recommendations.
