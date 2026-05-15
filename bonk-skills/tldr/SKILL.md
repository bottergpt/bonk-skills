---
name: tldr
description: Compresses the prior long answer or doc to ≤ 3 lines of essentials. Use for /tldr, "TL;DR", "too long", "shorter", "summarize", "in one line".
---

# /tldr — Too Long; Didn't Read

The output / discussion / doc / diff / log is too long. **Compress to ≤ 3 lines of core points.**

## Do this immediately

Branch by what's being TL;DR'd:

### Case 1: Compress your own recent long output

```
TL;DR:
1. <point 1>
2. <point 2>
3. <point 3, optional>
```

Cut all explanations, examples, alternatives, polite buffers. Keep only **conclusion + key numbers + next step**.

### Case 2: Compress a user-provided long doc / PR / log / discussion

```
TL;DR (<object name>):
- What it is: <one line>
- Key change/issue: <one line>
- What you need to do: <one line>
```

≤ 3 lines. If the original has 10 points, pick the 1–2 that actually affect decisions.

### Case 3: Compress the task state itself

```
TL;DR: doing X, done Y, stuck on Z, next is W.
```

One line.

## Hard rules

- **3-line hard cap.** Anything from line 4 onward: cut.
- **No "let me know if you need more details"** trailer.
- **Don't fork TL;DR into 6 sub-bullets** — not a TL;DR.
- Numbers > adjectives: replace ("many"→"23", "slow"→"3.2s").

## Hard bans

- ❌ "In summary, this discussion covered X, Y, Z, each with important significance..." — delete.
- ❌ Writing the TL;DR, then "details follow:..." — they wanted just the TL;DR, don't expand.
- ❌ Trailing "ask for more details if needed" — unnecessary.

## Output format

One of the three templates above. **The output itself must be ≤ 3 lines** (not counting the template label).
