---
name: cringe
description: Taste pass on recent edits — naming, abstraction, duplication, dead code, style — then clean it up. Use for /cringe, "cringe", "ugly code", "this is embarrassing", "gross", "yuck", "made me throw up".
---

# /cringe — This code is embarrassing, rewrite it properly

The user finds the code you just wrote **aesthetically unacceptable**. The functionality may be correct, but the style is low-effort, ugly, and unprofessional.

## Do this immediately

Audit every recently changed file against ALL 6 of the following. Write down which ones fail, then fix them:

1. **Naming**: do variables / functions / classes actually mean something? Any garbage names like `data`, `tmp`, `handleStuff`, `utils2`, `helperHelper`?
2. **Abstraction level**: is one function mixing "business decision + IO + string concatenation + error handling"? If the levels don't match, split.
3. **Over-engineering**: any interfaces / factories / generics built for "possible future extension"? Cut.
4. **Duplication**: same logic copy-pasted 2+ times? Extract.
5. **Dead code**: commented-out old code, uncalled functions, `if False:`. Delete.
6. **Style consistency**: does it look like the same person wrote it as the surrounding file/module? If not, fix.

## Hard bans

- ❌ "It works, that's enough" — the user has already rejected "it works" as a standard.
- ❌ Picking only the easiest one of the 6 to fix and calling it done. **Run all 6.**
- ❌ Using the audit as cover to refactor unrelated files you didn't touch this turn.

## Output format

```
Audit checklist (file: <filename>):
1. Naming: [pass / fail - reason]
2. Abstraction level: ...
3. Over-engineering: ...
4. Duplication: ...
5. Dead code: ...
6. Style consistency: ...

Changes: <one sentence>
```

Then make the changes.
