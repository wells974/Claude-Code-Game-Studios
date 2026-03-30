# 升级 Claude Code Game Studios

本指南涵盖了如何将你现有的游戏项目仓库从该模板的一个版本升级到下一个版本。

**查找你当前的版本**，请在你的 Git 日志中执行：
```bash
git log --oneline | grep -i "release\|setup"
```
或者检查 `README.md` 中的版本徽章。

---

## 目录

- [升级策略](#升级策略)
- [v0.2.0 → v0.3.0](#v020--v030)
- [v0.1.0 → v0.2.0](#v010--v020)

---

## 升级策略

有三种方法可以拉取模板的更新。请根据你的仓库设置方式进行选择。

### 策略 A — Git 远程合并（推荐）

最适用情况：你克隆了该模板，并在其基础上进行了自己的提交。

```bash
# 添加模板作为远程仓库（一次性设置）
git remote add template https://github.com/Donchitos/Claude-Code-Game-Studios.git

# 获取新版本
git fetch template main

# 合并到你的分支
git merge template/main --allow-unrelated-histories
```

Git 只会在模板和你*都*修改过的文件中标记冲突。解决每一个冲突——保留你的游戏内容，同时采纳架构和结构上的改进。然后提交合并。

**提示：** 最有可能发生冲突的文件是 `CLAUDE.md` 和 `.claude/docs/technical-preferences.md`，因为你已经用自己的引擎和项目设置填充了它们。保留你的内容；接受结构的变更。

---

### 策略 B — 挑选特定提交 (Cherry-pick)

最适用情况：你只想要一个特定的功能（例如，只需要新技能，而不需要完整更新）。

```bash
git remote add template https://github.com/Donchitos/Claude-Code-Game-Studios.git
git fetch template main

# 挑选你想要的特定提交
git cherry-pick <commit-sha>
```

每个版本的提交 SHA 均列在下方对应的版本部分中。

---

### 策略 C — 手动复制文件

最适用情况：你没有使用 Git 来设置模板（只是下载了 zip 文件）。

1. 将新版本下载或克隆到你的仓库旁边。
2. 直接复制列在 **“可安全覆盖”** 下的文件。
3. 对于列在 **“需小心合并”** 下的文件，请并排打开两个版本并手动合并结构上的更改，同时保留你的内容。

---

## v0.2.0 → v0.3.0

**发布日期：** 2026-03-09
**提交范围：** `e289ce9..HEAD`
**关键主题：** `/design-system` GDD 编写、`/map-systems` 重命名、自定义状态栏

### 破坏性变更

#### `/design-systems` 重命名为 `/map-systems`

为了表意更清晰（分解 = *映射(mapping)*，而不是 *设计(designing)*），`/design-systems` 技能被重命名为 `/map-systems`。

**需要采取的行动：** 更新任何调用了 `/design-systems` 的文档、笔记或脚本。新的调用方式为 `/map-systems`。

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新技能** | `/design-system`（引导式 GDD 编写，逐节进行） |
| **重命名技能** | `/design-systems` → `/map-systems`（破坏性重命名） |
| **新文件** | `.claude/statusline.sh`，`.claude/settings.json` 状态栏配置 |
| **技能更新** | `/gate-check` — 在通过时写入 `production/stage.txt`，新增阶段定义 |
| **技能更新** | `brainstorm`、`start`、`design-review`、`project-stage-detect`、`setup-engine` — 交叉引用修复 |
| **错误修复** | `log-agent.sh`、`validate-commit.sh` — 修复钩子执行问题 |
| **文档** | 新增 `UPGRADING.md`，更新 `README.md`，更新 `WORKFLOW-GUIDE.md` |

---

### 文件：可安全覆盖

**需要添加的新文件：**
```
.claude/skills/design-system/SKILL.md
.claude/statusline.sh
```

**需覆盖的现有文件（无用户内容）：**
```
.claude/skills/map-systems/SKILL.md      ← 原为 design-systems/SKILL.md
.claude/skills/gate-check/SKILL.md
.claude/skills/brainstorm/SKILL.md
.claude/skills/start/SKILL.md
.claude/skills/design-review/SKILL.md
.claude/skills/project-stage-detect/SKILL.md
.claude/skills/setup-engine/SKILL.md
.claude/hooks/log-agent.sh
.claude/hooks/validate-commit.sh
README.md
docs/WORKFLOW-GUIDE.md
UPGRADING.md
```

**删除（被重命名替代）：**
```
.claude/skills/design-systems/   ← 整个目录；被 map-systems/ 替代
```

---

### 文件：需小心合并

#### `.claude/settings.json`

新版本添加了一个指向 `.claude/statusline.sh` 的 `statusLine` 配置块。如果你没有自定义过 `settings.json`，则可以安全地覆盖。否则，请手动添加此代码块：

```json
"statusLine": {
  "script": ".claude/statusline.sh"
}
```

---

### 新功能

#### 自定义状态栏

`.claude/statusline.sh` 会在终端状态栏中显示包含 7 个阶段的生产管线面包屑导航：

```
ctx: 42% | claude-sonnet-4-6 | Systems Design
```

在 Production（制作）、Polish（打磨）和 Release（发布）阶段，如果存在 `<!-- STATUS -->` 块，它还会显示来自 `production/session-state/active.md` 的活动 Epic/功能/任务：

```
ctx: 42% | claude-sonnet-4-6 | Production | Combat System > Melee Combat > Hitboxes
```

当前阶段会从项目产物中自动检测，或者也可以通过向 `production/stage.txt` 写入阶段名称来进行固定。

#### `/gate-check` 阶段推进

当确认关卡为 PASS（通过）裁决时，`/gate-check` 现在会将新的阶段名称写入 `production/stage.txt`。这会立即更新所有未来会话的状态栏，而无需手动编辑文件。

---

### 升级后

1. **删除旧的技能目录：**
   ```bash
   rm -rf .claude/skills/design-systems/
   ```

2. **测试状态栏**，通过启动一个 Claude Code 会话——你应该在终端底部看到阶段面包屑导航。

3. **验证钩子执行** 是否仍然正常工作：
   ```bash
   bash .claude/hooks/log-agent.sh '{}' '{}'
   bash .claude/hooks/validate-commit.sh '{}' '{}'
   ```

---

## v0.1.0 → v0.2.0

**发布日期：** 2026-02-21
**提交范围：** `ad540fe..e289ce9`
**关键主题：** 上下文弹性、AskUserQuestion 集成、`/map-systems` 技能

### 变更内容

| 类别 | 变更 |
|----------|---------|
| **新技能** | `/start`（引导入门）、`/map-systems`（系统分解）、`/design-system`（引导式 GDD 编写） |
| **新钩子** | `session-start.sh`（恢复）、`detect-gaps.sh`（缺口检测） |
| **新模板** | `systems-index.md`、3 个协作协议模板 |
| **上下文管理** | 重大重写 — 添加了基于文件的状态策略 |
| **智能体更新** | 14 个设计/创意智能体 — 集成了 AskUserQuestion |
| **技能更新** | 所有 7 个 `team-*` 技能 + `brainstorm` — 在阶段过渡时使用 AskUserQuestion |
| **CLAUDE.md** | 从约 159 行精简至约 60 行；使用了 5 个文档导入代替 10 个 |
| **钩子更新** | 所有 8 个钩子 — 修复了 Windows 兼容性，增加了新功能 |
| **文档移除** | `docs/IMPROVEMENTS-PROPOSAL.md`、`docs/MULTI-STAGE-DOCUMENT-WORKFLOW.md` |

---

### 文件：可安全覆盖

这些纯粹是基础架构文件——你没有自定义过它们。可以直接复制新版本，对你的项目内容没有任何风险。

**需要添加的新文件：**
```
.claude/skills/start/SKILL.md
.claude/skills/map-systems/SKILL.md
.claude/skills/design-system/SKILL.md
.claude/docs/templates/systems-index.md
.claude/docs/templates/collaborative-protocols/design-agent-protocol.md
.claude/docs/templates/collaborative-protocols/implementation-agent-protocol.md
.claude/docs/templates/collaborative-protocols/leadership-agent-protocol.md
.claude/hooks/detect-gaps.sh
.claude/hooks/session-start.sh
production/session-state/.gitkeep
docs/examples/README.md
.github/ISSUE_TEMPLATE/bug_report.md
.github/ISSUE_TEMPLATE/feature_request.md
.github/PULL_REQUEST_TEMPLATE.md
```

**需覆盖的现有文件（无用户内容）：**
```
.claude/skills/brainstorm/SKILL.md
.claude/skills/design-review/SKILL.md
.claude/skills/gate-check/SKILL.md
.claude/skills/project-stage-detect/SKILL.md
.claude/skills/setup-engine/SKILL.md
.claude/skills/team-audio/SKILL.md
.claude/skills/team-combat/SKILL.md
.claude/skills/team-level/SKILL.md
.claude/skills/team-narrative/SKILL.md
.claude/skills/team-polish/SKILL.md
.claude/skills/team-release/SKILL.md
.claude/skills/team-ui/SKILL.md
.claude/hooks/log-agent.sh
.claude/hooks/pre-compact.sh
.claude/hooks/session-stop.sh
.claude/hooks/validate-assets.sh
.claude/hooks/validate-commit.sh
.claude/hooks/validate-push.sh
.claude/rules/design-docs.md
.claude/docs/hooks-reference.md
.claude/docs/skills-reference.md
.claude/docs/quick-start.md
.claude/docs/directory-structure.md
.claude/docs/context-management.md
docs/COLLABORATIVE-DESIGN-PRINCIPLE.md
docs/WORKFLOW-GUIDE.md
README.md
```

**需覆盖的智能体文件**（如果你没有在其中写入自定义提示词）：
```
.claude/agents/art-director.md
.claude/agents/audio-director.md
.claude/agents/creative-director.md
.claude/agents/economy-designer.md
.claude/agents/game-designer.md
.claude/agents/level-designer.md
.claude/agents/live-ops-designer.md
.claude/agents/narrative-director.md
.claude/agents/producer.md
.claude/agents/systems-designer.md
.claude/agents/technical-director.md
.claude/agents/ux-designer.md
.claude/agents/world-builder.md
.claude/agents/writer.md
```

如果你*确实*自定义过智能体提示词，请参阅下方的“需小心合并”。

---

### 文件：需小心合并

这些文件既包含模板结构，也包含你特定于项目的内容。
**不要**覆盖它们——请手动合并变更。

#### `CLAUDE.md`

模板版本已从约 159 行精简至约 60 行。关键的结构变更：移除了 5 个文档导入，因为它们无论如何都会被 Claude Code 自动加载（agent-roster、skills-reference、hooks-reference、rules-reference、review-workflow）。

**需要保留你版本中的哪些内容：**
- `## Technology Stack`（技术栈）部分（你对引擎/语言的选择）
- 你添加的任何特定于项目的内容

**需要采纳新版本中的哪些内容：**
- 更精简的导入列表（如果存在，请删除那 5 个多余的 `@` 导入）
- 更新的协作协议表述

#### `.claude/docs/technical-preferences.md`

如果你运行过 `/setup-engine`，该文件包含了你的引擎配置、命名规范和性能预算。请全部保留。模板版本只是一个空占位符。

#### `.claude/docs/templates/game-concept.md`

微小的结构更新 — 添加了一个指向 `/map-systems` 的 `## Next Steps`（下一步）部分。如果你想要更新后的指南，可以将该部分添加到你的副本中，但这不是必须的。

#### `.claude/settings.json`

检查新版本是否添加了你想要的任何权限规则。变更很小（架构更新）。如果你没有自定义过 `settings.json`，则可以安全地覆盖。

#### 自定义智能体文件

如果你已向任何智能体 `.md` 文件添加了项目特定的知识或自定义行为，请执行差异对比并手动添加新的 AskUserQuestion 集成部分，而不是直接覆盖。每个智能体中的变化是系统提示词末尾添加了一个标准化的协作协议块。

---

### 文件：删除

这些文件在 v0.2.0 中已被移除。如果你的仓库中存在这些文件，你可以安全地将它们删除——它们已被组织得更好的替代品所取代。

```
docs/IMPROVEMENTS-PROPOSAL.md      → 被 WORKFLOW-GUIDE.md 取代
docs/MULTI-STAGE-DOCUMENT-WORKFLOW.md → 内容合并到了 context-management.md 中
```

---

### 升级后

1. **运行 `/project-stage-detect`** 以验证系统是否能使用新的检测逻辑正确读取你的项目。

2. **运行 `/start`** 一次（如果你还没有使用过）——它现在能正确识别你所处的阶段，并跳过你已经完成的引导步骤。

3. **检查 `production/session-state/`** 是否存在并且被 Git 忽略：
   ```bash
   ls production/session-state/
   cat .gitignore | grep session-state
   ```

4. **测试钩子执行** — 如果你在 Windows 上，验证新钩子是否能在 Git Bash 中无错误运行：
   ```bash
   bash .claude/hooks/detect-gaps.sh '{}' '{}'
   bash .claude/hooks/session-start.sh '{}' '{}'
   ```

---

*未来的每个版本都将在本文件中拥有自己的专属部分。*
