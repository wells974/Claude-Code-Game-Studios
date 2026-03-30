# Codex Game Studios 仓库指南

本仓库现以 `AGENTS.md` 作为 Codex 的主入口说明文件。`CLAUDE.md` 已废弃，仅保留迁移提示；涉及仓库使用、协作约定、工作室架构和文档入口时，统一以本文件为准。

## 仓库定位

本仓库是一个面向游戏开发的 AI 工作室模板，不是可直接编译的应用。它提供：

- 53 个按工作室层级组织的智能体定义
- 37 个面向常见生产流程的技能工作流
- 一组 hook、rule、模板与参考文档
- 适用于 Godot、Cocos Creator、Unity、Unreal 的引擎专家体系

核心配置位于 `.claude/`，当前目录命名仍然沿用历史结构，但仓库的实际使用目标已经转向 Codex。

## 主入口与相关文档

- `AGENTS.md`：Codex 主说明文件，定义仓库级行为预期
- `README.md`：面向使用者的总览、安装与快速开始
- `UPGRADING.md`：模板升级与合并策略
- `.claude/docs/directory-structure.md`：完整目录说明
- `.claude/docs/technical-preferences.md`：项目技术偏好与引擎约束
- `.claude/docs/coordination-rules.md`：多智能体协作和升级路径
- `.claude/docs/coding-standards.md`：编码规范
- `.claude/docs/context-management.md`：上下文与会话管理

## 项目结构与模块组织

核心配置位于 `.claude/`：

- `.claude/agents/`：角色定义
- `.agents/skills/<name>/SKILL.md`：技能工作流
- `.claude/hooks/`：会话、提交、推送与资产校验脚本
- `.claude/rules/`：基于路径的规范
- `.claude/docs/`：详细说明、模板和参考资料

其他关键目录：

- `docs/engine-reference/`：引擎版本与外部参考
- `production/`：会话状态、阶段推进、里程碑与发布产物
- `tests/`：测试资产和示例

## 工作室架构

智能体按照三层工作室结构组织：

- 第一层级：总监，使用 `gpt-5.4`
- 第二层级：部门主管，使用 `gpt-5.3-codex`
- 第三层级：专家，使用 `gpt-5.3-codex` 或 `gpt-5.1-codex-mini`

引擎专家覆盖：

- `godot-specialist`：Godot 4
- `cocos-specialist`：Cocos Creator 3.8
  - `cocos-typescript-specialist`：TypeScript 组件、生命周期与事件
  - `cocos-ui-specialist`：Canvas、Widget、SafeArea 与 UI 适配
  - `cocos-rendering-specialist`：Builtin / CRP、材质与渲染性能
  - `cocos-asset-specialist`：Asset Bundle、资源加载释放与热更新
- `unity-specialist`：Unity
- `unreal-specialist`：Unreal Engine 5

如果任务跨越多个领域，应由协调角色先拆分，再委派给具体专家。通常由 `producer`、领域主管或引擎主管负责协调。

## 技术栈占位

创建项目实例时，请尽快明确以下内容，并同步到相关文档：

- 引擎：Godot 4 / Cocos Creator 3.8 / Unity / Unreal Engine 5
- 语言：GDScript / TypeScript / JavaScript / C# / C++ / Blueprint
- 版本控制：Git，默认主干开发
- 构建系统：由所选引擎决定
- 资产流水线：由所选引擎和团队工具决定

## 常用命令与工作流

本仓库没有传统构建流水线，常用操作如下：

- `codex`：打开 Codex 会话
- `$start`：执行首次初始化和项目阶段路由
- `$setup-engine godot 4.6`：固定引擎相关指导，也可替换为其他引擎版本
- `bash .claude/hooks/validate-commit.sh`：手动执行提交前校验
- `git commit` 与 `git push`：触发 `validate-commit.sh` 和 `validate-push.sh`

直接运行 `.sh` hook 时，请使用 Git Bash 或其他兼容 POSIX 的 shell。

> 第一次进入项目且尚未确定阶段时，优先运行 `$start`。

## Codex 协作协议

本仓库遵循“用户驱动协作，而不是自主执行”的原则。处理任务时应遵循：

- 先澄清，再行动；在方案未明确前不要直接大改
- 提供选项和权衡，最终决策由用户做出
- 在写入重要文件前，先给出草稿、摘要或实施方向
- 多文件变更视为一个变更集，需要整体把握影响范围
- 未经用户明确要求，不进行 commit、push、重置或破坏性操作

如果问题属于跨部门决策：

- 创意与体验冲突：升级给 `creative-director`
- 架构、性能、技术路线冲突：升级给 `technical-director`
- 范围、排期、跨团队依赖：升级给 `producer`

## 编码风格与命名约定

- 文件名统一使用小写加连字符，例如 `creative-director.md`、`team-release`、`test-standards.md`
- Agent、skill 和 rule 文件采用 YAML frontmatter + 简洁 Markdown 说明
- 编辑文件时遵循该文件现有语言风格；本仓库的大部分核心文档为中文
- Markdown 段落保持简短，正文中优先使用仓库相对路径
- 避免引入平台专属 shell 假设
- Hooks 必须保持可移植，并在缺少 `jq` 或 Python 时优雅降级

## 测试与验证规范

这里的“测试”主要指工作流校验、hook 安全性和 Codex 会话内行为验证。

- 修改 skill 或 agent 后，提交前应至少在一次 Codex 会话中实际验证
- 若变更涉及 `tests/**` 下的测试资产或示例，命名必须遵循 `test_[system]_[scenario]_[expected]`
- 测试用例保持明确的 arrange/act/assert 结构与可重复执行性
- 每个缺陷修复都应补充对应的回归覆盖

## 提交与拉取请求规范

- 提交信息保持简洁、祈使句风格，可选 conventional scope
- 一次提交只聚焦一类变更
- PR 需填写 `.github/PULL_REQUEST_TEMPLATE.md`
- 若新增或修改 agent、skill、hook、rule，需要同步更新相关参考文档

## 全局偏好

- 除非用户明确要求其他语言，否则默认使用简体中文回复
- 如无特别要求，优先保持答复简洁、可执行、可核查
