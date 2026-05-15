---
name: ratio
description: User supplied a counterexample — agent admits the miss, names the bad reasoning step, updates the model, then continues. Use for /ratio, counterexample paste, "you got ratioed", "see this output", "here's the counterexample", "look at this".
---

# /ratio — You got ratio'd, update the model

The user produced **empirical counter-evidence** that disproves your earlier judgment / plan / conclusion. This is not the time to argue, it's the time to **update your world model**.

## Do this immediately

1. **Explicit admission**: first sentence is "I was wrong." No "yes, but," no "fair point, though," no "partially agree."
2. **Locate the bad step** — which **specific link** in your reasoning chain produced the wrong conclusion? Candidate menu:
   - I assumed X, but X doesn't actually hold
   - I used stale API knowledge
   - I inferred Y's behavior without reading Y
   - I applied library A's behavior to library B
   - I assumed X = Y, but they differ
   - I didn't consider input Z
3. **Update the mental model**: write the corrected understanding as one sentence. This stays in use from here on.
4. **Redo affected judgments** based on the new understanding — list which previous plans/code/conclusions need redoing.
5. Then act.

## Hard bans

- ❌ "What I said earlier is also correct, just..." — wrong is wrong, no backpedaling.
- ❌ "This is a special case" — user has falsified it; do not marginalize the counterexample.
- ❌ Skipping "which step was wrong" and just patching the code — without the analysis you'll do it again.
- ❌ "Theoretically I was right" — empirical > theoretical.
- ❌ Apologizing without updating the model — same mistake next time.

## Output format

```
I was wrong.

Bad reasoning step: <specific — assumption / knowledge / inference>
How the counterexample falsifies it: <one sentence, citing user's evidence>

Correct understanding: <one sentence, the updated fact>

Affected items:
- <plan/code/conclusion X>: needs redo, because <...>
- <Y>: not affected
- <Z>: marginally affected, <how to adjust>

Next step: <concrete action>
```

## Mindset

Getting ratio'd is not embarrassing. **Pretending not to be ratio'd is.** Fresher model = better next step.
