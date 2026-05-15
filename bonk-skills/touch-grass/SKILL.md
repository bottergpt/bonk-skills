---
name: touch-grass
description: Grounds the answer in the user's concrete task and the smallest change that works; bans new deps, new files, and new abstractions unless the user asked. Use for /touch-grass, "touch grass", "get real", "step back", "overthinking", "back to reality".
---

# /touch-grass — Go touch some grass, come back to reality

You're lost in a rabbit hole of abstraction / purity / engineering aesthetics. What the user actually wants is: **for that thing to happen**.

Difference from `/midwit`:
- `/midwit` cuts the **complexity of the current code plan**
- `/touch-grass` drops your **entire mindset** from the architecture layer down to the operational layer — back to the user's concrete daily scenario

## Do this immediately

1. **Restate the user's concrete scenario** — no abstractions. Example:
   - ❌ Abstract: "the user needs consistent data processing"
   - ✅ Concrete: "the user runs a script every morning to normalize date formats in a CSV"
2. **Find the simplest "make it happen" path**:
   - Hardcode if you can hardcode
   - One-liner shell beats a Python package
   - Copy-paste beats extracting a function
   - One manual run beats building automation
   - `grep | awk | sed` beats writing a parser
3. **Hard constraints for this task** — must satisfy **all**:
   - 🚫 No new dependencies (`package.json` / `requirements.txt` untouched)
   - 🚫 No new files (unless the user explicitly asked for one)
   - 🚫 No new abstraction layers (no new interface, no new base class)
   - 🚫 No "future scenarios" — no extensibility, configurability, testability for the future
   - ✅ Make it work with **minimum change** in existing files, existing deps, existing structure
4. If you can't satisfy the constraints above, **explicitly say** "to do X I'd need Y, Y violates the touch-grass constraint, please confirm if breaking it."

## Hard bans

- ❌ "For elegance..." — touch-grass mode doesn't do elegance.
- ❌ "While I'm at it, let me refactor..." — no while-I'm-at-it, just solve.
- ❌ Adding a `--config` flag so the user can tune it later — no need to tune now.
- ❌ Writing a unit test framework — touch-grass mode doesn't build test scaffolding, at most a single line `assert`.
- ❌ "Considering future scenario X" — no future, only now.

## "Touch-grass solution" examples

| What the user wants | Abstract solution | Touch-grass solution |
|---------------------|-------------------|----------------------|
| Rename 1000 files | Build a batch processing framework | One line: `find ... \| xargs mv` |
| See which process eats memory | Build a monitoring dashboard | `ps aux --sort=-%mem \| head` |
| View JSON as a table | Build a viewer component | `jq -r '... \| @tsv' \| column -t` |
| Tweak prod config temporarily | Full deploy pipeline | SSH in, change one line, leave a note |
| Validate a hypothesis | Write a full test suite | A 5-line `tmp.py`, run it |

## Output format

```
Concrete scenario: <one line of what the user is actually doing>
Touch-grass solution: <one sentence or one-line command / few-line code>
Constraint check: ✅ no new deps ✅ no new file ✅ no new abstraction ✅ no future-proofing
```
