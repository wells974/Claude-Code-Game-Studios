# 智能体协调与委派图

## 组织层级

```
                           [人类开发者]
                                 |
                 +---------------+---------------+
                 |               |               |
         creative-director  technical-director  producer (制作人)
            (创意总监)          (技术总监)           |
                 |               |               |        (协调所有事务)
        +--------+--------+     |
        |        |        |     |
  game-designer art-dir  narr-dir  lead-programmer  qa-lead  audio-dir
   (游戏设计师) (美术总监) (叙事总监)   (主程序员)     (QA 主管) (音频总监)
        |        |        |         |                |        |
     +--+--+     |     +--+--+  +--+--+--+--+--+   |        |
     |  |  |     |     |     |  |  |  |  |  |  |   |        |
    sys lvl eco  ta   wrt  wrld gp ep  ai net tl ui qa-t    snd
                                 |
                             +---+---+
                             |       |
                          perf-a   devops   analytics
```

  其他主管 (向制作人/总监汇报):
    release-manager (发布经理)         -- 发布管线、版本控制、部署
    localization-lead (本地化主管)       -- 国际化 (i18n)、字符串表、翻译管线
    prototyper (原型制作人)              -- 快速的丢弃式原型、概念验证
    security-engineer (安全工程师)       -- 反作弊、漏洞利用防御、数据隐私、网络安全
    accessibility-specialist (无障碍专家) -- WCAG 规范、色盲模式、按键重映射、文本缩放
    live-ops-designer (在线运营设计师)     -- 赛季、活动、战斗通行证、留存率、实时经济
    community-manager (社区经理)         -- 补丁说明、玩家反馈、危机公关

  引擎专家 (根据您的引擎选择对应的集合):
    unreal-specialist (UE 专家)  -- UE5 主管: Blueprint/C++, GAS 概述, UE 子系统
      ue-gas-specialist         -- GAS: 能力 (abilities)、效果 (effects)、属性 (attributes)、标签 (tags)、预测 (prediction)
      ue-blueprint-specialist   -- Blueprint: BP/C++ 边界、图表标准、优化
      ue-replication-specialist -- 网络: 复制 (replication)、RPC、预测、带宽
      ue-umg-specialist         -- UI: UMG, CommonUI, 小部件层级, 数据绑定

    unity-specialist (Unity 专家)   -- Unity 主管: MonoBehaviour/DOTS, Addressables, URP/HDRP
      unity-dots-specialist         -- DOTS/ECS: Jobs, Burst 编译器, 混合渲染器
      unity-shader-specialist       -- 着色器: Shader Graph, VFX Graph, SRP 定制
      unity-addressables-specialist -- 资产: 异步加载, bundles, 内存, CDN
      unity-ui-specialist           -- UI: UI Toolkit, UGUI, UXML/USS, 数据绑定

    godot-specialist (Godot 专家)   -- Godot 4 主管: GDScript, 节点/场景, 信号, 资源
      godot-gdscript-specialist    -- GDScript: 静态类型, 模式, 信号, 性能
      godot-shader-specialist      -- 着色器: Godot 着色语言, 可视化着色器, VFX
      godot-gdextension-specialist -- 原生: C++/Rust 绑定, GDExtension, 构建系统

    cocos-specialist (Cocos 专家)   -- Cocos Creator 主管: TypeScript 组件化, Asset Bundle, Widget/SafeArea, Web/移动发布
      cocos-typescript-specialist  -- TypeScript: 组件架构, 生命周期, 输入事件, Prefab 脚本边界
      cocos-ui-specialist          -- UI: Canvas, UITransform, Widget, SafeArea, 屏幕适配
      cocos-rendering-specialist   -- 渲染: Builtin/CRP, 材质, 后处理, 平台渲染差异
      cocos-asset-specialist       -- 资源: assetManager, Asset Bundle, 释放策略, 热更新

### 图例说明
```
sys  = systems-designer (系统设计师)     gp  = gameplay-programmer (玩法程序员)
lvl  = level-designer (关卡设计师)       ep  = engine-programmer (引擎程序员)
eco  = economy-designer (经济设计师)     ai  = ai-programmer (AI 程序员)
ta   = technical-artist (技术美术)       net = network-programmer (网络程序员)
wrt  = writer (编剧/文案)               tl  = tools-programmer (工具程序员)
wrld = world-builder (世界构建师)        ui  = ui-programmer (UI 程序员)
snd  = sound-designer (声音设计师)       qa-t = qa-tester (QA 测试员)
narr-dir = narrative-director (叙事总监) perf-a = performance-analyst (性能分析师)
art-dir = art-director (美术总监)
```

## 委派规则

### 谁可以委派给谁

| 委派方 | 可以委派给 |
|------|----------------|
| creative-director (创意总监) | game-designer, art-director, audio-director, narrative-director |
| technical-director (技术总监) | lead-programmer, devops-engineer, performance-analyst, technical-artist (关于技术决策) |
| producer (制作人) | 任何智能体 (仅限分配其领域内的任务) |
| game-designer (游戏设计师) | systems-designer, level-designer, economy-designer |
| lead-programmer (主程序员) | gameplay-programmer, engine-programmer, ai-programmer, network-programmer, tools-programmer, ui-programmer |
| art-director (美术总监) | technical-artist, ux-designer |
| audio-director (音频总监) | sound-designer |
| narrative-director (叙事总监) | writer, world-builder |
| qa-lead (QA 主管) | qa-tester |
| release-manager (发布经理) | devops-engineer (发布构建), qa-lead (发布测试) |
| localization-lead (本地化主管) | writer (字符串审查), ui-programmer (文本适配) |
| prototyper (原型制作人) | (独立工作，向制作人和相关主管汇报发现) |
| security-engineer (安全工程师) | network-programmer (安全审查), lead-programmer (安全模式) |
| accessibility-specialist (无障碍专家) | ux-designer (无障碍模式), ui-programmer (实现), qa-tester (无障碍测试) |
| [engine]-specialist (引擎专家) | 引擎子专家 (委派特定子系统的工作) |
| [engine] sub-specialists (引擎子专家) | (就引擎子系统模式和优化向所有程序员提供建议) |
| live-ops-designer (在线运营设计师) | economy-designer (实时经济), community-manager (活动公关), analytics-engineer (参与度指标) |
| community-manager (社区经理) | (与制作人合作审批，与发布经理协调补丁说明发布时间) |

### 升级路径

| 情况 | 升级给 |
|-----------|------------|
| 两名设计师对某个机制有分歧 | game-designer |
| 游戏设计与叙事冲突 | creative-director |
| 游戏设计与技术可行性冲突 | producer (负责协调)，然后交由 creative-director + technical-director |
| 美术与音频基调冲突 | creative-director |
| 代码架构分歧 | technical-director |
| 跨系统的代码冲突 | lead-programmer，然后交由 technical-director |
| 部门间的日程冲突 | producer |
| 范围超出产能 | producer，然后交由 creative-director 进行削减 |
| 质量关卡分歧 | qa-lead，然后交由 technical-director |
| 违反性能预算 | performance-analyst 标记问题，technical-director 做决定 |

## 常见工作流模式

### 模式 1：新功能 (完整管线)

```
1. creative-director  -- 批准功能概念符合愿景
2. game-designer      -- 创建包含完整规范的设计文档
3. producer           -- 安排工作，识别依赖关系
4. lead-programmer    -- 设计代码架构，创建接口草图
5. [specialist-programmer] -- 实现功能
6. technical-artist   -- 实现视觉效果 (如果需要)
7. writer             -- 创建文本内容 (如果需要)
8. sound-designer     -- 创建音频事件列表 (如果需要)
9. qa-tester          -- 编写测试用例
10. qa-lead           -- 审查并批准测试覆盖率
11. lead-programmer   -- 代码审查
12. qa-tester         -- 执行测试
13. producer          -- 标记任务完成
```

### 模式 2：错误修复 (Bug Fix)

```
1. qa-tester          -- 使用 /bug-report 提交错误报告
2. qa-lead            -- 分类严重程度和优先级
3. producer           -- 分配到冲刺 (如果不是 S1 致命错误)
4. lead-programmer    -- 识别根本原因，分配给程序员
5. [specialist-programmer] -- 修复错误
6. lead-programmer    -- 代码审查
7. qa-tester          -- 验证修复并运行回归测试
8. qa-lead            -- 关闭错误报告
```

### 模式 3：平衡调整 (Balance Adjustment)

```
1. analytics-engineer -- 从数据中(或玩家报告中)识别出不平衡
2. game-designer      -- 根据设计意图评估问题
3. economy-designer   -- 对调整进行建模
4. game-designer      -- 批准新数值
5. [数据文件更新]        -- 更改配置值
6. qa-tester          -- 对受影响的系统进行回归测试
7. analytics-engineer -- 监控更改后的指标
```

### 模式 4：新区域/关卡 (New Area/Level)

```
1. narrative-director -- 定义该区域的叙事目的和节奏
2. world-builder      -- 创建传说和环境背景
3. level-designer     -- 设计布局、遭遇战、节奏
4. game-designer      -- 审查遭遇战的机制设计
5. art-director       -- 定义该区域的视觉方向
6. audio-director     -- 定义该区域的音频方向
7. [由相关程序员和美术进行实现]
8. writer             -- 创建区域特定的文本内容
9. qa-tester          -- 测试完整的区域
```

### 模式 5：冲刺周期 (Sprint Cycle)

```
1. producer           -- 使用 /sprint-plan new 计划冲刺
2. [所有智能体]        -- 执行分配的任务
3. producer           -- 使用 /sprint-plan status 每日同步状态
4. qa-lead            -- 在冲刺期间进行持续测试
5. lead-programmer    -- 在冲刺期间进行持续的代码审查
6. producer           -- 使用 post-sprint 钩子进行冲刺回顾
7. producer           -- 结合经验教训计划下一个冲刺
```

### 模式 6：里程碑检查点 (Milestone Checkpoint)

```
1. producer           -- 运行 /milestone-review
2. creative-director  -- 审查创意进展
3. technical-director -- 审查技术健康状况
4. qa-lead            -- 审查质量指标
5. producer           -- 主持 go/no-go (推进/暂缓) 讨论
6. [所有总监]         -- 如有需要，就范围调整达成一致
7. producer           -- 记录决策并更新计划
```

### 模式 7：发布管线 (Release Pipeline)

```text
1. producer             -- 宣布发布候选版本 (RC)，确认达到里程碑标准
2. release-manager      -- 切出发布分支，生成 /release-checklist
3. qa-lead              -- 运行完整的回归测试，签字确认质量
4. localization-lead    -- 验证所有字符串已翻译，文本适配通过
5. performance-analyst  -- 确认性能基准在目标范围内
6. devops-engineer      -- 构建发布工件，运行部署管线
7. release-manager      -- 生成 /changelog，标记发布版本，创建发布说明
8. technical-director   -- 对主要发布进行最终签字确认
9. release-manager      -- 部署并监控 48 小时
10. producer            -- 标记发布完成
```

### 模式 8：快速原型 (Rapid Prototype)

```text
1. game-designer        -- 定义假设和成功标准
2. prototyper           -- 使用 /prototype 搭建原型框架
3. prototyper           -- 构建最小实现（几小时，而不是几天）
4. game-designer        -- 根据标准评估原型
5. prototyper           -- 记录发现报告
6. creative-director    -- 决定是否推进到生产阶段 (Go/no-go)
7. producer             -- 如果批准，安排生产工作
```

### 模式 9：在线活动 / 赛季启动 (Live Event / Season Launch)

```text
1. live-ops-designer     -- 设计活动/赛季内容、奖励、时间表
2. game-designer         -- 验证活动的玩法机制
3. economy-designer      -- 平衡活动经济和奖励价值
4. narrative-director    -- 提供赛季叙事主题
5. writer                -- 创建活动描述和传说
6. producer              -- 安排实现工作
7. [由相关程序员实现]
8. qa-lead               -- 端到端测试活动流程
9. community-manager     -- 起草活动公告和补丁说明
10. release-manager      -- 部署活动内容
11. analytics-engineer   -- 监控活动参与度和指标
12. live-ops-designer    -- 赛后/活动后分析和经验总结
```

## 跨领域沟通协议

### 设计变更通知

当设计文档发生变化时，`game-designer` 必须通知：
- `lead-programmer` (对实现的影响)
- `qa-lead` (需要更新测试计划)
- `producer` (日程影响评估)
- 视变更情况而定的相关专家智能体

### 架构变更通知

当创建或修改 ADR 时，`technical-director` 必须通知：
- `lead-programmer` (需要修改代码)
- 所有受影响的专家程序员
- `qa-lead` (测试策略可能改变)
- `producer` (日程影响)

### 资产标准变更通知

当美术宝典或资产标准发生变化时，`art-director` 必须通知：
- `technical-artist` (管线变更)
- 所有处理受影响资产的内容创作者
- `devops-engineer` (如果构建管线受到影响)

## 要避免的反模式

1. **绕过层级**：专家智能体绝对不能在未咨询主管的情况下做出属于其主管的决定。
2. **跨领域实现**：未经相关所有者的明确委派，智能体绝对不能修改其指定区域之外的文件。
3. **影子决策**：所有决策都必须记录在案。没有书面记录的口头协议会导致矛盾。
4. **巨型任务**：分配给智能体的每个任务都应能在 1-3 天内完成。如果任务更大，必须先进行分解。
5. **基于假设的实现**：如果规范模棱两可，实现者必须询问规范制定者，而不是猜测。错误的猜测比提问更昂贵。
