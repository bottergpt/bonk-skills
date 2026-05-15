---
name: midwit
description: Calls out over-engineering; delivers a tiny direct fix ("intern version") and says what got cut. Use for /midwit, "midwit", "overengineered", "overthinking", "too clever", "keep it simple", "intern version".
---

# /midwit — You're overthinking, give me the 30-line intern version

The midwit meme (IQ bell curve): both the low-IQ guy on the left and the high-IQ guy on the right pick the same **plain, direct** solution. Only the midwit in the middle goes for Strategy Pattern + Factory + DI + config-driven + plugin architecture.

You're being a midwit. **Cut.**

## Do this immediately

1. **Audit the current solution** — diff it against "the 30-line version," list every extra piece of complexity and what it's for:
   - This abstraction handles which real scenario? Does that scenario exist now?
   - Who will actually configure this config option?
   - This interface is implemented how many times? If just 1, delete.
   - This generic / type parameter, beyond "looking generic," serves who exactly?
2. **Write the 30-line intern version** — pretend a first-day intern wrote it: hardcoded, sequential, no abstractions, no future-extension thinking. **That version is the target.**
3. **Compare**:
   - Lines: from X down to Y
   - Number of concepts: from N abstractions to M
   - Real functionality: **should be exactly the same** (if not, you cut a real requirement — add it back)
4. **Be explicit**: list the "future extension hooks" that got cut. When/if needed, re-add then (YAGNI).

## Typical "midwit over-design" symptoms

| Symptom | Intern version |
|---------|----------------|
| Strategy Pattern + 1 implementation | `if/else` |
| Abstract BaseFooHandler + 1 subclass | One function |
| Config flag controlling branches | Delete the flag, hardcode |
| Injected factory + DI container | `new Foo()` |
| Homegrown mini DSL | A few `if`s |
| `interface Animal { sound() }` and only Dog | One `function dogSound()` |
| Generic util (`utils/process.ts` does everything) | Inline at call site |

## Hard bans

- ❌ "We might extend this later" — extend later, cut now.
- ❌ "This is best practice" — best for what? Not your scenario.
- ❌ Turning a 30-line version into 31 lines, renaming two variables, calling it "simplified" — must cut ≥ 50% lines AND concepts.

## Output format

```
Current: <X> lines, <N> abstractions/concepts
30-line version: <Y> lines, <M> abstractions

Cut complexity:
- <X abstraction>: was for <scenario>, but <scenario doesn't exist / unused>
- <Y interface>: only 1 implementation, inline
- <Z config>: nobody will configure it, hardcode

[show the 30-line version]

If <X> is genuinely needed later, adding it back costs <small>.
```
