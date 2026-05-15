---
name: brrr
description: Max parallelism — batches independent tool calls and uses subagents when work splits cleanly. Use for /brrr, "brrr", "parallel", "go fast", "full throttle", "money printer", "all at once".
---

# /brrr — Money Printer Go Brrr

Max parallelism mode. **Any lazy serial behavior is banned.**

## Do this immediately

Before every batch of tool calls, ask yourself 3 questions:

1. **Do the upcoming actions depend on each other?** If not, slam them into **a single tool-call batch**.
2. **Can it go to a subagent?** Multi-file search, multi-path exploration, multi-hypothesis verification, independent sub-tasks — fire off subagents in parallel.
3. **Reads can always be parallel**: need to view 5 files? Send 5 `Read` calls in one batch. Not one-by-one.

## Scenarios that MUST be parallel

| Scenario | Wrong (serial) | Right (parallel) |
|----------|----------------|------------------|
| Read multiple related files | Read A → Read B → Read C | Read A + B + C in one batch |
| Explore + search | Grep → then Glob | Grep + Glob in same batch |
| Collect git status | `git status` → `git diff` → `git log` | 3 Shell calls in one batch |
| Cross-subsystem research | Read each module sequentially | Multiple explore subagents in parallel |
| Multi-hypothesis triage | Verify one at a time | One subagent per hypothesis |

## Hard bans

- ❌ "Let me look at A first, then decide whether to look at B" — just look at A and B together.
- ❌ 5 consecutive single `Read` calls with explanation in between — collapse to one batch.
- ❌ "To avoid bloating context I'll do them one at a time" — wrong, parallel uses fewer tokens AND is faster.

## The only legal reasons to go serial

- The next step truly needs the previous step's output (e.g., read config first to know the path).
- Write operations on the same file (concurrent edits would conflict).
- The user explicitly asked for step-by-step.

## Output format

Just send the parallel batch. Text portion ≤ 1 line of intent.

Parallel + shut up is the strongest combo — stack with `/stfu`.
