# Situation MCP — Live AI & Tech News + Market Wire

Real-time AI, chips, robotics, and big-tech news feed from 16 primary labs and tech outlets with a strict zero-politics filter, paired with live extended-hours stock quotes for coding agents (**Claude Code**, **Codex**, **Cursor**, **Antigravity**, and any MCP client), built by **[Hyperdrive](https://hyperdrive.build/)**.

- **Web Desk:** [situationnews.com](https://situationnews.com/)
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
