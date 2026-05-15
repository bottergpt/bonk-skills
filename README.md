# bonk — slap the agent and tell it to get to work

**[中文 README](README.zh.md)** · [Setup guide (中文)](docs/guide.zh.md) · [English setup guide](docs/guide.en.md)

A pack of **whip-cracking skills** that mirror the short, sharp human feedback you actually give at work.
Each skill is a **semantic button**: type a short word and the agent enters the matching working mode. No negotiation.

How to fire one:
- Type the slash command directly: `/gfy`, `/wtf`, `/stfu`, …
- Or just express the corresponding emotion in plain language: `"redo"`, `"what the hell"`, `"less talk"` — the description will match and trigger the skill too.
- They stack: e.g. `/stfu /jfdi` (shut up + do it now), `/brrr /jfdi` (max parallelism + shortest path).

---

## 🥊 Class 1: Quality rejection (I'm not accepting this delivery)

| Command | Long form | Forced behavior |
|---------|-----------|-----------------|
| `/gfy` | Go fuck yourself | Reject the last output, redo from a new angle. No defending the original. |
| `/cringe` | Cringe | 6-point taste audit on recent code (naming / abstraction / over-engineering / duplication / dead code / style). All must pass. |
| `/skill-issue` | Skill issue | No blaming env/tool/library/user. Root cause must point at your own action or understanding. |

## ⚡ Class 2: Action drivers (less talk, more work)

| Command | Long form | Forced behavior |
|---------|-----------|-----------------|
| `/jfdi` | Just Fucking Do It | Stop asking / stop planning; shortest path only — execute now, no scope creep. First tool call within 3 lines. |
| `/stfu` | Shut The Fuck Up | Each reply's text ≤ 3 lines. No preamble, no summary, no extra explanation. |
| `/brrr` | Money Printer Go Brrr | Max parallelism — independent tool calls in one batch, spin up subagents when possible. |
| `/yolo` | You Only Live Once | Skip non-essential confirmation, commit/deploy/execute directly. Only 6 red lines (force push to main, wipe home dir, flush prod, etc.) still need confirmation. |

## 🔍 Class 3: Investigate the truth (something's off)

| Command | Long form | Forced behavior |
|---------|-----------|-----------------|
| `/wtf` | What The Fuck | Freeze writes. Explain root cause (with file:line + evidence) before doing anything. |
| `/sus` | Suspicious | List ≥ 3 specific falsifiable hypotheses, tag each with ✅/❌/❓ + evidence. |
| `/fafo` | Fuck Around and Find Out | Run/read/verify for real — paste output; "should work" / unverified sign-off banned. |
| `/rtfm` | Read The Fucking Manual | No answering APIs from memory. Read source / docs / type defs first, quote excerpts. |
| `/cap` | Cap (= lying) | Extract every factual claim from the previous reply, mark ✅ verified / ❌ retracted / ❓ pending. Rewrite using only ✅ items. |

## 🔄 Class 4: Direction correction (wrong path)

| Command | Long form | Forced behavior |
|---------|-----------|-----------------|
| `/ngmi` | Not Gonna Make It | Current path is rejected — give 2–3 mechanically different alternatives + a pick + biggest risk. |
| `/cope` | Cope | Retract "known limitation" / "trade-off" / "user doesn't really need it" excuses. Give Easy/Medium/Hard solutions. |
| `/rage-quit` | Rage quit | Reset the entire session direction — re-read the original requirement, paraphrase, admit detours, list env state. |
| `/ratio` | Getting ratio'd | User gave a counterexample — explicitly admit, pinpoint the wrong reasoning step, update mental model. |

## 🪓 Class 5: Complexity control (no fancy stuff)

| Command | Long form | Forced behavior |
|---------|-----------|-----------------|
| `/midwit` | Midwit | Current plan is over-engineered — produce the "30-line intern version," compare what was cut. |
| `/touch-grass` | Touch grass | Drop out of the abstraction layer. Most direct solution. **Banned**: new deps / new files / new abstractions / future scenarios. |
| `/srs` | Be serious | No hedge words (depends, maybe, perhaps, it depends…). Give a verdict. |

## ✅ Class 6: Positive feedback

| Command | Long form | Forced behavior |
|---------|-----------|-----------------|
| `/based` | Based | Record the specific praised behavior into `[SESSION PREF]`, name the opposite that you're no longer doing. |

---

## Extras / candidates (9 more)

| Command | Long form | Use |
|---------|-----------|-----|
| `/iykyk` | If You Know You Know | Just do it the conventional way, no explanation |
| `/tldr` | Too Long; Didn't Read | Compress the previous long output / doc to ≤ 3 lines |
| `/eli5` | Explain Like I'm 5 | Re-explain using everyday-life analogies, no jargon |
| `/imo` | (ironic) ban "in my opinion" | No hedge softeners — state facts or make explicit recommendations |
| `/wdym` | What Do You Mean | Previous sentence was vague — replace with concrete nouns / numbers / actions |
| `/ftfy` | Fixed That For You | User gave a corrected version — accept, reflect on what was wrong, continue on user's version |
| `/fml` | Fuck My Life | Same problem recurring — apology + 5-min post-mortem + slow-path/fast-path pick |
| `/copium` | Cope + Opium | You're self-medicating — list optimistic statements, the worst case, design fallbacks before continuing |
| `/dgaf` | Don't Give A Fuck | Prototype/spike mode: happy path only, tag the file header as throwaway |

---

## Design philosophy

1. **Profanity is the shell; the behavior protocol is the core.** Each skill is not "the AI learns to swear," it's encoding the most effective human-boss/teammate feedback patterns as work modes the agent must follow.
2. **Force > politeness.** Every SKILL.md has "hard bans" and "red-flag thoughts" sections specifically calling out how the agent will try to weasel out.
3. **Stackable.** Commands are orthogonal: `/stfu /brrr` = shut up and go parallel. `/wtf /rtfm` = read the source before explaining the root cause.
4. **Not a performance.** When the user types `/gfy` it's not a joke — they really want the agent to reject and redo. The tone of each skill is meant to match that seriousness.

---

## Install

Each command is a folder with `SKILL.md`. Install by copying each skill folder into the directory your agent runtime scans:

| Runtime | Personal install dir | Project-local install dir |
|---------|----------------------|---------------------------|
| Cursor | `~/.cursor/skills/<skill-name>/` | `.cursor/skills/<skill-name>/` |
| Claude Code | `~/.claude/skills/<skill-name>/` | `.claude/skills/<skill-name>/` |
| Codex | `~/.agents/skills/<skill-name>/` | `.agents/skills/<skill-name>/` |
| opencode | `~/.config/opencode/skills/<skill-name>/` | `.opencode/skills/<skill-name>/` |

From the repo root, choose one target:

```bash
target="$HOME/.cursor/skills"              # Cursor
# target="$HOME/.claude/skills"            # Claude Code
# target="$HOME/.agents/skills"            # Codex
# target="$HOME/.config/opencode/skills"   # opencode

for d in bonk-skills/*/; do
  name=$(basename "$d")
  mkdir -p "$target/$name"
  cp -R "$d/." "$target/$name/"
done
```

Overwrite or pick names if a skill id already exists. For project-local installs, set `target` to the matching project directory above (for example `.agents/skills` for Codex).

## Directory structure

```
bonk-skills/                 ← README.md lives one level above this tree
├── based/SKILL.md
├── brrr/SKILL.md
├── cap/SKILL.md
├── cope/SKILL.md
├── copium/SKILL.md
├── cringe/SKILL.md
├── dgaf/SKILL.md
├── eli5/SKILL.md
├── fafo/SKILL.md
├── fml/SKILL.md
├── ftfy/SKILL.md
├── gfy/SKILL.md
├── imo/SKILL.md
├── iykyk/SKILL.md
├── jfdi/SKILL.md
├── midwit/SKILL.md
├── ngmi/SKILL.md
├── rage-quit/SKILL.md
├── ratio/SKILL.md
├── rtfm/SKILL.md
├── skill-issue/SKILL.md
├── srs/SKILL.md
├── stfu/SKILL.md
├── sus/SKILL.md
├── tldr/SKILL.md
├── touch-grass/SKILL.md
├── wdym/SKILL.md
├── wtf/SKILL.md
└── yolo/SKILL.md
```