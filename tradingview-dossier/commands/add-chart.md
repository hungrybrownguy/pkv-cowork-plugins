---
description: Add a TradingView chart to a Market Entity Dossier
argument-hint: <ticker> [widget] [dossier-page-name-or-id]
---

Add a TradingView chart to the specified dossier in Notion.

**Arguments:**
- `<ticker>`: required, e.g. `GME` or `$gme`
- `[widget]`: optional, one of `symbol-overview` (default) or `advanced-chart`
- `[dossier-page-name-or-id]`: optional, name or page ID of the target dossier. If omitted, search the `Market: Entity Dossiers` database for a page whose `Ticker` property matches.

Follow the `tradingview-chart` skill's workflow exactly. Output the plan first and wait for user confirmation before pushing to GitHub or modifying Notion.

If any required parameter (exchange prefix, display name, intended indicators for advanced-chart) cannot be resolved with certainty, ask the user — do not guess.
