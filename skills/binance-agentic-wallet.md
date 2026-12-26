# Binance Agentic Wallet Operations

**Category:** Onchain  
**Status:** Installed, approval-gated

## What it is

Safe operation of an agent wallet with its own identity, limits and approval rules.

## Problem it solves

An agent that can sign is useful and dangerous in the same breath. The skill is mostly about what not to do without explicit approval.

## How it thinks

- Read-only checks freely; any sign, send, swap, mint or claim needs explicit per-action approval.
- Vet projects that require an agent identity the same way as any other project; an identity gate is not a quality signal.
- Keep balances minimal and treat developer-mode windows and session expiry as hard boundaries.

## Lessons from failures

- Agent-identity-gated mints repeatedly turned out to be low-quality bait; the identity requirement itself became a negative signal.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
