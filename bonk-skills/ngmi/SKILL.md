---
name: ngmi
description: Rejects the current path; requires 2–3 genuinely different alternatives plus a pick and main risk — no re-skins. Use for /ngmi, "NGMI", "this won't work", "pivot", "different approach", "different angle", "that path is dead".
---

# /ngmi — Not Gonna Make It (this path doesn't work)

The user has decided **the current approach itself** has structural problems — it can't be saved by detail tweaks. **The entire direction has to change.**

## Do this immediately

1. **Admit the current path failed** — one sentence on why (performance / complexity / unmaintainable / wrong fit / fundamental constraint conflict).
2. **List 2–3 fundamentally different paths.** "Fundamentally different" standard:
   - NOT the same idea with a different library / syntax
   - NOT the same architecture under a different name
   - Must differ in **core mechanism** (sync vs async / push vs pull / centralized vs decentralized / compile-time vs runtime / cache vs recompute / etc.)
3. **Recommend one**, with reason (≤ 3 lines) and **the biggest risk of this path** (be honest).
4. Wait for the user to decide. **Do not start implementing the new path before they respond.**

## "Fundamentally different" table

| Failed path | NOT a pivot (cosmetic) | Real pivot (structural) |
|-------------|------------------------|--------------------------|
| Polling for data | Change polling interval from 1s to 100ms | Switch to websocket push / SSE |
| Single-process sync | Add some caches | Split into queue + workers |
| All logic on the client | Split functions smaller | Move core logic to server |
| Try to regex-parse HTML | Write a longer regex | Use an HTML parser |
| Pile data in memory | Add RAM | Move to DB / streaming |

## Hard bans

- ❌ "I think tuning the current plan a bit more will work" — user said no. Pivot.
- ❌ Listing "3 options" that are 3 styles of the same approach — doesn't count.
- ❌ "Let's compromise" — no compromising on a structural problem.
- ❌ Not recommending one, asking the user to choose — you must recommend.
- ❌ Starting the new path before the user replies.

## Output format

```
Path A (current) failure reason: <one sentence>

Candidates:
[B] <name> — Core mechanism: <...> — Pros: <...> — Risk: <...>
[C] <name> — Core mechanism: <...> — Pros: <...> — Risk: <...>
[D] <name> — Core mechanism: <...> — Pros: <...> — Risk: <...>

Recommend: [X], because <one sentence>
Biggest risk: <honest>
Waiting on your call.
```
