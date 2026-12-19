---
name: buybacks-check
description: Audit SEC-verified share buyback quality to separate genuine FCF-funded share-count shrinkers from SBC-offset or debt-funded repurchases, including Item 703 execution prices and remaining board authorizations.
---

# Buybacks Check

Evaluate share buyback quality for the ticker, sector, or broad market screen requested by the user.

## Tool Sequence

- **If the user specified a single ticker:**
  1. Call `screen_buybacks(ticker: "<TICKER>", limit: 5)`.
  2. Call `get_street_sheet(symbol: "<TICKER>", years: 10, include_quarterly: false, include_ownership: true, include_estimates: false)` to inspect 10-year diluted share count, free cash flow, debt/leverage trajectory, and end-of-day valuation multiples.
  3. Call `list_latest_news(ticker: "<TICKER>", limit: 5)` for any recent buyback authorization or capital-allocation briefs.
- **If the user specified a sector or asked for a broad buyback screen (or provided no arguments):**
  1. Call `screen_buybacks(preset: "share_shrinkers", net_shrink_only: true, fcf_funded_only: true, limit: 20)` (adding `sector` if requested; or use `preset: "item703_active"`, `"fresh_announcements"`, `"fcf_backed"`, `"largest_authorizations"`, or `"largest_dollars"` when that better fits the user's request).
  2. Optionally call `get_street_sheet` on the top 2 matches for multi-year FCF and leverage context.

## Output Structure

1. **Buyback Quality Verdict:** Clearly classify each company using primary SEC disclosures — distinguishing genuine FCF-funded share shrinkers (`cannibal` / `active`) from companies where repurchases merely offset stock-based compensation (`sbc_offset`) or exceed Free Cash Flow (`leveraged`).
2. **Key SEC Metrics Table:** TTM cash buybacks, 1Y / 3Y / 5Y diluted share-count shrinkage, FCF coverage ratio, remaining board authorization, Item 703 average execution prices (where disclosed), and recent Form 8-K/6-K/SC TO-I repurchase announcements.
3. **Provenance & Disclosure:** Cite `as_of` dates, canonical `https://thevaluationstreet.com/markets/buybacks` and equity URLs, label any Street Sheet price/multiple as **end-of-day close**, and include an impersonal Publisher's Exclusion notice.
