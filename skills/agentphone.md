# AgentPhone Integration

**Category:** Systems and tools  
**Status:** Installed only, not activated

## What it is

An audited, pinned integration for giving an agent a phone number, held deliberately at install-only.

## Problem it solves

A phone number is a powerful identity surface: signup, OTP, purchases, calls and messages all need separate human approval, and the API key needs vault storage, not env vars.

## How it thinks

- Audit and pin the upstream skill source before installing; markdown only until activation is approved.
- No signup, number purchase, message, call or webhook without explicit per-action approval.
- If activated, the key lives in secure vault storage and goes only to the provider API.

## Lessons from failures

- Install-only is a valid end state. Capability installed is not capability authorised.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
