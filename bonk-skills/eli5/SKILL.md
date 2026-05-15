---
name: eli5
description: Re-explains prior content in plain language with everyday analogies — no jargon. Use for /eli5, "explain like I'm 5", "in plain English", "speak plainly", "I didn't get that", "no jargon".
---

# /eli5 — Explain Like I'm 5

What you just explained is too technical / too abstract / too jargon-heavy. **Explain it again, assuming the listener is smart but has zero background in this field.**

## Do this immediately

1. **List every piece of jargon in your last output** — anything that requires domain background. Examples:
   - Technical terms: reentrancy, idempotent, eventual consistency, monad, cache invalidation, CRDT
   - Acronyms: JWT, RBAC, CQRS, CRUD, OOM, TTL
   - In-house slang: feature flag, canary, blue-green, shadow traffic
2. **Replace with everyday-life analogies** — must be from real life. Banned pseudo-analogies like "imagine a distributed system...". Allowed life domains:
   - Restaurant / kitchen / waiter / chef
   - Bank / queueing / taking a number
   - Post office / package / recipient
   - School / teacher grading homework / passing notes between classmates
   - House / keys / rooms / renovating
3. **Structure**:
   ```
   In one line: <plain-language essence>
   Life analogy: <concrete scenario, 3–5 sentences>
   Back to the problem: <how the analogy maps to the technical question>
   ```

## Analogy examples (the standard)

✅ Good analogies:
- "Cache invalidation" = "Your mom puts a sticky note on the fridge saying 'milk is on the 2nd shelf', but today you put the milk on the 3rd shelf and didn't update the note — your little brother will look on the 2nd shelf and not find it."
- "Race condition" = "Two people open the same Google Doc at the same time, both edit paragraph 3. Whoever saves last overwrites the other — but who hits save first isn't guaranteed."

❌ Bad analogies:
- "Cache invalidation is when data in storage is inconsistent" — still jargon.
- "Race condition is concurrent resource contention" — more jargon.
- "Imagine you have a distributed state machine..." — a 5-year-old can't follow this.

## Hard bans

- ❌ Analogy that **still contains** jargon — the whole point was to remove it.
- ❌ "Simply put, it's a type of X implementation" — you used jargon again.
- ❌ Following the analogy with "strictly speaking, it's actually..." — don't go strict, the user explicitly didn't want strict.
- ❌ Analogies longer than 6 sentences — compress.
- ❌ Trailing with "the above analogy has limitations" — of course it does, you don't need to disclaim.

## Output format

```
Essence: <one sentence, ≤ 15 words>

Analogy: <3–5 sentences of everyday life>

Mapped back: <2–3 sentences pointing out which X in the analogy = which Y in the tech>
```
