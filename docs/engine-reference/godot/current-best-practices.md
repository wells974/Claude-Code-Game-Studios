# Godot — 当前最佳实践 (Current Best Practices)

最后验证日期: 2026-02-12 | 引擎版本: Godot 4.6

自模型训练数据 (~4.3) 以来**新增或更改**的最佳实践。
这是对智能体内置知识的补充（而不是替换）。

## GDScript (4.5+)

- **可变参数 (Variadic arguments)**: 函数可以接受任意数量的参数
  ```gdscript
  func log_values(prefix: String, values: Variant...) -> void:
      for v in values:
          print(prefix, ": ", v)
  ```

- **抽象类和方法 (Abstract classes and methods)**: 使用 `@abstract` 强制继承
  ```gdscript
  @abstract
  class_name BaseEnemy extends CharacterBody3D

  @abstract
  func get_attack_pattern() -> Array[Attack]:
      pass  # 子类必须覆盖此方法
  ```

- **脚本回溯 (Script backtracing)**: 即使在 Release 构建中也能提供详细的调用堆栈

## Physics 物理 (4.6)

- **Jolt Physics 是新项目的默认 3D 引擎**
  - 比 GodotPhysics3D 具有更好的确定性和稳定性
  - 某些 HingeJoint3D 属性（如 `damp`）仅在 GodotPhysics 下有效
  - 切换方法: Project Settings (项目设置) → Physics → 3D → Physics Engine
  - 2D 物理未更改（仍为 Godot Physics 2D）

## Rendering 渲染 (4.6)

- **Windows 上的默认后端是 D3D12**（以前是 Vulkan） — 为了更好的驱动程序兼容性
- **泛光 (Glow) 现在在色调映射 (tonemapping) 之前处理**，并采用屏幕混合模式 — 现有的泛光设置看起来可能会有所不同
- **SSR 全面翻新** — 在真实感、稳定性和性能方面有显著提升
- **AgX 色调映射器** — 新增白点 (white point) 和对比度 (contrast) 控制

## Rendering 渲染 (4.5)

- **着色器烘焙器 (Shader Baker)**: 预编译着色器以消除启动时的卡顿
- **SMAA 1x**: 新的抗锯齿 (AA) 选项 — 比 FXAA 更清晰，比 TAA 性能开销更低
- **模板缓冲区 (Stencil buffer)**: 可用于高级遮罩/传送门效果
- **弯曲法线贴图 (Bent normal maps)**: 法线贴图纹理中的定向遮蔽
- **高光遮蔽 (Specular occlusion)**: 环境光遮蔽现在会影响反射

## Accessibility 辅助功能 (4.5+)

- **屏幕阅读器支持**: Control 节点通过 AccessKit 与辅助功能工具集成
- **实时翻译预览**: 直接在编辑器中测试不同语言的 GUI 布局
- **FoldableContainer**: 全新的手风琴式 UI 节点，用于可折叠部分
- **递归禁用 Control**: 可通过单一属性禁用整个节点层次结构的鼠标/焦点交互

## Animation 动画 (4.5+)

- **骨骼约束 3D (BoneConstraint3D)**: 使用修饰符将骨骼绑定到其他骨骼
  - AimModifier3D (瞄准修饰符), CopyTransformModifier3D (复制变换修饰符), ConvertTransformModifier3D (转换变换修饰符)

## Animation 动画 (4.6)

- **IK 系统完全恢复**: 3D 重新引入了完整的反向动力学 (Inverse kinematics)
  - 可用的修饰符: CCDIK, FABRIK, Jacobian IK, Spline IK, TwoBoneIK
  - 通过 `SkeletonModifier3D` 节点应用

## Resources 资源 (4.5+)

- **`duplicate_deep()`**: 对嵌套资源树进行显式深度复制
  - 保留了旧的 `duplicate()` 行为以实现向后兼容
  - 当你需要嵌套资源的每个实例副本时，请使用 `duplicate_deep()`

## Navigation 导航 (4.5+)

- **专用的 2D 导航服务器**: 不再通过 3D NavigationServer 进行代理
  - 减小了纯 2D 游戏的导出二进制文件体积

## UI 用户界面 (4.6)

- **双焦点系统 (Dual-focus system)**: 鼠标/触摸焦点现在与键盘/手柄焦点分离
  - 视觉反馈因输入方法而异
  - 在设计自定义焦点行为时需要考虑这一点

## Editor Workflow 编辑器工作流 (4.6)

- 灵活的停靠面板拖放，带有蓝色轮廓预览（包括底部面板）
- 大多数面板支持浮动窗口（除了调试器 Debugger）
- 新的键盘快捷键: Alt+O (输出 Output), Alt+S (着色器 Shader)
- 导出变量自动生成: 将资源从文件系统拖入脚本编辑器
- 启用“实时预览 (Live Preview)”后，快速打开对话框 (Quick Open) 支持实时预览
- 新的“选择模式 (Select Mode)”（v 键）防止意外变换；旧模式重命名为“变换模式 (Transform Mode)”（q 键）

## Platform 平台 (4.5+)

- **visionOS 导出**: 自开源以来的第一个新平台（窗口化应用模式）
- **SDL3 手柄驱动**: 更好的跨平台手柄支持
- **Android**: 无边框显示、摄像头数据流访问、16KB 页面支持 (Android 15+)
- **Linux**: Wayland 子窗口支持，可实现多窗口功能