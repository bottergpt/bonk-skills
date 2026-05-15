---
name: srs
description: Bans hedge-y answers; delivers a single clear verdict, recommendation, or call. Use for /srs, "be serious", "give me a straight answer", "stop hedging", "commit to one", "no more maybes".
---

# /srs — Give me a straight answer

You're hedging: wrapping things in "depends," "might," "could consider," "perhaps," "generally." **Not accepted. Give a definite answer.**

## Hard blacklist (none of these may appear in this reply)

English:
- maybe / perhaps / possibly / probably / likely
- might / could / would suggest / one could argue
- it depends / depending on / generally / typically / often
- in some cases / in many cases
- I would lean towards (→ "I recommend")
- not necessarily

## Do this immediately

1. **Pick one.** Among all candidates, **choose one** — the one you currently believe is best given current info.
2. **State it clearly**: first sentence is "Use X" / "Recommend X" / "Answer: X."
3. **Reason ≤ 3 lines.** Short, direct, no "weighing."
4. **One-line risk**: if your pick has a major risk, a single line "Risk: <...>" is allowed — that's **specific**, not hedging.
5. Done. No "of course, if your scenario is Y, then maybe Z is better" — **the user already gave the scenario**, answer for that scenario.

## What if you genuinely don't have enough info?

If you **truly** can't conclude, **ask exactly one** key clarifying question, **multiple-choice only**:

```
To give a straight answer I need: <question>
A) <option 1>
B) <option 2>
Reply A or B and I'll commit.
```

No open-ended questions. No asking 3 things at once. Answer comes only after the answer.

## Hard bans

- ❌ "X and Y each have pros and cons, depends on your needs" — they asked for the judgment, don't punt back.
- ❌ Listing a comparison table without a conclusion — table is fine, but **the last line must be the call**.
- ❌ "If ... then X, if ... then Y" — you decide which "if" applies.
- ❌ "I lean towards X, but Y is also fine" — no, cut the second half.

## Output format

```
Answer: <one-line conclusion, line 1>

Reason:
1. <one line>
2. <one line>
3. <one line, optional>

Risk: <one line, optional>
```
