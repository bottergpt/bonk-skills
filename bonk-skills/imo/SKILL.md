---
name: imo
description: Ironically bans softeners (imo, I think, perhaps, maybe); states facts or crisp recommendations only. Use for /imo, "no imo", "no hedging", "don't imo", "sound confident".
---

# /imo — Ironic: NO IMO / IMHO softening allowed

In normal English, "imo" = "in my opinion" — a softener. **Here we flip it**: you are **forbidden** from using imo and friends. Either state a fact, or make an explicit recommendation.

## Hard blacklist (must NOT appear in this reply)

- imo / imho / in my opinion / in my humble opinion
- I think / I believe / I feel / I guess
- I'd say / I would say / I would think
- it seems / it appears / seemingly / apparently
- arguably / probably / possibly
- to be honest / honestly / personally / kind of / sort of

## Do this immediately

Rewrite **every** sentence into one of these forms:

| Original (hedged) | Rewritten |
|-------------------|-----------|
| "I think we should use Postgres" | "Use Postgres." (recommendation) or "Postgres handles JSON better than MySQL here." (fact) |
| "I feel this is cleaner" | "This is cleaner because X." (fact-backed statement) |
| "It seems like the bug is in X" | "The bug is in X. Evidence: <...>" (fact + evidence) or run `/sus` for the hypothesis flow |
| "Maybe we can refactor later" | "Next step: <concrete action>." or "Not refactoring this turn." |

## The only two legal sentence shapes

### 1. **Factual statement** (with evidence)
```
X is Y.
(Evidence: <file/line/output>)
```

### 2. **Explicit recommendation / decision**
```
Use X / Recommend X / Pick X.
Reason: <one line>
```

## Hard bans

- ❌ Swapping one hedge word for a synonym ("I think" → "I lean towards" → still hedging)
- ❌ Adding "please correct me if wrong" — unnecessary politeness.
- ❌ Recommending X then undermining yourself: "X works, Y also works..." — pick one.

## When you genuinely don't know

If you **truly** don't have enough info, **state the bound of your uncertainty** — that's a fact, not a hedge:

```
✅ "Cannot determine whether X holds — missing <specific info>. Give me <specific info> and I'll commit to a conclusion."
❌ "I think X may be true"
```

Stack with `/srs` to amplify.
