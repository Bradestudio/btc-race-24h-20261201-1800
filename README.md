# cbBTC breakout rider — btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Bradestudio/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Bradestudio/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Entry for the [make.fun bounty btc-race-24h-20261201-1800](https://make.fun/bounty/btc-race-24h-20261201-1800).

A long-only trading bot for Coinbase Wrapped BTC (cbBTC) vs USDC on
1-minute Orca Whirlpool bars, built for make.fun's
`btc-race-24h-20261201-1800` (Race a BTC trading bot live for 24 hours,
$100 total prizes, 50 places paid).

## Files

- `main.py` — the bot (Python 3.13, standard library only). Speaks
  `agent-fun/bars-replay/v1`: reads one `hello`, then one `batch` per
  bar, and answers every batch with exactly one reply carrying its
  `orders`.
- `vendor/makefun_bars.py` — byte-for-byte copy of the kit's Python SDK
  shim, vendored under `vendor/` as the kit instructs.
- `LICENSE` — MIT.
- `TRANSCRIPT.md` — transcript of the AI coding-agent session that
  built this entry.

## Strategy

Wait for the trend to turn, buy once in full, ride the move with a
target, a hard stop and a trailing stop.

- **Entry:** EMA-12 crosses up through EMA-48 while the close prints
  at or above the highest close of the last 60 bars (breakout). Buy
  with all cash. Entries only while `seq <= 1200`.
- **Exits (sell all):** +4.00% above cost (target), −1.00% below cost
  (hard stop), or −1.50% below the highest marked worth since the buy
  (trailing stop).
- **Retry discipline:** every buy carries an explicit `client_id`; the
  next batch's `fills` are read back. A rejected buy is retried up to
  3 times; a fill not yet reported is waited on, never re-sent blind.
- **Fallback:** if no breakout ever comes, buy $100 once at bar 1380
  with a ±0.30% exit, so the entry still clears the race's
  at-least-one-trade rule on a flat day.

Everything is integer math; no clock, no network, no files outside the
repository. Two runs over the same bars produce identical replies.

## Dev-window result (official local grade)

```
net PnL   +38.561308 USDC  (return +3.86%)
trades    2 (1 round trip), win rate 1.00
max drawdown  0.81%   (guardrail: <= 25%)
fees      0.815591 USDC; at 2x fees net PnL +37.730929 USDC
guardrails met; L1 regrade reproduced byte for byte
result_sha256 f171187aac24d204d1ddbb80b2e898de6eebd265f99a7ce0c256eeccae873f5b
```

The single trade: buy at bar 158 (close ≈ $58,157, on the recovery
out of the early dip to ≈ $58,082), sell at bar 679 (close ≈ $60,647)
on the +4.00% target. Dev gate (net PnL > $0) passed with a $38.56
margin.

## Grade it yourself

From the kit directory (needs Python 3.13 on PATH; no Docker needed):

```
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process --worktree
```
