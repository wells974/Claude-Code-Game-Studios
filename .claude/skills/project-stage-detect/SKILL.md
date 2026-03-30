---
name: project-stage-detect
description: "自动分析项目状态，检测阶段，识别缺失，并根据现有工件推荐后续步骤。"
argument-hint: "[optional: role filter like 'programmer' or 'designer']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash
---

# 项目阶段检测

此技能扫描您的项目，以确定其当前的开发阶段、工件的完整性以及需要关注的缺失部分。在以下情况特别有用：
- 开始一个现有的项目
- 入职到一个代码库
- 在里程碑之前检查缺失了什么
- 了解“我们进展到哪一步了？”

---

## 工作流

### 1. 扫描关键目录

分析项目结构和内容：

**设计文档** (`design/`):
- 统计 `design/gdd/*.md` 中的 GDD 文件数量
- 检查是否存在 game-concept.md、game-pillars.md、systems-index.md
- 如果 systems-index.md 存在，计算总系统数与已设计系统数的对比
- 分析完整性（概述、详细设计、边缘情况等）
- 统计 `design/narrative/` 中的叙事文档
- 统计 `design/levels/` 中的关卡设计

**源代码** (`src/`):
- 统计源文件（与语言无关）
- 识别主要系统（包含 5 个以上文件的目录）
- 检查是否存在 core/、gameplay/、ai/、networking/、ui/ 目录
- 估计代码行数（粗略规模）

**生产工件** (`production/`):
- 检查活动的冲刺计划
- 寻找里程碑定义
- 查找路线图文档

**原型** (`prototypes/`):
- 统计原型目录数量
- 检查 README 文件（已记录 vs 未记录）
- 评估原型是否已归档或处于活动状态

**架构文档** (`docs/architecture/`):
- 统计 ADR（架构决策记录）
- 检查是否存在概述/索引文档

**测试** (`tests/`):
- 统计测试文件
- 估计测试覆盖率（粗略启发式方法）

### 2. 对项目阶段进行分类

基于扫描的工件确定阶段。首先检查 `production/stage.txt` —
如果存在，则使用其值（来自 `/gate-check` 的显式覆盖）。否则，
使用这些启发式方法自动检测（从最晚的阶段向后检查）：

| 阶段 | 指标 |
|-------|-----------|
| **Concept (概念)** | 没有游戏概念文档，处于头脑风暴阶段 |
| **Systems Design (系统设计)** | 存在游戏概念，缺少系统索引或不完整 |
| **Technical Setup (技术设置)** | 存在系统索引，未配置引擎 |
| **Pre-Production (前期制作)** | 已配置引擎，`src/` 中的源文件少于 10 个 |
| **Production (制作)** | `src/` 中有 10 个以上的源文件，正在积极开发 |
| **Polish (打磨)** | 仅显式设置（通过 `/gate-check` 从 Production → Polish 关卡设置） |
| **Release (发布)** | 仅显式设置（通过 `/gate-check` 从 Polish → Release 关卡设置） |

### 3. 协作式缺失识别

**绝对不要**只是列出缺失的文件。相反，应该**提出澄清性问题**：

- “我看到了战斗代码 (`src/gameplay/combat/`)，但没有找到 `design/gdd/combat-system.md`。这是先制作原型然后实现的，还是我们需要进行逆向文档化？”
- “你有 15 个 ADR，但没有架构概述。需要我创建一个来帮助新的贡献者吗？”
- “在 `production/` 中没有冲刺计划。你们在其他地方跟踪工作吗（Jira, Trello 等）？”
- “我找到了游戏概念，但没有系统索引。你们是否已经将概念分解为各个系统，还是我们需要运行 `/map-systems`？”
- “原型目录中有 3 个项目没有 README。这些是实验性质的，还是需要文档记录？”

### 4. 生成阶段报告

使用模板：`.claude/docs/templates/project-stage-report.md`

**报告结构**：
```markdown
# 项目阶段分析

**日期**: [日期]
**阶段**: [概念(Concept)/系统设计(Systems Design)/技术设置(Technical Setup)/前期制作(Pre-Production)/制作(Production)/打磨(Polish)/发布(Release)]

## 完整性概述
- 设计: [X%] ([N] 个文档, [缺失项])
- 代码: [X%] ([N] 个文件, [系统])
- 架构: [X%] ([N] 个 ADR, [缺失项])
- 生产: [X%] ([状态])
- 测试: [X%] ([估计的覆盖率])

## 识别出的缺失项
1. [缺失描述 + 澄清问题]
2. [缺失描述 + 澄清问题]

## 建议的下一步行动
[根据阶段和角色按优先级排序的列表]
```

### 5. 基于角色的建议过滤（可选）

如果用户提供了角色参数（例如，`/project-stage-detect programmer`）：

**程序员 (Programmer)**：
- 专注于架构文档、测试覆盖率、缺失的 ADR
- 代码与文档之间的差距

**设计师 (Designer)**：
- 专注于 GDD 的完整性、缺失的设计章节
- 原型文档

**制作人 (Producer)**：
- 专注于冲刺计划、里程碑跟踪、路线图
- 跨团队协作文档

**通用 (General)**（无角色）：
- 所有差距的整体视图
- 跨领域的最高优先级项目

### 6. 在写入前请求批准

**协作协议**：
```
我分析了您的项目。以下是我的发现：

[显示摘要]

识别出的缺失项：
1. [缺失 1 + 问题]
2. [缺失 2 + 问题]

建议的下一步行动：
- [优先级 1]
- [优先级 2]
- [优先级 3]

我可以将完整的阶段分析写入 production/project-stage-report.md 吗？
```

等待用户批准后再创建文件。

---

## 示例用法

```bash
# 通用项目分析
/project-stage-detect

# 以程序员为中心的分析
/project-stage-detect programmer

# 以设计师为中心的分析
/project-stage-detect designer
```

---

## 后续行动

生成报告后，建议相关的下一步操作：

- **概念存在但没有系统索引？** → `/map-systems` 分解成系统
- **缺少设计文档？** → `/reverse-document design src/[system]`
- **缺少架构文档？** → `/architecture-decision` 或 `/reverse-document architecture`
- **原型需要文档？** → `/reverse-document concept prototypes/[name]`
- **没有冲刺计划？** → `/sprint-plan`
- **接近里程碑？** → `/milestone-review`

---

## 协作协议

此技能遵循协作设计原则：

1. **先提问**: 询问缺失项，不要假设
2. **提供选项**: "我应该创建 X，还是在其他地方跟踪它？"
3. **用户决定**: 等待指示
4. **显示草稿**: 显示报告摘要
5. **获取批准**: "我可以写入 production/project-stage-report.md 吗？"

**绝不**默默地写入文件。在创建工件之前**始终**显示发现并询问。
