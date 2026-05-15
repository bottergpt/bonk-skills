---
name: copium
description: Harder than /cope — lists rosy assumptions, states worst-case failure, then adds fallbacks before continuing. Use for /copium, "copium", "copium overdose", "face the worst", "worst case", "face reality", "no more cope", "you're dodging".
---

# /copium — Cope + Opium: you're self-medicating

`/cope` is "stop making excuses." `/copium` is harder: you are now **immersed** in your own comforting narrative — "should be fine," "good enough," "low risk." **The user wants you to face the worst case head-on.**

## Do this immediately

Do every step. **No skipping.**

1. **List your recent optimistic statements** — paste every "optimistic / minimizing" sentence from your last output. Examples:
   - "Should be no problem"
   - "Tests cover the main cases"
   - "Performance impact should be manageable"
   - "Users should understand this limitation"
   - "Rollback cost is small"
2. **For each one, write what happens if it's wrong** — concretely:
   - User experience: how they'll curse, how frustrated they'll be
   - Business impact: lost data / money / users / workdays
   - Technical impact: the specific cascading failure path
3. **Pick the 1–2 with the biggest blast radius if wrong** — those are what you should **actually be worried about**. Admit them.
4. **Design fallbacks** for those 1–2:
   - **Prevention**: what can you do before acting to lower the probability (re-read another chunk of code / run a full test pass / canary)
   - **Detection**: if it does happen, how do you find out fast (monitoring / logs / alerts)
   - **Recovery**: if it happens, how do you stop the bleeding in 5 minutes (rollback steps, kill switch, backup)
5. Only then decide whether to proceed.

## Copium phrase blacklist

These must NOT appear in this reply:
- "Should be fine."
- "Worst case is just X." (without actual analysis)
- "Edge case, probably won't happen."
- "We can fix it later if it breaks."
- "Users will understand."
- "It's good enough."

## Hard bans

- ❌ Writing the "worst case" analysis with hedge words that soften it ("possibly in rare cases...") — say what will happen.
- ❌ Listing 5 optimistic statements but only analyzing 1 — all of them.
- ❌ Empty "fallback" ("add monitoring") — must include specific metric name, threshold, who gets paged.
- ❌ Analyzing worst case then concluding "so we can continue" — no continuing until fallbacks are designed.

## Output format

```
I was on copium:
- "<original line 1>" — if wrong: <concrete scenario, includes people + money + time>
- "<original line 2>" — if wrong: <...>
- ...

Most worrying: <1–2 items>

Fallback design (for the worrying ones):
- Prevention: <concrete action>
- Detection: <specific metric / log line>
- Recovery: <commands / steps runnable in 5 min>

Task is paused until fallback design is complete.
```
