# Unity 6.3 LTS — 可选包与系统

**最后验证日期:** 2026-02-13

本文档索引了 Unity 6.3 LTS 中可用的**可选包和系统**。
这些不是核心引擎的一部分，但常用于特定类型的游戏。

---

## 如何使用本指南

**✅ 提供详细文档** - 查阅 `plugins/` 目录获取全面指南
**🟡 仅简要概述** - 链接到官方文档，使用 WebSearch 获取详细信息
**⚠️ 预览版 (Preview)** - 可能在未来版本中出现破坏性更改
**📦 需要包 (Package Required)** - 通过包管理器 (Package Manager) 安装

---

## 生产就绪的包 (提供详细文档)

### ✅ Cinemachine
- **用途:** 虚拟摄像机系统（动态摄像机，过场动画，摄像机混合）
- **适用场景:** 第三人称游戏，电影级过场，复杂的摄像机行为
- **知识差距:** Cinemachine 3.0+ (Unity 6) 与 2.x 相比有重大的 API 更改
- **状态:** 生产就绪 (Production-Ready)
- **包:** `com.unity.cinemachine` (Package Manager)
- **详细文档:** [plugins/cinemachine.md](plugins/cinemachine.md)
- **官方:** https://docs.unity3d.com/Packages/com.unity.cinemachine@3.0/manual/index.html

---

### ✅ Addressables (可寻址资产)
- **用途:** 高级资产管理（异步加载，远程内容，内存控制）
- **适用场景:** 大型项目，DLC，远程内容分发
- **知识差距:** Unity 6 改进，更好的性能
- **状态:** 生产就绪
- **包:** `com.unity.addressables` (Package Manager)
- **详细文档:** [plugins/addressables.md](plugins/addressables.md)
- **官方:** https://docs.unity3d.com/Packages/com.unity.addressables@2.0/manual/index.html

---

### ✅ DOTS / Entities (ECS)
- **用途:** 面向数据的技术栈 (用于大规模场景的高性能 ECS)
- **适用场景:** 拥有成千上万个实体的游戏，RTS，模拟类游戏
- **知识差距:** Entities 1.3+ (Unity 6) 已生产就绪，相比 0.x 有重大重写
- **状态:** 生产就绪 (截至 Unity 6.3 LTS)
- **包:** `com.unity.entities` (Package Manager)
- **详细文档:** [plugins/dots-entities.md](plugins/dots-entities.md)
- **官方:** https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/index.html

---

## 其他生产就绪的包 (简要概述)

### 🟡 Input System (新输入系统 - 已覆盖)
- **用途:** 现代的输入处理（可重新绑定，跨平台）
- **状态:** 生产就绪 (在 Unity 6 中为默认设置)
- **包:** `com.unity.inputsystem`
- **文档:** 参见 [modules/input.md](../modules/input.md)
- **官方:** https://docs.unity3d.com/Packages/com.unity.inputsystem@1.11/manual/index.html

---

### 🟡 UI Toolkit (已覆盖)
- **用途:** 现代的运行时 UI（类似 HTML/CSS，性能高）
- **状态:** 生产就绪 (Unity 6)
- **包:** 内置
- **文档:** 参见 [modules/ui.md](../modules/ui.md)
- **官方:** https://docs.unity3d.com/Packages/com.unity.ui@2.0/manual/index.html

---

### 🟡 Visual Effect Graph (VFX Graph / 视觉效果图)
- **用途:** GPU 加速的粒子系统（数百万个粒子）
- **适用场景:** 大规模视觉特效，火，烟，魔法，爆炸
- **状态:** 生产就绪
- **包:** `com.unity.visualeffectgraph` (仅限 URP/HDRP)
- **官方:** https://docs.unity3d.com/Packages/com.unity.visualeffectgraph@17.0/manual/index.html

---

### 🟡 Shader Graph (着色器图)
- **用途:** 可视化着色器编辑器（基于节点的着色器创建）
- **适用场景:** 无需编写 HLSL 代码即可自定义着色器
- **状态:** 生产就绪
- **包:** `com.unity.shadergraph` (URP/HDRP)
- **官方:** https://docs.unity3d.com/Packages/com.unity.shadergraph@17.0/manual/index.html

---

### 🟡 Timeline (时间轴)
- **用途:** 电影级序列（过场动画，脚本化事件）
- **适用场景:** 故事驱动的游戏，电影级动画，脚本化序列
- **状态:** 生产就绪
- **包:** `com.unity.timeline` (内置)
- **官方:** https://docs.unity3d.com/Packages/com.unity.timeline@1.8/manual/index.html

---

### 🟡 Animation Rigging (动画绑定)
- **用途:** 运行时 IK (反向运动学)，程序化动画
- **适用场景:** 脚部 IK，瞄准偏移，程序化肢体放置
- **状态:** 生产就绪 (Unity 6)
- **包:** `com.unity.animation.rigging`
- **官方:** https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.3/manual/index.html

---

### 🟡 ProBuilder
- **用途:** 编辑器内 3D 建模（关卡原型制作，白盒测试/灰盒测试）
- **适用场景:** 快速原型制作，关卡构建
- **状态:** 生产就绪
- **包:** `com.unity.probuilder`
- **官方:** https://docs.unity3d.com/Packages/com.unity.probuilder@6.0/manual/index.html

---

### 🟡 Netcode for GameObjects
- **用途:** 官方的 Unity 多人网络系统
- **适用场景:** 多人游戏（客户端-服务器架构）
- **状态:** 生产就绪
- **包:** `com.unity.netcode.gameobjects`
- **官方:** https://docs-multiplayer.unity3d.com/netcode/current/about/

---

### 🟡 Burst Compiler (Burst 编译器)
- **用途:** 用于 C# 作业的基于 LLVM 的编译器（大幅提升性能）
- **适用场景:** 对性能要求极高的代码，DOTS，作业系统 (Jobs System)
- **状态:** 生产就绪
- **包:** `com.unity.burst` (随 DOTS 自动安装)
- **官方:** https://docs.unity3d.com/Packages/com.unity.burst@1.8/manual/index.html

---

### 🟡 Jobs System (作业系统)
- **用途:** 多线程作业调度（CPU 并行化）
- **适用场景:** 性能优化，并行处理
- **状态:** 生产就绪
- **包:** 内置
- **官方:** https://docs.unity3d.com/Manual/JobSystem.html

---

### 🟡 Mathematics (数学库)
- **用途:** SIMD 数学库（为 Burst 优化）
- **适用场景:** DOTS，高性能数学运算
- **状态:** 生产就绪
- **包:** `com.unity.mathematics`
- **官方:** https://docs.unity3d.com/Packages/com.unity.mathematics@1.3/manual/index.html

---

### 🟡 ML-Agents (机器学习)
- **用途:** 使用强化学习训练 AI
- **适用场景:** 高级 AI 训练，程序化行为
- **状态:** 生产就绪
- **包:** `com.unity.ml-agents`
- **官方:** https://github.com/Unity-Technologies/ml-agents

---

### 🟡 Recorder (录制器)
- **用途:** 捕获游戏画面、截图、动画剪辑
- **适用场景:** 预告片，回放，调试录制
- **状态:** 生产就绪
- **包:** `com.unity.recorder`
- **官方:** https://docs.unity3d.com/Packages/com.unity.recorder@5.0/manual/index.html

---

## 预览/实验性包 (谨慎使用)

### ⚠️ Splines (样条线)
- **用途:** 运行时样条线创建和编辑
- **适用场景:** 道路，路径，程序化内容
- **状态:** 生产就绪 (Unity 6)
- **包:** `com.unity.splines`
- **官方:** https://docs.unity3d.com/Packages/com.unity.splines@2.6/manual/index.html

---

### ⚠️ Muse (AI 助手)
- **用途:** AI 驱动的资产创建（纹理，精灵，动画）
- **状态:** 预览版 (Unity 6)
- **包:** `com.unity.muse.*`
- **官方:** https://unity.com/products/muse

---

### ⚠️ Sentis (神经网络推理)
- **用途:** 在 Unity 中运行神经网络 (AI 推理)
- **状态:** 预览版
- **包:** `com.unity.sentis`
- **官方:** https://docs.unity3d.com/Packages/com.unity.sentis@2.0/manual/index.html

---

## 弃用的包 (避免在新项目中使用)

### ❌ UGUI (Canvas UI)
- **状态:** 仍然受支持，但推荐使用 UI Toolkit
- **替代方案:** UI Toolkit

---

### ❌ Legacy Particle System (旧版粒子系统)
- **状态:** 已弃用
- **替代方案:** Visual Effect Graph (VFX Graph)

---

### ❌ Legacy Animation (旧版动画)
- **状态:** 已弃用
- **替代方案:** Animator Controller (Mecanim)

---

## 按需 WebSearch 策略

对于未在上方列出的包，当用户询问时，使用以下方法：

1. 使用 **WebSearch** 查找最新文档: `"Unity 6.3 [包名称]"`
2. 验证包是否：
   - 在知识截止日期之后（超出 2025 年 5 月的训练数据）
   - 是预览版还是生产就绪版
   - 在 Unity 6.3 LTS 中是否仍受支持
3. 可以选择将发现缓存到 `plugins/[包名称].md` 中以备将来参考

---

## 快速决策指南

**我需要虚拟摄像机** → **Cinemachine**
**我需要异步资产加载 / DLC** → **Addressables**
**我需要成千上万个实体 (RTS, 模拟)** → **DOTS/Entities**
**我需要现代输入系统** → **Input System** (参见 modules/input.md)
**我需要 GPU 粒子** → **Visual Effect Graph**
**我需要可视化着色器** → **Shader Graph**
**我需要电影级过场** → **Timeline**
**我需要运行时 IK** → **Animation Rigging**
**我需要制作关卡原型** → **ProBuilder**
**我需要多人游戏** → **Netcode for GameObjects**

---

**最后更新:** 2026-02-13
**引擎版本:** Unity 6.3 LTS
**LLM 知识截止日期:** 2025 年 5 月
