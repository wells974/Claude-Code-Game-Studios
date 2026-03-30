<p align="center">
  <h1 align="center">Codex Game Studios</h1>
  <p align="center">
    将单次的 Codex 会话转变为一个完整的游戏开发工作室。
    <br />
    53 个智能体。37 个工作流。一个协同工作的 AI 团队。
  </p>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT License"></a>
  <a href=".claude/agents"><img src="https://img.shields.io/badge/agents-53-blueviolet" alt="53 Agents"></a>
  <a href=".agents/skills"><img src="https://img.shields.io/badge/skills-37-green" alt="37 Skills"></a>
  <a href=".claude/hooks"><img src="https://img.shields.io/badge/hooks-8-orange" alt="8 Hooks"></a>
  <a href=".claude/rules"><img src="https://img.shields.io/badge/rules-11-red" alt="11 Rules"></a>
  <a href="https://openai.com/codex/get-started/"><img src="https://img.shields.io/badge/built%20for-Codex-10a37f" alt="Built for Codex"></a>
  <a href="https://ko-fi.com/donchitos"><img src="https://img.shields.io/badge/Ko--fi-Support%20this%20project-ff5e5b?logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
</p>

---

## 存在意义

用 AI 独立开发游戏非常强大——但单一的聊天会话缺乏结构。没有人阻止你硬编码魔法数字、跳过设计文档或编写意大利面条式的代码。没有 QA 检查，没有设计评审，也没有人问“这真的符合游戏的愿景吗？”

**Codex Game Studios** 通过为你的 AI 会话提供真实工作室的结构来解决这个问题。你得到的不再是一个通用的助手，而是 53 个专门的智能体，它们按照工作室的层级组织——守护愿景的总监，负责各自领域的部门主管，以及执行具体工作的专家。每个智能体都有明确的职责、升级路径和质量把控关卡。

结果是：你仍然做每一个决定，但现在你拥有了一个团队，他们会提出正确的问题，及早发现错误，并使你的项目从最初的头脑风暴到最终发布都保持井井有条。

---

## 目录

- [包含内容](#包含内容)
- [工作室层级](#工作室层级)
- [技能工作流](#技能工作流)
- [快速开始](#快速开始)
- [升级指南](#升级指南)
- [项目结构](#项目结构)
- [工作原理](#工作原理)
- [设计理念](#设计理念)
- [自定义配置](#自定义配置)
- [平台支持](#平台支持)
- [社区](#社区)
- [开源协议](#开源协议)

---

## 包含内容

| 类别 | 数量 | 描述 |
|----------|-------|-------------|
| **智能体 (Agents)** | 53 | 涵盖设计、编程、美术、音频、叙事、QA 和制作的专业子智能体 |
| **技能 (Skills)** | 37 | 用于常见工作流的技能调用（`$start`、`$sprint-plan`、`$code-review`、`$brainstorm` 等） |
| **钩子 (Hooks)** | 8 | 对提交、推送、资产变更、会话生命周期、智能体审计和缺口检测进行自动验证 |
| **规则 (Rules)** | 11 | 基于路径的编码标准，在编辑游戏玩法、引擎、AI、UI、网络代码等时强制执行 |
| **模板 (Templates)** | 29 | 用于 GDD、ADR、冲刺计划、经济模型、派系设计等的文档模板 |

## 工作室层级

智能体被组织成三个层级，与真实工作室的运作方式相匹配：

```
第一层级 — 总监 (gpt-5.4)
  创意总监 (creative-director)    技术总监 (technical-director)    制作人 (producer)

第二层级 — 部门主管 (gpt-5.3-codex)
  游戏设计师 (game-designer)        主程序员 (lead-programmer)       艺术总监 (art-director)
  音频总监 (audio-director)       叙事总监 (narrative-director)    QA主管 (qa-lead)
  发布经理 (release-manager)      本地化主管 (localization-lead)

第三层级 — 专家 (gpt-5.3-codex / gpt-5.1-codex-mini)
  玩法程序员 (gameplay-programmer)  引擎程序员 (engine-programmer)     AI程序员 (ai-programmer)
  网络程序员 (network-programmer)   工具程序员 (tools-programmer)      UI程序员 (ui-programmer)
  系统设计师 (systems-designer)     关卡设计师 (level-designer)        经济设计师 (economy-designer)
  技术美术 (technical-artist)     音效设计师 (sound-designer)        编剧 (writer)
  世界构建师 (world-builder)        UX设计师 (ux-designer)           原型设计师 (prototyper)
  性能分析师 (performance-analyst)  DevOps工程师 (devops-engineer)       分析工程师 (analytics-engineer)
  安全工程师 (security-engineer)    QA测试员 (qa-tester)             无障碍专家 (accessibility-specialist)
  在线运营设计师 (live-ops-designer)    社区经理 (community-manager)
```

### 引擎专家

该模板包含适用于四类常用引擎的智能体集。请使用与你的项目相匹配的集合：

| 引擎 | 主管智能体 | 子领域专家 |
|--------|-----------|-----------------|
| **Godot 4** | `godot-specialist` | GDScript, Shaders, GDExtension |
| **Cocos Creator 3.8 LTS** | `cocos-specialist` | `cocos-typescript-specialist`, `cocos-ui-specialist`, `cocos-rendering-specialist`, `cocos-asset-specialist` |
| **Unity** | `unity-specialist` | DOTS/ECS, Shaders/VFX, Addressables, UI Toolkit |
| **Unreal Engine 5** | `unreal-specialist` | GAS, Blueprints, Replication, UMG/CommonUI |

其中 Cocos Creator 3.8 LTS 现已提供完整的专业子专家链路：

- `cocos-typescript-specialist` — TypeScript 组件、生命周期、输入与事件流
- `cocos-ui-specialist` — Canvas、Widget、SafeArea、屏幕适配与 HUD/UI 交互
- `cocos-rendering-specialist` — Builtin / CRP、材质、后处理与渲染性能
- `cocos-asset-specialist` — `assetManager`、Asset Bundle、资源释放、热更新与内容分发

## 技能工作流

在 Codex 中可以直接点名技能，或用自然语言要求执行对应工作流，即可访问全部 37 项技能：

**评审与分析**
`$design-review` `$code-review` `$balance-check` `$asset-audit` `$scope-check` `$perf-profile` `$tech-debt`

**制作**
`$sprint-plan` `$milestone-review` `$estimate` `$retrospective` `$bug-report`

**项目管理**
`$start` `$project-stage-detect` `$reverse-document` `$gate-check` `$map-systems` `$design-system`

**发布**
`$release-checklist` `$launch-checklist` `$changelog` `$patch-notes` `$hotfix`

**创意**
`$brainstorm` `$playtest-report` `$prototype` `$onboard` `$localize`

**团队协作**（协调多个智能体完成单一功能）
`$team-combat` `$team-narrative` `$team-ui` `$team-release` `$team-polish` `$team-audio` `$team-level`

## 快速开始

### 前置要求

- [Git](https://git-scm.com/)
- [Codex CLI](https://help.openai.com/en/articles/11096431-openai-codex-ci-getting-started) (`npm install -g @openai/codex`)
- **推荐**：[jq](https://jqlang.github.io/jq/)（用于钩子验证）和 Python 3（用于 JSON 验证）

所有钩子在缺少可选工具时都会优雅地降级——不会破坏任何东西，只是失去验证功能。

### 安装设置

1. **克隆或作为模板使用**：
   ```bash
   git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
   cd my-game
   ```

2. **打开 Codex** 并启动会话：
   ```bash
   codex
   ```

3. **完成登录** — 首次启动时按提示使用 ChatGPT 账号登录，或预先配置 API key。

4. **运行 `$start`** — 系统会询问你当前所处的阶段（毫无头绪、模糊概念、清晰设计、已有工作成果）并引导你进入正确的工作流。不作任何预设假设。

   或者，如果你已经知道需要什么，可以直接跳转到特定技能：
   - `$brainstorm` — 从零开始探索游戏创意
   - `$setup-engine godot 4.6` — 如果你已经确定，配置你的引擎
   - `$project-stage-detect` — 分析现有项目

## 升级指南

如果你已经在使用此模板的旧版本，请参阅 [UPGRADING.md](UPGRADING.md) 获取逐步迁移说明、版本变更详情，以及哪些文件可以安全覆盖，哪些需要手动合并的指导。

## 项目结构

```
AGENTS.md                           # Codex 主说明文件
.agents/
  skills/                           # 37 个斜杠命令（每个技能一个子目录）
.claude/
  settings.json                     # 钩子、权限、安全规则
  agents/                           # 53 个智能体定义（Markdown + YAML frontmatter）
  hooks/                            # 8 个钩子脚本（Bash，跨平台）
  rules/                            # 11 个基于路径的编码标准
  docs/
    quick-start.md                  # 详细使用指南
    agent-roster.md                 # 包含各自领域的完整智能体列表
    agent-coordination-map.md       # 委派和升级路径
    setup-requirements.md           # 前置要求和平台说明
    templates/                      # 29 个文档模板
src/                                # 游戏源代码
assets/                             # 美术、音频、VFX、着色器、数据文件
design/                             # GDD、叙事文档、关卡设计
docs/                               # 技术文档和 ADR
tests/                              # 测试套件
tools/                              # 构建和流水线工具
prototypes/                         # 废弃原型（与 src/ 隔离）
production/                         # 冲刺计划、里程碑、发布跟踪
```

## 工作原理

### 智能体协同

智能体遵循结构化的委派模型：

1. **垂直委派** — 总监委派给主管，主管委派给专家
2. **水平咨询** — 同层级的智能体可以互相咨询，但不能做出具有约束力的跨领域决定
3. **冲突解决** — 分歧向上升级给共同的上级（设计问题找 `creative-director`，技术问题找 `technical-director`）
4. **变更传播** — 跨部门变更由 `producer`（制作人）协调
5. **领域边界** — 未经明确委派，智能体不得修改其领域之外的文件

### 协作而非自治

这**不是**一个自动驾驶系统。每个智能体都遵循严格的协作协议：

1. **询问** — 智能体在提出解决方案之前会先提问
2. **提供选项** — 智能体提供 2-4 个选项并列出优缺点
3. **由你决定** — 始终由用户做最终决定
4. **起草** — 智能体在定稿前会展示工作成果
5. **批准** — 没有你的签字认可，任何内容都不会被写入

你始终保持控制权。智能体提供的是结构和专业知识，而不是自主权。

### 自动化安全机制

**钩子 (Hooks)** 在每次会话中自动运行：

| 钩子 | 触发条件 | 功能说明 |
|------|---------|--------------|
| `validate-commit.sh` | `git commit` | 检查硬编码值、TODO 格式、JSON 有效性、设计文档结构 |
| `validate-push.sh` | `git push` | 在推送到受保护分支时发出警告 |
| `validate-assets.sh` | 写入 `assets/` 文件 | 验证命名规范和 JSON 结构 |
| `session-start.sh` | 会话开启 | 加载冲刺上下文和最近的 Git 活动 |
| `detect-gaps.sh` | 会话开启 | 检测新项目（建议运行 `$start`）并在有代码/原型时检测缺失的文档 |
| `pre-compact.sh` | 上下文压缩 | 保留会话进度笔记 |
| `session-stop.sh` | 会话关闭 | 记录已完成的成就 |
| `log-agent.sh` | 智能体生成 | 所有子智能体调用的审计跟踪 |

`settings.json` 中的**权限规则**自动允许安全操作（git status、运行测试），并阻止危险操作（强制推送、`rm -rf`、读取 `.env` 文件）。

### 基于路径的规则

根据文件位置自动强制执行编码标准：

| 路径 | 强制要求 |
|------|----------|
| `src/gameplay/**` | 数据驱动的值，使用增量时间(delta time)，无 UI 引用 |
| `src/core/**` | 热路径(hot paths)零分配，线程安全，API 稳定性 |
| `src/ai/**` | 性能预算，可调试性，数据驱动参数 |
| `src/networking/**` | 服务器权威，版本化消息，安全性 |
| `src/ui/**` | 不拥有游戏状态，为本地化准备，无障碍访问 |
| `design/gdd/**` | 必需的 8 个部分，公式格式，边缘情况 |
| `tests/**` | 测试命名，覆盖率要求，夹具(fixture)模式 |
| `prototypes/**` | 放宽的标准，需要 README，记录假设 |

## 设计理念

此模板植根于专业的游戏开发实践：

- **MDA 框架** — 机制(Mechanics)、动态(Dynamics)、美学(Aesthetics)游戏设计分析
- **自我决定理论** — 自主性、胜任力、关联性，用于激发玩家动机
- **心流状态设计** — 挑战与技能的平衡，提高玩家参与度
- **巴特尔玩家分类** — 目标受众定位与验证
- **验证驱动开发** — 测试先行，然后实现

## 自定义配置

这是一个**模板**，而不是封闭的框架。所有内容都旨在被自定义：

- **添加/移除智能体** — 删除你不需要的智能体文件，为你的领域添加新的智能体
- **编辑智能体提示词** — 调整智能体行为，添加项目特定的知识
- **修改技能** — 调整工作流以匹配你团队的流程
- **添加规则** — 为你项目的目录结构创建新的基于路径的规则
- **调整钩子** — 调整验证的严格程度，添加新的检查
- **选择你的引擎** — 使用 Godot、Cocos Creator、Unity 或 Unreal 智能体集（或不使用）

## 平台支持

在装有 Git Bash 的 **Windows 10** 上进行了测试。所有钩子均使用兼容 POSIX 的模式（使用 `grep -E`，而不是 `grep -P`）并包含缺少工具时的备用方案。无需修改即可在 macOS 和 Linux 上运行。

## 社区

- **讨论区** — [GitHub Discussions](https://github.com/Donchitos/Claude-Code-Game-Studios/discussions) 用于提问、交流想法以及展示你构建的作品
- **Issues** — [Bug 报告和功能请求](https://github.com/Donchitos/Claude-Code-Game-Studios/issues)

---

*本项目正在积极开发中。智能体架构、技能和协调系统目前已经非常成熟可用——但未来还会推出更多功能。*

## 开源协议

MIT License。详见 [LICENSE](LICENSE) 文件。
