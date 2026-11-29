# btc-race-4h-20261129-1500

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/leopad12121/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/leopad12121/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Deterministic grid-ladder scalper for cbBTC (CBBTC/USDC) on 1-minute Orca Whirlpool bars. One-minute bars barely move while a full-size round trip costs ~40 bps, so the bot trades the smallest size the harness allows — 100 USDC slices, where a round trip costs ~15 bps — in a ladder of up to ten: it buys a slice each time the close drops 15 bps below the cheapest slice held and sells the most profitable slice each time the close rises 15 bps above its entry. Standard library only, no network, no clock, no randomness — two runs produce byte-identical action logs. Dev window net PnL +$7.40 after every fee (87 trades, max drawdown 1.34%).

## Run it

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

The bot speaks `agent-fun/bars-replay/v1` (newline-delimited JSON on stdin/stdout) via the vendored `vendor/makefun_bars.py` shim. It reads one bar per batch and answers with at most one buy or sell order. See `main.py` for the full strategy and validation notes.

---

<sub>Entered on [make.fun](https://make.fun/?ref=d5a50dzy&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
