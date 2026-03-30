---
name: patch-notes
description: "通过结合 git 提交日志、问题跟踪和设计文档差异，起草面向玩家的补丁说明，确保语气一致并专注于玩家的影响。"
argument-hint: "[version-or-date-range]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash
---

当调用此技能时：

> **注意**: 此技能与 `changelog` 类似，但专门专注于**面向玩家的补丁说明**，包括格式化以供在 Steam 或应用商店发布，并综合设计背景。

1. **建立范围**：读取参数（版本标签或日期范围）。如果未提供，默认查找从上一个版本标签到 HEAD 的更改。
   - 检查 git 可用性（`git rev-parse --is-inside-work-tree`）。如果不可用，请回退到分析冲刺数据或最近修改的文件。

2. **收集数据**：
   - 运行 `git log` 收集技术更改。
   - 扫描 `design/balance/` 或 `assets/data/` 的差异，以捕获具体的数值变化。
   - 读取已完成的冲刺报告以了解高级别的功能。

3. **翻译和分类**：将技术提交翻译成玩家友好的语言。
   - *技术性*: "Refactored inventory UI to use object pooling to fix GC stutter." (重构了物品栏 UI，使用对象池来修复 GC 卡顿。)
   - *面向玩家*: "Fixed an issue where opening a large inventory would cause the game to stutter." (修复了打开大型物品栏会导致游戏卡顿的问题。)

4. **撰写补丁说明**：

```markdown
# 补丁说明 [版本/更新名称]

[一个简短的、引人入胜的介绍段落，总结这次更新的最大变化，设定基调。]

## 亮点功能 (Highlights)
[为 1-3 个最重要的补充内容提供较长的描述，可能的话带有占位符以供后续添加动图/图片。解释这为什么令人兴奋。]

## 平衡性调整 (Balance Changes)
*开发者的想法：[如果存在重大的转变，提供关于为什么做出这些改变的高级别背景。]*

**[系统/角色名称]**
- [机制] 增加/减少（旧值 -> 新值）。
  *这背后的原因。*
- [另一项更改]

## 改进和优化 (Improvements & Optimizations)
- [列出生活质量 (QoL) 的改进。]
- [列出性能提升，重点关注对玩家的影响（例如，"提高了密集战斗场景中的帧率"）。]

## 错误修复 (Bug Fixes)
- **[类别]**: 修复了 [问题]。
- **[类别]**: 修复了 [问题]。
```

5. **审查语气**：确保语气与游戏的品牌一致（例如，对于生存恐怖游戏要严肃，对于休闲游戏要轻松）。如果提示中没有明确给出，则从 `game-concept.md` 中推断语气。

6. **输出草稿**，并建议用户在发布之前审查并添加具体的媒体资产（截图/动图）。
