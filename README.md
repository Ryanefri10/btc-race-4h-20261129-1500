[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Ryanefri10/btc-race-4h-20261129-1500/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Ryanefri10/btc-race-4h-20261129-1500/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

# Dip-buy core + satellite churn cbBTC bot — make.fun btc-race-4h-20261129-1500

A long-only bot that trades Coinbase Wrapped BTC (cbBTC) against USDC on
1-minute on-chain bars, starting with $1,000 of paper money. Competition:
"BTC scalp race on 1-minute bars: race a trading bot live for 4 hours",
$100 pot (1st $20, top 50 paid), entries open 2026-11-29 15:00 UTC
(22:00 WIB), deadline 2026-11-30 15:00 UTC (22:00 WIB 30 Nov), race
window 2026-11-30 15:15–19:15 UTC.

## Strategy

This is a 4-hour scalp race, so the bot must do two things at once:
make money on the dev window (the gate) and make at least 20 trades on
the 240-bar race window (the guardrail, with max drawdown ≤ 25%). The
dev window (2026-11-28 15:00 UTC to 2026-11-29 15:00 UTC) is choppy
and low-volatility — 1-minute returns have a ~5.7 bps standard
deviation, 30% of bars are flat, and the price grinds sideways near
$59,300 for ~1000 bars before dipping to ~$58,600 and recovering to
~$59,900. Measuring it showed two things: frequent scalping loses
(a full-size round trip costs ~20–44 bps in fees, slippage and pool
impact, while the typical 1-minute move is ~2.4 bps), and the only
reliably profitable move is the one big dip-and-recovery. So the bot
runs two layers:

- **Core (the money) — dip-buy, full size.** Buy all cash when the
  30-minute return first reaches −130 bps. Exit (sell everything) at
  +200 bps above the entry fill (take profit), −200 bps below it (stop
  loss), or after 480 bars held (~8h, stale cap). A thin-pool guard
  skips the entry when a full-size buy would pay more than 25 bps of
  price impact. On the dev window this fires once (buy the ~$58,600
  dip, sell near +200 bps) for about +$18.57 standalone.
- **Satellite churn (the trade count) — $105, paced.** A $105 satellite
  (just above the $100 minimum buy) cycles open one bar, close the
  next: while flat it buys $105 and sells it back; while a core
  position is held it sells a $105 slice of the position and buys it
  back, so churn works even if the core is held the whole race window.
  One cycle every 16 bars while seq < 240, then every 48 bars — the
  fast pace covers exactly the 240-bar race window (~29 trades there,
  well above the 20-trade bar) while the slower pace keeps the dev
  window's churn cost down. Each round trip costs ~$0.16, so churn
  costs ~$2.45 over a race window.

## Dev-window result (local grade, kit grader, process driver)

- Net PnL: **+$12.541170** after all fees (80 trades, maximum drawdown
  1.33%). Net PnL at 2x fees is still +$8.415357.
- The dev gate needs net PnL above $0, which this clears with margin.
- Guardrail proxy: 29 trades in the first 240 bars of the dev window
  (the race window is the same length), max drawdown 1.33% — both bars
  met with margin.
- Context on the same window: buy-and-hold +$6.39 (1 trade),
  the kit's momentum baseline and the plain breakout family lose money.
- The local grade runs the bot twice; the two action logs match byte
  for byte (see BUILD-RECORD.md).

## Files

- `main.ts` — the bot (TypeScript, Node 22 type stripping, standard
  library only, plus the vendored protocol shim).
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit's TypeScript
  protocol shim (`sdk/makefun-bars.ts`, sha256
  `9677370b0ab7e759c486a929afc95a11fb0fb32c7ec37053d3ebabd426aec5c8`).

## Determinism

All signal comparisons are exact integer cross-multiplications on bar
closes; the satellite is tracked as a signed sub-position and
reconciled against the harness's own account every batch. No wall
clock, no randomness, no network, no files outside the repository —
two runs on the same data produce the same orders (the local grader
runs the bot twice and requires matching action logs).

## License

GPL-3.0-only. See `LICENSE`.
