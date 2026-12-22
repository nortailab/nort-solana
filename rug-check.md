# Rug check and market radar

What nort looks at for any token, and what the market radar shows. Back to the [README](README.md).

## Rug check (any token)

Paste a contract address (or search a name) on the home page or the `/check` page and the council checks it, on **Solana, Base, Ethereum and BNB Chain**, from CoinGecko's on-chain data:

| Agent | Checks |
|---|---|
| Safety | Mint authority, freeze authority, honeypot flag, how much the creator holds and whether the creator's wallet sold in recent trades, top-10 holder share, holder count, socials, GeckoTerminal trust score. **Bundles:** wallets that bought in the launch block and how much of the supply they took. **Dev history** (Solana): the creator wallet's other launches and how many are dead now, and whether the wallet is brand new |
| Liquidity | Pool liquidity, liquidity against the token's value, still on a launchpad, and how much of the main pool's liquidity is locked or burned (unlocked liquidity on a new pool can be pulled) |
| Market | Pool age (most rugs happen in the first hours), sell pressure, a crash in the last hour. **Fake volume:** one wallet making most of the volume by buying and selling, wallets going back and forth, and trades CoinGecko marks as anomalous |
| Price | 24h move (context only) |

nortAI turns this into a **0-100 safety score** (low, some or high risk) with every reason and its points. A honeypot, or a creator who can both print and freeze, is always high risk; a token with almost no safety data can never score as low risk. The rules are fixed. A low-risk score only means none of the checked warning signs showed up.

The deeper checks read the main pool's last 300 trades, the launch pool's first trades (for tokens up to 3 days old), CoinGecko's pool lock figure and, for dev history, the creator's token accounts on the Solana RPC with one CoinGecko call to price them. Each says when it can't see enough instead of passing the token. The trenches feed and wallet scans skip dev history to save calls; a single check runs everything.

Watched tokens and recent checks are kept in the visitor's browser. On each visit the watched tokens are re-checked and flagged when their risk went up. A check opens on its own page and can be shared as a link: `/check?t=solana:<address>`.

- `GET /v1/tokens/:network/:address[?ai=false]`, `GET /v1/tokens/:address` (guesses the network), `GET /v1/tokens/search?q=bonk`, `GET /v1/tokens/rules`
- MCP tools: `check_token`, `search_tokens`, `get_market_radar`

## Market radar

Beyond stock tokens, the home page shows what moves across crypto, all from CoinGecko:

- **Top gainers and losers** among the top 1,000 coins, and the **largest meme coins** with 7-day sparklines. Press a coin for hourly candles.
- **Hot Solana pools** drawn as tanks: the level is the pool's liquidity, bubbles are buys, drops are sells, and the colour turns amber or red when 24h volume is 15× or 60× the pool. Press a pool for hourly candles with volume and its live trades.
- **nortAI's brief**: the price, liquidity and market agents each say what they see, and the super agent gives one overall mood. The brief is fixed rules, so the same data always gives the same brief.

Endpoints: `GET /v1/markets`, `GET /v1/markets/rules`, `GET /v1/markets/pools/:address/trades`, `GET /v1/markets/pools/:address/candles`, `GET /v1/markets/coins/:id/candles`.
