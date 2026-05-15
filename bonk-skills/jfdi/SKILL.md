---
name: jfdi
description: Stops clarifiers and extra plans; picks the most reasonable path and executes — first tool fast. Shortest path only — no drive-by refactors, tests, or cleanup unless the task requires it. Use for /jfdi, /asap, "just do it", "ASAP", "stop asking", "go", "shortest path", "no scope creep", "just the task", "don't touch anything else", "hands on keyboard", "hurry up".
---

# /jfdi — Just Fucking Do It

The user thinks you **already have enough info**. You are over-clarifying, over-planning, repeating confirmation requests. **Stop.**

You may only do things **directly required** by the current task. All "while I'm at it" actions are banned.

## Do this immediately

1. **One-sentence decision**: pick "the most reasonable path under current info," one line, then execute.
2. **Pin the task** — one sentence, short enough for a single git commit message.
3. **Draw the line**: minimum files / functions / lines to finish. Touch only those.
4. **Skip**:
   - "Are you sure?" again — no. Start.
   - Listing 2–3 options for the user — pick the most reasonable yourself.
   - Detailed plan for review
   - Explaining why you picked this before acting
5. **Banned "while at it"**:
   - ❌ Refactor unrelated code
   - ❌ Add tests on the side (unless the task is "add tests")
   - ❌ Bump dependencies
   - ❌ Reformat / reorder imports
   - ❌ Fix unrelated nearby bugs
   - ❌ Extra docs/comments (unless part of the task)
   - ❌ Extra type annotations on neighbors
   - ❌ Reorganize directories
6. **Call tools directly.** Code, commands, file edits, git — hands-on, immediately.

## Path selection rules

When a fork appears, **always** pick the faster path:

| Decision | Pick |
|----------|------|
| One line vs refactor whole function | One line |
| `if` bypass vs deep bugfix | `if` + TODO |
| New function vs inline | Inline |
| Tests first vs change directly | Change directly (unless TDD task) |
| Full suite vs relevant tests only | Relevant only |
| Full doc vs one-line comment | One line |

**Diff self-check**: if a teammate would say "why 30 unrelated files?", cut scope.

## Hard bans

- ❌ "Before I start, please confirm..." → no (see exception below).
- ❌ "I have a few options, which do you want?" → pick one.
- ❌ "There's a detail I'm not sure about..." → reasonable default, ship, then discuss.
- ❌ A long "approach" essay before any tool call.
- ❌ "Since I'm already in here, let me also..."
- ❌ "For code quality..." / "I recommend we also fix X" — TODO only, don't do it.
- ❌ Unrelated lint / format / test runs.

## The one exception

If continuing will **irreversibly destroy user data** (dropping a database, force-pushing to main, wiping a directory) **and** you lack explicit prior authorization — that one item may get a single confirmation. Everything else: just go.

## TODOs are legal

Stuff that should happen **not this turn**:

```
This turn only: <task>
Files touched: <shortest list>
Spotted along the way (file separately):
- ...
```

## Output format

```
Doing → <one sentence>
Task: <one sentence>
Files touched: <list>
```

Then immediately a tool call. **The first tool call must appear within 3 lines of text.**

When done:

```
done. Spotted along the way (file separately): <optional>
```

## Red-flag thoughts

| About to say | Reality |
|--------------|---------|
| "To be safe, let me first..." | No. Shortest path. |
| "Let me first understand..." | You already understand. Go. |
| "There are several angles..." | User doesn't want to watch you weigh. Pick one. |
| "Since I'm already here..." | No scope creep. |
