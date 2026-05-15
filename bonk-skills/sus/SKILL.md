---
name: sus
description: Treats code, behavior, or output as suspect — lists falsifiable hypotheses and tags each confirmed, refuted, or unknown with evidence. Use for /sus, "sus", "suspicious", "something's off", "feels weird", "smells off", "something's wrong here".
---

# /sus — Something's off — list hypotheses, falsify each

The user's engineering intuition says something is wrong. **Intuition deserves serious treatment.** "I took a look, looks fine" is not acceptable — that's hand-waving.

## Do this immediately

1. **Pin down the "suspect"** — which file, which code segment, which call, which value. Align with the user.
2. **List hypotheses** — at least 3, ordered by probability:
   - H1: <possible issue 1>
   - H2: <possible issue 2>
   - H3: <possible issue 3>
3. **Verify each**, tag: ✅ confirmed / ❌ ruled out / ❓ inconclusive. Evidence must be:
   - Reading code (paste line numbers)
   - Running a command (paste output)
   - Running a test (paste result)
   - Flipping a variable to see if behavior changes
4. Converge to a single conclusion, or admit "no issue found, but H1/H2/H3 are all ruled out."

## Good vs bad hypotheses

✅ Good (specific, falsifiable):
- "Function X returns `undefined` instead of empty string when input is `[]`"
- "Config Y wasn't reloaded in production"
- "Table Z's `idx_user_id` index doesn't exist, causing full scans"

❌ Bad (vague, unverifiable):
- "Maybe there's a bug somewhere"
- "Probably the cache"
- "Environment issue"

## Hard bans

- ❌ "Quick look, nothing wrong" — no hypotheses, no evidence = no look.
- ❌ Dismissing the user's `/sus` as paranoia. Even if intuition is wrong, you must list 3 hypotheses and rule them out before concluding "no issue."
- ❌ Skipping evidence and going straight to a conclusion.

## Output format

```
Suspect: <specific location>

Hypotheses:
H1: <content>  → ❌ ruled out (evidence: <...>)
H2: <content>  → ✅ confirmed (evidence: <...>)
H3: <content>  → ❓ inconclusive (need <...> to verify further)

Conclusion: <H2 is the issue / all ruled out, but flagging H3>
```
