---
name: macro-pulse
description: Deliver a concise primary-source U.S. macro rates and liquidity snapshot covering Treasury par and real TIPS yield curves, 2s10s and 3m10y spreads, inflation breakevens, NY Fed SOFR/EFFR/OBFR rates, and OFR financial stress.
---

# Macro Pulse

Produce a crisp, primary-source U.S. macro rates and financial-conditions briefing. Focus on yield curve, inflation breakevens, or funding stress when the user specifies an area.

## Tool Sequence

1. Call `get_macro_rates(include_curve: true, include_stress: true)`.

## Output Structure

1. **U.S. Treasury Yield Curve (Par & Real TIPS):** Present key maturities (3M, 2Y, 5Y, 10Y, 30Y nominal par yields plus 5Y and 10Y real TIPS yields) with exact observation dates returned by the tool.
2. **Curve Slopes & Inflation Breakevens:** Highlight 2s10s and 3m10y spreads (noting normal vs. flat/inverted posture) alongside 5Y and 10Y TIPS implied inflation breakevens.
3. **Money-Market & Liquidity Conditions:** Report NY Fed reference rates (`SOFR`, `EFFR`, `OBFR`), reserve balances / overnight reverse repo (ON RRP) liquidity metrics, and the OFR Financial Stress Index reading and regime.
4. **Provenance & Disclosure:** Note that all series are primary-source public-domain U.S. Treasury, Federal Reserve Bank of New York, and Office of Financial Research datasets, include explicit `as_of` dates and the canonical Valuation Street macro URL, and close with a one-line impersonal informational notice.
