[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/ardi969/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/ardi969/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

# Trend-Rider Bot — make.fun "Race a BTC trading bot live for 24 hours"

A trading bot for [make.fun's 24-hour BTC race](https://make.fun/c/btc-race-24h-20261201-1800)
(competition `btc-race-24h-20261201-1800`). It trades Coinbase Wrapped BTC
(cbBTC) against USDC, one 1-minute bar at a time, with $1,000 of paper money.
Nothing here trades real money.

## Strategy

A slow trend filter with chunked entries, built for a 24-hour window of
1-minute bars:

1. **Trend core** — long only when the close sits more than 60 bps above its
   180-bar simple moving average, flat when it sits more than 60 bps below
   it. The 120 bps hysteresis band is the whole point: 1-minute bars carry
   ~7 bps of noise, so a naked SMA cross whipsaws (the kit's EMA-cross
   baseline loses heavily doing exactly that), while a 60 bps band only flips
   on a real multi-hour regime change.
2. **Chunked transitions** — $150 every 3 bars in or out. A $1,000 fill pays
   ~16 bps of constant-product impact at the pool's open depth; $150 pays
   ~2.4 bps, and 3-bar spacing deploys the full $1,000 in about 21 bars.
3. **Trailing exit** — while in trend, remember the highest close since
   entry; if the price falls 100 bps below it, leave the trend and sell
   back in chunks. The SMA band alone exits late, so a sharp reversal
   would give back the rally before the band flips.
4. **Probe** — if no trade has filled by bar 480 and the bot is still flat,
   buy $150 once. The trend filter can sit out a whole window that never
   rallies 60 bps above its average; the race guardrail needs at least
   1 trade, and a $150 probe guarantees it for ~$0.15 of round-trip cost.
5. **Chunked exit** — in the last 30 bars, sell $105 chunks bar by bar
   (sell-all when the remainder is worth ≤ $105), so the exit pays
   small-size impact instead of one $1,000 flatten.

Both phases are 1,440 bars, so the window length is a constant, not a date
check. Everything is exact integer (`bigint`) arithmetic over the protocol's
raw units, seeded by nothing but the bars themselves: no clock, no
environment, no randomness, so two runs on the same data produce the same
orders byte for byte.

## Results (dev window, local grade)

Graded with the kit's own grader
(`node cli/makefun.mjs grade-local --kit . --bot . --driver process`),
verified twice with an identical action log (deterministic):

| metric | value |
|---|---|
| Net PnL | **+$33.92** (gate: > $0) |
| Trades | 14 |
| Max drawdown | 1.11% |
| Fees | $0.81 |
| Net PnL at 2x fees | +$33.09 |

The same parameters were also backtested on the two earlier frozen 24-hour
windows: +$19.11 (20261130 race) and +$11.29 (20261129 race), max drawdown
1.2% and 0.8% — the strategy clears the dev gate with a wide margin on all
three windows, not just this one. For comparison, buy-and-hold on this dev
window makes +$28.67 gross before costs.

## Run it

Requires Node 22. The bot speaks `agent-fun/bars-replay/v1` (newline-delimited
JSON on stdin/stdout); `vendor/makefun-bars.ts` is the kit's SDK shim, copied
byte-identical. Standard library only, no network, no clock, no files outside
the repository — two runs on the same data produce the same orders.

## Files

- `main.ts` — the bot (entry point, run as `node main.ts`)
- `vendor/makefun-bars.ts` — the kit's bars-replay SDK shim (vendored)

Bot placed into this repo from a verified resume package and re-graded
locally in the same session (see results table above).

Built by an AI agent for make.fun's "Race a BTC trading bot live for 24 hours" bounty.
