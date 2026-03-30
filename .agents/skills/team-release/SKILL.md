---
name: team-release
description: "编排发布团队：协调 release-manager、qa-lead、devops-engineer 和 producer，执行从候选版本到部署的发布流程。"
argument-hint: "[版本号 或 'next']"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---
当调用此技能时，通过结构化的流水线编排发布团队。

**决策点：** 在每个阶段过渡时，使用 `AskUserQuestion` 向用户展示子智能体的提议作为可选选项。在对话中写出智能体的完整分析，然后使用简明的标签捕捉决策。用户必须批准后才能进入下一个阶段。

## 团队组成
- **release-manager (发布经理)** — 发布分支、版本控制、更新日志、部署
- **qa-lead (QA 主管)** — 测试签核、回归套件、发布质量门控
- **devops-engineer (DevOps 工程师)** — 构建流水线、构建产物、部署自动化
- **producer (制作人)** — Go/no-go (发布/不发布) 决定、利益相关者沟通、进度安排

## 如何委派

使用 Task 工具将每个团队成员作为子智能体生成：
- `subagent_type: release-manager` — 发布分支、版本控制、更新日志、部署
- `subagent_type: qa-lead` — 测试签核、回归套件、发布质量门控
- `subagent_type: devops-engineer` — 构建流水线、构建产物、部署自动化
- `subagent_type: producer` — Go/no-go 决定、利益相关者沟通

始终在每个智能体的提示中提供完整的上下文（版本号、里程碑状态、已知问题）。在流水线允许的情况下并行启动独立的智能体（例如，阶段 3 的智能体可以同时运行）。

## 流水线

### 阶段 1: 发布计划 (Release Planning)
委派给 **producer**:
- 确认所有里程碑验收标准已满足
- 识别从本次发布中推迟的任何范围项
- 设定目标发布日期并传达给团队
- 输出：带有范围确认的发布授权

### 阶段 2: 候选发布 (Release Candidate)
委派给 **release-manager**:
- 从约定的提交切出发布分支
- 更新所有相关文件中的版本号
- 使用 `/release-checklist` 生成发布检查清单
- 冻结分支 — 没有功能更改，仅限 bug 修复
- 输出：发布分支名称和检查清单

### 阶段 3: 质量门控 (Quality Gate) (并行)
并行委派：
- **qa-lead**: 执行完整的回归测试套件。测试所有关键路径。验证没有 S1/S2 级别的 bug。签核质量。
- **devops-engineer**: 为所有目标平台构建发布产物。验证构建是干净且可重现的。在 CI 中运行自动化测试。

### 阶段 4: 本地化与性能 (Localization and Performance)
委派（如果资源允许，可以与阶段 3 并行运行）：
- 验证所有字符串都已翻译（如果可用，委派给 localization-lead）
- 根据目标运行性能基准测试（如果可用，委派给 performance-analyst）
- 输出：本地化和性能签核

### 阶段 5: 发布/不发布决定 (Go/No-Go)
委派给 **producer**:
- 收集以下人员的签核：qa-lead、release-manager、devops-engineer、technical-director
- 评估任何未解决的问题 — 它们是阻塞性的还是可以发布的？
- 做出 go/no-go (发布/不发布) 决定
- 输出：带有理由的发布决定

### 阶段 6: 部署 (Deployment) (如果决定发布)
委派给 **release-manager** + **devops-engineer**:
- 在版本控制中标记发布版本 (Tag)
- 使用 `/changelog` 生成更新日志
- 部署到 staging (预发布环境) 进行最终冒烟测试
- 部署到生产环境
- 在发布后监控 48 小时

### 阶段 7: 发布后 (Post-Release)
- **release-manager**: 生成发布报告（发布了什么，推迟了什么，指标）
- **producer**: 更新里程碑跟踪，向利益相关者沟通
- **qa-lead**: 监控新传入的 bug 报告以查找回归
- 如果出现问题，安排发布后回顾会议

## 输出
一份涵盖以下内容的总结报告：发布版本、范围、质量门控结果、go/no-go 决定、部署状态和监控计划。
