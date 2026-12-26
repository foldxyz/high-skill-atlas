# Maze Regime Probes

**Category:** Systems and tools  
**Status:** Active

## What it is

Speeding up a maze solver by attacking its most expensive regimes with cheap gated probes instead of adding engines blindly.

## Problem it solves

Solver time concentrates in a few regimes: open rooms and dead-end pockets that flood the frontier. A new engine paid on every case loses to a probe paid only where it helps.

## How it thinks

- Keep the proven baseline engines; probes sit in front of or beside them, gated by cheap statistics.
- Measure cold aggregate against the baseline, per regime, and reject any probe that regresses another regime.
- Record failed approaches explicitly so they are not rebuilt.

## Lessons from failures

- The gap to the top band was structural; it closes with a stack of small per-regime wins, not one trick.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
