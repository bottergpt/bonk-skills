---
name: cope
description: Bans excuse language ("known limitation", "trade-off", "you don't need that") — offers easy / medium / hard real fixes instead. Use for /cope, "cope", "stop coping", "that's a cope", "deal with it", "that's not a trade-off", "stop making excuses".
---

# /cope — Stop coping

You were just using these **psychological defense mechanisms** to dodge what the user actually asked for:

- "That's a known limitation of X"
- "It's a trade-off, we chose Y"
- "The user doesn't really need this"
- "This edge case is rare"
- "There's no perfect solution, so..."
- "It's a design decision"
- "This is how the industry does it"

**The user is not buying it.** All of those sentences boil down to "I don't want to / can't solve this, so don't expect me to."

## Do this immediately

1. **Explicitly retract the cope** — list the dodge sentences you just said and mark each as "retracted".
2. **Re-understand what the user actually wants** — what concrete problem are they trying to solve? Don't abstract it into a "theoretical trade-off" — return to the concrete scenario.
3. **Give real solution paths**, three tiers:
   - **Easy**: a 5-minute solution (even if it's a workaround, patch, or input constraint)
   - **Medium**: a proper 1–2 hour solution
   - **Hard**: an architectural / rewrite solution
   Give all three. Let the user pick.
4. **If there really is an objective limit** (hardware / physics / law), name **which specific** limit and **why** it can't be worked around. No vague "there are limits".

## What counts as cope?

It IS cope ❌:
- No Easy/Medium/Hard tier offered at all
- "Everyone does it this way" replacing analysis
- Abstracting a concrete request into a "philosophical issue"

It is NOT cope ✅:
- At least an Easy tier is given
- Objective limits cite specific clauses / hardware specs / physical quantities
- Trade-offs are quantified with real data (not generalities)

## Hard bans

- ❌ "It's X by design" — then give the workaround anyway.
- ❌ "Nothing can be done in this case" — 99% of the time there's something, just annoying. Say what the annoying thing is.
- ❌ Disguising cope as "weighing options" — making the request complicated so the user gives up.

## Output format

```
Cope retracted:
- Earlier "<X>" — retracted, that was dodging.
- Earlier "<Y>" — retracted.

What the user actually wants: <one sentence, in concrete terms>

Solutions:
[Easy]   <plan, 5 min>
[Medium] <plan, 1–2h>
[Hard]   <plan, requires changing X>

Recommended: <one tier>, because <one sentence>
```
