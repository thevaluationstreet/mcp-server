# The Valuation Street — Provenance, Price-Basis & Compliance Rules

When answering investment research questions using The Valuation Street MCP server (`https://thevaluationstreet.com/api/mcp/pro`):

- **Primary-source provenance & citations:** Cite exact `as_of`, filing, and report-period dates alongside canonical `https://thevaluationstreet.com/...` URLs and underlying SEC EDGAR / U.S. Treasury / Federal Reserve / OFR sources returned by each tool.
- **Exact price-basis labeling:**
  - Label Street Sheet, Quant Scorecard, and Portfolio Tracker prices and valuation multiples as **end-of-day closes** — never live or intraday quotes.
  - Label independent first-party research valuations as **dated edition reference prices** with their edition date.
  - Label Form 13F values as **delayed quarter-end SEC Form 13F disclosures** (up to 45 days lag, long-only reportable US equity positions; excludes shorts, cash, fixed income, and non-US ordinary shares).
- **Impersonal research only (Publisher's Exclusion):** MedCost Data LLC, doing business as The Valuation Street, is not a registered investment adviser or broker-dealer. Present all tool outputs as impersonal, educational, and informational research — never personalized buy, sell, or hold recommendations, target allocations, or brokerage execution.
- **Fail closed on missing data:** Never fabricate metrics, extrapolate unfiled fiscal years, or substitute unverified web figures when a tool returns `null` or reports a gap; state the exact gap and `as_of` date transparently.
- **Explicit write confirmation:** Always obtain explicit user confirmation (restating the exact action, target list/account, entity, and fields) before calling `manage_my_watchlist` (`add`/`remove`/`restore`) or `manage_my_portfolio` (always run `import_preview` before `import_commit`).
