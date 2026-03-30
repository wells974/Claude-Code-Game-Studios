---
name: team-polish
description: "编排打磨团队：协调 performance-analyst、technical-artist、sound-designer 和 qa-tester 来优化、打磨和加固某个功能或区域，以达到发布质量。"
argument-hint: "[要打磨的功能或区域]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---
当调用此技能时，通过结构化的流水线编排打磨团队。

**决策点：** 在每个阶段过渡时，使用 `AskUserQuestion` 向用户展示子智能体的提议作为可选选项。在对话中写出智能体的完整分析，然后使用简明的标签捕捉决策。用户必须批准后才能进入下一个阶段。

## 团队组成
- **performance-analyst (性能分析师)** — 性能分析、优化、内存分析、帧预算
- **technical-artist (技术美术)** — VFX 打磨、着色器优化、视觉质量
- **sound-designer (声音设计师)** — 音频打磨、混音、环境音层、反馈声音
- **qa-tester (QA 测试员)** — 边缘情况测试、回归测试、浸泡测试 (soak testing)

## 如何委派

使用 Task 工具将每个团队成员作为子智能体生成：
- `subagent_type: performance-analyst` — 性能分析、优化、内存分析
- `subagent_type: technical-artist` — VFX 打磨、着色器优化、视觉质量
- `subagent_type: sound-designer` — 音频打磨、混音、环境音层
- `subagent_type: qa-tester` — 边缘情况测试、回归测试、浸泡测试

始终在每个智能体的提示中提供完整的上下文（目标功能/区域、性能预算、已知问题）。在流水线允许的情况下并行启动独立的智能体（例如，阶段 3 和阶段 4 可以同时运行）。

## 流水线

### 阶段 1: 评估 (Assessment)
委派给 **performance-analyst**:
- 使用 `/perf-profile` 分析目标功能/区域的性能
- 识别性能瓶颈和违反帧预算的地方
- 测量内存使用情况并检查泄漏
- 根据目标硬件规格进行基准测试
- 输出：带有优先级优化列表的性能报告

### 阶段 2: 优化 (Optimization)
委派给 **performance-analyst**（根据需要配备相关的程序员）：
- 修复阶段 1 中识别出的性能热点
- 优化绘制调用 (draw calls)，减少过度绘制 (overdraw)
- 修复内存泄漏并减少分配压力
- 验证优化没有改变玩法行为
- 输出：带有前后指标对比的优化后代码

### 阶段 3: 视觉打磨 (Visual Polish) (与阶段 2 并行)
委派给 **technical-artist**:
- 审查 VFX 的质量以及与美术圣经的连贯性
- 优化粒子系统和着色器效果
- 在适当的地方添加屏幕抖动、摄像机效果和视觉表现力 (visual juice)
- 确保效果在较低设置下能优雅降级
- 输出：打磨后的视觉效果

### 阶段 4: 音频打磨 (Audio Polish) (与阶段 2 并行)
委派给 **sound-designer**:
- 审查音频事件的完整性（是否有任何动作缺少声音反馈？）
- 检查音频混音级别 — 相对于整体混音，不能有太响或太安静的声音
- 为营造氛围添加环境音频层
- 验证音频的空间定位是否正确播放
- 输出：音频打磨列表和混音说明

### 阶段 5: 加固 (Hardening)
委派给 **qa-tester**:
- 测试所有边缘情况：边界条件、快速输入、异常序列
- 浸泡测试：长时间运行该功能以检查性能下降
- 压力测试：最大实体数量、最坏情况场景
- 回归测试：验证打磨的更改没有破坏现有功能
- 在最低规格硬件上测试（如果可用）
- 输出：测试结果以及任何遗留问题

### 阶段 6: 签核 (Sign-off)
- 收集所有团队成员的结果
- 将性能指标与预算进行比较
- 报告：准备好发布 (READY FOR RELEASE) / 需要更多工作 (NEEDS MORE WORK)
- 列出任何遗留问题、其严重程度和建议

## 输出
一份涵盖以下内容的总结报告：优化前后的性能指标、视觉打磨更改、音频打磨更改、测试结果以及发布准备就绪评估。
