# Bonk Skills 使用指引（中文）

本指引说明如何在 **Cursor**、**Claude Code**、**Codex**、**opencode** 及其他支持 Agent Skills 的环境里安装、触发和组合使用本仓库的 **bonk-skills**。

---

## 它是什么

Bonk-skills 是一组 **Agent Skills**：每个技能是一个目录里的 `SKILL.md`，通过 YAML 中的 `description` 被模型匹配。目的是把你在真实协作里常用的「短指令」固定成可复用的工作模式——例如少废话、先验证、别 over-engineer、别甩锅。

粗口是外壳，**内核是强制行为协议**（硬禁令、输出格式、自检表）。

---

## 安装

每个技能的安装方式都是复制整个技能目录（包括 `SKILL.md`）到对应 agent runtime 会扫描的位置。

### 个人全局（所有项目可用）

| Runtime | 个人全局安装目录 |
|---------|------------------|
| Cursor | `~/.cursor/skills/<name>/` |
| Claude Code | `~/.claude/skills/<name>/` |
| Codex | `~/.agents/skills/<name>/` |
| opencode | `~/.config/opencode/skills/<name>/` |

在仓库根目录（与顶层 `README.md` 同级、内含 `bonk-skills/` 子目录）执行：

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

若旧版曾安装过已删除的技能目录（如单独的 `asap`、`lgtm-not`），可手动删除以免混淆：

```bash
rm -rf ~/.cursor/skills/asap ~/.cursor/skills/lgtm-not
```

### 仅当前仓库

将同上结构复制到对应仓库内目录，便于团队共享同一套行为：

| Runtime | 仓库内安装目录 |
|---------|----------------|
| Cursor | `.cursor/skills/<name>/` |
| Claude Code | `.claude/skills/<name>/` |
| Codex | `.agents/skills/<name>/` |
| opencode | `.opencode/skills/<name>/` |

**注意：** 不要把自定义技能放到 `~/.cursor/skills-cursor/`，该路径留给 Cursor 内置技能。

安装后新开一条 agent 对话，或重载窗口，便于技能列表刷新。

---

## 如何触发

1. **斜杠命令**：在对话里输入 `/jfdi`、`/fafo`、`/wtf` 等（与目录名一致）。
2. **自然语言**：例如「别问了直接做」「实际跑一下看输出」「这话啥意思」——与各 skill 的 `description` 中的触发词对应时，模型会选用该技能。
3. **可叠放**：同一条消息里写多个，例如 `/stfu /jfdi`（少废话 + 立刻执行）、`/brrr /jfdi`（并行 + 最短路径）。

完整命令表见仓库根目录 [`README.zh.md`](../README.zh.md)（中文）或 [`README.md`](../README.md)（英文）。

---

## 已合并的技能（迁移说明）

以下旧命令名仍可在 **新技能的 `description` 里作为别名**被匹配，但仓库里不再单独提供目录：

| 过去 | 现在 |
|------|------|
| `/asap`（最短路径、禁止顺手重构） | 并入 **`/jfdi`** |
| `/lgtm-not`（禁止「应该行了」、必须验证） | 并入 **`/fafo`** |

习惯说 `/asap` 或 `/lgtm-not` 的用户无需改口，继续用即可；安装时只需同步最新的 `jfdi` 与 `fafo` 的 `SKILL.md`。

---

## 推荐用法：按阶段选技能

以下为常见节奏，可按需裁剪。

| 阶段 | 建议 | 作用 |
|------|------|------|
| 开工 | `/jfdi` | 停止反复确认与长篇计划；**最短路径**改最少文件，先动手。 |
| 查事实 | `/rtfm` | 先读源码/文档/类型，再写结论，禁止纯靠记忆猜 API。 |
| 验证 | `/fafo` | 必须跑命令或测试，贴真实输出；**禁止**未验证就「应该可以了」。 |
| 代码太花 | `/midwit` 或 `/cringe` | 简化到「能用的朴素版」或做品味审查。 |
| 模型找借口 | `/cope` | 禁止用「已知限制」糊弄，要给出可执行档位的方案。 |
| 方向错了 | `/ngmi` | 要求多条本质不同的备选路线并做取舍。 |
| 根因不清 | `/wtf` | 先停手改代码，用证据讲清楚为什么会这样。 |

---

## 最短示例对话

**你：** 给这个脚本加一个 `--dry-run`，别动别的。`/jfdi`

**你：** 你刚说修好了，在本地跑一遍并把终端输出贴出来。`/fafo`

**你：** 这段命名和抽象太别扭，按 `/cringe` 收一收。

---

## 故障排除

- **技能似乎没生效**：检查 `~/.cursor/skills/<name>/SKILL.md` 是否为最新；新开 Agent 会话；必要时加强该技能文件里 `description` 的触发短语。
- **和团队不一致**：把同一批 `SKILL.md` 放进仓库的 `.cursor/skills/` 并纳入版本管理。

更完整的命令清单与设计理念见 [`README.zh.md`](../README.zh.md) 或 [`README.md`](../README.md)。

---

## 相关文件

| 路径 | 说明 |
|------|------|
| [`README.zh.md`](../README.zh.md) | 中文命令总表与目录结构 |
| [`README.md`](../README.md) | 英文主页 |
| [`docs/guide.en.md`](guide.en.md) | English guide |
