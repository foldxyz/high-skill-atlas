# Binance Morning Market Scan

**Category:** Onchain  
**Status:** Active

## What it is

A morning scalping scan that sets major-timeframe bias before naming any mover.

## Problem it solves

Chasing the fastest 24h gainer without context is how accounts bleed. The scan exists to correct yesterday before proposing today.

## How it thinks

- Recheck yesterday's picks first, with old price, new price and 24h change; cut reversals out loud.
- Set BTC major-timeframe bias and breadth before looking at movers.
- Keep only volume-confirmed movers whose short-timeframe direction agrees with the bias; check funding and open interest for chase warnings.
- The scan names candidates and warnings, never entry or stop levels; execution stays human.

## Lessons from failures

- A parabolic 24h gain is a warning, not an entry signal.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
