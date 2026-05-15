# pkv-cowork-plugins

Cowork plugins for **Pirate King Ventures** workflows.

## Plugins in this marketplace

### `tradingview-dossier`

Generate TradingView chart embeds for **Market: Entity Dossiers** in Notion. Writes widget HTML files to a GitHub Pages repo, commits & pushes, then inserts the resulting public URL as a Notion embed block.

Supported widgets on day 1:
- `symbol-overview` — the dossier header chart
- `advanced-chart` — analysis chart with indicators & interval control

Default theme: **light** (matches PKV's Kami-aesthetic deliverables).

---

## Installation

In Cowork (or Claude Code):

```bash
claude plugin marketplace add hungrybrownguy/pkv-cowork-plugins
claude plugin install tradingview-dossier@pkv-cowork-plugins
```

## Prerequisites

The `tradingview-dossier` plugin assumes:

1. **GitHub Pages repo exists & is cloned locally**: `~/dev/Notion-Trading` by default. If your clone lives elsewhere, set `NOTION_TRADING_REPO_PATH` in your shell env before invoking the skill.
2. **Push access to the repo**: either `gh auth login` complete, or an SSH key with push rights.
3. **Notion MCP connected in Cowork**: the skill calls Notion via the existing connector to insert embed blocks.
4. **GitHub Pages enabled** on the repo, serving from `main` branch root.

## Usage

Two ways to invoke:

**Slash command (explicit):**
```
/tradingview-dossier:add-chart GME advanced-chart
```

**Natural language (skill auto-fires):**
```
Add an advanced chart of $AAPL to the Apple dossier with RSI and 50 MA
```

The skill outputs a plan first and waits for confirmation before pushing or modifying Notion.

## File layout produced

Files are written to `tickers/{ticker-lower}-{widget}.html` in the GitHub Pages repo:

- `tickers/gme-symbol-overview.html` → `https://hungrybrownguy.github.io/Notion-Trading/tickers/gme-symbol-overview.html`
- `tickers/gme-advanced.html` → `https://hungrybrownguy.github.io/Notion-Trading/tickers/gme-advanced.html`

The legacy root-level `symbol-overview.html` (hardcoded to GME) is preserved untouched.

## PKV conventions baked in

- Colons over em-dashes
- `&` over "and"
- Digits over spelled numbers
- Light theme as default
- Dash lists, not bullets
- Plan-review approval gate before any file write or push
