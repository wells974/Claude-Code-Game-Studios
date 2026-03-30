---
name: team-audio
description: "编排音频团队：audio-director + sound-designer + technical-artist + gameplay-programmer，执行从方向到实现的完整音频流水线。"
argument-hint: "[要设计音频的功能或区域]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---

当调用此技能时，通过结构化的流水线编排音频团队。

**决策点：** 在每个步骤过渡时，使用 `AskUserQuestion` 向用户展示子智能体的提议作为可选选项。在对话中写出智能体的完整分析，然后使用简明的标签捕捉决策。用户必须批准后才能进入下一个步骤。

1. **读取参数** 以获取目标功能或区域（例如，`战斗`、`主菜单`、`森林生物群落`、`Boss 遭遇战`）。

2. **收集上下文**：
   - 读取 `design/gdd/` 中该功能的相关设计文档
   - 如果存在，读取位于 `design/gdd/sound-bible.md` 的声音圣经
   - 读取 `assets/audio/` 中现有的音频资产列表
   - 读取该区域的任何现有声音设计文档

## 如何委派

使用 Task 工具将每个团队成员作为子智能体生成：
- `subagent_type: audio-director` — 声音特征、情感基调、音频调色板
- `subagent_type: sound-designer` — SFX 规范、音频事件、混音组
- `subagent_type: technical-artist` — 音频中间件、总线结构、内存预算
- `subagent_type: gameplay-programmer` — 音频管理器、玩法触发器、自适应音乐

始终在每个智能体的提示中提供完整的上下文（功能描述、现有的音频资产、设计文档参考）。

3. **按顺序编排音频团队**：

### 步骤 1: 音频方向 (Audio Direction) (audio-director)
生成 `audio-director` 智能体来：
- 定义此功能/区域的声音特征
- 指定情感基调和音频调色板
- 设定音乐方向（自适应层、分轨、过渡）
- 定义音频优先级和混音目标
- 建立任何自适应音频规则（战斗强度、探索、紧张感）

### 步骤 2: 声音设计 (Sound Design) (sound-designer)
生成 `sound-designer` 智能体来：
- 为每个音频事件创建详细的 SFX 规范
- 定义声音类别（环境音、UI、玩法、音乐、对话）
- 指定每个声音的参数（音量范围、音高变化、衰减）
- 规划带有触发条件的音频事件列表
- 定义混音组和闪避 (ducking) 规则

### 步骤 3: 技术实现 (Technical Implementation) (technical-artist)
生成 `technical-artist` 智能体来：
- 设计音频中间件集成 (Wwise/FMOD/原生)
- 定义音频总线结构和路由
- 指定每个平台音频资产的内存预算
- 规划流式传输与预加载资产的策略
- 设计任何响应音频的视觉效果

### 步骤 4: 代码集成 (Code Integration) (gameplay-programmer)
生成 `gameplay-programmer` 智能体来：
- 实现音频管理器系统或审查现有系统
- 将音频事件连接到玩法触发器
- 实现自适应音乐系统（如果指定）
- 设置音频遮挡/混响区域
- 为音频事件触发器编写单元测试

4. **汇总音频设计文档**，合并所有团队的输出。

5. **保存至** `design/gdd/audio-[功能].md`。

6. **输出摘要**，包括：音频事件数量、预估资产数量、实现任务，以及团队成员之间的任何未决问题。
