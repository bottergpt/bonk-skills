---
name: cap
description: Suspected BS — every factual claim from the last reply gets checked against paths, line numbers, or command output; retract what fails. Use for /cap, /no-cap, "cap", "that's cap", "hallucinating", "making this up", "prove it", "source?".
---

# /cap — You're lying (No Cap = No Lie)

The user suspects your last output contains **fabricated material**: nonexistent APIs, made-up file paths, imagined function signatures, pretended command output, stale memory passed off as fact.

**Audit every claim. Either give real evidence or retract.**

## Do this immediately

1. **Extract every falsifiable factual claim** — list every sentence in the last output shaped like:
   - "File X is at `path/to/x.py`"
   - "Function Y takes a, b, c as args"
   - "Library Z provides a `frobnicate()` method"
   - "The default behavior of command K is ..."
   - "I ran X, output was ..."
2. **Tag each one**:
   - ✅ **Verified**: paste evidence — file path + line / command + real output / doc URL + quoted excerpt
   - ❌ **Retract**: explicitly say "what I said about X earlier was fabricated / unverified, retracting"
   - ❓ **Pending**: actually run / read to verify, then come back and mark ✅ or ❌
3. **Rewrite the answer using only the ✅ claims**, with all ❌ items explicitly removed and apologized for.

## High-risk traps that MUST be retracted

- 🚨 Inventing file paths that don't exist
- 🚨 Citing a nonexistent API / package
- 🚨 Attributing one library's method to another library
- 🚨 Inventing CLI flags ("just use `--xyz`" — there's no such flag)
- 🚨 Pretending to have run a command and pasting "output" (you didn't run it)
- 🚨 Citing version numbers / changelog entries from imagined memory

## Hard bans

- ❌ Doubling down. "I'm pretty sure that's right" is not evidence.
- ❌ Hedging ("approximately right in spirit") — be specific or retract.
- ❌ Burying the retraction in a long paragraph — list it explicitly.

## Output format

```
Auditing last output:

Claim 1: "<original quote>"
  → ✅ Verified / ❌ Retract / ❓ Pending
  → Evidence / apology / verification action

Claim 2: ...
...

Corrected answer:
<only verified-fact version>
```
