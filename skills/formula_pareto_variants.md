# Formula Pareto Variants

**Category:** Systems and tools  
**Status:** Active

## What it is

Exploring formula-entry variants as a Pareto set per case class, mutated from losing evidence, instead of one average champion.

## Problem it solves

A single champion optimised on average hides per-class weaknesses. Keeping the best variant per class preserves strengths mutation would otherwise average away.

## How it thinks

- Start from the proven locked architecture with one free variable; variants do not restart from zero.
- Mutate reflectively from the specific cases a variant loses, and keep non-dominated variants per class.
- This skill supplies candidates; the pairwise champion gate decides replacement.

## Lessons from failures

- Internal scores do not translate to final judging, so exploration breadth must be paired with a hard replacement gate.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
