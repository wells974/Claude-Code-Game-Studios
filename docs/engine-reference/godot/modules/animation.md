# Godot 动画 — 快速参考

最后验证日期: 2026-02-12 | 引擎版本: Godot 4.6

## 自 ~4.3 (LLM 知识截止日期) 以来的变化

### 4.6 更改
- **IK 系统已完全恢复**: 用于 3D 骨骼的完整反向动力学 (Inverse kinematics)
  - CCDIK, FABRIK, Jacobian IK, Spline IK, TwoBoneIK
  - 通过 `SkeletonModifier3D` 节点应用（而不是旧的 IK 方法）
- **动画编辑器体验(QoL)提升**: 为贝塞尔节点组提供独奏(Solo)/隐藏/锁定/删除功能；可拖动的缩放时间轴

### 4.5 更改
- **骨骼约束 3D (BoneConstraint3D)**: 使用修饰符将骨骼绑定到其他骨骼
  - `AimModifier3D`, `CopyTransformModifier3D`, `ConvertTransformModifier3D`

### 4.3 更改（在训练数据中）
- **AnimationMixer**: AnimationPlayer 和 AnimationTree 的基类
  - `method_call_mode` → `callback_mode_method`
  - `playback_active` → `active`
  - `bone_pose_updated` 信号 → `skeleton_updated`
- **`Skeleton3D.add_bone()`**: 现在返回 `int32`（以前是 `void`）

## 当前 API 模式

### AnimationPlayer (API 未变，新基类)
```gdscript
@onready var anim_player: AnimationPlayer = %AnimationPlayer

func play_attack() -> void:
    anim_player.play(&"attack")
    await anim_player.animation_finished
```

### IK 设置 (4.6 — 新增)
```gdscript
# 将基于 SkeletonModifier3D 的 IK 节点添加为 Skeleton3D 的子节点
# 可用类型:
# - SkeletonModifier3D (基类)
# - TwoBoneIK (手臂、腿部)
# - FABRIK (链条、触手)
# - CCDIK (尾巴、脊柱)
# - Jacobian IK (复杂的多关节)
# - Spline IK (沿曲线)

# 在编辑器或代码中配置:
# 1. 添加 IK 修饰符节点作为 Skeleton3D 的子节点
# 2. 设置目标骨骼 (target bone) 和末端骨骼 (tip bone)
# 3. 添加一个 Marker3D 作为 IK 目标
# 4. IK 求解器每帧自动运行
```

### 骨骼约束 3D (BoneConstraint3D) (4.5 — 新增)
```gdscript
# 作为 Skeleton3D 的子节点添加
# 类型:
# - AimModifier3D: 使骨骼指向目标
# - CopyTransformModifier3D: 镜像另一个骨骼的变换
# - ConvertTransformModifier3D: 重新映射变换值
```

### AnimationTree (在 4.3 中基类已更改)
```gdscript
# AnimationTree 现在继承自 AnimationMixer（不再直接继承自 Node）
# 使用 AnimationMixer 的属性:
@onready var anim_tree: AnimationTree = %AnimationTree

func _ready() -> void:
    anim_tree.active = true  # 注意: 不是 playback_active（4.3 中已废弃）
```

## 常见错误
- 使用 `playback_active` 而不是 `active`（自 4.3 起废弃）
- 使用 `bone_pose_updated` 信号而不是 `skeleton_updated`（在 4.3 中重命名）
- 使用旧的 IK 方法而不是 SkeletonModifier3D 系统（在 4.6 中恢复）
- 在对动画节点进行类型检查时，未检查 `is AnimationMixer`