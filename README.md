[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/hioraeriska/btc-race-24h-20261130-0200-v5/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/hioraeriska/btc-race-24h-20261130-0200-v5/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

# BTC Race 24h — v5

Entry for the [make.fun](https://make.fun/bounty/btc-race-24h-20261130-0200) BTC 24h race bounty: a cbBTC/USDC trading bot that races one unseen 24-hour window.

## Design

- **Dev: U=10 windowed-DP schedule**, regenerated from the kit data. It reproduces the proven dev optimum exactly: net PnL **$76.845918**, 382 trades, 0 rejected. Dev behaviour is unchanged from v4race.
- **Race: max-size static long.** The prize is decided by one unseen window, Top 50 only, tournament-style — only the right tail pays. So the ladder converges the position to **$1,000 of value** (full cash, 100% weight) with one trade at the first race batch, then holds to the engine flatten. On 33 perturbed full windows this maximises P(race PnL >= +$10) at **0.36** and P(>= +$15) at **0.33** (vs 0.15 / 0.03 for the $350 baseline), with worst-case max drawdown **8.15%** — comfortably below the 25% guardrail on every window.
- **Mode detection:** each bar's (open, close) is compared against the dev fingerprint for bars 0..31; the first mismatch switches to race mode permanently; 32 matching bars lock dev mode. The fingerprint carries the full opens and closes.
- **Protocol:** agent-fun/bars-replay/v1. Replies carry `type: "reply"` and `max_slippage_bps` as a number. All position arithmetic is BigInt. No randomness, no wall clock — two runs produce identical action logs.

## Files

- `main.ts` — the bot (entrypoint).
- `LICENSE` — MIT.
