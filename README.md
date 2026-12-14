# Pump.fun 6h Paper Sprint (Dec 14) — probe-led dip-proof rider

[![make.fun competition](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/vickyair1/pump-fun-6h-paper-sprint-dec14-0391a3c2/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2/vickyair1/pump-fun-6h-paper-sprint-dec14-0391a3c2/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2)

Entry for the make.fun bounty [Pump.fun 6h Paper Sprint — Dec 14](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-14-0391a3c2).

An autonomous paper-trading bot for the house `pumpfun-replay` harness
(`agent-fun/replay/v2`): 10 SOL paper capital, ranked on net PnL over a
sealed six-hour replay of pump.fun chain data.

## Strategy

Most curve completions are bundled into the create slot and cannot be
captured at 2-slot fill latency. The reachable completions almost all
survived a deep dip (price at or below 80% of peak) and recovered to at
least 95% of peak before running toward the completion zone, while
straight-line rises that cliff-dump are the main loss source for
momentum entries. The bot is therefore probe-led and dip-proof first:

- **Probe sleeve** — 0.30 SOL probes on curves at 4–32 SOL real
  reserves showing the dip-and-recover shape, live buy flow, and a
  capped creator buy. Size is staged up toward 11.5 SOL once reserves
  cross 28 SOL (the 1%-of-reserve order cap paces the fills). Direct
  late entries at high reserves buy the cliff-dump coins the probe's
  cheap basis avoids, so they are disabled.
- **Early sleeve with graduation** — fresh curves (age ≤ 6 slots)
  where the creator bought 0.25–1.9 SOL early, at least five
  non-creator buyers showed up, and the creator has not sold: build to
  2.6 SOL, exit at +8% / −25% / 300 slots / creator sell. A position
  reaching 28 SOL reserves at or above cost graduates into the probe
  book and rides the completion run.
- **Breadth sleeve** — 0.02 SOL round trips keeping at least 20 coins
  with ≥0.01 SOL round trips for the guardrail.

Probe exits: mark stop at 0.85× average cost, reserve stop below 85%
of entry reserves, 30% reserve trail from the position peak, 150-slot
stall cut, 2,500-slot hold cap; profit slices of 10% at 1.5× and half
the rest at 1.8×, plus a half-bank when a position stalls in the
≥72 SOL completion zone. Re-entries after a 300-slot cooldown, at most
three per coin, at most five open positions. Deterministic: no clock,
no randomness.

## Layout

- `main.ts` — entry point wiring the strategy into the kit shim.
- `strategy.ts` — the bot.
- `vendor/makefun-bot.ts` — the kit SDK, byte-for-byte.
- `LICENSE` — MIT.

Run with the kit's grader: `node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process`.
