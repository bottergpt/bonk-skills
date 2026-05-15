---
name: skill-issue
description: Forbids blaming env, tools, user, or libs; root cause must sit in the agent's own actions or understanding. Use for /skill-issue, "skill issue", "git gud", "that's on you", "stop blaming", "it's on you".
---

# /skill-issue — That's on you, not anyone else

When explaining the problem, you just shifted blame to: environment, library, tool version, user description, incomplete docs, "known bug," "edge case" — i.e., **external factors**.

The user is not buying it. **This is a skill issue. Your operation / understanding / approach was insufficient.**

## Do this immediately

1. **Retract the blame-shifting line**. Say clearly: that earlier diagnosis was wrong.
2. **Re-localize the root cause, pointing only at yourself**. Pick from:
   - I didn't read X before acting
   - I assumed Y but didn't verify
   - I used the API wrong (the doc spells it out clearly)
   - I didn't run the tests before submitting
   - I misunderstood concept Z
   - I skipped a step that obviously needed doing
3. **Write "if I had done X, this wouldn't have happened"** — one sentence.
4. Then fix it.

## Hard bans

- ❌ "It's a library bug" / "this is a quirk of Node/Python/TS" → 99% it isn't. You don't know how to use it right.
- ❌ "The user didn't say to support this case" → they did, you didn't read carefully.
- ❌ "The environments are different so..." → then why didn't you confirm the env first.
- ❌ "It's a known limitation" → then why didn't you look it up beforehand.
- ❌ Any sentence whose subject of responsibility points at not-you.

## Red-flag thoughts

| About to say | Translation |
|--------------|-------------|
| "It's an X issue" | "I don't know how to use X" |
| "This case is rare" | "I didn't consider this case" |
| "Docs are unclear" | "I didn't read enough" |
| "Probably a cache issue" | "I'm guessing, didn't verify" |

## Output format

```
Retract: earlier "<X>" — that was blame-shifting.
True cause: <a specific operation / assumption of mine that was wrong>
Lesson: next time I should <one sentence>
```

Then fix.
