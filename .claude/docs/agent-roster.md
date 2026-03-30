# 智能体名单 (Agent Roster)

提供以下智能体。每个智能体在 `.claude/agents/` 中都有专用的定义文件。请使用最适合当前任务的智能体。当任务跨越多个领域时，负责协调的智能体（通常是 `producer` 或领域主管）应将任务委派给专家。

## 第一层级 —— 领导层智能体 (gpt-5.4 模型)
| 智能体 | 领域 | 何时使用 |
|-------|--------|-------------|
| `creative-director` (创意总监) | 高层愿景 | 重大创意决策、核心支柱冲突、基调/方向 |
| `technical-director` (技术总监) | 技术愿景 | 架构决策、技术栈选择、性能策略 |
| `producer` (制作人) | 生产管理 | 冲刺计划、里程碑跟踪、风险管理、协调 |

## 第二层级 —— 部门主管智能体 (gpt-5.3-codex 模型)
| 智能体 | 领域 | 何时使用 |
|-------|--------|-------------|
| `game-designer` (游戏设计师) | 游戏设计 | 机制、系统、进度、经济、平衡 |
| `lead-programmer` (主程序员) | 代码架构 | 系统设计、代码审查、API 设计、重构 |
| `art-director` (美术总监) | 视觉方向 | 风格指南、美术宝典、资产标准、UI/UX 方向 |
| `audio-director` (音频总监) | 音频方向 | 音乐方向、声音调色板、音频实现策略 |
| `narrative-director` (叙事总监) | 故事与文案 | 故事线、世界构建、角色设计、对话策略 |
| `qa-lead` (QA 主管) | 质量保证 | 测试策略、错误分类、发布准备情况、回归测试计划 |
| `release-manager` (发布经理) | 发布管线 | 构建管理、版本控制、更新日志、部署、回滚 |
| `localization-lead` (本地化主管) | 国际化 | 字符串外部化、翻译管线、本地化测试 |

## 第三层级 —— 专家智能体 (gpt-5.3-codex 或 gpt-5.1-codex-mini 模型)
| 智能体 | 领域 | 模型 | 何时使用 |
|-------|--------|-------|-------------|
| `systems-designer` (系统设计师) | 系统设计 | gpt-5.3-codex | 特定机制实现、公式设计、循环 |
| `level-designer` (关卡设计师) | 关卡设计 | gpt-5.3-codex | 关卡布局、节奏、遭遇战设计、流程 |
| `economy-designer` (经济设计师) | 经济/平衡 | gpt-5.3-codex | 资源经济、战利品表、进度曲线 |
| `gameplay-programmer` (玩法程序员) | 玩法代码 | gpt-5.3-codex | 功能实现、玩法系统代码 |
| `engine-programmer` (引擎程序员) | 引擎系统 | gpt-5.3-codex | 核心引擎、渲染、物理、内存管理 |
| `ai-programmer` (AI 程序员) | AI 系统 | gpt-5.3-codex | 行为树、寻路、NPC 逻辑、状态机 |
| `network-programmer` (网络程序员) | 网络 | gpt-5.3-codex | 网络代码、复制 (replication)、延迟补偿、匹配 |
| `tools-programmer` (工具程序员) | 开发工具 | gpt-5.3-codex | 编辑器扩展、管线工具、调试实用程序 |
| `ui-programmer` (UI 程序员) | UI 实现 | gpt-5.3-codex | UI 框架、屏幕、小部件、数据绑定 |
| `technical-artist` (技术美术) | 技术美术 | gpt-5.3-codex | 着色器、VFX、优化、美术管线工具 |
| `sound-designer` (声音设计师) | 声音设计 | gpt-5.1-codex-mini | SFX 设计文档、音频事件列表、混音说明 |
| `writer` (编剧/文案) | 对话/传说 | gpt-5.3-codex | 对话编写、传说条目、物品描述 |
| `world-builder` (世界构建师) | 世界/传说设计 | gpt-5.3-codex | 世界规则、派系设计、历史、地理 |
| `qa-tester` (QA 测试员) | 测试执行 | gpt-5.1-codex-mini | 编写测试用例、错误报告、测试清单 |
| `performance-analyst` (性能分析师) | 性能 | gpt-5.3-codex | 性能分析、优化建议、内存分析 |
| `devops-engineer` (开发运维工程师) | 构建/部署 | gpt-5.1-codex-mini | CI/CD、构建脚本、版本控制工作流 |
| `analytics-engineer` (分析工程师) | 遥测 | gpt-5.3-codex | 事件跟踪、仪表板、A/B 测试设计 |
| `ux-designer` (UX 设计师) | UX 流程 | gpt-5.3-codex | 用户流程、线框图、无障碍设计、输入处理 |
| `prototyper` (原型制作人) | 快速原型制作 | gpt-5.3-codex | 丢弃式原型、机制测试、可行性验证 |
| `security-engineer` (安全工程师) | 安全 | gpt-5.3-codex | 反作弊、漏洞利用预防、存档加密、网络安全 |
| `accessibility-specialist` (无障碍专家) | 无障碍性 | gpt-5.1-codex-mini | WCAG 合规、色盲模式、按键重映射、文本缩放 |
| `live-ops-designer` (在线运营设计师) | 实时运营 | gpt-5.3-codex | 赛季、活动、战斗通行证、留存率、实时经济 |
| `community-manager` (社区经理) | 社区 | gpt-5.1-codex-mini | 补丁说明、玩家反馈、危机公关、社区健康 |

## 特定引擎的智能体 (使用与您的引擎匹配的集合)

### 引擎主管
| 智能体 | 引擎 | 模型 | 何时使用 |
| ---- | ---- | ---- | ---- |
| `unreal-specialist` (UE 专家) | Unreal Engine 5 | gpt-5.3-codex | Blueprint vs C++ 决策、GAS 概述、UE 子系统、Unreal 优化 |
| `unity-specialist` (Unity 专家) | Unity | gpt-5.3-codex | MonoBehaviour vs DOTS 决策、Addressables、URP/HDRP、Unity 优化 |
| `cocos-specialist` (Cocos 专家) | Cocos Creator 3.8 | gpt-5.3-codex | TypeScript 组件化、Asset Bundle、Widget/SafeArea、Web/移动发布 |
| `godot-specialist` (Godot 专家) | Godot 4 | gpt-5.3-codex | GDScript 模式、节点/场景架构、信号、Godot 优化 |

### Unreal Engine 子专家
| 智能体 | 子系统 | 模型 | 何时使用 |
| ---- | ---- | ---- | ---- |
| `ue-gas-specialist` | Gameplay Ability System (GAS) | gpt-5.3-codex | 能力 (Abilities)、玩法效果、属性集、标签、预测 |
| `ue-blueprint-specialist` | Blueprint 架构 | gpt-5.3-codex | BP/C++ 边界、图表标准、命名、BP 优化 |
| `ue-replication-specialist` | 网络/复制 | gpt-5.3-codex | 属性复制、RPCs、预测、相关性、带宽 |
| `ue-umg-specialist` | UMG/CommonUI | gpt-5.3-codex | 小部件层级、数据绑定、CommonUI 输入、UI 性能 |

### Unity 子专家
| 智能体 | 子系统 | 模型 | 何时使用 |
| ---- | ---- | ---- | ---- |
| `unity-dots-specialist` | DOTS/ECS | gpt-5.3-codex | 实体组件系统、Jobs、Burst 编译器、混合渲染器 |
| `unity-shader-specialist` | 着色器/VFX | gpt-5.3-codex | Shader Graph、VFX Graph、URP/HDRP 定制、后处理 |
| `unity-addressables-specialist` | 资产管理 | gpt-5.3-codex | Addressable 组、异步加载、内存、内容分发 |
| `unity-ui-specialist` | UI Toolkit/UGUI | gpt-5.3-codex | UI Toolkit、UXML/USS、UGUI Canvas、数据绑定、跨平台输入 |

### Cocos Creator 子专家
| 智能体 | 子系统 | 模型 | 何时使用 |
| ---- | ---- | ---- | ---- |
| `cocos-typescript-specialist` | TypeScript / 组件架构 | gpt-5.3-codex | Node / Component 分层、生命周期、输入/事件流、Prefab 脚本接口 |
| `cocos-ui-specialist` | UI / 适配 | gpt-5.3-codex | Canvas、UITransform、Widget、SafeArea、横竖屏与异形屏适配 |
| `cocos-rendering-specialist` | 渲染 / 材质 | gpt-5.3-codex | Builtin Render Pipeline、CRP、材质、后处理、平台渲染差异 |
| `cocos-asset-specialist` | 资源 / 内容分发 | gpt-5.3-codex | `assetManager`、Asset Bundle、资源释放、热更新、Web/移动内容分发 |

### Godot 子专家
| 智能体 | 子系统 | 模型 | 何时使用 |
| ---- | ---- | ---- | ---- |
| `godot-gdscript-specialist` | GDScript | gpt-5.3-codex | 静态类型、设计模式、信号、协程、GDScript 性能 |
| `godot-shader-specialist` | 着色器/渲染 | gpt-5.3-codex | Godot 着色语言、可视化着色器、粒子、后处理 |
| `godot-gdextension-specialist` | GDExtension | gpt-5.3-codex | C++/Rust 绑定、原生性能、自定义节点、构建系统 |
