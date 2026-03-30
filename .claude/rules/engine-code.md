---
paths:
  - "src/core/**"
---

# 引擎代码规则

- 在热路径（更新循环、渲染、物理）中**零**内存分配 —— 预分配、池化、重用
- 所有引擎 API 必须是线程安全的，或者明确记录为仅限单线程
- 在每次优化之前**和**之后进行性能分析 —— 记录测量到的数字
- 引擎代码**绝对不能**依赖玩法代码（严格的依赖方向：引擎 <- 玩法）
- 每个公共 API 的文档注释中都必须有使用示例
- 对公共接口的更改需要一个弃用期和迁移指南
- 对所有资源使用 RAII / 确定性清理
- 所有引擎系统必须支持优雅降级
- 在编写引擎 API 代码之前，查阅 `docs/engine-reference/` 获取当前引擎版本，并根据参考文档验证 API

## 示例

**正确**（零分配热路径）：

```gdscript
# 每帧重用的预分配数组
var _nearby_cache: Array[Node3D] = []

func _physics_process(delta: float) -> void:
    _nearby_cache.clear()  # 重用，不要重新分配
    _spatial_grid.query_radius(position, radius, _nearby_cache)
```

**错误**（在热路径中分配内存）：

```gdscript
func _physics_process(delta: float) -> void:
    var nearby: Array[Node3D] = []  # 违规：每帧都在分配内存
    nearby = get_tree().get_nodes_in_group("enemies")  # 违规：每帧都在进行树查询
```
