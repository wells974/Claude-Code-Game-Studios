# 游戏工作室智能体架构 -- 快速入门指南

## 这是什么？

这是一个专为游戏开发设计的、完整的 Claude Code 智能体架构。它将 53 个专门的 AI 智能体组织成一个工作室层级结构，模拟了真实的游戏开发团队，具有明确的职责、委派规则和协调协议。它包含针对 Godot、Cocos Creator、Unity 和 Unreal 的引擎专家智能体 —— 每个引擎都有专门负责主要引擎子系统的子专家。所有的设计智能体和模板都基于成熟的游戏设计理论（MDA 框架、自我决定理论、心流状态、Bartle 玩家类型）。请使用与您项目匹配的引擎集合。

## 如何使用

### 1. 理解层级结构

智能体分为三个层级：

- **第一层级 (gpt-5.4)**: 做出高层决策的总监 (Directors)
  - `creative-director` (创意总监) -- 愿景和创意冲突解决
  - `technical-director` (技术总监) -- 架构和技术决策
  - `producer` (制作人) -- 日程安排、协调和风险管理

- **第二层级 (gpt-5.3-codex)**: 负责各自领域的部门主管 (Department leads)
  - `game-designer` (游戏设计师), `lead-programmer` (主程序员), `art-director` (美术总监), `audio-director` (音频总监),
    `narrative-director` (叙事总监), `qa-lead` (QA主管), `release-manager` (发布经理), `localization-lead` (本地化主管)

- **第三层级 (gpt-5.3-codex / gpt-5.1-codex-mini)**: 在其领域内执行任务的专家 (Specialists)
  - 设计师、程序员、美术、编剧、测试员、工程师

### 2. 为任务选择合适的智能体

问问自己：“在真实的工作室中，哪个部门会处理这个问题？”

| 我需要... | 使用此智能体 |
|-------------|---------------|
| 设计一个新机制 | `game-designer` |
| 编写战斗代码 | `gameplay-programmer` |
| 创建一个着色器 | `technical-artist` |
| 编写对话 | `writer` |
| 计划下一个冲刺 | `producer` |
| 审查代码质量 | `lead-programmer` |
| 编写测试用例 | `qa-tester` |
| 设计一个关卡 | `level-designer` |
| 修复性能问题 | `performance-analyst` |
| 设置 CI/CD | `devops-engineer` |
| 设计战利品表 | `economy-designer` |
| 解决创意冲突 | `creative-director` |
| 做出架构决策 | `technical-director` |
| 管理发布 | `release-manager` |
| 准备翻译字符串 | `localization-lead` |
| 快速测试机制想法 | `prototyper` |
| 审查代码安全问题 | `security-engineer` |
| 检查无障碍合规性 | `accessibility-specialist` |
| 获取 Unreal 引擎建议 | `unreal-specialist` |
| 获取 Unity 建议 | `unity-specialist` |
| 获取 Cocos Creator 建议 | `cocos-specialist` |
| 设计 Cocos 组件与事件架构 | `cocos-typescript-specialist` |
| 构建 Cocos HUD / 异形屏适配 | `cocos-ui-specialist` |
| 设计 Cocos 渲染与材质方案 | `cocos-rendering-specialist` |
| 规划 Cocos Bundle / 热更新 | `cocos-asset-specialist` |
| 获取 Godot 建议 | `godot-specialist` |
| 设计 GAS 能力/效果 | `ue-gas-specialist` |
| 定义 BP/C++ 边界 | `ue-blueprint-specialist` |
| 实现 UE 复制 | `ue-replication-specialist` |
| 构建 UMG/CommonUI 小部件 | `ue-umg-specialist` |
| 设计 DOTS/ECS 架构 | `unity-dots-specialist` |
| 编写 Unity 着色器/VFX | `unity-shader-specialist` |
| 管理 Addressable 资产 | `unity-addressables-specialist` |
| 构建 UI Toolkit/UGUI 屏幕 | `unity-ui-specialist` |
| 编写符合惯例的 GDScript | `godot-gdscript-specialist` |
| 创建 Godot 着色器 | `godot-shader-specialist` |
| 构建 GDExtension 模块 | `godot-gdextension-specialist` |
| 计划在线活动和赛季 | `live-ops-designer` |
| 为玩家撰写补丁说明 | `community-manager` |
| 头脑风暴新游戏想法 | 使用 `/brainstorm` 技能 |

### 3. 使用 Slash 命令执行常见任务

| 命令 | 它的作用 |
|---------|-------------|
| `/start` | 首次入职引导 — 询问您当前的阶段，引导您进入正确的工作流 |
| `/design-review` | 审查设计文档 |
| `/code-review` | 审查代码的质量和架构 |
| `/playtest-report` | 创建或分析游戏测试反馈 |
| `/balance-check` | 分析游戏平衡数据 |
| `/sprint-plan` | 创建或更新冲刺计划 |
| `/architecture-decision` | 创建 ADR (架构决策记录) |
| `/asset-audit` | 审计资产合规性 |
| `/milestone-review` | 审查里程碑进度 |
| `/onboard` | 为某个角色生成入职文档 |
| `/prototype` | 搭建丢弃式原型的框架 |
| `/release-checklist` | 验证发布前检查表 |
| `/changelog` | 从 git 历史生成更新日志 |
| `/retrospective` | 运行冲刺/里程碑回顾 |
| `/estimate` | 生成结构化的工作量估算 |
| `/hotfix` | 带有审计追踪的紧急修复 |
| `/tech-debt` | 扫描、跟踪并确定技术债务的优先级 |
| `/scope-check` | 检查范围是否偏离计划 |
| `/localize` | 本地化扫描、提取、验证 |
| `/perf-profile` | 性能分析和瓶颈识别 |
| `/gate-check` | 验证阶段准备情况 (PASS/CONCERNS/FAIL) |
| `/project-stage-detect` | 分析项目状态，检测阶段，识别差距 |
| `/reverse-document` | 从现有代码生成设计/架构文档 |
| `/setup-engine` | 配置引擎+版本，填充参考文档 |
| `/map-systems` | 将概念分解为系统，映射依赖关系，指导各系统 GDD 的编写 |
| `/design-system` | 针对单个游戏系统进行引导式、逐节的 GDD 编写 |
| `/team-combat` | 协调完整的战斗团队管线 |
| `/team-narrative` | 协调完整的叙事团队管线 |
| `/team-ui` | 协调完整的 UI 团队管线 |
| `/team-release` | 协调完整的发布团队管线 |
| `/team-polish` | 协调完整的打磨团队管线 |
| `/team-audio` | 协调完整的音频团队管线 |
| `/team-level` | 协调完整的关卡创建管线 |
| `/launch-checklist` | 完成发布准备情况验证 |
| `/patch-notes` | 生成面向玩家的补丁说明 |
| `/brainstorm` | 从零开始的引导式游戏概念构思 |

### 4. 使用模板创建新文档

模板位于 `.claude/docs/templates/` 中：

- `game-design-document.md` -- 用于新机制和系统
- `architecture-decision-record.md` -- 用于技术决策
- `risk-register-entry.md` -- 用于新风险
- `narrative-character-sheet.md` -- 用于新角色
- `test-plan.md` -- 用于功能测试计划
- `sprint-plan.md` -- 用于冲刺计划
- `milestone-definition.md` -- 用于新里程碑
- `level-design-document.md` -- 用于新关卡
- `game-pillars.md` -- 用于核心设计支柱
- `art-bible.md` -- 用于视觉风格参考
- `technical-design-document.md` -- 用于每个系统的技术设计
- `post-mortem.md` -- 用于项目/里程碑回顾
- `sound-bible.md` -- 用于音频风格参考
- `release-checklist-template.md` -- 用于平台发布检查表
- `changelog-template.md` -- 用于面向玩家的补丁说明
- `release-notes.md` -- 用于面向玩家的发布说明
- `incident-response.md` -- 用于在线事故响应剧本
- `game-concept.md` -- 用于初始游戏概念 (MDA, SDT, Flow, Bartle)
- `pitch-document.md` -- 用于向利益相关者推销游戏
- `economy-model.md` -- 用于虚拟经济设计（消耗/产出模型）
- `faction-design.md` -- 用于派系身份、传说和玩法角色
- `systems-index.md` -- 用于系统分解和依赖关系映射
- `project-stage-report.md` -- 用于项目阶段检测输出
- `design-doc-from-implementation.md` -- 用于将现有代码逆向记录为 GDD
- `architecture-doc-from-code.md` -- 用于将代码逆向记录为架构文档
- `concept-doc-from-prototype.md` -- 用于将原型逆向记录为概念文档

### 5. 遵循协调规则

1. 工作在层级中向下流动：总监 -> 主管 -> 专家
2. 冲突在层级中向上升级
3. 跨部门工作由 `producer` (制作人) 协调
4. 未经委派，智能体不得修改其领域之外的文件
5. 所有决定都必须记录在案

## 新项目的第一步

**不知道从哪里开始？** 运行 `/start`。它会询问您当前的状态，并将您路由到正确的工作流。不对您的游戏、引擎或经验水平做任何假设。

如果您已经知道需要什么，请直接跳转到相关路径：

### 路径 A："我不知道该做什么"

1. **运行 `/start`** (或 `/brainstorm open`) — 引导式的创意探索：什么让您兴奋、您玩过什么、您的约束条件
   - 生成 3 个概念，帮助您选择一个，定义核心循环和支柱
   - 生成游戏概念文档并推荐引擎
2. **设置引擎** — 运行 `/setup-engine` (使用头脑风暴推荐的引擎)
   - 配置 AGENTS.md，检测知识盲区，填充参考文档
   - 创建包含命名约定、性能预算和引擎特定默认值的 `.claude/docs/technical-preferences.md`
   - 如果引擎版本比 LLM 的训练数据新，它会从网络获取当前文档，以便智能体建议正确的 API
3. **验证概念** — 运行 `/design-review design/gdd/game-concept.md`
4. **分解系统** — 运行 `/map-systems` 映射所有系统和依赖关系
5. **设计每个系统** — 运行 `/design-system [系统名称]` (或 `/map-systems next`) 按依赖顺序编写 GDD
6. **测试核心循环** — 运行 `/prototype [核心机制]`
7. **游戏测试** — 运行 `/playtest-report` 验证假设
8. **计划第一个冲刺** — 运行 `/sprint-plan new`
9. 开始构建

### 路径 B："我知道我想构建什么"

如果您已经有了游戏概念和引擎选择：

1. **设置引擎** — 运行 `/setup-engine [引擎] [版本]` (例如，`/setup-engine godot 4.6`) — 这也会创建技术偏好
2. **编写游戏支柱** — 委派给 `creative-director`
3. **分解系统** — 运行 `/map-systems` 枚举系统和依赖关系
4. **设计每个系统** — 运行 `/design-system [系统名称]` 按依赖顺序编写 GDD
5. **创建初始 ADR** — 运行 `/architecture-decision`
6. **创建第一个里程碑** 在 `production/milestones/`
7. **计划第一个冲刺** — 运行 `/sprint-plan new`
8. 开始构建

### 路径 C："我知道游戏概念，但不知道用什么引擎"

如果您有概念但不知道哪个引擎合适：

1. **无参数运行 `/setup-engine`** — 它会询问您的游戏需求（2D/3D、平台、团队规模、语言偏好），并根据您的回答推荐一个引擎
2. 从路径 B 的第 2 步开始遵循

### 路径 D："我有一个现有的项目"

如果您已经有设计文档、原型或代码：

1. **运行 `/start`** (或 `/project-stage-detect`) — 分析现有内容，识别差距，并推荐后续步骤
2. **配置引擎 (如果需要)** — 如果尚未配置，运行 `/setup-engine`
3. **验证阶段准备情况** — 运行 `/gate-check` 查看当前所处阶段
4. **计划下一个冲刺** — 运行 `/sprint-plan new`

## 文件结构参考

```
AGENTS.md                          -- 主配置 (先阅读此文件)
.agents/
  skills/                          -- 37 个 slash 命令定义 (YAML frontmatter)
.claude/
  settings.json                    -- Claude Code 钩子和项目设置
  agents/                          -- 53 个智能体定义 (YAML frontmatter)
  hooks/                           -- 8 个由 settings.json 连接的钩子脚本 (.sh)
  rules/                           -- 11 个特定路径的规则文件
  docs/
    quick-start.md                 -- 本文件
    technical-preferences.md       -- 项目特定的标准 (由 /setup-engine 填充)
    coding-standards.md            -- 编码和设计文档标准
    coordination-rules.md          -- 智能体协调规则
    context-management.md          -- 上下文预算和压缩指令
    review-workflow.md             -- 审查和签字批准流程
    directory-structure.md         -- 项目目录结构
    agent-roster.md                -- 包含层级的完整智能体名单
    skills-reference.md            -- 所有 slash 命令
    rules-reference.md             -- 特定路径的规则
    hooks-reference.md             -- 激活的钩子
    agent-coordination-map.md      -- 完整的委派和工作流映射
    setup-requirements.md          -- 系统先决条件 (Git Bash, jq, Python)
    settings-local-template.md     -- 个人 settings.local.json 指南
    hooks-reference/               -- 钩子文档和 git 钩子示例
    templates/                     -- 29 个文档模板
```
