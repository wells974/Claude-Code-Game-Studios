# Godot 导航 — 快速参考

最后验证日期: 2026-02-12 | 引擎版本: Godot 4.6

## 自 ~4.3 (LLM 知识截止日期) 以来的变化

### 4.5 更改
- **专用的 2D 导航服务器**: 不再是 3D NavigationServer 的代理
  - 减小了纯 2D 游戏的导出二进制文件体积
  - 2D 和 3D 的 API 保持不变

### 4.3 更改（在训练数据中）
- **`NavigationRegion2D`**: 移除了 `avoidance_layers` 和 `constrain_avoidance` 属性

## 当前 API 模式

### NavigationAgent3D（大多数情况下的首选）
```gdscript
@onready var nav_agent: NavigationAgent3D = %NavigationAgent3D

func _ready() -> void:
    nav_agent.path_desired_distance = 0.5
    nav_agent.target_desired_distance = 1.0
    nav_agent.velocity_computed.connect(_on_velocity_computed)

func navigate_to(target: Vector3) -> void:
    nav_agent.target_position = target

func _physics_process(delta: float) -> void:
    if nav_agent.is_navigation_finished():
        return
    var next_pos: Vector3 = nav_agent.get_next_path_position()
    var direction: Vector3 = global_position.direction_to(next_pos)
    nav_agent.velocity = direction * move_speed

func _on_velocity_computed(safe_velocity: Vector3) -> void:
    velocity = safe_velocity
    move_and_slide()
```

### NavigationAgent2D
```gdscript
@onready var nav_agent: NavigationAgent2D = %NavigationAgent2D

func navigate_to(target: Vector2) -> void:
    nav_agent.target_position = target

func _physics_process(delta: float) -> void:
    if nav_agent.is_navigation_finished():
        return
    var next_pos: Vector2 = nav_agent.get_next_path_position()
    var direction: Vector2 = global_position.direction_to(next_pos)
    velocity = direction * move_speed
    move_and_slide()
```

### 底层路径查询 (3D)
```gdscript
# 直接查询服务器以实现自定义寻路逻辑
var query := NavigationPathQueryParameters3D.new()
query.map = get_world_3d().navigation_map
query.start_position = global_position
query.target_position = target_pos
query.navigation_layers = navigation_layers

var result := NavigationPathQueryResult3D.new()
NavigationServer3D.query_path(query, result)
var path: PackedVector3Array = result.path
```

### 避障 (Avoidance)
```gdscript
# 启用基于 RVO2 的局部避障
nav_agent.avoidance_enabled = true
nav_agent.radius = 0.5
nav_agent.max_speed = move_speed
nav_agent.neighbor_distance = 10.0

# 使用 velocity_computed 信号实现避障安全的移动
nav_agent.velocity_computed.connect(_on_velocity_computed)

# 每帧设置 velocity（避障需要此操作）
nav_agent.velocity = desired_velocity
```

### 导航层 (Navigation Layers)
```gdscript
# 使用层按代理(agent)类型分离可行走区域
# 第 1 层: 地面单位
# 第 2 层: 飞行单位
# 第 3 层: 游泳单位
nav_agent.navigation_layers = 1  # 仅地面
nav_agent.navigation_layers = 1 | 2  # 地面 + 飞行
```

## 常见错误
- 在不检查 `is_navigation_finished()` 的情况下调用 `get_next_path_position()`
- 在启用避障时，没有在代理上设置 `velocity`（RVO2 必需）
- 使用 `NavigationRegion2D.avoidance_layers`（在 4.3 中已移除）
- 在修改几何体后忘记烘焙导航网格 (navigation mesh)
- 未设置 `navigation_layers`（默认使用所有层）