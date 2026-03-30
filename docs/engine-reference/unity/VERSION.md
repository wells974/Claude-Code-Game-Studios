# Unity 引擎 — 版本参考

| 字段 | 值 |
|-------|-------|
| **引擎版本** | Unity 6.3 LTS |
| **发布日期** | 2025 年 12 月 |
| **项目固定日期** | 2026-02-13 |
| **最后文档验证** | 2026-02-13 |
| **LLM 知识截止日期** | 2025 年 5 月 |

## 知识差距警告

LLM 的训练数据可能只覆盖到 Unity 的 ~2022 LTS (2022.3) 版本。整个 Unity 6 发布系列（以前称为 Unity 2023 Tech Stream）引入了模型**不知道**的重大更改。在建议 Unity API 调用之前，请务必交叉引用此目录。

## 截止日期后的版本时间线

| 版本 | 发布时间 | 风险级别 | 关键主题 |
|---------|---------|------------|-----------|
| 6.0 | 2024 年 10 月 | 高 (HIGH) | Unity 6 品牌重塑，新的渲染功能，Entities 1.3，DOTS 改进 |
| 6.1 | 2024 年 11 月 | 中 (MEDIUM) | Bug 修复，稳定性改进 |
| 6.2 | 2024 年 12 月 | 中 (MEDIUM) | 性能优化，新的输入系统改进 |
| 6.3 LTS | 2025 年 12 月 | 高 (HIGH) | 6.0 以来的首个 LTS 版本，生产就绪的 DOTS，增强的图形功能 |

## 从 2022 LTS 到 Unity 6.3 LTS 的主要更改

### 破坏性更改 (Breaking Changes)
- **Entities/DOTS**: Entities 1.0+ 中的重大 API 彻底改革，完全重新设计了 ECS 模式
- **输入系统 (Input System)**: 旧版 Input Manager 被弃用，新的 Input System 成为默认设置
- **渲染 (Rendering)**: URP/HDRP 的重大升级，SRP Batcher 的改进
- **Addressables**: 资产管理工作流更改
- **脚本 (Scripting)**: 支持 C# 9，新的 API 模式

### 新功能（截止日期后）
- **DOTS**: 生产就绪的实体组件系统 (Entity Component System) (Entities 1.3+)
- **图形 (Graphics)**: 增强的 URP/HDRP 管线，GPU 常驻绘制器 (GPU Resident Drawer)
- **多人游戏 (Multiplayer)**: Netcode for GameObjects 的改进
- **UI Toolkit**: 生产就绪的运行时 UI（在新项目中取代 UGUI）
- **异步资产加载**: Addressables 性能的改进
- **Web**: 支持 WebGPU

### 弃用的系统
- **旧版 Input Manager**: 请使用新的 Input System 包
- **旧版粒子系统 (Particle System)**: 请使用视觉效果图 (Visual Effect Graph)
- **UGUI**: 仍然受支持，但建议新项目使用 UI Toolkit
- **旧的 ECS (GameObjectEntity)**: 被现代的 DOTS/Entities 取代

## 验证来源

- 官方文档: https://docs.unity3d.com/6000.0/Documentation/Manual/index.html
- Unity 6 发布说明: https://unity.com/releases/unity-6
- Unity 6.3 LTS 公告: https://unity.com/blog/unity-6-3-lts-is-now-available
- 迁移指南: https://docs.unity3d.com/6000.0/Documentation/Manual/upgrade-guides.html
- Unity 6 支持: https://unity.com/releases/unity-6/support
- C# API 参考: https://docs.unity3d.com/6000.0/Documentation/ScriptReference/index.html
