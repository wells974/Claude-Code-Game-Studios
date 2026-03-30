# Godot — 废弃 API (Deprecated APIs)

最后验证日期: 2026-02-12

如果智能体建议使用“已废弃 (Deprecated)”列中的任何 API，则**必须**将其替换为“替代方案 (Use Instead)”列中的内容。

## 节点与类 (Nodes & Classes)

| 已废弃 (Deprecated) | 替代方案 (Use Instead) | 起始版本 | 备注 |
|------------|-------------|-------|-------|
| `TileMap` | `TileMapLayer` | 4.3 | 每层一个节点，取代多层的单个节点 |
| `VisibilityNotifier2D` | `VisibleOnScreenNotifier2D` | 4.0 | 为了清晰起见重命名 |
| `VisibilityNotifier3D` | `VisibleOnScreenNotifier3D` | 4.0 | 为了清晰起见重命名 |
| `YSort` | `Node2D.y_sort_enabled` | 4.0 | 成为 Node2D 的属性，不再是独立的节点 |
| `Navigation2D` / `Navigation3D` | `NavigationServer2D` / `NavigationServer3D` | 4.0 | 基于服务器的 API |
| `EditorSceneFormatImporterFBX` | `EditorSceneFormatImporterFBX2GLTF` | 4.3 | 重命名 |

## 方法与属性 (Methods & Properties)

| 已废弃 (Deprecated) | 替代方案 (Use Instead) | 起始版本 | 备注 |
|------------|-------------|-------|-------|
| `yield()` | `await signal` | 4.0 | GDScript 2.0 协程语法 |
| `connect("signal", obj, "method")` | `signal.connect(callable)` | 4.0 | 基于 Callable 的连接 |
| `instance()` | `instantiate()` | 4.0 | 重命名 |
| `PackedScene.instance()` | `PackedScene.instantiate()` | 4.0 | 重命名 |
| `get_world()` | `get_world_3d()` | 4.0 | 显式分离 2D/3D |
| `OS.get_ticks_msec()` | `Time.get_ticks_msec()` | 4.0 | 首选使用 Time 单例 |
| `duplicate()` 用于嵌套资源时 | `duplicate_deep()` | 4.5 | 显式控制深度复制 |
| `Skeleton3D` 的信号 `bone_pose_updated` | `skeleton_updated` | 4.3 | 重命名 |
| `AnimationPlayer.method_call_mode` | `AnimationMixer.callback_mode_method` | 4.3 | 移至基类 |
| `AnimationPlayer.playback_active` | `AnimationMixer.active` | 4.3 | 移至基类 |

## 模式 (不仅限于 API)

| 废弃模式 (Deprecated Pattern) | 替代方案 (Use Instead) | 原因 |
|--------------------|-------------|-----|
| 基于字符串的 `connect()` | 类型化信号连接 (Typed signal connections) | 类型安全，对重构友好 |
| 在 `_process()` 中使用 `$NodePath` | 使用 `@onready var` 缓存引用 | 性能: 避免每帧进行路径查找 |
| 无类型的 `Array` / `Dictionary` | `Array[Type]`, 类型化变量 | 获得 GDScript 编译器优化 |
| 着色器参数中的 `Texture2D` | `Texture` 基类 | 在 4.4 版本中已更改 |
| 手动的后期处理视口链 (viewport chains) | `Compositor` + `CompositorEffect` | 结构化的后期处理 (4.3+) |
| 新项目使用 GodotPhysics3D | Jolt Physics 3D | 4.6 起成为默认；稳定性更好 |