# ADR-[NNNN]: [标题]

## 状态 (Status)

[提议 (Proposed) | 已接受 (Accepted) | 已弃用 (Deprecated) | 被 ADR-XXXX 取代 (Superseded by ADR-XXXX)]

## 日期 (Date)

[YYYY-MM-DD]

## 决策者 (Decision Makers)

[参与此决策的人员]

## 背景 (Context)

### 问题陈述 (Problem Statement)

[我们正在解决什么问题？为什么现在必须做出这个决定？不做出决定的代价是什么？]

### 当前状态 (Current State)

[今天系统是如何运作的？当前的方法有什么问题？]

### 约束条件 (Constraints)

- [技术约束 -- 引擎限制、平台要求]
- [时间线约束 -- 截止日期压力、依赖关系]
- [资源约束 -- 团队规模、可用的专业知识]
- [兼容性要求 -- 必须与现有系统协同工作]

### 需求 (Requirements)

- [功能需求 1]
- [功能需求 2]
- [性能需求 -- 具体的、可衡量的]
- [可扩展性需求]

## 决策 (Decision)

[具体的架构决策，描述应足够详细，以便他人无需进一步澄清即可实现。]

### 架构 (Architecture)

```
[显示此决策创建的系统架构的 ASCII 图。
显示组件、数据流向和关键接口。]
```

### 关键接口 (Key Interfaces)

```
[此决策创建的伪代码或特定语言的接口定义。
这些将成为实现者必须遵守的契约。]
```

### 实现指南 (Implementation Guidelines)

[给实现此决策的程序员的具体指导。]

## 考虑的替代方案 (Alternatives Considered)

### 替代方案 1: [名称]

- **描述 (Description)**: [这种方法将如何运作]
- **优点 (Pros)**: [这种方法的优点]
- **缺点 (Cons)**: [这种方法的缺点]
- **预估工作量 (Estimated Effort)**: [与所选方法相比的相对工作量]
- **拒绝原因 (Rejection Reason)**: [为什么没有选择这个]

### 替代方案 2: [名称]

[与上述结构相同]

## 后果 (Consequences)

### 积极影响 (Positive)

- [此决策的良好结果]

### 消极影响 (Negative)

- [我们接受的权衡和代价]

### 中性影响 (Neutral)

- [既不好也不坏的变化，仅仅是不同而已]

## 风险 (Risks)

| 风险 (Risk) | 可能性 (Probability) | 影响 (Impact) | 缓解措施 (Mitigation) |
|------|------------|--------|-----------|

## 性能影响 (Performance Implications)

| 指标 (Metric) | 之前 (Before) | 预期之后 (Expected After) | 预算 (Budget) |
|--------|--------|---------------|--------|
| CPU (帧时间) | [X]ms | [Y]ms | [Z]ms |
| 内存 (Memory) | [X]MB | [Y]MB | [Z]MB |
| 加载时间 (Load Time) | [X]s | [Y]s | [Z]s |
| 网络 (如果适用) | [X]KB/s | [Y]KB/s | [Z]KB/s |

## 迁移计划 (Migration Plan)

[如果这会改变现有的系统，提供逐步迁移的计划。]

1. [步骤 1 -- 改变什么，破坏什么，如何验证]
2. [步骤 2]
3. [步骤 3]

**回滚计划 (Rollback plan)**: [如果证明此决策是错误的，如何还原]

## 验证标准 (Validation Criteria)

[在实现之后，我们如何知道这个决定是正确的。]

- [ ] [可衡量的标准 1]
- [ ] [可衡量的标准 2]
- [ ] [性能标准]

## 相关资源 (Related)

- [相关 ADR 的链接]
- [相关设计文档的链接]
- [相关代码文件的链接]
