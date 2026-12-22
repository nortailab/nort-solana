<p align="center">
  <a href="https://solana.nortai.xyz"><img src="banner.jpg" alt="nort on Solana" width="100%"></a>
</p>

> This is nort's Solana app, at [solana.nortai.xyz](https://solana.nortai.xyz). For nort itself, see
> [nortailab/nort](https://github.com/nortailab/nort).

<p align="center">
  <a href="https://solana.nortai.xyz"><b>Website</b></a> ·
  <a href="https://solana.nortai.xyz/docs"><b>Docs</b></a> ·
  <a href="https://solana.nortai.xyz/docs/mcp"><b>MCP server</b></a> ·
  <a href="https://t.me/NortAICouncilbot"><b>Telegram bot</b></a> ·
  <a href="https://x.com/nortailab"><b>X</b></a>
</p>

A tokenized stock should track one real share. On Solana it often doesn't: tokens trade all weekend while the real
market is closed, and many sit in thin pools. An agent trading blind can't tell.

**nort is a council of agents that checks the token first.** It compares the price with the real stock, looks at the pool
and the market's hours, and answers **allow**, **caution** or **block**, with reasons. Every answer is a signed record
that anyone can re-check.

<p align="center">
  <a href="https://solana.nortai.xyz"><img src="home.jpg" alt="The nort home page: the council checking COINx on price, peg, liquidity and market hours" width="100%"></a>
</p>
<p align="center">
  <a href="https://solana.nortai.xyz/stocks"><img src="stocks.jpg" alt="Council verdicts for ten stock tokens" width="49%"></a>
  <a href="https://solana.nortai.xyz/check"><img src="check.jpg" alt="A rug check on Bonk, scored 87 out of 100" width="49%"></a>
</p>

## Plug in your agent

No key, no sign-up.

```bash
claude mcp add --transport http nortai https://nortai.xyz/mcp
```

Any other MCP client: point it at `https://nortai.xyz/mcp` (Streamable HTTP). Or call the REST API before a swap:

```bash
curl -L -X POST https://nortai.xyz/v1/council/check-trade \
  -H 'content-type: application/json' \
  -d '{"symbol":"NVDAx","side":"buy","amount_usd":10000}'
```

A real answer from 22 December 2026, shortened:

```json
{
  "action": "caution",
  "line": "Caution: NVDAx on Solana, buy $10k. Corporate action in progress.",
  "reasons": [
    { "source": "price", "tone": "clear", "text": "price fresh" },
    { "source": "peg", "tone": "clear", "text": "on peg (0.14%)" },
    { "source": "liquidity", "tone": "clear", "text": "$4.2M in pools, $7.1M traded in 24h" },
    { "source": "market", "tone": "caution", "text": "corporate action in progress" }
  ],
  "estimate": { "price_impact_pct": 0.05, "price_impact_source": "jupiter" },
  "run_id": "cr_ca5d2be500841602"
}
```

## What it does

| | | Try it |
|---|---|---|
| **Stock token council** | Four agents check any of the 100+ stock tokens on Solana and nort gives one verdict. | [/stocks](https://solana.nortai.xyz/stocks) · `run_stock_token_council` |
| **Trade guardrail** | Send a token, side and size. Get the price impact for that exact size, and allow, caution or block. | `check_trade` |
| **Rug check** | Any token on Solana, Base, Ethereum or BNB Chain, scored 0-100: mint and freeze authority, bundled launches, the creator's past launches, pullable liquidity, fake volume. | [/check](https://solana.nortai.xyz/check) · `check_token` |
| **Trenches** | New launches, each with a rug score, and a buy-then-sell quote before you ape. | [/trenches](https://solana.nortai.xyz/trenches) · `check_buy` |
| **Chat** | Ask in plain words: "is BONK safe?" | [/chat](https://solana.nortai.xyz/chat) · `ask_nortai` |
| **Watch agent** | Watches the tokens in your Solana wallet and flags new rug signs. | [/agent](https://solana.nortai.xyz/agent) |
| **Alerts** | Opt-in, on Telegram, Discord or your own webhook. | [/alerts](https://solana.nortai.xyz/alerts) · `/v1/alerts/feed` |

## How it works

```mermaid
flowchart LR
  A["Your agent<br/>MCP or REST"] --> C{{"nort council"}}
  D["CoinGecko<br/>prices, pools, trades"] --> C
  J["Jupiter<br/>quote for your size"] --> C
  C --> P["Price"] & G["Peg"] & L["Liquidity"] & M["Market hours"]
  P & G & L & M --> V["Verdict<br/>allow · caution · block"]
  V --> R["Signed, hash-linked record"]
  R --> S["Solana memo"]
  R --> X["Anyone can verify"]
```

| Agent | Asks |
|---|---|
| **Price** | Is the price fresh, and does it agree across chains? |
| **Peg** | How far is it from one real share? |
| **Liquidity** | Is the pool deep enough? |
| **Market** | Is the stock market open, halted, or in the middle of a split or dividend? |

**The verdict comes from fixed rules, not a language model.** The same inputs always give the same answer. AI is only
used for optional plain-words summaries, which are labelled and kept out of the findings.

**Every run leaves a record.** Each input, finding and verdict is hashed and linked to the one before, the run is signed
(EIP-712), and its head hash can be written to Solana. `verify_council_run` re-checks the hashes and the signature, then
re-runs the agents on the logged inputs.

## Check us yourself

nort's rules are open. [nort-verify](https://github.com/nortailab/nort-verify) re-checks any record on your own machine:
the hashes, the signature, the Solana memo, and the answer itself, by running the same rules again.

## More

| | |
|---|---|
| [How the council decides](council.md) | The agents, the trade rules and the signed record |
| [Rug check](rug-check.md) | Every warning sign nort looks for |
| [API](api.md) | The main REST calls and all the MCP tools |
| [Alerts](alerts.md) | Telegram, Discord and your own webhook |
| [Examples](https://github.com/nortailab/nort-examples) | Small agents that ask nort before a trade |

Something broken, or a verdict that looks wrong? [Open an issue](https://github.com/nortailab/nort-solana/issues). For a security
problem, send a direct message to [@nortailab](https://x.com/nortailab) instead.

## Good to know

- **Read-only, and not financial advice.** nort never holds funds or signs a trade for you. It flags risk; you decide.
- **A signature isn't truth.** It proves the record came from nort and wasn't changed, not that the source data was right.
- **"Low risk" isn't "safe".** It means nort found few or no warning signs, so read the reasons too.

---

<p align="center">Built with <a href="https://www.coingecko.com/en/api">CoinGecko</a> data. <a href="LICENSE">MIT licensed</a>.</p>
