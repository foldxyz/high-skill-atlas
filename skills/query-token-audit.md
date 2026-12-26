# Query Token Audit

**Category:** Security  
**Status:** Installed

## What it is

Querying token security data to detect honeypots, rug patterns and malicious contract functions before a trade.

## Problem it solves

Manual contract reading does not scale to every candidate a discovery sweep produces; a security API gives a fast first filter.

## How it thinks

- Use the audit as a first filter, not a verdict: dangerous ownership functions, tax behaviour and honeypot flags decide whether deeper manual checks are worth it.
- Cross-check with holder structure and deployer history from the token scan skill before any entry.

## Lessons from failures

- A clean automated score never overrides a deployer with a graveyard of dead tokens.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
