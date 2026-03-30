# Godot — 破坏性更改 (Breaking Changes)

最后验证日期: 2026-02-12

Godot 版本之间的更改，重点关注 LLM 知识截止日期之后的更改 (4.4+)。

## 4.5 → 4.6 (2026年1月 — 截止日期后，高风险)

| 子系统 | 更改 | 详细信息 |
|-----------|--------|---------|
| Physics (物理) | Jolt 现在是 **默认** 的 3D 物理引擎 | 新项目自动使用 Jolt。现有项目保留其原有设置。某些 HingeJoint3D 属性（如 `damp`）仅在 GodotPhysics 下有效。 |
| Rendering (渲染) | 泛光 (Glow) 在色调映射 (tonemapping) **之前** 处理 | 以前是在色调映射之后。带有泛光的场景看起来会有所不同。在 WorldEnvironment 中调整强度/混合 (intensity/blend)。 |
| Rendering (渲染) | Windows 上的默认后端改为 D3D12 | 以前是 Vulkan。为了更好的驱动程序兼容性。 |
| Rendering (渲染) | AgX 色调映射器 (tonemapper) 新增控制 | 添加了白点 (white point) 和对比度 (contrast) 参数。 |
| Core (核心) | Quaternion 初始化为单位四元数 (identity) | 以前是零 (zero)。不太可能影响大多数代码，但在技术上是破坏性更改。 |
| UI (用户界面) | 双焦点系统 (Dual-focus system) | 鼠标/触摸焦点现在与键盘/手柄焦点分离。视觉反馈因输入方法而异。 |
| Animation (动画) | IK 系统已完全恢复 | CCDIK, FABRIK, Jacobian IK, Spline IK, TwoBoneIK 通过 SkeletonModifier3D 节点实现。 |
| Editor (编辑器) | 新的“现代 (Modern)”主题默认设置 | 灰度取代了蓝色调。恢复方法: Editor Settings → Interface → Theme → Style: Classic |
| Editor (编辑器) | “选择模式 (Select Mode)”快捷键更改 | 新的“选择模式”（v 键）可防止意外变换。旧模式重命名为“变换模式 (Transform Mode)”（q 键）。 |
| 2D | TileMapLayer 场景图块旋转 | 场景图块 (Scene tiles) 现在可以像图集图块 (atlas tiles) 一样旋转。 |
| Localization (本地化) | CSV 复数形式支持 | 不再需要 Gettext 来实现复数形式。添加了上下文 (Context) 列。 |
| C# | 自动字符串提取 | 翻译字符串自动从 C# 代码中提取。 |
| Plugins (插件) | 新的 EditorDock 类 | 用于插件停靠面板 (docks) 的专用容器，具有布局控制功能。 |

## 4.4 → 4.5 (2025年末 — 截止日期后，高风险)

| 子系统 | 更改 | 详细信息 |
|-----------|--------|---------|
| GDScript | 添加了可变参数 (Variadic arguments) | 函数可以接受 `...` 任意参数 — 新的语言特性 |
| GDScript | `@abstract` 装饰器 | 抽象类和方法现在可以被强制执行 |
| GDScript | 脚本回溯 (Script backtracing) | 即使在 Release 构建中也能提供详细的调用堆栈 |
| Rendering (渲染) | 模板缓冲区 (Stencil buffer) 支持 | 用于高级视觉效果的新功能 |
| Rendering (渲染) | SMAA 1x 抗锯齿 | 新的后处理 AA 选项 |
| Rendering (渲染) | 着色器烘焙器 (Shader Baker) | 预编译着色器 — 据报道在某些演示中启动速度提高了 20 倍 |
| Rendering (渲染) | 弯曲法线贴图 (Bent normal maps)，高光遮蔽 (specular occlusion) | 新的材质特性 |
| Accessibility (辅助功能) | 屏幕阅读器支持 | Control 节点通过 AccessKit 与辅助功能工具集成 |
| Editor (编辑器) | 实时翻译预览 | 在编辑器中测试不同语言的 GUI 布局 |
| Physics (物理) | 3D 插值重构 | 从 RenderingServer 移至 SceneTree。API 未变，但内部结构不同。 |
| Animation (动画) | 骨骼约束 3D (BoneConstraint3D) | 新增: AimModifier3D, CopyTransformModifier3D, ConvertTransformModifier3D |
| Resources (资源) | 添加了 `duplicate_deep()` | 用于深度复制嵌套资源的新显式方法 |
| Navigation (导航) | 专用的 2D 导航服务器 | 不再是 3D 导航的代理；为 2D 游戏提供更小的导出体积 |
| UI (用户界面) | FoldableContainer 节点 | 用于可折叠 UI 部分的全新手风琴式容器 |
| UI (用户界面) | 递归 Control 行为 | 可以在整个节点层次结构中禁用鼠标/焦点交互 |
| Platform (平台) | visionOS 导出支持 | 新的平台目标 |
| Platform (平台) | SDL3 手柄驱动 | 将手柄处理委托给 SDL 库 |
| Platform (平台) | Android 16KB 页面支持 | 针对 Android 15+ 的 Google Play 必需要求 |

## 4.3 → 4.4 (2025年中 — 接近截止日期，需验证)

| 子系统 | 更改 | 详细信息 |
|-----------|--------|---------|
| Core (核心) | `FileAccess.store_*` 返回 `bool` | 以前是 `void`。涉及方法: `store_8`, `store_16`, `store_32`, `store_64`, `store_buffer`, `store_csv_line`, `store_double`, `store_float`, `store_half`, `store_line`, `store_pascal_string`, `store_real`, `store_string`, `store_var` |
| Core (核心) | `OS.execute_with_pipe` | 添加了可选的 `blocking` 参数 |
| Core (核心) | `RegEx.compile/create_from_string` | 添加了可选的 `show_error` 参数 |
| Rendering (渲染) | `RenderingDevice.draw_list_begin` | 移除了许多参数；添加了 `breadcrumb` 参数 |
| Rendering (渲染) | 着色器纹理类型 | 参数/返回类型从 `Texture2D` 更改为 `Texture` |
| Particles (粒子) | `.restart()` 方法 | 添加了可选的 `keep_seed` 参数 (CPU/GPU 2D/3D) |
| GUI | `RichTextLabel.push_meta` | 添加了可选的 `tooltip` 参数 |
| GUI | `GraphEdit.connect_node` | 添加了可选的 `keep_alive` 参数 |

## 4.2 → 4.3 (在训练数据内 — 低风险)

| 子系统 | 更改 | 详细信息 |
|-----------|--------|---------|
| Animation (动画) | `Skeleton3D.add_bone` 返回 `int32` | 以前是 `void` |
| Animation (动画) | `bone_pose_updated` 信号 | 替换为 `skeleton_updated` |
| TileMap | `TileMapLayer` 取代 `TileMap` | 每层一个节点，取代多层的单个节点 |
| Navigation (导航) | `NavigationRegion2D` | 移除了 `avoidance_layers`, `constrain_avoidance` 属性 |
| Editor (编辑器) | `EditorSceneFormatImporterFBX` | 重命名为 `EditorSceneFormatImporterFBX2GLTF` |
| Animation (动画) | AnimationMixer 基类 | AnimationPlayer 和 AnimationTree 现在继承自 AnimationMixer |