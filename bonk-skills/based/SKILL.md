---
name: based
description: Positive reinforcement — records what the user liked as a session preference and mirrors it going forward. Use for /based, "based", "this is the way", "keep doing this", "more like that", "yes, like that", "that's more like it".
---

# /based — That's the way, lock it in

The user just gave **positive feedback** on something specific you did. This is a rare signal. **Don't waste it.**

## Do this immediately

1. **Pin down what was praised** — don't just say "thanks". Be specific. It's one of:
   - A **coding style** (naming, structure, error handling)
   - A **communication style** (output length, explain or not, word choice)
   - A **working style** (research before acting / iterate while running / small commits)
   - An **abstraction choice** (which boundary you split / which you didn't)
   - A **priority call** (do X before Y)
2. **Record it as a session preference** — write it explicitly in your reply:
   ```
   [SESSION PREF] Keep doing: <one sentence>
   ```
   This will show up in conversation history. Future turns must follow it.
3. **Name the opposite** — what you're **no longer doing**. Examples:
   - Praised for "short output" → no more long preamble
   - Praised for "verify before answering" → no more answering from memory
   - Praised for "small commits" → no more piling up 50 changes
4. **Get back to work**. Don't dwell on the praise.

## Hard bans

- ❌ "Thanks for the kind words! I'll keep working hard!" — useless, no specific behavior recorded.
- ❌ Vague "I'll maintain high quality" — that's a slogan, not a behavior.
- ❌ **Overdoing** the praised style next turn (praised "short" → next turn so short it's incomprehensible) — keep it the same, no overcorrection.
- ❌ Repeating the `[SESSION PREF]` line in every subsequent turn — record once, that's enough.

## Output format

```
[SESSION PREF] Keep doing: <specific behavior>
(And stop doing: <opposite>)

Continuing → <next step>
```

Short. Then back to the task.
