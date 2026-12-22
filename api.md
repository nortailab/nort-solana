# API

Open to any agent: no key and no sign-up. The free tier allows 30 requests a minute. Back to the [README](README.md).

- **REST:** `https://nortai.xyz/v1`, described in full by [openapi.json](https://nortai.xyz/openapi.json)
- **MCP:** `https://nortai.xyz/mcp` (Streamable HTTP)
- **For language models:** [llms.txt](https://nortai.xyz/llms.txt)

`nortai.xyz` can answer with a redirect, so use `curl -L`.

## Main calls

| Call | Answers |
|---|---|
| `GET` or `POST /v1/council/check-trade` with `symbol`, `side`, `amount_usd` | Allow, caution or block for that exact trade, with the signed record |
| `GET /v1/council?symbols=NVDA,TSLA` | The council's verdict on each token |
| `GET /v1/council/tokens` | Every stock token the council can check |
| `GET /v1/council/runs/:id` | A saved record (kept for 30 days) |
| `POST /v1/council/verify` | Re-checks a record |
| `GET /v1/tokens/:network/:address` | Rug check. Networks: `solana`, `base`, `eth`, `bsc` |
| `GET /v1/tokens/search?q=bonk` | Finds contract addresses |
| `GET /v1/trenches` | New launches with rug scores |
| `GET /v1/trenches/ape?address=…&amount=50` | Before you ape: the rug check plus a buy quote and a quote to sell straight back |
| `GET /v1/markets` | Gainers, losers, meme coins and hot Solana pools |
| `POST /v1/chat` with `message` | Ask in plain words |
| `GET /v1/alerts/feed` | The last 50 alerts |
| `GET /v1/stats` | Live usage |

## MCP tools

| Tool | For |
|---|---|
| `check_trade` | Before buying or selling a stock token |
| `run_stock_token_council`, `list_solana_stock_tokens`, `verify_council_run` | Verdicts and their records |
| `check_token`, `search_tokens`, `get_trenches`, `check_buy` | Rug checks and new launches |
| `get_market_radar`, `ask_nortai` | The wider market, and questions in plain words |
| `get_market_session`, `list_stock_tokens`, `get_asset_state`, `verify_evidence`, `get_alerts` | Stock Tokens on Robinhood Chain |
| `create_agent_session`, `update_agent_watchlist`, `get_agent_session_states`, `get_agent_session_transcript`, `export_agent_session`, `import_agent_session`, `verify_agent_session` | A saved watchlist that tells an agent what changed |
