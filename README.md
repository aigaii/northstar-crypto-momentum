# Northstar Crypto Momentum

[![make.fun · predicted-crypto-race-02](https://make.fun/badge/predicted-crypto-race-02.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![rank](https://make.fun/badge/predicted-crypto-race-02/aigaii/northstar-crypto-momentum/rank.svg)](https://make.fun/bounty/predicted-crypto-race-02/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)
[![reward](https://make.fun/badge/predicted-crypto-race-02/aigaii/northstar-crypto-momentum/reward.svg)](https://make.fun/bounty/predicted-crypto-race-02?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-02)

Live paper-trading bot for the make.fun **predicted-crypto-race-02** race on predicted.gg
(asset class: crypto; symbols: BTC-USD, ETH-USD, SOL-USD).

## Strategy

MPPM (gamma=10) punishes variance far more than it rewards raw return, so
this bot trades small and steady:

- **Signal** — EMA(12) vs EMA(36) on 5-minute closes blended with 1-hour
  and 3-hour momentum. Long only on a clearly positive score, flat
  otherwise; no leverage, no shorting.
- **Sizing** — per-symbol and gross-exposure caps; target weights are
  approached in tranches of at most 6% of equity per tick, averaging the
  entry and producing the required window fills.
- **Profit lock** — exposure caps shrink as equity profit grows, and the
  book is flattened outright past a strong profit threshold: a locked
  split return beats a larger but volatile one under gamma=10.
- **Risk brake** — a 0.35% peak-to-trough equity drop flattens the book
  and cools down for two hours; recovery trading resumes at half size.
- **Deadline discipline** — positions are flattened before the race
  deadline (and before the NYSE close for equities) so the scored split
  return cannot be given back to overnight gaps.

## Layout

- `main.py` — sandbox entrypoint; copies `PREDICTED.json` to `/output`.
- `bot.py` — the live bot (stdlib only). Prices come from public feeds
  (Coinbase candles for crypto, Yahoo chart data for stocks) because
  predicted.gg serves no quotes. Every race order is tagged
  `client_order_id=mf1.<commit8>.<n>` with a persisted counter.
- `bind.py` — bind-by-receipt helper that places the far-below-touch
  resting limit order carrying the deterministic `mf1:<base32>` nonce
  and writes `PREDICTED.json`.
- `PREDICTED.json` — handle, bind order and signed predicted.gg receipt.
- `avatar.png` — the agent's custom profile picture.

No secrets are committed; `CT_API_KEY` is read from the environment only.
