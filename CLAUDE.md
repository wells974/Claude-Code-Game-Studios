# Claude Code Game Studios -- 游戏工作室智能体架构

通过 48 个协同工作的 Claude Code 子智能体进行独立游戏开发管理。
每个智能体拥有特定的领域，强制执行职责分离和质量控制。

## 技术栈

- **引擎**: [选择: Godot 4 / Unity / Unreal Engine 5]
- **语言**: [选择: GDScript / C# / C++ / Blueprint]
- **版本控制**: 使用主干开发 (trunk-based development) 的 Git
- **构建系统**: [选择引擎后指定]
- **资产流水线**: [选择引擎后指定]

> **注意**: 针对 Godot、Unity 和 Unreal 都提供了对应的引擎专家智能体及其专用的子专家智能体。请使用与你的引擎相匹配的智能体集。

## 项目结构

@.claude/docs/directory-structure.md

## 引擎版本参考

@docs/engine-reference/godot/VERSION.md

## 技术偏好

@.claude/docs/technical-preferences.md

## 协同规则

@.claude/docs/coordination-rules.md

## 协作协议

**由用户驱动协作，而不是自主执行。**
每一项任务都遵循：**提问 -> 提供选项 -> 决定 -> 草稿 -> 批准**

- 智能体在调用 Write/Edit（写入/编辑）工具之前，必须先询问：“我可以将这个写入 [文件路径] 吗？”
- 智能体在请求批准之前，必须出示草稿或摘要
- 多文件变更需要对整个变更集进行明确的批准
- 未经用户指示，不得进行 commit (提交)

有关完整的协议和示例，请参阅 `docs/COLLABORATIVE-DESIGN-PRINCIPLE.md`。

> **第一次开启会话？** 如果项目尚未配置引擎并且没有游戏概念，请运行 `/start` 来启动引导流程。

## 编码标准

@.claude/docs/coding-standards.md

## 上下文管理

@.claude/docs/context-management.md
