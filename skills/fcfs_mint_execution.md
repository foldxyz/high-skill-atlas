# FCFS Mint Execution

**Category:** Onchain  
**Status:** Active, battle-tested

## What it is

Planning and firing first-come-first-served NFT mints so every prepared lane actually reaches the opening second.

## Problem it solves

Free public phases can sell out in seconds. Most losses are self-inflicted: wrong phase selected, one lane misconfigured, a wallet on the wrong network, or a balance that covers expected gas but not the full gas limit.

## How it thinks

- Decide first whether a phase is truly a race, then verify collection, chain, phase times, price, limits and eligibility from the project or contract itself, never from a listing label alone.
- Re-verify remaining supply and phase timing in the same session before quoting odds or asking for funding; schedules move and earlier phases keep consuming supply.
- Preflight every lane before the opening: explicit phase, uniform configuration, target-chain RPC, and balance covering the full gas limit at the chosen fee.
- Watch a held spot on the contract and mint page directly, not on a status or announcement page.
- Report each lane from its own receipt, and label every speed figure as measured or estimated.

## Lessons from failures

- A public phase that looked relaxed from a snapshot sold out in seconds and every lane died on preparation errors, not on supply. That failure became the preflight checklist.
- A guaranteed spot was once lost because the watch read an application page while the mint ran elsewhere. Lesson: monitor the contract, not the status page.
- Never call a pace safe from a minted-count snapshot.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
