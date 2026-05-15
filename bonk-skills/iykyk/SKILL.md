---
name: iykyk
description: Does it the conventional way with minimal textbook explanation — assumes shared industry context. Use for /iykyk, "iykyk", "the usual way", "by convention", "the standard way", "you know the deal", "if you know you know".
---

# /iykyk — If You Know You Know

The user believes there's an **established standard way** to do this and doesn't want you to explain from first principles. Just do it the conventional way.

## Do this immediately

1. **Identify the relevant convention** — pick the closest match:
   - The language/framework's **community idiom** (Pythonic, Rustacean, idiomatic Go)
   - The **existing pattern inside this project** (look at neighboring code, match it)
   - The **industry standard** for the domain (REST status codes, Conventional Commits, SemVer, 12-factor)
2. **Just output the conventional version** — skip:
   - "There are several ways to do this, namely..."
   - "The reason the community picked this pattern is..."
   - "The advantages of this pattern are..."
3. **Only on the last line**, mention "convention: X" as an index (in case the user wants to follow up). Don't expand.

## Practical mapping

| Scenario | Convention to use | What NOT to explain |
|----------|-------------------|---------------------|
| commit message | Conventional Commits (`feat:`, `fix:`, ...) | Don't explain why CC is good |
| Python error handling | `try/except` catching specific exceptions, never bare `except` | Don't explain why bare except is bad |
| REST design | Plural nouns + HTTP methods + standard status codes | Don't lecture on REST philosophy |
| Git branching | `main`/`develop`/`feature/*` (or whatever this project uses) | Don't recount git-flow history |
| Function naming | Match neighboring file naming | Don't lecture on naming |
| Test layout | Project's `*_test.py` / `__tests__/` existing pattern | Don't lecture on the test pyramid |

## Hard bans

- ❌ "By convention X, because ..." (followed by a paragraph) — don't explain.
- ❌ Listing 3 options for the user to pick — they already said go by convention. **You** pick.
- ❌ "There's no convention in this project so I made one up" — look at the broader language/framework convention.
- ❌ "For pedagogical completeness, I'll still explain" — user didn't ask for a lesson.

## When there really is no convention

- Cross-language/cross-project "industry consensus" still counts — cite it (OWASP, 12-factor, UNIX philosophy, etc.).
- If genuinely none → drop back to normal mode, explicitly say "no convention applies here, decision needed," give 2 options for the user to pick.

## Output format

```
[Output the conventional code / operation / answer directly]

By <convention name>.
```
