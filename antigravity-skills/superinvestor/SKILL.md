---
name: superinvestor
description: Analyze a tracked superinvestor's latest SEC Form 13F equity portfolio, quarter-over-quarter NEW, INCREASED, DECREASED, and EXITED moves, and Valuation Street fundamental and Quant context on the largest new buys.
---

# Superinvestor Form 13F Briefing

Produce an institutional Form 13F briefing for the superinvestor requested by the user. If no manager was provided, call `get_superinvestor_holdings(list_managers: true)` and present the tracked directory so the user can pick one.

## Tool Sequence

1. **Resolve manager slug:** If the slug is uncertain or only a manager/firm name was provided (for example, "Buffett", "Ackman", "Klarman"), call `get_superinvestor_holdings(list_managers: true)` first to confirm the exact canonical `slug`.
2. **Fetch full Form 13F portfolio & QoQ changes:** Call `get_superinvestor_holdings(slug: "<slug>", include_changes: true, limit: 100)` (pass `period: "YYYY-MM-DD"` only if the user requested a historical quarter-end).
3. **Fundamental cross-check on top moves:** Pick the top 2 to 3 `NEW` or largest `INCREASED` equity positions (by portfolio weight or dollar change) and call `get_street_sheet(symbol, years: 5, include_quarterly: false, include_ownership: true, include_estimates: true)` and `get_quant_scorecard(symbol)`, plus `get_research_summary(symbol)` if covered by `list_covered_research`.

## Output Structure

1. **Filing Header & Lag Notice:** Manager name, report quarter-end (`period`), SEC filing date, total reportable 13F equity value, total positions, concentration (top-5 and top-10 weight), and canonical `https://thevaluationstreet.com/superinvestors/...` URL. Explicitly note that Form 13F covers delayed quarter-end long reportable US equity holdings only (filed up to 45 days after quarter-end; excludes shorts, non-US ordinary shares, cash, and fixed income).
2. **Top Holdings Table:** Largest positions with ticker, company name, portfolio weight, reported shares, reported quarter-end value, and QoQ change.
3. **Biggest Quarter-over-Quarter Moves:** Separate highlights for `NEW` initiations, top `INCREASED` additions, major `DECREASED` trims, and full `EXITED` sales.
4. **Fundamental Context on Top New/Added Ideas:** Compact Valuation Street takeaways (EOD multiples vs. 5Y/10Y medians, 7-axis Quant scorecard, financial quality, and independent Bear/Base/Bull valuation if covered) with explicit price-basis labels and a brief impersonal research disclosure.
