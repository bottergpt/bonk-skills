# Bonk Skills User Guide (English)

This guide explains how to **install**, **invoke**, and **combine** the **bonk-skills** pack in **Cursor**, **Claude Code**, **Codex**, **opencode**, and other environments that support Agent Skills.

---

## What it is

Bonk-skills is a set of **Agent Skills**. Each skill is a folder containing `SKILL.md` with YAML frontmatter; the `description` field is how the model decides when the skill applies. The goal is to codify the short, sharp feedback you give real teammates—less yak shaving, verify with real output, no over-engineering, no buck-passing.

The strong language is packaging; the **behavior protocol** (hard bans, output shapes, self-check tables) is what matters.

---

## Installation

Each skill is installed by copying its folder, including `SKILL.md`, into the directory your agent runtime scans.

### Personal (all projects)

| Runtime | Personal install dir |
|---------|----------------------|
| Cursor | `~/.cursor/skills/<name>/` |
| Claude Code | `~/.claude/skills/<name>/` |
| Codex | `~/.agents/skills/<name>/` |
| opencode | `~/.config/opencode/skills/<name>/` |

From the repository root (same level as the top-level `README.md`, containing the `bonk-skills/` directory):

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

If you previously installed removed top-level skills (`asap`, `lgtm-not`), delete stale copies:

```bash
rm -rf ~/.cursor/skills/asap ~/.cursor/skills/lgtm-not
```

### Project-only

Use the matching project-local skills directory so the team shares one behavior contract:

| Runtime | Project-local install dir |
|---------|---------------------------|
| Cursor | `.cursor/skills/<name>/` |
| Claude Code | `.claude/skills/<name>/` |
| Codex | `.agents/skills/<name>/` |
| opencode | `.opencode/skills/<name>/` |

**Do not** put custom skills in `~/.cursor/skills-cursor/`; that area is reserved for Cursor’s built-in skills.

After installing, start a fresh agent session or reload the window so skills are picked up.

---

## How to invoke

1. **Slash commands**: Type `/jfdi`, `/fafo`, `/wtf`, etc. (matching folder names).
2. **Natural language**: e.g. “stop asking and do it”, “actually run it and paste output”, “that sentence was vague”—when it aligns with a skill’s `description`, the model should load that skill.
3. **Stacking**: Put several in one message, e.g. `/stfu /jfdi` (minimal prose + execute now), `/brrr /jfdi` (parallelism + shortest path).

The authoritative table of commands is in the repo root [`README.md`](../README.md).

---

## Merged skills (migration)

These legacy slash names still appear in the **combined** skills’ YAML `description` as aliases, but no longer have their own folders:

| Before | Now |
|--------|-----|
| `/asap` (shortest path; no drive-by refactors) | folded into **`/jfdi`** |
| `/lgtm-not` (no unverified “LGTM”; must verify) | folded into **`/fafo`** |

Keep saying `/asap` or `/lgtm-not` if you like; just sync the latest `jfdi` and `fafo` `SKILL.md` files when you install.

---

## Suggested flow by phase

Use as a menu, not a mandatory ceremony.

| Phase | Skill | Effect |
|-------|-------|--------|
| Start work | `/jfdi` | Stop re-confirming and megaplanning; **shortest path**, minimal files touched, tools first. |
| Ground truth | `/rtfm` | Read source/docs/types before asserting behavior—no memory-only API answers. |
| Verify | `/fafo` | Run commands/tests; paste real output; **no** “should work” without evidence. |
| Too fancy | `/midwit` or `/cringe` | “Intern-sized” solution or a taste pass on recent code. |
| Excuses | `/cope` | Retract hand-wavy limitations; give Easy/Medium/Hard options that are actually actionable. |
| Wrong track | `/ngmi` | Force multiple genuinely different approaches and pick one. |
| Unclear root cause | `/wtf` | Freeze risky edits; explain *why* with file:line and evidence. |

---

## Minimal example dialogue

**You:** Add `--dry-run` to this script; don’t touch anything else. `/jfdi`

**You:** You said it’s fixed—run it locally and paste the terminal output. `/fafo`

**You:** The naming and abstraction here are awkward—clean it up per `/cringe`.

---

## Troubleshooting

- **Skill doesn’t seem active**: Confirm `~/.cursor/skills/<name>/SKILL.md` is up to date; open a new Agent session; if needed, add trigger phrases to that skill’s `description`.
- **Team mismatch**: Commit the same `SKILL.md` set under the repo’s `.cursor/skills/`.

Full command list and design notes: [`README.md`](../README.md).

---

## See also

| Path | Description |
|------|-------------|
| [`README.zh.md`](../README.zh.md) | Full command matrix (Chinese) |
| [`README.md`](../README.md) | Full command matrix (English) |
| [`docs/guide.zh.md`](guide.zh.md) | 中文指引 |
