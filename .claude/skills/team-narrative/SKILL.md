---
name: team-narrative
description: "编排叙事团队：协调 narrative-director、writer、world-builder 和 level-designer 来创建连贯的故事内容、世界传说以及叙事驱动的关卡设计。"
argument-hint: "[叙事内容描述]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Task, AskUserQuestion, TodoWrite
---
当调用此技能时，通过结构化的流水线编排叙事团队。

**决策点：** 在每个阶段过渡时，使用 `AskUserQuestion` 向用户展示子智能体的提议作为可选选项。在对话中写出智能体的完整分析，然后使用简明的标签捕捉决策。用户必须批准后才能进入下一个阶段。

## 团队组成
- **narrative-director (叙事总监)** — 故事弧线、角色设计、对话策略、叙事愿景
- **writer (编剧/作家)** — 对话编写、传说条目、物品描述、游戏内文本
- **world-builder (世界构建师)** — 世界规则、派系设计、历史、地理、环境叙事
- **level-designer (关卡设计师)** — 服务于叙事的关卡布局、节奏、环境叙事节拍

## 如何委派

使用 Task 工具将每个团队成员作为子智能体生成：
- `subagent_type: narrative-director` — 故事弧线、角色设计、叙事愿景
- `subagent_type: writer` — 对话编写、传说条目、游戏内文本
- `subagent_type: world-builder` — 世界规则、派系设计、历史、地理
- `subagent_type: level-designer` — 服务于叙事的关卡布局、节奏

始终在每个智能体的提示中提供完整的上下文（叙事简报、传说依赖项、角色简介）。在流水线允许的情况下并行启动独立的智能体（例如，阶段 2 的智能体可以同时运行）。

## 流水线

### 阶段 1: 叙事方向 (Narrative Direction)
委派给 **narrative-director**:
- 定义此内容的叙事目的：它服务于什么故事节拍？
- 识别涉及的角色、他们的动机以及这如何融入整体弧线
- 设定情感基调和节奏目标
- 指定任何传说依赖项或引入的新传说
- 输出：包含故事要求的叙事简报

### 阶段 2: 世界基础 (World Foundation) (并行)
并行委派：
- **world-builder**: 为与此内容相关的派系、位置和历史创建或更新传说条目。与现有传说进行交叉引用以查找矛盾之处。设定新条目的正典 (canon) 级别。
- **writer**: 使用声音配置文件起草角色对话。确保所有台词少于 120 个字符，使用命名占位符表示变量，并为本地化做好准备。

### 阶段 3: 关卡叙事整合 (Level Narrative Integration)
委派给 **level-designer**:
- 审查叙事简报和传说基础
- 在关卡中设计环境叙事元素
- 放置叙事触发器、对话区域和发现点
- 确保节奏同时服务于玩法和故事

### 阶段 4: 审查与连贯性 (Review and Consistency)
委派给 **narrative-director**:
- 根据角色声音配置文件审查所有对话
- 验证新旧条目之间的传说连贯性
- 确认叙事节奏与关卡设计一致
- 检查所有谜团是否有记录的“真实答案”

### 阶段 5: 打磨 (Polish)
- Writer 审查所有文本是否准备好进行本地化
- 验证没有台词超出对话框限制
- 确认所有文本都使用字符串键 (string keys)（本地化流水线就绪）
- World-builder 最终确定所有新传说的正典级别

## 输出
一份涵盖以下内容的总结报告：叙事简报状态、创建/更新的传说条目、编写的对话台词、关卡叙事整合点、连贯性审查结果以及任何未解决的矛盾。
