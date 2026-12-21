# Situation MCP — Live AI & Tech News + Market Wire

Real-time AI, chips, robotics, and big-tech news feed from 16 primary labs and tech outlets with a strict zero-politics filter, paired with live extended-hours stock quotes for coding agents (**Claude Code**, **Codex**, **Cursor**, **Antigravity**, and any MCP client), built by **[Hyperdrive](https://hyperdrive.build/)**.

- **Web Desk:** [situationnews.com](https://situationnews.com/) · [AI & Tech Change Digest](https://situationnews.com/digest) · [Live NVDA & Tech Stock Wire](https://situationnews.com/stocks/nvda) · [After-Hours Move Calculator](https://situationnews.com/tools/after-hours-move-calculator/) · [Situation vs Ground News](https://situationnews.com/compare/situation-vs-ground-news/)
- **Streamable HTTP MCP Endpoint:** `https://situationnews.com/mcp`
- **Official MCP Registry:** `build.hyperdrive/situation`
- **Agent Skill Guide:** [situationnews.com/SKILL.md](https://situationnews.com/SKILL.md)
- **Zero-Install Terminal Brief:** `curl -sS https://situationnews.com/brief`

## Quick Connect (Zero Install)

### Claude Code
```bash
claude mcp add --transport http situation https://situationnews.com/mcp
```

### Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.situation]
url = "https://situationnews.com/mcp"
```

### Cursor / MCP JSON Config
```json
{
  "mcpServers": {
    "situation": {
      "url": "https://situationnews.com/mcp"
    }
  }
}
```

### Zero-Install CLI & Local Stdio Bridge
```bash
curl -fsSL https://situationnews.com/cli.mjs | node - --mcp
```

## Available Tools

| Tool | Description |
|---|---|
| `get_situation_feed` | Latest AI & tech stories from 16 primary labs and outlets (zero-politics filter, filterable by `brand` and `day_group`). |
| `get_live_wire` | Real-time chronological AI & Tech Live Wire with Pacific timestamps, top 4 summary bullets, and top mover. |
| `search_news` | Search today's live AI & tech stories by keyword, company, model name, or stock ticker. |
| `get_tech_stocks` | Regular and extended-hours quotes for the 12 core AI/tech tickers (`NVDA`, `TSLA`, `AAPL`, `MSFT`, `GOOGL`, `META`, `AMZN`, `AMD`, `TSM`, `PLTR`, `NET`, `F`) or custom symbols. |
| `get_stock_quote` | Live stock quote with extended-hours price, Day/52W range, key stats, and chart sparkline. |
| `search_stocks` | Search public stocks and ETFs by ticker symbol or company name. |
| `get_change_digest` | Source-linked Markdown briefing of what materially changed in AI, chips, big tech, or robotics over 1–72 hours. |

## More from Hyperdrive (Local-First Tools, CLI & MCP)

[![7-Day Free Mac DMG Early Access · Ends Dec 27](https://img.shields.io/badge/Free%20Mac%20DMG%20Early%20Access-Ends%20Dec%2027%20PST-059669?style=flat)](https://hyperdrive.build/free-today) [![Homebrew Tap · 7 Mac Casks](https://img.shields.io/badge/Homebrew%20Tap-7%20Apple%20Silicon%20Casks-111111?style=flat&logo=homebrew&logoColor=white)](https://github.com/hyperdrive-build/homebrew-tap) [![Official MCP Registry · 39 Servers](https://img.shields.io/badge/Official%20MCP%20Registry-39%20Live%20Servers-0f766e?style=flat)](https://registry.modelcontextprotocol.io/v0/servers?search=hyperdrive-build) [![skills.sh · 46 Agent Skills](https://img.shields.io/badge/skills.sh-46%20Agent%20Skills-1d4ed8?style=flat)](https://github.com/hyperdrive-build/.github#agent-skills-skillssh--46-installable-skills)

- **[App Store Keyword Popularity & 100-Char Packer](https://appstoreradar.com/tools/keyword-packer/)** — Free zero-login browser tool backed by 8,171 official US Apple Search Ads popularity scores (`appstoreradar.com`).
- **7-Day Free Mac DMG Early Access (Ends Sun Dec 27, 2026 · 23:59 PST):** Try **[Statements](https://statementspdf.com/)** (local bank PDF-to-QBO/Excel), **[Lightspeak](https://lightspeak.dev/)** (offline Apple Silicon MLX dictation), **[ClearTake](https://cleartakevideo.com/)** (auto-zoom Mac screen studio), **[Deckcut](https://deckcut.com/)**, and **[Roomier](https://useroomier.com/)** via `brew tap hyperdrive-build/tap` or **[hyperdrive.build/free-today](https://hyperdrive.build/free-today)**.
- **46 Agent Skills (`skills.sh`):** `npx skills add hyperdrive-build/.github` — install any Hyperdrive skill into Claude Code, Codex, or Cursor in one command.
- **39 Official Streamable HTTP MCP Servers & 31 Free Browser Tools:** Browse the full zero-auth catalog at [`github.com/hyperdrive-build`](https://github.com/hyperdrive-build).
