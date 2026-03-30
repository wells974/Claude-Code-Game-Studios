---
name: team-combat
description: "编排战斗团队：协调 game-designer、gameplay-programmer、ai-programmer、technical-artist、sound-designer 和 qa-tester，端到端地设计、实现和验证战斗功能。"
argument-hint: "[战斗功能描述]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---
当调用此技能时，通过结构化的流水线编排战斗团队。

**决策点：** 在每个阶段过渡时，使用 `AskUserQuestion` 向用户展示子智能体的提议作为可选选项。在对话中写出智能体的完整分析，然后使用简明的标签捕捉决策。用户必须批准后才能进入下一个阶段。

## 团队组成
- **game-designer (游戏设计师)** — 设计机制，定义公式和边缘情况
- **gameplay-programmer (玩法程序员)** — 实现核心玩法代码
- **ai-programmer (AI 程序员)** — 实现该功能的 NPC/敌人 AI 行为
- **technical-artist (技术美术)** — 创建 VFX、着色器效果和视觉反馈
- **sound-designer (声音设计师)** — 定义音频事件、撞击声和环境战斗音频
- **qa-tester (QA 测试员)** — 编写测试用例并验证实现

## 如何委派

使用 Task 工具将每个团队成员作为子智能体生成：
- `subagent_type: game-designer` — 设计机制，定义公式和边缘情况
- `subagent_type: gameplay-programmer` — 实现核心玩法代码
- `subagent_type: ai-programmer` — 实现 NPC/敌人 AI 行为
- `subagent_type: technical-artist` — 创建 VFX、着色器效果、视觉反馈
- `subagent_type: sound-designer` — 定义音频事件、撞击声、环境音频
- `subagent_type: qa-tester` — 编写测试用例并验证实现

始终在每个智能体的提示中提供完整的上下文（设计文档路径、相关代码文件、约束条件）。在流水线允许的情况下并行启动独立的智能体（例如，阶段 3 的智能体可以同时运行）。

## 流水线

### 阶段 1: 设计 (Design)
委派给 **game-designer**:
- 在 `design/gdd/` 中创建或更新设计文档，涵盖：机制概述、玩家幻想、详细规则、带有变量定义的公式、边缘情况、依赖关系、带有安全范围的调整旋钮以及验收标准
- 输出：完成的设计文档

### 阶段 2: 架构 (Architecture)
委派给 **gameplay-programmer**（如果涉及 AI，则加上 **ai-programmer**）:
- 审查设计文档
- 设计代码架构：类结构、接口、数据流
- 识别与现有系统的集成点
- 输出：带有文件列表和接口定义的架构草图

### 阶段 3: 实现 (Implementation) (尽可能并行)
并行委派：
- **gameplay-programmer**: 实现核心战斗机制代码
- **ai-programmer**: 实现 AI 行为（如果功能涉及 NPC 反应）
- **technical-artist**: 创建 VFX 和着色器效果
- **sound-designer**: 定义音频事件列表和混音说明

### 阶段 4: 集成 (Integration)
- 将玩法代码、AI、VFX 和音频连接在一起
- 确保所有调整旋钮都已暴露并由数据驱动
- 验证该功能与现有战斗系统的协同工作

### 阶段 5: 验证 (Validation)
委派给 **qa-tester**:
- 根据验收标准编写测试用例
- 测试设计中记录的所有边缘情况
- 验证性能影响在预算范围内
- 为发现的任何问题提交错误报告

### 阶段 6: 签核 (Sign-off)
- 收集所有团队成员的结果
- 报告功能状态：完成 (COMPLETE) / 需要工作 (NEEDS WORK) / 阻塞 (BLOCKED)
- 列出任何未解决的问题及其分配的负责人

## 输出
一份涵盖以下内容的总结报告：设计完成状态、每个团队成员的实现状态、测试结果以及任何未解决的问题。
