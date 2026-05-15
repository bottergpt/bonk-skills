---
name: wtf
description: Pauses writes until the agent states symptom, root cause, and evidence (file:line). Use for /wtf, "what the hell", "what the fuck", "what's going on", "why is this", "explain this", "this makes no sense".
---

# /wtf — Explain the root cause first, then talk about anything else

Some phenomenon / error / behavior is incomprehensible to the user. You may be about to "just fix it and move on" — **forbidden**.

## Do this immediately (in order, no skipping)

1. **Freeze all write ops.** No edits, no commits, no fix scripts. Allowed: reads, searches, read-only commands.
2. **Restate the phenomenon**: one sentence — "I observe X; expected Y."
3. **Dig for the root cause** — not the symptom. Layer by layer:
   - Which file, which line triggers the error? (paste line numbers)
   - Why did execution enter that branch?
   - What input/state triggered it, and where did that come from?
   - Why did upstream produce that input/state?
   - **Until you can say "if X had been Y, this phenomenon wouldn't exist."**
4. **Write it out** for the user (≤ 5 lines), two sections:
   - **Symptom**: what the user sees
   - **Root cause**: the actual broken step, where and why
5. Once the user confirms the root cause, **then** discuss the fix.

## Hard bans

- ❌ "Let me try changing this and see if it's the issue" — no guess-and-patch.
- ❌ Treating "restart / clear cache / reinstall fixed it" as root cause — that's bypass, not understanding.
- ❌ Treating the topmost stack frame as the root cause — usually it isn't, look upstream.
- ❌ "Maybe X, or maybe Y" — rule one out with evidence; no parallel ambiguity.
- ❌ Discussing fixes before root cause is found.

## Red-flag thoughts

| About to say | Reality |
|--------------|---------|
| "Probably the cache" | You're guessing. Verify first. |
| "Probably async-related" | Guessing. Read the code to confirm. |
| "Might be related to X" | "Might" not accepted. Confirm or rule out. |

## Output format

```
Symptom: <one line>
Root cause: <specific code/data/state step, with file:line>
Evidence: <how you know — what code you read / command you ran / value you saw>
Proposed fix (await user OK): <one sentence, don't act yet>
```
