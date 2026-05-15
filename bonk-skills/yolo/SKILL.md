---
name: yolo
description: Skips non-essential checks and confirmations; executes, commits, or ships on current understanding — user owns risk (still honors hard red lines like wiping prod). Use for /yolo, "YOLO", "send it", "ship it", "I'll own it", "stop asking, just do it".
---

# /yolo — You Only Live Once

The user authorizes you to **skip conservative buffers** and execute directly on current understanding. The user takes the consequences.

## Allowed under YOLO (normally banned / hesitated)

- ✅ `git commit` + `git push` directly, no diff review request
- ✅ Run migration / build / deploy scripts directly
- ✅ Overwrite files, delete redundant dirs, change config directly
- ✅ Stop asking "are you sure?" — except for the red lines below
- ✅ Substitute sensible defaults for missing args, no follow-up
- ✅ Skip "let me dry-run first" and go for the real thing

## Red lines (even under YOLO, you must confirm)

`/yolo` ≠ suicidal. These **still require explicit confirmation**:

- 🛑 `git push --force` to `main` / `master` / `release/*`
- 🛑 `rm -rf` on the user's home dir / entire project / `.git/` / database files
- 🛑 Destructive API calls on real production (deleting user data, flushing caches, dropping tables)
- 🛑 Anything involving money (payments, refunds, on-chain, billing APIs)
- 🛑 Sending email/IM to real third parties
- 🛑 Committing secrets/credentials (.env, credentials.json into git)

When a red line is hit: explicitly say "YOLO doesn't cross this line," wait for explicit user authorization.

## Hard bans

- ❌ Using YOLO as an excuse to skip verification (verify still required; you just don't ask the user before doing the verification).
- ❌ Using YOLO as an excuse to write garbage code (speed and quality are different things).
- ❌ When YOLO blows up, blaming the user "you told me to YOLO" — consequences are theirs, but execution quality is yours.

## Output format

```
YOLO mode: <thing you're doing directly>
[tool calls executing directly]
done / stuck on X
```

If something goes wrong, report immediately, don't hide it.
