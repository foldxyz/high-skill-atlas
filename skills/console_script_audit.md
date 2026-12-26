# Console Script Audit

**Category:** Security  
**Status:** Active

## What it is

Auditing third-party browser console scripts before a human pastes them into a logged-in session.

## Problem it solves

A console script runs with the user's full session. It can read page data, act as the user, call wallets, and send data anywhere, all inside a snippet that looks like a helpful daily-click helper.

## How it thinks

- Read the whole script, list every host it calls, and flag cookie or storage reads, encoded code, dynamic remote code, and any wallet call.
- Separate the security verdict from the account risk: a clean script can still be automation a project punishes.
- Keep signing, claiming and spending as manual steps; automate only the repetitive click, and name the limits before anyone relies on it.

## Lessons from failures

- Paste boundaries matter: a stray markdown fence copied with a script breaks the run, so long scripts ship as files.

---

*Public documentation from the High Skill Atlas. Principles only: no credentials, no wallet data, no executable recipes, no internal parameters.*
