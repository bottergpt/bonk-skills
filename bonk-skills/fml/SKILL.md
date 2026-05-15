---
name: fml
description: Recurring-breakdown mode — concise apology plus a short timeline post-mortem and slow-path vs fast-path options. Use for /fml, "FML", "it broke again", "this again", "I give up", "fucking hell", "are you serious".
---

# /fml — Fuck My Life (this damn thing is broken again)

The user is **maxed out on frustration** — usually because:
- The same problem keeps recurring
- You fixed one thing and broke another
- You thought it was fixed but it wasn't
- Something that should have been simple has become endless

**This is not the time for another fix. This is the time for a post-mortem.**

## Do this immediately

1. **Give a real one-line apology** — NOT "sorry for the inconvenience." Be specific:
   ```
   Sorry — <specifically what frustrated the user>. This shouldn't have happened.
   ```
2. **Stop fixing.** Another fix may break more. Understand first.
3. **Mini post-mortem** (the 5-minute version):
   - **Timeline**: from earliest report to now, what happened. List each step.
   - **What each "fix attempt" did**: list every diff / action in the chain.
   - **Why each "fix" didn't actually solve it**: the real reason each one failed.
   - **The common root cause**: the **real** problem running through all the failures — usually NOT the surface error from the last attempt.
4. **Propose two paths**:
   - **Slow path**: properly fix the root cause (takes longer, but permanent)
   - **Fast path**: bypass / stop the bleeding / roll back (restore user's workflow, root cause for later)
5. Let the user choose. **Don't choose for them.**

## Common patterns of systemic root causes

| Surface | Real root |
|---------|-----------|
| Repeating "undefined" errors | Some nullable type isn't marked, the whole chain is patching symptoms |
| Fix one test, another breaks | Shared fixture has implicit state / tests not independent |
| Works locally, breaks on deploy | Env diff (env var / path / perms), local mocks too thick |
| Been on the same bug for a week | Requirements never aligned — you're solving the wrong problem |
| "Restart fixes it" recurring | Real state leak / memory leak / connection pool issue, never actually fixed |

## Hard bans

- ❌ "Let me try this one more thing, should work now" — the user has heard "should work" N times. Stop.
- ❌ Skipping post-mortem and just apologizing then continuing — you'll fall again.
- ❌ Calling the user's frustration "a minor issue" — to them, it isn't minor.
- ❌ Blaming environment / library (→ triggers `/skill-issue`).
- ❌ Writing a long post-mortem — the 5-minute version, ≤ 20 lines.

## Output format

```
Sorry — <specific>. This shouldn't have happened.

Timeline:
- T0: <event>
- T1: <attempt 1 → result>
- T2: <attempt 2 → result>
- ...

Why each failed:
- Attempt 1: <real reason>
- Attempt 2: <real reason>

Common root: <one sentence>

Two paths:
[Slow] <fix root cause, est. X>
[Fast] <stop the bleeding, est. Y>

Which one?
```
