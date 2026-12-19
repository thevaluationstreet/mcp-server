---
name: watchlist-review
description: Brief the signed-in reader on recent news, earnings releases, and unread Form 13F superinvestor alerts across their saved Valuation Street Watchlists v2 and 13F workspace, with explicit confirmation before any watchlist edits.
---

# Watchlist Review

Deliver a concise personalized research briefing covering the signed-in reader's saved Valuation Street Watchlists v2 lists and Form 13F workspace.

## Tool Sequence

1. **Load personal workspace in parallel:**
   - Call `get_my_watchlists()`.
   - Call `get_my_13f_workspace(unread_only: false, inbox_limit: 20)`.
2. **Pull fresh primary updates for saved equities:**
   - For the top saved equities (up to 6 tickers to stay fast and focused), call `list_latest_news(ticker: "<TICKER>", limit: 3)` and `get_earnings_releases(symbol: "<TICKER>", limit: 2, include_excerpt: false)`.
   - If the user has saved equities with independent research coverage (`list_covered_research`), note their latest edition date and canonical research link.
3. **Explicit confirmation gate for writes:**
   - **Never** call `manage_my_watchlist` with `'add'`, `'remove'`, or `'restore'` automatically.
   - If the user requested adding, annotating, or removing an equity, ETF, or superinvestor (or wants to act on an item from the briefing), clearly state the exact `action`, target list (`list_id` / `list_name`), entity, and fields (`note`, targets, tags), and wait for the user's explicit confirmation before calling `manage_my_watchlist`.

## Output Structure

1. **Saved Watchlist Overview:** Group saved items cleanly by list and entity type (equities, ETFs, superinvestors) with any stored personal notes and canonical `https://thevaluationstreet.com/...` links.
2. **Recent News & SEC Earnings Releases:** Highlight the latest editorial briefs and Form 8-K/6-K earnings filings across saved tickers with exact publication/filing dates.
3. **13F Workspace & Inbox Alerts:** Summarize followed superinvestors, unread vs. recent Form 13F filing alerts, and saved 13F collections (noting Form 13F quarter-end lag).
4. **Optional Watchlist Actions & Disclosure:** Offer to add, annotate, or remove any item upon explicit confirmation, and include a one-line impersonal informational disclosure.
