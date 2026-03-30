---
paths:
  - "tests/**"
---

# 测试标准

- 测试命名：`test_[系统]_[场景]_[预期结果]` 模式
- 每个测试都必须有清晰的 arrange/act/assert（准备/执行/断言）结构
- 单元测试不得依赖外部状态（文件系统、网络、数据库）
- 集成测试必须在运行后清理自身状态
- 性能测试必须指定可接受的阈值，如果超过则失败
- 测试数据必须定义在测试本身或专用的 fixtures（夹具）中，绝不要共享可变状态
- 模拟 (Mock) 外部依赖 —— 测试应该是快速且确定性的
- 每个错误修复都必须有一个回归测试，该测试原本能够捕获到该原始错误

## 示例

**正确**（正确的命名 + 准备/执行/断言）：

```gdscript
func test_health_system_take_damage_reduces_health() -> void:
    # 准备 (Arrange)
    var health := HealthComponent.new()
    health.max_health = 100
    health.current_health = 100

    # 执行 (Act)
    health.take_damage(25)

    # 断言 (Assert)
    assert_eq(health.current_health, 75)
```

**错误**：

```gdscript
func test1() -> void:  # 违规：没有描述性名称
    var h := HealthComponent.new()
    h.take_damage(25)  # 违规：没有准备步骤，没有清晰的断言
    assert_true(h.current_health < 100)  # 违规：断言不够精确
```
