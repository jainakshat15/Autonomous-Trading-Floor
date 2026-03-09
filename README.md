# Autonomous Trading Floor

Four autonomous trading agents, three local MCP servers (accounts, market, push), a researcher agent using optional external MCP (fetch, Brave Search, memory), Polygon API (or fallback prices), and a Gradio dashboard. **Fully implemented in this repo** — no parent repo required.

## Features

- **4 trading agents** – Warren (Patience), George (Bold), Ray (Systematic), Cathie (Crypto), each with a distinct strategy
- **3 local MCP servers** (stdio, started by the agents SDK):
  - **accounts_server** – balance, holdings, buy/sell, change strategy
  - **market_server** – share price lookup (Polygon or fallback)
  - **push_server** – push notifications (e.g. Pushover)
- **Researcher agent** – uses optional external MCP: `uvx mcp-server-fetch`, Brave Search, and libsql memory (requires Node/npx and optionally `BRAVE_API_KEY`)
- **Polygon API** – market data; if key is missing, demo uses random prices
- **Gradio dashboard** – per-trader view: portfolio value, chart, logs, holdings, transactions

## Setup

### 1. Prerequisites

- Python 3.10+
- [UV](https://docs.astral.sh/uv/)
- **Optional (for researcher web search and memory):** Node.js (for `npx`), `uvx` (from UV), and `BRAVE_API_KEY` for Brave Search

### 2. Install

```bash
cd trading-floor
uv sync
```

### 3. Environment

```bash
cp .env.example .env
```

Configure at least:

- `OPENAI_API_KEY` – required for traders

Optional:

- `POLYGON_API_KEY` – [Polygon.io](https://polygon.io); without it, share prices are random for demo
- `POLYGON_PLAN` – `free` (default), `paid`, or `realtime`
- `PUSHOVER_USER` / `PUSHOVER_TOKEN` – push notifications; if unset, push is skipped
- `BRAVE_API_KEY` – for researcher web search (with npx Brave Search MCP)
- `RUN_EVERY_N_MINUTES` – default 60
- `RUN_EVEN_WHEN_MARKET_IS_CLOSED` – default false
- `USE_MANY_MODELS` – if true, each trader uses a different model (DeepSeek, Gemini, Grok, etc.); requires the corresponding API keys

### 4. Reset accounts (optional)

Seed the four trader accounts with their strategies:

```bash
uv run python reset.py
```

### 5. Run the trading loop

Runs all four traders on a schedule (trade and rebalance rounds). MCP servers are started automatically by the agents SDK (stdio subprocesses).

```bash
uv run python trading_floor.py
```

### 6. Run the dashboard

Read-only UI over the same SQLite DB (accounts + logs). Run in another terminal:

```bash
uv run python app.py
```

## Project structure

```
trading-floor/
├── README.md
├── pyproject.toml
├── .env.example
├── app.py                 # Gradio dashboard
├── trading_floor.py       # Scheduler: run agents every N minutes
├── traders.py             # Trader agents + researcher tool, MCP wiring
├── accounts.py            # Account model and persistence
├── accounts_server.py     # MCP server: accounts
├── accounts_client.py     # MCP client for accounts (resources)
├── market.py              # Polygon / fallback prices, market open
├── market_server.py       # MCP server: market
├── push_server.py         # MCP server: push
├── database.py            # SQLite: accounts, logs, market cache
├── mcp_params.py          # MCP server commands (trader + researcher)
├── tracers.py             # Log tracer → database write_log
├── templates.py           # Prompts (researcher, trader, trade/rebalance)
├── util.py                # CSS/JS/colors for Gradio
├── reset.py               # Reset four accounts with strategies
├── accounts.db            # Created at first run (gitignored)
└── memory/                # Researcher libsql DBs per trader (gitignored)
```

## License

MIT
