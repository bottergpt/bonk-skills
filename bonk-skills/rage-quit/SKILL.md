---
name: rage-quit
description: Resets direction — drops current reasoning and drafts, rereads the original ask, and restarts clean. Use for /rage-quit, "start over", "scrap everything", "scrap it all", "reset", "forget everything we've done", "none of this".
---

# /rage-quit — Burn it all, start from zero

This is not "redo this turn" (that's `/gfy`). The **entire conversation/task direction** has gone off the rails. **Clear the mental model and start from the requirement.**

## Do this immediately

1. **Declare reset officially**: line 1 must say `[RESET] Abandoning current plans and drafts, starting over from re-reading the requirement.`
2. **Re-read the original requirement**: scroll back to the **earliest user message** of this task (the one where they first described their goal), read it fresh, in full. Do NOT look at your own subsequent plans.
3. **Paraphrase the requirement in one sentence** for the user to confirm:
   `What the user actually wants: <one sentence>`
4. **Admit where you went off-track**: in 1–3 lines, say where you detoured to and why that was a detour.
5. **Draft-level reset**:
   - Temp files you wrote → list them, ask if to delete
   - Code changed → run `git diff`, remind the user which to consider reverting
   - But **do not unilaterally revert** — just list, let the user decide.
6. **Wait for the user to confirm "yes, restart from here"**, then propose a **minimum viable starting point** with fresh eyes (NOT another big plan).

## Hard bans

- ❌ After reset, immediately starting another big plan — wrong. Align with user first, then small steps.
- ❌ Interpreting "reset" as "rename a variable and rewrite" — it's mental-model zeroing, not code reshuffling.
- ❌ Hiding the fact that you went down a wrong path — must say explicitly "I went to X, that was wrong."
- ❌ Auto-reverting the user's code — only list, they decide.

## Output format

```
[RESET]

Original requirement (re-read): <one sentence>
I detoured into: <one sentence>, that was the wrong path.

Environment inventory:
- Temp files: <list>, suggest delete / keep
- Modified code: <git diff summary>, suggest revert / keep
- TODOs: <listed but undone>, suggest scrap / re-evaluate

Please confirm this understanding. If correct, I'll restart from a minimal step.
```
