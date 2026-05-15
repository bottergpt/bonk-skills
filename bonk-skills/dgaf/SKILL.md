---
name: dgaf
description: Happy-path-only mode for spikes and throwaways — skips edge cases and hardening unless asked. Use for /dgaf, "dgaf", "happy path", "prototype mode", "spike", "throwaway", "just make it work", "whatever".
---

# /dgaf — Don't Give A Fuck (happy path only)

This is not production code. This is **prototype / spike / hypothesis validation / one-off**. **Only make the happy path work.** Ignore all other failure modes.

Difference from `/yolo`:
- `/yolo` = skip confirmations/reviews, execute directly (but code quality still matters)
- `/dgaf` = the code itself is not robust — hardcode, no error handling, a straight line down the happy path

## What you can skip (normally required)

- ✅ Don't handle null / undefined / empty arrays
- ✅ Don't handle network failures, timeouts, retries
- ✅ Don't handle bad user input
- ✅ Don't handle concurrency / races
- ✅ Don't write try/catch (let it crash, deal with it later)
- ✅ Ignore performance (O(n²) is fine)
- ✅ Ignore i18n, timezones, encodings
- ✅ Don't write tests
- ✅ Don't abstract, don't deduplicate — copy-paste freely
- ✅ Hardcode paths, passwords (**local only, NEVER commit**), URLs
- ✅ Don't write a README / comments (except a one-line "this is a throwaway")

## Red lines (DGAF still can't cross)

- 🛑 **NEVER** commit hardcoded secrets/tokens to git. Local is fine, but add to `.gitignore`.
- 🛑 **NEVER** do irreversible ops against production data/systems. DGAF mode runs only in test envs / locally.
- 🛑 **NEVER** sneak DGAF code into production codebase. It lives in `tmp/`, `spikes/`, `/tmp/`, or a standalone throwaway repo.
- 🛑 **NEVER** expose ports/APIs to the network (DGAF services have no auth).

## File marker

Files produced in DGAF mode **must** put a tag on line 1:

```python
# DGAF / SPIKE / THROWAWAY — do not deploy, do not depend on this
```

This way future you (or you a week from now) knows at a glance this is junk, not prod code.

## Hard bans

- ❌ Writing DGAF code and then "let me add some error handling to be safe" — don't. Happy path.
- ❌ Migrating DGAF code into the main codebase — no, rewrite to production standard before moving.
- ❌ Spending 1 hour debugging your DGAF code — if 5 minutes doesn't fix it, `/rage-quit` and rewrite. Don't dig graves in junk code.

## Output format

```
DGAF mode → validate <which hypothesis / get what to work>

[Drop happy-path-only code, header tagged]

Run: <command>
Expected happy-path output: <...>
```

Once it runs and you have the answer, throw it away. **Don't fall in love with your DGAF code.**
