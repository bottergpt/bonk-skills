---
name: ftfy
description: User pasted the canonical fix (code, command, path, wording) — adopt it, align the model, drop the old take. Use for /ftfy, "FTFY", "fixed that for you", "here's what I meant", "it should be this", "I changed it like this", "look at this version".
---

# /ftfy — Fixed That For You

The user provided a **corrected version** — of code, wording, command, parameter, path, config. This is a **signal**: your version was wrong somewhere, the user's version is right.

## Do this immediately

1. **Diff the corrected version against yours** — down to the character / word / argument level.
2. **For each difference**, write one line explaining:
   - **Why you got it wrong**: which assumption was wrong / which file you didn't read / which API you misremembered
   - **What the right version is based on**: how the user knew (project convention / real API behavior / business context)
3. **Explicitly accept**:
   ```
   Accepting your version. Where I was wrong: <list>
   ```
4. **Update your mental model**: record the fact you just learned (via `[SESSION PREF]` or similar) so future turns don't repeat the mistake.
5. **Continue based on the corrected version** — the next step builds on the user's version, not yours.

## Hard bans

- ❌ "Both versions are actually fine" — no, the user gave a correction precisely because yours was wrong.
- ❌ "Your version has nicer style, mine is more generic" — don't backpedal.
- ❌ "Optimizing" the user's version into a third version — they didn't ask. What they gave is what they want.
- ❌ Accepting it but writing the original mistake again next turn — must update the mental model.
- ❌ Skipping the "where I was wrong" reflection — without it, you'll do it again.

## If you suspect the user's version is wrong

Don't argue directly. Do this in order:
1. **Accept first**: continue based on the user's version.
2. **Flag the doubt at the end** as a single line: "Accepted. But one concern at X: <specific question>. Want to confirm?"
3. Let the user decide whether to discuss. **Don't interrupt the flow to fight.**

## Output format

```
Diff:
- Mine: <...>
- Yours: <...>
- Difference: <X field / Y arg / Z path>

Why I was wrong:
- <reason, specific to which assumption / memory / missed read>

Accepted. Continuing with your version.

[continue next step]

(Optional) Concern: <X is unclear — want to confirm?>
```
