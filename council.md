# Council, guardrail and proof

How nort judges a stock token, checks a trade and records the answer. Back to the [README](README.md).

## The stock token council

| Agent | Reads | Checks |
|---|---|---|
| Price | CoinGecko on-chain token prices and last trade | Price age; per-share gap between chains |
| Peg | Token price vs nortAI's signed real-stock price | Gap to one share, softened when the stock market is closed |
| Liquidity | Pool reserves and 24h volume (CoinGecko on-chain) | Thin pools or low volume |
| Market | nortAI session clocks, halts, corporate actions | Whether the market is open, halted or mid split/dividend |
| nortAI (super agent) | All findings | One plain verdict per token, plus an optional AI summary |

The agents are [fixed rules](https://github.com/nortailab/nort-verify), so the same inputs always give the same finding. The council covers **Solana (xStocks)** by default, and **Robinhood Chain** when asked (`venues=solana,robinhood_chain`). The token list comes live from CoinGecko, so new listings show up without a code change.

- `GET /v1/council?symbols=NVDA,TSLA&venues=solana&summary=false&fresh=true`
- `GET /v1/council/tokens` (every stock token on Solana), `GET /v1/council/status`, `GET /v1/council/latest`, `GET /v1/council/runs/:id`
- MCP tools: `run_stock_token_council`, `list_solana_stock_tokens`

## Pre-trade guardrail

```bash
curl -L -X POST https://nortai.xyz/v1/council/check-trade \
  -H 'content-type: application/json' \
  -d '{"symbol":"MRVLx","side":"buy","amount_usd":10000}'
# → { "action": "block", "line": "Block: …", "reasons": [...], "estimate": { "price_impact_pct": 86.19, "price_impact_source": "jupiter" | "pool_estimate", ... }, ... }
```

The guardrail runs the council for that one token, then applies fixed rules (`trade-gate@1.1.0`):

- **Price impact** from Jupiter's quote for the exact size (buys: USDC in; sells: USDC out). Caution at 1%, block at 3%. If Jupiter can't be reached, it falls back to an estimate from pool depth and says so.
- **Size against volume:** caution when the trade is 25% or more of the token's 24h volume.
- **The council's verdict:** a token that fails checks is blocked.

The check is logged as a `trade_check` entry in the run's record, with the intent and the quote, so `verify` can recompute it. Also `GET /v1/council/check-trade?symbol=…&side=…&amount_usd=…` and the MCP tool `check_trade`.

## Proof: signed, chained, anchored

- Each run is a chain of entries (`run_header`, inputs, each agent's findings, verdicts, trade checks), each hashed with keccak256 over canonical JSON and linked to the one before. Each run also links to the previous run.
- The head hash is signed with EIP-712 (`CouncilAttestation`) by nort's key, `0xef8fd175165ec752d6EC524D6d2606bf814F7Db7`.
- The head hash is written to Solana in one Memo transaction per run: `nortai:council:v1 run=<id> head=<head_hash>`.
- `POST /v1/council/verify` (MCP: `verify_council_run`) runs 13 checks: payload and entry hashes, chain links, head hash, that findings, decisions, summary and header match the record, recomputed findings and decisions, the trade check against the record and recomputed, and the signature. If the run was anchored, it also reads the memo back from Solana.

A signature proves the record came from nortAI's key and hasn't changed. It does not prove the data was right; re-running the agents shows the verdict follows from the logged inputs.
