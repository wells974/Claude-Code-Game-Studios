---
name: gate-check
description: "验证在开发阶段之间推进的准备情况。生成 PASS/CONCERNS/FAIL 结论，并附带具体的阻碍项和必需的工件。"
argument-hint: "[target-phase: systems-design | technical-setup | pre-production | production | polish | release]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Bash, Write
---

# 阶段关卡验证 (Phase Gate Validation)

此技能验证项目是否准备好进入下一个开发阶段。它检查所需的工件、质量标准和阻碍项。

**区别于 `/project-stage-detect`**: 该技能是诊断性的（"我们在哪里？"）。
此技能是规定性的（带有正式结论的"我们准备好前进了么？"）。

## 生产阶段 (7)

项目将经历以下阶段：

1. **概念 (Concept)** — 头脑风暴，游戏概念文档
2. **系统设计 (Systems Design)** — 映射系统，编写 GDD
3. **技术设置 (Technical Setup)** — 引擎配置，架构决策
4. **前期制作 (Pre-Production)** — 原型制作，垂直切片验证
5. **制作 (Production)** — 功能开发（史诗/功能/任务 跟踪处于活动状态）
6. **打磨 (Polish)** — 性能，游戏测试，错误修复
7. **发布 (Release)** — 发布准备，认证

**当通过一个关卡时**，将新的阶段名称写入 `production/stage.txt`（单行，例如 `Production`）。这会立即更新状态栏。

---

## 1. 解析参数

- **带参数**: `/gate-check production` — 验证特定阶段的准备情况
- **无参数**: 使用与 `/project-stage-detect` 相同的启发式方法自动检测当前阶段，然后验证**下一个**阶段的转换

---

## 2. 阶段关卡定义

### 关卡: 概念 (Concept) → 系统设计 (Systems Design)

**所需工件:**
- [ ] `design/gdd/game-concept.md` 存在且包含内容
- [ ] 定义了游戏支柱（在概念文档或 `design/gdd/game-pillars.md` 中）

**质量检查:**
- [ ] 游戏概念已通过审查（`/design-review` 结论不是 MAJOR REVISION NEEDED）
- [ ] 描述并理解了核心循环
- [ ] 确定了目标受众

---

### 关卡: 系统设计 (Systems Design) → 技术设置 (Technical Setup)

**所需工件:**
- [ ] 系统索引存在于 `design/gdd/systems-index.md`，至少列出了 MVP 系统
- [ ] 在 `design/gdd/` 中至少有 1 个 GDD（除了 game-concept.md 和 systems-index.md 之外）

**质量检查:**
- [ ] GDD 通过设计审查（存在 8 个必需部分）
- [ ] 在系统索引中映射了系统依赖关系
- [ ] 定义了 MVP 优先级层级

---

### 关卡: 技术设置 (Technical Setup) → 前期制作 (Pre-Production)

**所需工件:**
- [ ] 已选择引擎（AGENTS.md 技术栈不是 `[CHOOSE]`）
- [ ] 已配置技术偏好（已填充 `.claude/docs/technical-preferences.md`）
- [ ] 在 `docs/architecture/` 中至少有 1 个架构决策记录 (ADR)
- [ ] 引擎参考文档存在于 `docs/engine-reference/` 中

**质量检查:**
- [ ] 架构决策涵盖核心系统（渲染、输入、状态管理）
- [ ] 技术偏好设置了命名约定和性能预算

---

### 关卡: 前期制作 (Pre-Production) → 制作 (Production)

**所需工件:**
- [ ] 在 `prototypes/` 中至少有 1 个带有 README 的原型
- [ ] 第一个冲刺计划存在于 `production/sprints/` 中
- [ ] 系统索引中所有的 MVP 层级 GDD 均已完成

**质量检查:**
- [ ] 原型验证了核心循环假设
- [ ] 冲刺计划引用了 GDD 中的实际工作项
- [ ] 定义了垂直切片范围

---

### 关卡: 制作 (Production) → 打磨 (Polish)

**所需工件:**
- [ ] `src/` 中有组织成子系统的活动代码
- [ ] GDD 中的所有核心机制都已实现（将 `design/gdd/` 与 `src/` 进行交叉引用）
- [ ] 主要游戏路径可从头到尾游玩
- [ ] 测试文件存在于 `tests/` 中
- [ ] 至少有 1 份游戏测试报告（或已运行 `/playtest-report`）

**质量检查:**
- [ ] 测试通过（如果配置了测试运行器，通过 Bash 运行测试套件）
- [ ] 在任何错误跟踪器或已知问题中没有严重/阻碍性错误
- [ ] 核心循环按照设计进行游玩（与 GDD 验收标准进行比较）
- [ ] 性能在预算范围内（检查 technical-preferences.md 目标）

---

### 关卡: 打磨 (Polish) → 发布 (Release)

**所需工件:**
- [ ] 里程碑计划中的所有功能均已实现
- [ ] 内容完成（设计文档中引用的所有关卡、资产、对话均存在）
- [ ] 本地化字符串已外部化（在 `src/` 中没有硬编码的面向玩家的文本）
- [ ] 存在 QA 测试计划
- [ ] 已审查平衡数据（已运行 `/balance-check`）
- [ ] 已完成发布检查表（已运行 `/release-checklist` 或 `/launch-checklist`）
- [ ] 已准备商店元数据（如果适用）
- [ ] 已起草更新日志/补丁说明

**质量检查:**
- [ ] `qa-lead` 已签署完整的 QA 通行证
- [ ] 所有测试通过
- [ ] 在所有目标平台上达到性能目标
- [ ] 没有已知的严重、高或中等严重性错误
- [ ] 涵盖基本无障碍功能（按键重映射，文本缩放（如果适用））
- [ ] 验证了所有目标语言的本地化
- [ ] 满足法律要求（EULA，隐私政策，年龄评级（如果适用））
- [ ] 构建干净地编译和打包

---

## 3. 运行关卡检查

对于目标关卡中的每个项目：

### 工件检查
- 使用 `Glob` 和 `Read` 验证文件是否存在且包含有意义的内容
- 不要只检查是否存在 —— 验证文件有真实内容（不仅仅是模板标题）
- 对于代码检查，验证目录结构和文件数量

### 质量检查
- 对于测试检查: 如果配置了测试运行器，通过 `Bash` 运行测试套件
- 对于设计审查检查: `Read` (读取) GDD 并检查 8 个必需的部分
- 对于性能检查: `Read` technical-preferences.md 并与 `tests/performance/` 中的任何分析数据或最近的 `/perf-profile` 输出进行比较
- 对于本地化检查: `Grep` 在 `src/` 中搜索硬编码字符串

### 交叉引用检查
- 将 `design/gdd/` 文档与 `src/` 实现进行比较
- 检查架构文档中引用的每个系统是否有相应的代码
- 验证冲刺计划引用了实际工作项

---

## 4. 协作评估

对于无法自动验证的项目，**询问用户**:

- "我无法自动验证核心循环是否好玩。是否经过了游戏测试？"
- "未找到游戏测试报告。是否进行过非正式测试？"
- "没有性能分析数据。你想运行 `/perf-profile` 吗？"

**永远不要对无法验证的项目假设 PASS（通过）。** 将它们标记为 MANUAL CHECK NEEDED（需要手动检查）。

---

## 5. 输出结论

```markdown
## 关卡检查: [当前阶段] → [目标阶段]

**日期**: [date]
**检查者**: gate-check skill

### 所需工件: [X/Y 存在]
- [x] design/gdd/game-concept.md — 存在，2.4KB
- [ ] docs/architecture/ — 缺失 (未找到 ADR)
- [x] production/sprints/ — 存在，1 个冲刺计划

### 质量检查: [X/Y 通过]
- [x] GDD 有 8/8 个必需部分
- [ ] 测试 — 失败 (tests/unit/ 中有 3 个失败)
- [?] 核心循环已测试 — 需要手动检查

### 阻碍项
1. **没有架构决策记录** — 在进入制作阶段之前，运行 `/architecture-decision` 创建一个涵盖核心系统架构的记录。
2. **3 个测试失败** — 在推进之前修复 tests/unit/ 中失败的测试。

### 建议
- [解决阻碍项的优先行动]
- [非阻碍性的可选改进]

### 结论: [通过 (PASS) / 有隐患 (CONCERNS) / 失败 (FAIL)]
- **PASS**: 存在所有必需工件，通过所有质量检查
- **CONCERNS**: 存在微小差距，但可以在下一阶段解决
- **FAIL**: 在推进之前必须解决严重的阻碍项
```

---

## 6. 在通过时更新阶段

当结论为 **PASS** 且用户确认他们想要推进时：

1. 将新的阶段名称写入 `production/stage.txt`（单行，没有尾随换行符）
2. 这将立即更新所有未来会话的状态栏

示例：如果通过了“前期制作 → 制作”关卡：
```bash
echo -n "Production" > production/stage.txt
```

**在写入前始终询问**: "关卡通过。我可以将 `production/stage.txt` 更新为 'Production' 吗？"

---

## 7. 后续行动

根据结论，建议具体的下一步：

- **没有游戏概念？** → `/brainstorm` 创建一个
- **没有系统索引？** → `/map-systems` 将概念分解为系统
- **缺少设计文档？** → `/reverse-document` 或委派给 `game-designer`
- **缺少 ADR？** → `/architecture-decision`
- **测试失败？** → 委派给 `lead-programmer` 或 `qa-tester`
- **没有测试数据？** → `/playtest-report`
- **性能未知？** → `/perf-profile`
- **未本地化？** → `/localize`
- **准备好发布了？** → `/launch-checklist`

---

## 协作协议

此技能遵循协作设计原则：

1. **首先扫描**: 检查所有工件和质量关卡
2. **询问未知事项**: 不要对无法验证的事项假设通过 (PASS)
3. **展示发现**: 显示带有状态的完整检查表
4. **用户决定**: 结论是一个建议 —— 最终决定权在用户
5. **获得批准**: "我可以将此关卡检查报告写入 production/gate-checks/ 吗？"

**永远不要**阻止用户前进 —— 结论是建议性的。记录风险，并让用户决定是否不顾隐患继续前进。
