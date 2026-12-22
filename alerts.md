# Alerts

Every nort alert is opt-in. Nothing is sent to a chat, a channel or a URL until it subscribes, and every
subscription can be paused or removed at any time.

## What you can get

| Topic | When | Telegram | Discord / webhook | X |
|---|---|---|---|---|
| `verdicts` | A stock token's verdict moves between allow, caution and block | yes | yes | yes, when on |
| `launches` | A new Solana launch passes the rug checks: fully checked, score 70+, low risk, at least 30 minutes old, creator not selling. At most 2 per check and 12 a day. | yes | yes | yes, when on |
| `market` | The US market opens or closes (holidays and early closes included) | yes | yes | off by default |
| wallet watch | Something in your Solana wallet turns risky: a rug sign, liquidity pulled, the creator selling. Checked about every 30 minutes. | yes, `/watch` | no | no |

Passing the checks means none of the warning signs nort looks for showed up. It never means a token is safe.

## Telegram

In [@NortAICouncilbot](https://t.me/NortAICouncilbot):

- `/alerts` opens the settings. Tap a topic to turn it on, tap it again to turn it off.
- `/watch <wallet>` starts wallet watch. nort only reads the wallet. `/unwatch` stops it.
- Every alert has a **Turn these off** button.
- `/alerts off` (or `/stop`) turns everything off.

## Discord and webhooks

On [nortai.xyz/alerts](https://nortai.xyz/alerts), paste a Discord channel webhook (Server settings → Integrations →
Webhooks → New webhook → Copy URL) or any https URL, pick topics and subscribe. The page keeps the subscription in
your browser so you can turn it off there.

Over the API:

```bash
curl -L -X POST https://nortai.xyz/v1/alerts/webhooks -H 'content-type: application/json' \
  -d '{"url":"https://your.server/nort","topics":["verdicts","launches","market"]}'
# → 201 { "id": "wh_…", "secret": "whsec_…", "topics": [...], "enabled": true }

curl -X PATCH  https://nortai.xyz/v1/alerts/webhooks/<id> -H 'authorization: Bearer <secret>' -d '{"enabled":false}'
curl -X DELETE https://nortai.xyz/v1/alerts/webhooks/<id> -H 'authorization: Bearer <secret>'
curl -X POST   https://nortai.xyz/v1/alerts/webhooks/<id>/test -H 'authorization: Bearer <secret>'
```

- Discord URLs get a Discord message. Any other URL gets JSON (`schema: "nortai/alert@1"`, with `id`, `topic`,
  `title`, `text`, `url` and `data`).
- Each JSON delivery is signed: `x-nort-signature: t=<unix seconds>,v1=<hex HMAC-SHA256(secret, "<t>.<raw body>")>`.
  Check it, and reject old timestamps.
- Only public https URLs are accepted. Redirects aren't followed. A URL that fails 10 times in a row is paused; turn
  it back on with `{"enabled": true}`.
- No server to receive them? Poll `GET /v1/alerts/feed` (the last 50 alerts, newest first).
