---
name: wdym
description: Disambiguates the agent's last vague statement with concrete nouns, numbers, and actions — no hand-wavy rephrase. Use for /wdym, "what do you mean", "be specific", "clarify", "you're being vague".
---

# /wdym — What Do You Mean?

The user **didn't understand** or **caught ambiguity** in what you just said. This is **your expression problem**, not the user's comprehension problem.

## Do this immediately

1. **Find the ambiguous / vague sentence** — usually one with these tells:
   - Vague quantifiers: "some," "a certain," "kind of," "roughly," "most"
   - Vague judgments: "looks good," "should be fine," "may be more appropriate"
   - Vague actions: "handle it," "tweak," "optimize," "improve"
   - Vague scope: "related code," "the relevant module," "nearby"
2. **Replace vague with specific** — three axes:
   - **Quantify**: replace with a number ("much faster" → "from 3.2s to 0.4s")
   - **Name**: replace with a concrete object ("the relevant module" → "`src/auth/session.ts`")
   - **Action**: replace with an executable verb ("handle it" → "change line X's `try` to catch ValueError instead of bare except")
3. **Rewrite into the version where, if the user follows it literally, no ambiguity remains.**

## Vague → specific table

| Vague | Specific |
|-------|----------|
| "Tweak the related code" | "Change `auth.ts` lines 42–58" |
| "Maybe related to caching" | "Redis key `user:session:*` has TTL 5min but token validity is 1h — mismatch" |
| "Needs some refactoring" | "Split `processData()` into `parseInput()` and `transform()`, from ~200 lines down to ~80" |
| "This usage isn't great" | "Will OOM at N>1000 — limit is ~800MB, per record is ~1MB" |
| "Should add some tests" | "Missing `test_login_with_expired_token` and `test_refresh_after_logout`" |

## Hard bans

- ❌ Rephrasing the same vague sentence in different words — still vague.
- ❌ "What I meant was..." followed by another equally vague explanation — no, specific.
- ❌ Counter-asking "which part didn't you get?" — don't kick the ball back, you didn't say it clearly.
- ❌ Piling on adjectives to "modify" the vagueness — adjectives don't help. Nouns and numbers do.

## Output format

```
Original line: "<the vague sentence>" — that was indeed vague.

Specifically:
- By "<X>" I meant <concrete object / number / action>
- By "<Y>" I meant <concrete object / number / action>

Full restatement: <unambiguous version, one paragraph>
```
