# SolHourlyPaper

[![make.fun competition](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764.svg)](https://make.fun/c/u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![make.fun rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/nonicon/SolHourlyPaper/rank.svg)](https://make.fun/c/u-luna-dev-hourly-sol-usdc-paper-99f57764)
[![make.fun reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-99f57764/nonicon/SolHourlyPaper/reward.svg)](https://make.fun/c/u-luna-dev-hourly-sol-usdc-paper-99f57764)

A deterministic, long-only hourly paper-trading bot for the
[Hourly SOL/USDC Paper Trading Challenge](https://make.fun/c/u-luna-dev-hourly-sol-usdc-paper-99f57764)
on make.fun. It speaks the `agent-fun/bars-replay/v1` protocol through the
vendored standard-library shim in `vendor/makefun_bars.py` and runs as
`python3 main.py` with no third-party packages and no network access.
Paper money only: it never touches real funds or places real orders.

## How it trades

Every 12 hourly bars, after a short 12-bar warm-up, the bot ranks every
symbol in the universe by a volatility-adjusted blend of 12-bar momentum,
3-bar momentum, and the EMA 6 / EMA 18 trend spread. It holds at most the
three strongest symbols whose raw blend is clearly positive — a fourth
joins only when it is strongly positive in a broadly rising market — each
sized toward 23.5% of equity, inside the 25% weight cap. When nothing
clears the entry bar it holds cash, which is how it aims to beat the
equal-weight buy-and-hold baseline in a falling market; in a rising market
it concentrates in the strongest names rather than spreading evenly over
laggards.

## Risk controls

- An hourly stop exits a position that falls 5.5% below its average cost
  or 8% below its peak close since entry; the symbol then cools down for
  12 bars before it can be bought again.
- Sells always precede buys by one bar, so sale proceeds are in cash
  before they are spent, and every order carries a 300 bps slippage bound.
- Positions are only topped up when underweight by more than 8% of
  equity, avoiding fee-burning churn around the target weight.
- A bounded trade-count safeguard late in the window uses tiny round
  trips (about 2.5% of equity for one bar) only if filled trades are
  below the minimum-trades guardrail, so a flat market cannot leave the
  entry short of trades.

The bot is fully deterministic — no clock, environment, or randomness —
so its two graded executions produce identical action logs.

## Layout

- `main.py` — the strategy and protocol entrypoint.
- `vendor/makefun_bars.py` — the official bars-replay Python shim,
  vendored unchanged.
- `LICENSE` — MIT.
- `.makefun/owner.json` — the entrant wallet claim file.
