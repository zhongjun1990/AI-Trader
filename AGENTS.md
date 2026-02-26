# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
AI-Trader is a Python-based autonomous AI trading benchmark platform. It runs LLM-powered agents that compete in simulated NASDAQ 100, SSE 50, and cryptocurrency trading. There is no test framework (no pytest/unittest) and no linter config.

### Services

| Service | Port | Start command (from repo root) |
|---------|------|-------------------------------|
| MCP Math | 8000 | `python3 agent_tools/tool_math.py` |
| MCP Search/News | 8001 | `python3 agent_tools/tool_alphavantage_news.py` |
| MCP Trade | 8002 | `python3 agent_tools/tool_trade.py` |
| MCP Price | 8003 | `python3 agent_tools/tool_get_price_local.py` |
| MCP Crypto Trade | 8005 | `python3 agent_tools/tool_crypto_trade.py` |
| All MCP (manager) | all above | `python3 agent_tools/start_mcp_services.py` (blocks; has interactive prompt for port conflicts) |
| Web Dashboard | 8888 | `cd docs && python3 -m http.server 8888` |

### Gotchas

- **MCP service manager is interactive**: `start_mcp_services.py` prompts for user input on port conflicts. When starting services non-interactively, launch each tool script individually as a background process instead.
- **Data format mismatch**: The repo's `data/merged.jsonl` currently contains `"Time Series (60min)"` (hourly) data, not `"Time Series (Daily)"`. The price tool's daily lookup (`get_price_local_daily`) looks for `"Time Series (Daily)"` key and will return empty results. Use hourly date format (`YYYY-MM-DD HH:MM:SS`) when querying prices.
- **Runtime env path**: The `.env` `RUNTIME_ENV_PATH` must be an absolute path (e.g., `/workspace/runtime_env.json`) for agent tools to find shared config across processes.
- **langchain-mcp-adapters API**: `MultiServerMCPClient` cannot be used as an async context manager (no `async with`). Use `client = MultiServerMCPClient(...)` then `tools = await client.get_tools()` instead.
- **Running the main trading agent** (`python main.py`) requires valid `OPENAI_API_KEY` and `OPENAI_API_BASE` in `.env` since it calls an LLM for agent reasoning. Without these, the MCP tools and web dashboard still work independently.
- **No automated tests or linter**: The project has no test suite and no lint configuration. Validation is done by running MCP services and checking tool responses.

### Standard commands
See the project `README.md` "Quick Start" section for full run instructions (data prep, MCP startup, trading agent, web UI).
