# Pairwise Champion Gate

**Category:** Systems and tools  
**Status:** Active

## What it is

A decision gate for replacing a live entry: the candidate must beat the champion pairwise, in both orders, on holdout, judged separately from its author.

## Problem it solves

When only the latest entry counts, resubmitting a weaker version destroys a stronger one irreversibly, and internal scores repeatedly failed to predict final judging.

## How it thinks

- The champion stands by default; the burden of proof is on the candidate, and a tie is not a reason to resubmit.
- Win in both presentation orders, because judge position bias is real and measured.
- The judge is separate from the author of the candidate.

## Lessons from failures

- Three upgrades with higher internal scores placed lower than the versions they replaced. That loss built this gate.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
