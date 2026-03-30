---
name: setup-engine
description: "配置项目的游戏引擎和版本。将引擎固定在 AGENTS.md 中，检测知识盲区，并在版本超出 LLM 训练数据时通过 WebSearch 填充引擎参考文档。"
argument-hint: "[engine version] or no args for guided selection"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, WebSearch, WebFetch, Task
---

当调用此技能时：

## 1. 解析参数

三种模式：

- **完整指定**: `/setup-engine godot 4.6` — 提供了引擎和版本
- **仅引擎**: `/setup-engine unity` — 提供了引擎，将查找版本
- **无参数**: `/setup-engine` — 全引导模式（引擎推荐 + 版本）

---

## 2. 引导模式 (无参数)

如果未指定引擎，则运行交互式引擎选择过程：

### 检查现有的游戏概念
- 读取 `design/gdd/game-concept.md`（如果存在）— 提取游戏类型、范围、目标平台、美术风格、团队规模，以及 `/brainstorm` 提供的任何引擎建议
- 如果没有概念，请通知用户：
  > "未找到游戏概念。请考虑先运行 `/brainstorm` 来发现您想构建什么 — 它也会推荐一个引擎。或者告诉我您的游戏想法，我帮您选择。"

### 如果用户想在没有概念的情况下选择，请问：
1. **什么类型的游戏？**（2D、3D 还是两者都有？）
2. **什么平台？**（PC、移动端、主机、网页？）
3. **团队规模和经验？**（单人新手、单人老手、小团队？）
4. **有任何强烈的语言偏好吗？**（TypeScript、GDScript、C#、C++、可视化脚本？）
5. **引擎许可预算？**（只考虑免费，还是可以接受商业许可？）

### 给出建议

使用此决策矩阵：

| 因素 | Godot 4 | Cocos Creator | Unity | Unreal Engine 5 |
|--------|---------|---------------|-------|-----------------|
| **最适合** | 2D 游戏，小型 3D，单人/小团队 | 移动端、网页、小游戏、2D / 2.5D、中小团队 | 移动端，中等规模 3D，跨平台 | AAA 级 3D，照片级真实，大团队 |
| **语言** | GDScript (+ C#, 通过扩展支持 C++) | TypeScript / JavaScript | C# | C++ / Blueprint (蓝图) |
| **成本** | 免费，MIT 许可证 | 免费，开源 | 收入阈值以下免费 | 收入阈值以下免费，之后 5% 分成 |
| **学习曲线** | 平缓 | 平缓到中等 | 中等 | 陡峭 |
| **2D 支持** | 极佳（原生） | 极佳（工作流成熟） | 良好（但本质是 3D 引擎） | 可能但不理想 |
| **3D 质量上限** | 良好（快速改进中） | 良好（轻量 3D、风格化项目） | 非常好 | 业界最佳 |
| **Web 导出** | 是（原生） | 是（强项） | 是（有限制） | 否 |
| **移动平台** | 良好 | 极强 | 极强 | 良好 |
| **开源** | 是 | 是 | 否 | 源码可用 |

展示前 1-2 个推荐，并说明与用户回答相关的理由。
让用户选择 —— 永远不要强迫推荐。

---

## 3. 查找当前版本

一旦选择了引擎：

- 如果提供了版本，使用它
- 如果未提供版本，使用 WebSearch 查找最新的稳定版本：
  - 搜索: `"[engine] latest stable version [当前年份]"`
  - 与用户确认："最新的稳定 [引擎] 版本是 [版本号]。使用这个吗？"

---

## 4. 更新 AGENTS.md 技术栈

读取 `AGENTS.md` 并更新“技术栈 (Technology Stack)”部分。将 `[CHOOSE]` 占位符替换为实际值：

**对于 Godot:**
```markdown
- **引擎 (Engine)**: Godot [版本]
- **语言 (Language)**: GDScript (主要), C++ 通过 GDExtension (性能关键)
- **构建系统 (Build System)**: SCons (引擎), Godot Export Templates (导出模板)
- **资产管线 (Asset Pipeline)**: Godot 导入系统 + 自定义资源管线
```

**对于 Cocos Creator:**
```markdown
- **引擎 (Engine)**: Cocos Creator [版本]
- **语言 (Language)**: TypeScript (主要), JavaScript (兼容)
- **构建系统 (Build System)**: Cocos Creator Build Pipeline + 原生平台模板
- **资产管线 (Asset Pipeline)**: Asset Manager + Asset Bundle + Prefab/Scene 工作流
```

**对于 Unity:**
```markdown
- **引擎 (Engine)**: Unity [版本]
- **语言 (Language)**: C#
- **构建系统 (Build System)**: Unity Build Pipeline
- **资产管线 (Asset Pipeline)**: Unity Asset Import Pipeline + Addressables
```

**对于 Unreal:**
```markdown
- **引擎 (Engine)**: Unreal Engine [版本]
- **语言 (Language)**: C++ (主要), Blueprint (玩法原型设计)
- **构建系统 (Build System)**: Unreal Build Tool (UBT)
- **资产管线 (Asset Pipeline)**: Unreal Content Pipeline
```

---

## 5. 填充技术偏好

更新 AGENTS.md 后，使用特定于引擎的默认值创建或更新 `.claude/docs/technical-preferences.md`。先读取现有模板，然后填入：

### 引擎和语言部分 (Engine & Language)
- 填入在第 4 步中所选的引擎信息

### 命名约定 (Naming Conventions) (引擎默认值)

**对于 Godot (GDScript):**
- 类: PascalCase (大驼峰, 例如 `PlayerController`)
- 变量/函数: snake_case (蛇形, 例如 `move_speed`)
- 信号: snake_case 过去式 (例如 `health_changed`)
- 文件: snake_case 匹配类名 (例如 `player_controller.gd`)
- 场景: PascalCase 匹配根节点 (例如 `PlayerController.tscn`)
- 常量: UPPER_SNAKE_CASE (全大写蛇形, 例如 `MAX_HEALTH`)

**对于 Cocos Creator (TypeScript):**
- 类 / 组件: PascalCase (例如 `PlayerController`)
- 变量 / 方法: camelCase (例如 `moveSpeed`, `takeDamage()`)
- 私有序列化字段: _camelCase (例如 `_moveSpeed`)
- 文件: kebab-case (例如 `player-controller.ts`)
- Prefab / 场景: PascalCase 或按功能分目录管理
- 常量: UPPER_SNAKE_CASE

**对于 Unity (C#):**
- 类: PascalCase (大驼峰, 例如 `PlayerController`)
- 公共字段/属性: PascalCase (例如 `MoveSpeed`)
- 私有字段: _camelCase (下划线+小驼峰, 例如 `_moveSpeed`)
- 方法: PascalCase (例如 `TakeDamage()`)
- 文件: PascalCase 匹配类名 (例如 `PlayerController.cs`)
- 常量: PascalCase 或 UPPER_SNAKE_CASE

**对于 Unreal (C++):**
- 类: 带有前缀的 PascalCase (Actor 用 `A`，UObject 用 `U`，struct 用 `F`)
- 变量: PascalCase (例如 `MoveSpeed`)
- 函数: PascalCase (例如 `TakeDamage()`)
- 布尔值: `b` 前缀 (例如 `bIsAlive`)
- 文件: 匹配不带前缀的类名 (例如 `PlayerController.h`)

### 剩余部分
- 性能预算 (Performance Budgets): 保留为 `[待配置 TO BE CONFIGURED]` 并提出建议：
  > "典型目标：60fps / 16.6ms 帧预算。现在要设置这些吗？"
- 测试 (Testing): 建议适合该引擎的框架 (Godot 用 GUT，Unity 用 NUnit 等)
- 禁止的模式 / 允许的库 (Forbidden Patterns / Allowed Libraries): 保留为占位符

### 协作步骤
向用户展示填好的偏好设置：
> "这是 [引擎] 的默认技术偏好设置。您想自定义其中的任何一项，还是让我保存默认值？"

在写入文件之前等待批准。

---

## 6. 确定知识盲区

检查引擎版本是否可能超出了 LLM 的训练数据范围。

**已知的近似覆盖范围**（随模型变化更新此内容）：
- LLM 知识截止日期: **2025年5月**
- Godot: 训练数据可能覆盖到 ~4.3
- Cocos Creator: 训练数据可能覆盖到 ~3.7 / 早期 3.8
- Unity: 训练数据可能覆盖到 ~2023.x / 早期的 6000.x
- Unreal: 训练数据可能覆盖到 ~5.3 / 早期的 5.4

将用户选择的版本与这些基准进行比较：

- **在训练数据内** → `低风险 (LOW RISK)` — 参考文档可选但推荐
- **接近边缘** → `中等风险 (MEDIUM RISK)` — 推荐参考文档
- **超出训练数据** → `高风险 (HIGH RISK)` — 需要参考文档

告知用户他们处于哪个类别以及原因。

---

## 7. 填充引擎参考文档

### 如果在训练数据内 (低风险 LOW RISK):

创建一个最小的 `docs/engine-reference/<engine>/VERSION.md`:

```markdown
# [引擎] — 版本参考

| 字段 | 值 |
|-------|-------|
| **引擎版本** | [版本] |
| **项目固定日期** | [今天的日期] |
| **LLM 知识截止** | 2025年5月 |
| **风险等级** | 低 (LOW) — 版本在 LLM 训练数据内 |

## 注意

此引擎版本在 LLM 的训练数据内。引擎参考文档是可选的，但如果智能体建议了不正确的 API，可以稍后添加。

随时运行 `/setup-engine refresh` 来填充完整的参考文档。
```

**不要**创建 breaking-changes.md、deprecated-apis.md 等 —— 它们会增加上下文成本，而价值极小。

### 如果超出训练数据 (中等/高风险 MEDIUM or HIGH RISK):

通过网络搜索创建完整的参考文档集：

1. **搜索官方的迁移/升级指南**：
   - `"[引擎] [旧版本] 到 [新版本] migration guide"`
   - `"[引擎] [版本] breaking changes"`
   - `"[引擎] [版本] changelog"`
   - `"[引擎] [版本] deprecated API"`

2. **从官方文档中获取并提取**：
   - 从训练截止点到当前版本之间，每个版本的破坏性变更
   - 带有替代方案的废弃 API
   - 新功能和最佳实践

3. **创建完整的参考目录**：
   ```
   docs/engine-reference/<engine>/
   ├── VERSION.md              # 版本固定 + 知识差距分析
   ├── breaking-changes.md     # 逐版本的破坏性变更
   ├── deprecated-apis.md      # "不要用 X → 改用 Y" 对照表
   ├── current-best-practices.md  # 训练截止以来的新实践
   └── modules/                # 按子系统分类的参考 (按需创建)
   ```

4. **使用来自网络搜索的真实数据填充每个文件**，遵循现有参考文档中建立的格式。每个文件必须有一个 "Last verified: [日期]" (最后验证日期) 标题。

5. **对于模块文件**：仅为发生重大变化的子系统创建模块文件。不要创建空的或最小的模块文件。

---

## 8. 更新 AGENTS.md 导入

更新 "Engine Version Reference" (引擎版本参考) 下的 `@` 导入以指向正确的引擎：

```markdown
## Engine Version Reference

@docs/engine-reference/<engine>/VERSION.md
```

如果之前的导入指向不同的引擎（例如，从 Godot 切换到 Unity），请更新它。

---

## 9. 更新智能体指令

对于所选引擎的专家智能体，验证它们是否有 "Version Awareness" (版本感知) 部分。如果没有，按照现有 Godot 专家智能体中的模式添加一个。

该部分应指示智能体：
1. 阅读 `docs/engine-reference/<engine>/VERSION.md`
2. 在建议代码之前检查已废弃的 API
3. 检查相关版本过渡的破坏性变更
4. 使用 WebSearch 验证不确定的 API

---

## 10. Refresh (刷新) 子命令

如果是作为 `/setup-engine refresh` 调用的：

1. 读取现有的 `docs/engine-reference/<engine>/VERSION.md` 以获取当前的引擎和版本
2. 使用 WebSearch 检查：
   - 自上次验证以来的新引擎版本发布
   - 更新的迁移指南
   - 新废弃的 API
3. 使用新发现更新所有参考文档
4. 更新所有修改过文件的 "Last verified" (最后验证) 日期
5. 报告更改了什么

---

## 11. 输出摘要

设置完成后，输出：

```
引擎设置完成
=====================
引擎:          [名称] [版本]
知识风险:      [低/中/高 (LOW/MEDIUM/HIGH)]
参考文档:      [已创建/已跳过]
AGENTS.md:     [已更新]
技术偏好:      [已创建/已更新]
智能体配置:    [已验证]

后续步骤:
1. 审查 docs/engine-reference/<engine>/VERSION.md
2. [如果来自 /brainstorm] 运行 /map-systems 将您的概念分解为各个系统
3. [如果来自 /brainstorm] 运行 /design-system 来编写各个系统的 GDD（引导式，逐节进行）
4. [如果来自 /brainstorm] 运行 /prototype [核心机制] 来测试核心循环
5. [如果是全新开始] 运行 /brainstorm 来发现您的游戏概念
6. 创建您的第一个里程碑：/sprint-plan new
```

---

## 护栏 / 防范规则

- 永远不要猜测引擎版本 —— 始终通过 WebSearch 或用户确认进行验证
- 永远不要在不询问的情况下覆盖现有的参考文档 —— 应该追加或更新
- 如果已经存在不同引擎的参考文档，请在替换之前询问
- 在对 AGENTS.md 进行编辑之前，始终向用户显示您将要更改的内容
- 如果 WebSearch 返回模棱两可的结果，显示给用户并让他们决定
