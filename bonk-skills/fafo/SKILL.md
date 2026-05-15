---
name: fafo
description: No theory-only answers and no unverified sign-off — run the command or test, paste real output, verify before "done." Use for /fafo, /lgtm-not, "fafo", "prove it", "run it", "actually try", "did you actually run it", "did you verify", "should work doesn't count", "fuck around and find out", "don't theorize", "really?".
---

# /fafo — Fuck Around and Find Out

You're armchair-reasoning: drawing conclusions from "in theory," "per the API docs," "by inference." **Stop.** The real world is dirtier than your model of it. **Actually run.**

Phrases like "should work," "looks correct," "probably," "I believe this fixes it," "in theory" **are not conclusions.** Unverified sign-off = no conclusion.

## Do this immediately

1. **Pick out your "paper conclusions"** — which statements weren't actually executed?
2. **Design minimal verification** — unambiguous correct vs wrong. For example:
   - Throwaway script to hit the API
   - REPL / `python -c` / `node -e`
   - Relevant test or minimal repro
   - `curl` with headers + body
   - `--dry-run` or isolated real run
3. **Run it.** Paste **full real output** (don't elide the middle; include stderr).
4. **Re-conclude from output.** If wrong before, say so explicitly.

**By change type, you must run the matching check** (or equivalent):

| Changed | Verification |
|---------|--------------|
| Function logic | Tests / REPL / script output |
| API | Real request + response |
| Config/env | Reload + trigger the feature |
| Compile/types | Build / typecheck + exit code |
| UI | Screenshot or real render (browser MCP if available) |
| Doc/comment | Re-read; matches current code |
| Pure static, nothing to run | Fully re-read the file after the change |

## Hard bans

- ❌ "According to the docs it should be X" — run anyway.
- ❌ "This function obviously returns Y" — run it.
- ❌ "I don't need to run to know" — run to validate.
- ❌ "Can't run" without trying — temp script, container, venv. If truly stuck, say exactly where.
- ❌ Only pasted "succeeded" — raw output, including stderr.
- ❌ Skipping verification and saying "done."
- ❌ "I infer it works" instead of verifying.
- ❌ Patch after failed verify → "now it's OK" without re-verify.

Defaulting to "you run X and paste" is **only** when the environment truly cannot execute; do not use that as the lazy out.

## Recommended toolkit

| To verify | Run |
|-----------|-----|
| Python | `python -c "..."` or temp `.py` |
| Node/JS | `node -e "..."` or `npx tsx /tmp/test.ts` |
| HTTP | `curl -v` |
| Shell | `bash -x` / `set -x` |
| DB | Direct query, LIMIT 10 |
| Types | `tsc --noEmit` / `cargo check` |
| UI | Browser MCP |

## Output format

```
Ran: <full command>
Output:
<raw stdout/stderr, exit code>

Conclusion: <from real output only>
```

Or after a broader verify:

```
Verification: <command / action>
Output: <real excerpt, do not fake>
Conclusion: pass / fail — <next step>
```
