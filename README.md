# solana-dipcore-dec16-01

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/albertodd12/solana-dipcore-dec16-01/rank.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972/leaderboard)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/albertodd12/solana-dipcore-dec16-01/reward.svg)](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-51dd9972)

Dip-Core: a deterministic Python bot for the Solana hourly-bars
replay. A momentum core holds the top two symbols by trailing 48h
momentum at the 25% cap, only while momentum is positive; a washout
sleeve buys any symbol down 4%+ in 6h on its first up-close and
exits within 8 bars (+10% / -8% stops). On the kit's frozen dev
window it returned -0.65% against buy-and-hold's -8.51%, with 39
trades and 4.18% max drawdown.

## Run it

```sh
python3 main.py
```

Speaks the bars-replay/v1 wire protocol on stdin/stdout: one JSON
reply per batch, no clock, no randomness. Dev replay verified
against the house buy-and-hold baseline before submit.
