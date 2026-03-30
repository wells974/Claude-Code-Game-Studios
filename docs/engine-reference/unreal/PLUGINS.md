# 虚幻引擎 5.7 插件 - 推荐及说明

**最后验证日期:** 2026-02-13

本文档列出了在 UE 5.7 中用于不同系统和功能的推荐插件。
大多数这些插件在引擎中都是内置的，但需要启用。

---

## 核心游戏玩法 (Core Gameplay)

### 游戏能力系统 (Gameplay Ability System - GAS)
- **状态:** 内置，生产就绪
- **用途:** 复杂的战斗系统、能力、增益/减益(buffs/debuffs)、属性。高度可扩展且支持多人游戏。
- **启用方法:** `Plugins > Gameplay Abilities`

### 增强输入 (Enhanced Input)
- **状态:** 内置，默认启用 (自 5.1 起)
- **用途:** 所有项目的标准输入系统。支持上下文、修饰符(modifiers)和触发器(triggers)。
- **启用方法:** 默认启用。

---

## 用户界面 (UI)

### Common UI
- **状态:** 内置，生产就绪
- **用途:** 跨平台 UI 开发。处理输入路由、手柄导航和 UI 堆栈管理。
- **启用方法:** `Plugins > Common UI`

---

## 动画 (Animation)

### 运动变形系统 (Motion Warping)
- **状态:** 内置
- **用途:** 动态调整动画以适应环境（例如，金库跳跃，与不同高度的墙对齐）。
- **启用方法:** `Plugins > Motion Warping`

### Control Rig
- **状态:** 内置，默认启用
- **用途:** 引擎内程序化动画和绑定系统。

---

## 摄像机 (Camera)

### 玩法摄像机系统 (Gameplay Camera System)
- **状态:** 内置，生产就绪 (自 5.5 起引入)
- **用途:** 新的基于节点的系统，用于创建复杂的行为摄像机（取代了传统的 Camera Manager/摄像机管理器）。
- **启用方法:** `Plugins > Gameplay Camera`

---

## 开放世界与程序化生成 (Open World & Procedural)

### 程序化内容生成框架 (Procedural Content Generation Framework - PCG)
- **状态:** 内置，在 5.7 中生产就绪
- **用途:** 基于节点的环境和关卡填充。取代了许多传统的植被(foliage)工具。
- **启用方法:** `Plugins > Procedural Content Generation Framework`

### 水系统 (Water System)
- **状态:** 内置 (实验性/Beta)
- **用途:** 具有浮力和波浪交互的海洋、河流和湖泊。
- **启用方法:** `Plugins > Water`

---

## 渲染与视觉特效 (Rendering & VFX)

### Substrate 材质 (Substrate Materials)
- **状态:** 内置，在 5.7 中生产就绪
- **用途:** 模块化材质系统。
- **启用方法:** `Project Settings > Engine > Substrate > Enable Substrate` (需要重启引擎，会重新编译着色器)

### Niagara
- **状态:** 内置，默认启用
- **用途:** 所有视觉特效的标准系统（取代了 Cascade）。

---

## 音频 (Audio)

### MetaSounds
- **状态:** 内置，默认启用
- **用途:** 所有项目的标准程序化音频系统。

---

## 开发者工具 (Developer Tools)

### 建模工具编辑器模式 (Modeling Tools Editor Mode)
- **状态:** 内置
- **用途:** 直接在虚幻引擎中创建和编辑网格体。
- **启用方法:** `Plugins > Modeling Tools Editor Mode`

### 虚幻引擎的 Python 编辑器脚本插件 (Python Editor Script Plugin)
- **状态:** 内置
- **用途:** 自动化编辑器任务、流水线集成。
- **启用方法:** `Plugins > Python Editor Script Plugin`

---

## 外部/第三方 (Third-Party) (可选，但常用)

### RiderLink (适用于 JetBrains Rider)
- **用途:** 如果使用 Rider 作为 C++ IDE，这提供了更好的集成（实时代码分析，引擎内控制台）。

### 虚幻引擎的 GitHub Copilot (或类似工具)
- **用途:** 在 IDE 中的 AI 辅助功能。

---

## 总结

对于现代的 UE 5.7 项目，强烈建议尽早启用并学习以下插件，因为它们代表了引擎的未来方向：

1. **Gameplay Ability System (GAS)** (用于复杂的角色/战斗)
2. **Common UI** (用于菜单和跨平台支持)
3. **Gameplay Camera System** (用于动态摄像机)
4. **PCG Framework** (用于世界构建)
