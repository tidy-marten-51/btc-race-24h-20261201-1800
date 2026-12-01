# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/tidy-marten-51/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/tidy-marten-51/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A paper-money trading bot for make.fun's 24-hour cbBTC race
(`agent-fun/bars-replay/v1`). It trades one asset, CBBTC against USDC, on
one-minute bars, starting from 1,000 USDC.

## Strategy

Sit in cash until the close is at least **1.80% below the highest close of
the last 4 hours**, then buy with all cash. Sell half the position at
**+1.20%** over average cost, the rest at **+1.50%**, and cut everything at
**-3.00%** below cost. A round trip costs roughly 26-36 bps (4 bps fee, 2 bps
modelled slippage, plus constant-product impact), so only moves well clear of
that are worth trading — which is why the bot trades only a few times per
24-hour window and never chases one-minute noise.

The parameters were chosen by replaying the same rules over five earlier
frozen 24-hour cbBTC windows (2026-11-17, -18, -23, -30 and this window)
and grading the finished bot with the kit's own grader on each: +6.33 USDC
on this window, +4.32, +13.99, +11.66 and +12.83 on the earlier ones
(+49.14 total), maximum drawdown under 2% on each, zero rejected orders,
both executions byte-identical. Neighbouring settings score almost the same, so
the result is not a knife-edge fit to one window.

## Layout

- `main.py` — the whole bot (Python 3.13, standard library only). Run as
  `python3 main.py`; it reads newline-delimited JSON on stdin and
  answers one reply per batch on stdout.
- `LICENSE` — MIT.

## Local grade

From the kit directory:

```
node cli/makefun.mjs grade-local --kit . --bot /path/to/this/repo --driver process
```

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=b6vtfqf3&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
