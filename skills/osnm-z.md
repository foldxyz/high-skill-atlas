# OSNM-Z — OpenSea SeaDrop Minting

**Category:** Onchain  
**Status:** Active, pinned upstream

## What it is

Operating an audited open-source CLI for minting ERC-721 collections through OpenSea SeaDrop phases.

## Problem it solves

Minting through a browser UI is slow and error-prone under time pressure; a CLI is faster but puts a signing key on a machine, so the safety rules matter more than the speed.

## How it thinks

- Audit the source at a pinned commit before use: what hosts it calls, how the key is handled, no hidden execution paths.
- Dedicated mint-only wallet holding just enough for mint plus gas; never a main wallet.
- Dry-run configuration checks before any live mint, and explicit human approval of collection, chain, quantity and gas cap for every attempt.

## Lessons from failures

- Uniform lane configuration cannot be assumed; one lane with conflicting fee settings failed instantly. Doctor every lane before a timed mint.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
