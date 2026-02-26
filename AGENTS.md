# AI-Trader Development Guide

## Cursor Cloud specific instructions

### Project Overview

AI-Trader is a Python-based autonomous AI trading benchmark platform. See `README.md` for full documentation. There is no build step, no linter configuration, no test framework, and no `pyproject.toml` — it is a pure Python project using `pip` and `requirements.txt`.

### Running the Application

**MCP Tool Servers** (must be started before the main agent):

```bash
# Start all 5 MCP services (long-running, use background or separate terminal):
python3 agent_tools/tool_math.py &        # Port 8000
python3 agent_tools/tool_alphavantage_news.py &  # Port 8001
python3 agent_tools/tool_trade.py &        # Port 8002
python3 agent_tools/tool_get_price_local.py &    # Port 8003
python3 agent_tools/tool_crypto_trade.py &  # Port 8005

# OR use the manager (interactive, not recommended for cloud agents):
# python3 agent_tools/start_mcp_services.py
```

> **Gotcha**: `start_mcp_services.py` has an interactive prompt on port conflicts. Start services individually in the background to avoid TTY blocking.

**Main Trading Agent** (requires API keys in `.env`):

```bash
python3 main.py                           # Uses configs/default_config.json
python3 main.py configs/astock_config.json # A-shares
python3 main.py configs/default_crypto_config.json # Crypto
```

**Web Dashboard**:

```bash
cd docs && python3 -m http.server 8888    # Visit http://localhost:8888
```

### Key Gotchas

- The `.env` file must exist (copy from `.env.example`). `RUNTIME_ENV_PATH` should be set to `./runtime_env.json` for local development.
- US stock data in `data/merged.jsonl` uses `Time Series (60min)` (hourly), not `Time Series (Daily)`. Date queries to the price tool for US stocks must use `YYYY-MM-DD HH:MM:SS` format.
- The `langchain-mcp-adapters` library (v0.2+) does NOT support `async with MultiServerMCPClient(...)`. Use `client = MultiServerMCPClient(...)` then `tools = await client.get_tools()` instead.
- Running `main.py` requires valid `OPENAI_API_KEY` and `OPENAI_API_BASE` for LLM inference. Without these, the agent cannot make trading decisions.
- There are no automated tests (`pytest`, `unittest`, etc.) in this codebase.
- There is no linter configuration. For ad-hoc linting use `python3 -m py_compile <file>` or install `flake8`/`ruff` separately.
- Additional Python packages not in `requirements.txt` but required at runtime: `python-dotenv`, `requests`, `numpy`, `pandas`.

### Service Ports (defaults from `.env.example`)

| Service | Port |
|---------|------|
| Math MCP | 8000 |
| Search/News MCP | 8001 |
| Trade MCP | 8002 |
| Price MCP | 8003 |
| Crypto Trade MCP | 8005 |
| Web Dashboard | 8888 |
