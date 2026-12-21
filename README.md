# PrognosX Remote MCP Server — Examples & 5-AI Benchmark Dataset
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-prognosx-grok-prognosx-mcp-examples-19c152ad/badge.svg)](https://www.tensorblock.co/mcp/servers/github-prognosx-grok-prognosx-mcp-examples-19c152ad)


Connect **Cline, Claude, ChatGPT, Cursor, Windsurf, VS Code**, or any MCP-compatible client to the free **[PrognosX Remote Streamable HTTP MCP Server](https://prognosx.com/en/mcp)** for live Polymarket sports market data, wallet calibration audits, and daily sports analytics alongside our open **5-AI Sports Prediction Benchmark** (**ChatGPT, Claude, DeepSeek, Grok, Gemini** + PrognosX consensus model).

- **Remote Endpoint:** `https://prognosx.com/mcp`
- **Transport:** Streamable HTTP (no local installation or Node/Python runtime required)
- **Authentication:** None required for read-only guest access (optional OAuth / Bearer token for higher tiers)
- **Rate Limits:** 60 requests/min per IP (6 requests/min for `check_wallet`)
- **Documentation:** [prognosx.com/en/mcp](https://prognosx.com/en/mcp)
- **5-AI Public Scoreboard:** [prognosx.com/en/ai-record](https://prognosx.com/en/ai-record)
- **Live Polymarket Sports Hub:** [prognosx.com/en/polymarket](https://prognosx.com/en/polymarket)
- **Glama Connector:** [glama.ai/mcp/connectors/com.prognosx/prognosx](https://glama.ai/mcp/connectors/com.prognosx/prognosx)

---

## Quick Start

### 1. Cline (One-Click / CLI)

See [`llms-install.md`](./llms-install.md) or run:

```bash
cline mcp add prognosx https://prognosx.com/mcp --transport streamableHttp --yes
```

Or add to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "prognosx": {
      "url": "https://prognosx.com/mcp",
      "transportType": "streamableHttp"
    }
  }
}
```

### 2. Cursor / Windsurf / VS Code

Add to your MCP config (`~/.cursor/mcp.json`, `.vscode/mcp.json`, or Windsurf MCP settings):

```json
{
  "mcpServers": {
    "prognosx": {
      "url": "https://prognosx.com/mcp"
    }
  }
}
```

### 3. Claude Code CLI

```bash
claude mcp add --transport http prognosx https://prognosx.com/mcp
```

### 4. Claude Desktop / Claude Web

Open **Settings → Connectors → Add custom connector** and enter:

```text
https://prognosx.com/mcp
```

### 5. Direct JSON-RPC `curl` Example (`initialize`)

```bash
curl -sS -X POST https://prognosx.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "initialize",
    "params": {
      "protocolVersion": "2025-03-26",
      "capabilities": {},
      "clientInfo": {"name": "curl-example", "version": "1.0.0"}
    }
  }'
```

---

## Available MCP Tools (11)

| Tool | Description |
| :--- | :--- |
| `check_wallet` | Audits any Polymarket `0x...` wallet: settled sports record, luck share, closing-line beat, and verdict |
| `big_money_radar` | Top 10 upcoming (24h) and live matches ranked by big-player volume |
| `big_bets_today` | Largest Polymarket sports fills over the last 24 hours |
| `find_match` | Search upcoming or live fixtures by team, fighter, or league name |
| `match_card` | Full match snapshot: current vs 24h prices, big-player volume, bet count, live score |
| `match_changes` | Price and big-money delta over a custom 15-minute to 24-hour window |
| `live_now` | In-play matches with score, period, live price, and pre-match vs in-play big money |
| `watchlist_brief` | Stateless brief for up to 5 teams (next/live fixture, 24h price move, big money) |
| `match_of_the_day` | Open daily featured fixture with the largest bet, side, stake, and price |
| `pick_of_the_day` | Daily open pick with its rolling 30-day public track record |
| `create_snapshot_link` | Saves a shareable public snapshot of a match over the last 15 min – 24 h |

---

## Open 5-AI Sports Prediction Benchmark Dataset (`dataset/`)

This repository also ships the verified **PrognosX 5-AI Sports Prediction Benchmark vs Polymarket (v1.0.0)** under `dataset/` (CC-BY-4.0), extracted directly from our live public ledger at [prognosx.com/en/ai-record](https://prognosx.com/en/ai-record):

- `dataset/prognosx_5ai_benchmark.csv` — 40 rows comparing **ChatGPT, Claude, DeepSeek, Grok, and Gemini** against pre-match Polymarket prices on Brier score and logLoss across **1,667 settled matches** (Football 1X2, Basketball, NBA, Hockey, NHL, Tennis, Esports).
- `dataset/prognosx_5ai_leaderboard.csv` — Head-to-head 5-AI Football Leaderboard on 133 identical settled matches (Dec 13–21, 2026).
- `dataset/prognosx_settled_picks_recent.csv` — 120 most recent settled AI analyst picks with odds and results.
- `dataset/prognosx_5ai_benchmark.json` — Complete structured JSON bundle.
- `dataset/prognosx_5ai_analysis.ipynb` — Ready-to-run Jupyter notebook reproducing all rankings and Brier-delta charts.
- `dataset/prognosx_5ai_benchmark_report.md` — Full empirical methodology report.

---

## Example Prompts

- *"Use `big_money_radar` to show the top 10 matches with the highest Polymarket big-player volume today."*
- *"Check Polymarket wallet `0x...` with `check_wallet` — is it beating the closing line?"*
- *"Give me a `watchlist_brief` for Arsenal, Lakers, and Real Madrid."*
- *"Use `match_changes` to see how prices moved over the last 2 hours."*

---

## Links

- **Website:** [prognosx.com/en](https://prognosx.com/en)
- **5-AI Sports Forecast Scoreboard:** [prognosx.com/en/ai-record](https://prognosx.com/en/ai-record)
- **Polymarket Sports Analytics:** [prognosx.com/en/polymarket](https://prognosx.com/en/polymarket)
- **MCP Documentation:** [prognosx.com/en/mcp](https://prognosx.com/en/mcp)
- **Python SDK:** [prognosx-grok/prognosx-sdk](https://github.com/prognosx-grok/prognosx-sdk)
- **52,429-Market Calibration Study:** [prognosx-grok/polymarket-sports-odds-accuracy](https://github.com/prognosx-grok/polymarket-sports-odds-accuracy)

*18+. PrognosX provides sports analytics and Polymarket market data for informational purposes only — not betting advice.*
