# Godot 物理 — 快速参考

最后验证日期: 2026-02-12 | 引擎版本: Godot 4.6

## 自 ~4.3 (LLM 知识截止日期) 以来的变化

### 4.6 更改
- **Jolt Physics 是新项目的默认 3D 引擎**
  - 现有项目保留其当前的物理引擎设置
  - 比 GodotPhysics3D 具有更好的确定性、稳定性和性能
  - 某些 HingeJoint3D 属性（如 `damp`）仅在 GodotPhysics3D 下有效
  - 2D 物理未更改（仍为 Godot Physics 2D）

### 4.5 更改
- **3D 物理插值重构**: 从 RenderingServer 移至 SceneTree
  - 面向用户的 API 保持不变，但在边缘情况下的内部行为可能会有所不同

## 物理引擎选择 (4.6)

```
Project Settings (项目设置) → Physics → 3D → Physics Engine:
- Jolt Physics (新项目的默认选项)
- GodotPhysics3D (旧版引擎，仍然可用)
```

### Jolt 对比 GodotPhysics3D

| 特性 | Jolt (默认) | GodotPhysics3D |
|---------|---------------|----------------|
| 确定性 (Determinism) | 更好 | 不一致 |
| 稳定性 (Stability) | 更好 | 足够使用 |
| 性能 (Performance) | 在复杂场景中更好 | 足够使用 |
| HingeJoint3D `damp` 属性 | **不支持** | 支持 |
| 运行时警告 | 是，针对不支持的属性会发出警告 | 否 |
| 碰撞边距 (Collision margins) | 行为可能不同 | 原始行为 |

## 当前 API 模式

### 基础物理设置 (未更改)
```gdscript
# CharacterBody3D 移动 — API 在不同引擎间保持不变
extends CharacterBody3D

@export var speed: float = 5.0
@export var jump_velocity: float = 4.5

func _physics_process(delta: float) -> void:
    if not is_on_floor():
        velocity += get_gravity() * delta

    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity

    var input_dir: Vector2 = Input.get_vector("left", "right", "forward", "back")
    var direction: Vector3 = (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()
    velocity.x = direction.x * speed
    velocity.z = direction.z * speed

    move_and_slide()
```

### 射线投射 (Raycasting - 未更改)
```gdscript
var space_state: PhysicsDirectSpaceState3D = get_world_3d().direct_space_state
var query := PhysicsRayQueryParameters3D.create(from, to)
query.collision_mask = collision_mask
var result: Dictionary = space_state.intersect_ray(query)
if result:
    var hit_point: Vector3 = result.position
    var hit_normal: Vector3 = result.normal
```

## 常见错误
- 假设 GodotPhysics3D 是默认引擎（自 4.6 起 Jolt 是默认引擎）
- 在没有检查物理引擎的情况下使用 HingeJoint3D 的 `damp` 属性（Jolt 会忽略它）
- 在切换物理引擎时，没有测试碰撞的边缘情况