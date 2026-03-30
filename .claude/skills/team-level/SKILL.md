---
name: team-level
description: "编排关卡设计团队：level-designer + narrative-director + world-builder + art-director + systems-designer + qa-tester，进行完整的区域/关卡创建。"
argument-hint: "[要设计的关卡名称或区域]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---

当调用此技能时：

**决策点：** 在每个步骤过渡时，使用 `AskUserQuestion` 向用户展示子智能体的提议作为可选选项。在对话中写出智能体的完整分析，然后使用简明的标签捕捉决策。用户必须批准后才能进入下一个步骤。

1. **读取参数** 以获取目标关卡或区域（例如，`教程`、`森林地牢`、`中心城镇`、`最终 Boss 竞技场`）。

2. **收集上下文**：
   - 读取位于 `design/gdd/game-concept.md` 的游戏概念
   - 读取位于 `design/gdd/game-pillars.md` 的游戏支柱
   - 读取 `design/levels/` 中现有的关卡文档
   - 读取 `design/narrative/` 中相关的叙事文档
   - 读取该区域/派系的世界构建文档

## 如何委派

使用 Task 工具将每个团队成员作为子智能体生成：
- `subagent_type: narrative-director` — 叙事目的、角色、情感弧线
- `subagent_type: world-builder` — 传说背景、环境叙事、世界规则
- `subagent_type: level-designer` — 空间布局、节奏、遭遇战、导航
- `subagent_type: systems-designer` — 敌人配置、战利品表、难度平衡
- `subagent_type: art-director` — 视觉主题、调色板、光照、资产要求
- `subagent_type: qa-tester` — 测试用例、边界测试、试玩检查清单

始终在每个智能体的提示中提供完整的上下文（游戏概念、支柱、现有关卡文档、叙事文档）。

3. **按顺序编排关卡设计团队**：

### 步骤 1: 叙事背景 (Narrative Context) (narrative-director + world-builder)
生成 `narrative-director` 智能体来：
- 定义此区域的叙事目的（这里会发生什么故事节拍？）
- 识别关键角色、对话触发器和传说元素
- 指定情感弧线（玩家在进入、期间、离开时应该有什么感觉？）

生成 `world-builder` 智能体来：
- 提供该区域的传说背景（历史、派系存在、生态）
- 定义环境叙事的机会
- 指定任何影响该区域玩法的世界规则

### 步骤 2: 布局与遭遇战设计 (Layout and Encounter Design) (level-designer)
生成 `level-designer` 智能体来：
- 设计空间布局（关键路径、可选路径、秘密）
- 定义节奏曲线（紧张高峰、休息区、探索区）
- 随着难度递增放置遭遇战
- 设计环境谜题或导航挑战
- 定义兴趣点和地标以辅助寻路
- 指定入口/出口点以及与相邻区域的连接

### 步骤 3: 系统集成 (Systems Integration) (systems-designer)
生成 `systems-designer` 智能体来：
- 指定敌人配置和遭遇战公式
- 定义战利品表和奖励放置
- 相对于预期的玩家等级/装备平衡难度
- 设计任何特定区域的机制或环境危害
- 指定资源分布（生命值拾取、保存点、商店）

### 步骤 4: 视觉方向 (Visual Direction) (art-director)
生成 `art-director` 智能体来：
- 定义该区域的视觉主题和调色板
- 指定光照情绪和一天中的时间设置
- 列出所需的美术资产（环境道具、独特资产）
- 定义视觉地标和视线
- 指定任何特殊的 VFX 需求（天气、粒子、雾）

### 步骤 5: QA 规划 (QA Planning) (qa-tester)
生成 `qa-tester` 智能体来：
- 为关键路径编写测试用例
- 识别边界和边缘情况（跳关、软锁定）
- 为该区域创建试玩检查清单
- 定义关卡完成的验收标准

4. **汇总关卡设计文档**，将所有团队的输出合并到关卡设计模板格式中。

5. **保存至** `design/levels/[关卡名称].md`。

6. **输出摘要**，包括：区域概述、遭遇战数量、预估资产列表、叙事节拍，以及任何跨团队的依赖关系或未决问题。
