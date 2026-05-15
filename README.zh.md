# bonk — 叫醒 agent，少说废话

这是一组 **鞭子型技能（whip-cracking skills）**：尽量贴近你在工作里真实会甩出去的那种短、硬反馈。  
每个技能是一个 **语义按钮**（semantic button）：打出短词，agent 就进入对应工作模式，**没有商量**。

[English README](README.md) · [详细指引（中文）](docs/guide.zh.md)

如何触发：

- 直接打斜杠命令：`/gfy`、`/wtf`、`/stfu`、…  
- 或用自然语言说相近意思：`「重做」`、`「搞什么」`、`「废话少点」` —— 与各 skill 的 `description` 对上就会触发。  
- 可以 **叠放**：例如 `/stfu /jfdi`（闭嘴 + 现在就干）、`/brrr /jfdi`（拉满并行 + 最短路径）。

---

## 🥊 第一类：质量拒收（这稿我不收）

| 命令 | 英文俗称 | 强制行为 |
|------|----------|----------|
| `/gfy` | Go fuck yourself | 否定最近一次产出，换角度重做；不得给原版辩护。 |
| `/cringe` | Cringe | 对近期代码做 6 维品味审计（命名 / 抽象 / 过度设计 / 重复 / 死代码 / 风格），须全部过关。 |
| `/skill-issue` | Skill issue | 禁止甩锅环境、工具、库或用户；根因须指向自身操作或理解。 |

## ⚡ 第二类：行动驱动（少扯多做）

| 命令 | 英文俗称 | 强制行为 |
|------|----------|----------|
| `/jfdi` | Just Fucking Do It | 别再问 / 别再规划；**只做最短路径** —— 立刻执行，禁止顺手扩张范围。正文 **3 行内** 须出现首次工具调用。 |
| `/stfu` | Shut The Fuck Up | 每次回复正文 ≤ 3 行：不要开场白、不要长篇总结、不要多解释。 |
| `/brrr` | Money Printer Go Brrr | 并行拉满：无依赖的工具同批调用；能开子任务就开。 |
| `/yolo` | You Only Live Once | 非必要不确认，可直接执行提交 / 部署等；仅少数红线（如强推 main、清空家目录、冲生产等）仍须确认。 |

## 🔍 第三类：求真（不对劲）

| 命令 | 英文俗称 | 强制行为 |
|------|----------|----------|
| `/wtf` | What The Fuck | **先停手改**。讲清根因（文件:行号 + 证据）再动。 |
| `/sus` | Suspicious | 列出 ≥3 条可证伪假设，逐条标 ✅/❌/❓ 并附证据。 |
| `/fafo` | Fuck Around and Find Out | 真跑 / 真读 / 真验证，贴上输出；禁止「应该好了」式 **未经验收** 的收尾。（已合并原「looks good 不算数」类要求。） |
| `/rtfm` | Read The Fucking Manual | 禁止凭记忆答 API；先读源码 / 文档 / 类型定义，并引用摘录。 |
| `/cap` | Cap（≈ 胡说） | 抽取上一轮所有事实陈述，标 ✅ 已核实 / ❌ 撤回 / ❓ 待证；仅用 ✅ 重写。 |

## 🔄 第四类：纠偏（路走岔了）

| 命令 | 英文俗称 | 强制行为 |
|------|----------|----------|
| `/ngmi` | Not Gonna Make It | 否决当前路线 —— 给 2–3 条 **本质不同** 的备选 + 你的选择 + 最大风险。 |
| `/cope` | Cope | 收回「已知限制」「trade-off」「用户其实不需要」式借口；给 Easy / Medium / Hard 可执行方案。 |
| `/rage-quit` | Rage quit | 重置会话方向：重读原始需求、复述、承认走偏、列出环境状态。 |
| `/ratio` | Getting ratio'd | 用户举了反例 —— 明确认输、指出哪步推理错了、更新模型再继续。 |

## 🪓 第五类：复杂度控制（别整花活）

| 命令 | 英文俗称 | 强制行为 |
|------|----------|----------|
| `/midwit` | Midwit | 方案过度设计 —— 产出「实习生 30 行版」，对照砍掉了什么。 |
| `/touch-grass` | Touch grass | 别堆抽象；最直给解法。**禁止**：新依赖 / 新文件 / 新抽象 / 为未来场景预设计。 |
| `/srs` | Be serious | 禁止车轱辘话（可能、也许、看情况…）；给明确结论。 |

## ✅ 第六类：正向反馈

| 命令 | 英文俗称 | 强制行为 |
|------|----------|----------|
| `/based` | Based | 把被表扬的具体行为记入 `[SESSION PREF]`，并写出你不再做的反面行为。 |

---

## 扩展 / 候选（另 9 个）

| 命令 | 英文俗称 | 用途 |
|------|----------|------|
| `/iykyk` | If You Know You Know | 按惯例直接做，少解释 |
| `/tldr` | Too Long; Didn't Read | 把上一轮长文 / 长文档压到 ≤3 行 |
| `/eli5` | Explain Like I'm 5 | 用日常类比重讲，少术语 |
| `/imo` | （反讽）禁止 "in my opinion" | 禁止软绵绵 hedge，陈述事实或明确建议 |
| `/wdym` | What Do You Mean | 上一轮含糊 —— 换成具体名词 / 数字 / 动作 |
| `/ftfy` | Fixed That For You | 用户给了修正版 —— 采纳、反思错在哪、按用户版继续 |
| `/fml` | Fuck My Life | 老问题复发 —— 道歉 + 短 post-mortem + 慢/快路径选择 |
| `/copium` | Cope + Opium | 别自我麻醉 —— 列乐观话、最坏情况、再继续前的兜底 |
| `/dgaf` | Don't Give A Fuck | 原型 / spike：只保 happy path，文件头标明可弃 |

---

## 设计原则

1. **粗口是壳，协议是核。** 不是教模型骂人，而是把最有效的「上司 / 队友式」反馈编码成必须遵守的工作模式。  
2. **强硬 > 客气。** 每个 `SKILL.md` 都有硬禁令与「红旗想法」表，专门堵 agent 耍滑的路径。  
3. **可叠放。** 命令大体正交：`/stfu /brrr` = 少废话 + 并行；`/wtf /rtfm` = 讲根因前先读源码。  
4. **不是演段子。** 用户打 `/gfy` 时是认真要你推倒重来；每条技能的语气是为这份严肃性服务的。

---

## 安装

每个命令对应一个目录，内含 `SKILL.md`。安装方式就是把每个技能目录复制到对应 agent runtime 会扫描的位置：

| Runtime | 个人全局安装目录 | 仓库内安装目录 |
|---------|------------------|----------------|
| Cursor | `~/.cursor/skills/<技能名>/` | `.cursor/skills/<技能名>/` |
| Claude Code | `~/.claude/skills/<技能名>/` | `.claude/skills/<技能名>/` |
| Codex | `~/.agents/skills/<技能名>/` | `.agents/skills/<技能名>/` |
| opencode | `~/.config/opencode/skills/<技能名>/` | `.opencode/skills/<技能名>/` |

在 **仓库根目录**（与「本文件」、`bonk-skills/` 子目录同级）执行；先选择目标目录：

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

若与已有技能 ID 冲突，可覆盖或改名。  
**仅本仓库使用**：把 `target` 改成上表里的仓库内安装目录，例如 Codex 用 `.agents/skills`。

不要往 `~/.cursor/skills-cursor/` 里装自定义技能（留给 Cursor 内置）。

---

## 目录结构

```
bonk-skills/                 ← 本 README.zh.md 与 README.md 位于上一级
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

（说明：原独立的 `asap`、`lgtm-not` 已分别并入 `jfdi` 与 `fafo`，触发词仍可在对应 `SKILL.md` 的 `description` 里作为别名匹配。）
