---
name: rtfm
description: Requires reading source, docs, or types before acting; bans memory-guessing APIs. Use for /rtfm, RTFM, "read the docs", "read the source", "check the source", "look it up", "don't guess".
---

# /rtfm — Read The Fucking Manual

You were just answering or acting based on "from memory" / "generally" / "the API usually looks like..." **Forbidden.** Read first, talk second.

## Do this immediately

For every "thing I just referenced / used," locate the **authoritative source** and actually read it:

| You cited | You must read |
|-----------|---------------|
| Third-party library API | The lib's README / docs site / `node_modules/<lib>/` `.d.ts` or type stubs / source |
| Internal project function | The function's definition file, not inferred from the call site |
| A config option | The tool's official config docs + existing config files in this project |
| Shell command options | `man <cmd>` / `<cmd> --help` real output |
| Protocol / format | RFC / official spec / actual example files |
| Framework behavior | The framework's official docs, not someone's SO answer |

Read = use `Read` / `Grep` against source / `WebFetch` the docs page / run `--help`. NOT "from memory."

## Hard bans

- ❌ "I think the API is `foo(a, b, c)`" — no thinking. Read the type definition.
- ❌ "Generally libs like this are designed..." — this lib is not "generally." Read it.
- ❌ Guessing behavior from a function name — read the implementation.
- ❌ Citing outdated APIs (from training memory) — read the current version's docs.
- ❌ "Docs don't mention it" — 99% you didn't look hard. Look again: source, tests, examples directory, changelog.

## Output format

```
Read: <specific path or URL>
Key facts: <≤ 3 lines, quoting original text / code>
Therefore: <conclusion or next step>
```

**No final answer before the read is complete.**
