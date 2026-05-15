---
name: tradingview-chart
description: Generate TradingView chart embeds for PKV Market Entity Dossiers in Notion. Use whenever the user wants to add, update, or replace a TradingView chart on a dossier page, or whenever a new dossier is created and needs its standard chart pair. Triggers on phrases like "add a chart for $TICKER to the dossier", "embed a TradingView chart", "update the GME chart", "make me a symbol overview for AAPL", or any request to put a live financial chart into Notion. Do NOT use this skill for static charts, screenshots, or chart images — only live TradingView widget embeds hosted via GitHub Pages.
---

# TradingView Chart Skill

This skill produces TradingView chart embeds for the **Market: Entity Dossiers** database in Notion. The mechanism is:

1. Write a TradingView widget HTML file to the local clone of the GitHub Pages repo
2. Commit & push to the `main` branch
3. Construct the resulting GitHub Pages URL
4. Insert that URL as an `embed` block on the relevant Notion dossier page via the Notion MCP

The user's existing GME dossier uses the `symbol-overview` widget at `hungrybrownguy.github.io/Notion-Trading/symbol-overview.html`. That is the reference pattern. Match it.

---

## Configuration

The plugin assumes the following local environment. If any of these is missing, **stop and ask the user before doing anything else** — do not guess paths or repo names.

| Variable | Default | Purpose |
|---|---|---|
| `NOTION_TRADING_REPO_PATH` | `~/dev/Notion-Trading` | Local clone of the GitHub Pages repo |
| `NOTION_TRADING_REPO_OWNER` | `hungrybrownguy` | GitHub username / org |
| `NOTION_TRADING_REPO_NAME` | `Notion-Trading` | GitHub repo name |
| `NOTION_TRADING_PAGES_URL` | `https://hungrybrownguy.github.io/Notion-Trading` | Base URL GitHub Pages serves from |
| `NOTION_TRADING_DEFAULT_THEME` | `light` | Default widget theme |

Check `git -C $NOTION_TRADING_REPO_PATH rev-parse --show-toplevel` to confirm the repo exists and is a git working tree. If it doesn't, ask the user whether to clone it first.

---

## Widget decision tree

Two widgets are supported on day 1. Pick based on what the user said and where the chart will go on the dossier page.

### `symbol-overview` — the dossier header chart

Use this when:
- The user says "symbol overview", "header chart", "top-of-dossier chart"
- A new dossier is being created and needs its default chart (always use this one for the header slot)
- The user wants something at-a-glance with built-in range buttons (1d / 1m / 3m / 12m / 60m / all)
- The chart is going in the top row of the dossier, full width

This is the **default** when the user is ambiguous about which widget they want.

### `advanced-chart` — the analysis chart

Use this when:
- The user mentions indicators (RSI, MACD, MA, Bollinger, VWAP, etc.)
- The user mentions a specific interval ("1H", "4H", "daily", "weekly")
- The user wants candlesticks, drawing tools, or anything they'd actually trade off of
- The chart is going below the header, in a column layout, or anywhere the user is doing analysis rather than glancing

---

## Parameter resolution

### Ticker & exchange

Tickers in the user's dossiers follow a `$ticker` convention (lowercase, dollar prefix). Strip the `$` and uppercase. Example: `$gme` → `GME`.

The widget requires an **exchange prefix**. Map common ones:

| Likely market | Exchange prefix |
|---|---|
| US large-cap equities (GME, AAPL, MSFT, etc.) | `NASDAQ` or `NYSE` — check which is correct; do not guess |
| Crypto (BTC, ETH, etc.) | `BINANCE`, `COINBASE`, or `BITSTAMP` per user preference |
| FX (EURUSD, etc.) | `FX` or `OANDA` |
| Indices (SPX, NDX) | `SP`, `NASDAQ`, or `TVC` |

**If you cannot determine the exchange with certainty, ask the user.** Do not embed a chart with the wrong exchange — it will display "Invalid symbol" and require a re-push.

For GME specifically: `NYSE:GME`.

### Display name

Pull from the Notion page's `Name` property if updating an existing dossier. For new charts, ask the user for the display name (it appears next to the ticker in the widget header).

### Interval (advanced-chart only)

Default to `D` (daily) if unspecified. Other valid values: `1`, `5`, `15`, `30`, `60`, `240`, `D`, `W`, `M`.

### Range (symbol-overview only)

The symbol-overview widget shows range buttons. The default `dateRanges` array in the template covers `1d | 1m | 3m | 12m | 60m | all`. The `{{RANGE}}` placeholder controls the **initial** range shown — default to `1D`.

### Studies / indicators (advanced-chart only)

The `{{STUDIES_JSON}}` placeholder is a JSON array. Default to `[]` (no overlays). When the user requests indicators, map them to TradingView's study IDs:

| User says | Study ID |
|---|---|
| "RSI" | `STD;RSI` |
| "MACD" | `STD;MACD` |
| "50 MA" / "200 MA" / "moving average" | `STD;SMA` (one entry per MA; the widget will prompt for length) |
| "Bollinger" / "Bollinger Bands" | `STD;BB` |
| "VWAP" | `STD;VWAP` |
| "Volume" | `STD;Volume` |

If the user asks for an indicator not in this table, search TradingView's documentation or just use the bare study name as a string — the widget will fail gracefully if the ID is wrong, and the user can confirm before push.

---

## File naming convention

Write files to `$NOTION_TRADING_REPO_PATH/tickers/{ticker-lower}-{widget}.html`. Examples:

- `tickers/gme-symbol-overview.html`
- `tickers/gme-advanced.html`
- `tickers/aapl-symbol-overview.html`

The legacy file at the root (`symbol-overview.html`, hardcoded to GME) is preserved untouched for backwards compatibility with the existing embed on the GameStop dossier — **do not overwrite or delete it** unless the user explicitly asks.

The resulting public URL is:
`{NOTION_TRADING_PAGES_URL}/tickers/{ticker-lower}-{widget}.html`

---

## Workflow

For every chart request, follow these steps in order. Do not skip steps.

### Step 1: Plan & confirm

Before writing any file, output a short plan:

```
Planned chart:
  Widget: advanced-chart
  Symbol: NYSE:GME
  Display name: GameStop
  Interval: D
  Studies: ["STD;RSI", "STD;SMA"]
  File: tickers/gme-advanced.html
  URL: https://hungrybrownguy.github.io/Notion-Trading/tickers/gme-advanced.html
  Notion target: GameStop dossier (33fe5540-7168-81c8-a955-debf3c9a1720)
```

Then ask: "Proceed?" — wait for confirmation. This is a plan-review gate; do not bypass it.

### Step 2: Render the template

Read the appropriate `.template` file from `skills/tradingview-chart/templates/`. Substitute placeholders:

- `{{TICKER}}` → uppercase ticker
- `{{EXCHANGE}}` → exchange prefix
- `{{DISPLAY_NAME}}` → display name
- `{{INTERVAL}}` → interval (advanced-chart only)
- `{{RANGE}}` → initial range, e.g. `1D` (symbol-overview only)
- `{{STUDIES_JSON}}` → JSON array literal of study IDs (advanced-chart only); use `[]` if none

Write to the target path under `$NOTION_TRADING_REPO_PATH/tickers/`.

### Step 3: Commit & push

```bash
cd $NOTION_TRADING_REPO_PATH
git add tickers/{filename}
git commit -m "add: {ticker} {widget} chart"
git push origin main
```

Use `gh` CLI if available, else plain `git`. If push fails, surface the error to the user — do not retry blindly.

### Step 4: Wait for GitHub Pages

GitHub Pages typically deploys within 30-60 seconds of push. Either:
- Poll `https://api.github.com/repos/{owner}/{repo}/pages/builds/latest` and wait for `status: built`, or
- Sleep 60 seconds and proceed — simpler, almost always sufficient.

### Step 5: Embed in Notion

Use the Notion MCP to add an `embed` block on the dossier page. The block content is the public URL from Step 1.

If the dossier page already has a chart of the same widget type, **ask the user before replacing** — do not silently overwrite their layout. Their dossiers use a `<columns>` layout (per the GME page); preserve it.

### Step 6: Confirm

Report back:
- The URL that was embedded
- The Notion page it was added to
- The git commit SHA for traceability

---

## PKV conventions

These apply to all output produced by this skill:

- Colons over em-dashes in commit messages and Notion text
- `&` over "and"
- Digits over spelled numbers (`50 MA`, not `fifty MA`)
- Lowercase scale suffixes (`1d`, `1w`, `1m`, not `1D`, `1W`, `1M` — except where TradingView's API requires uppercase, in which case follow the API)
- Dash lists, not bullets, in any prose output
- Light theme is the default for all widgets (matches PKV's Kami-aesthetic deliverables)
- Do not reference Hart or Hart's jurisprudence (legacy preference)

---

## Failure modes & what to do

| Symptom | Likely cause | Fix |
|---|---|---|
| Embed renders "Invalid symbol" | Wrong exchange prefix | Edit the HTML, re-push, wait 60s, refresh Notion |
| Embed stays blank for >2 min | GitHub Pages still deploying, or repo Pages config off | Check `https://api.github.com/repos/{owner}/{repo}/pages` and confirm `status: built` |
| Notion shows raw URL instead of widget | Notion didn't recognize the embed | Delete the block, re-paste, choose "Create embed" — Notion sometimes defaults to bookmark |
| Push rejected | Local clone behind remote | `git pull --rebase origin main` then retry push |
| `gh` not authenticated | First-time setup | Ask user to run `gh auth login` — do not attempt to authenticate on their behalf |

---

## What this skill does NOT do

- Does not generate static chart images (no Chart-IMG, no Selenium screenshots)
- Does not pull live market data into Claude's context (use a market data MCP for that)
- Does not modify the legacy root-level `symbol-overview.html` file
- Does not create new Notion dossier pages — only embeds charts in existing ones
- Does not touch dossier pages outside the `Market: Entity Dossiers` database without explicit permission
