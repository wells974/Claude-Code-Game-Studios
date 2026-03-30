---
paths:
  - "src/gameplay/**"
---

# 玩法代码规则

- **所有**玩法数值**必须**来自外部配置文件/数据文件，**绝对不能**硬编码
- 在**所有**与时间相关的计算中使用 delta time（实现帧率独立性）
- **不要**直接引用 UI 代码 —— 使用事件/信号进行跨系统通信
- 每个玩法系统都必须实现一个清晰的接口
- 状态机必须有明确的转换表，并记录了文档的状态
- 为所有玩法逻辑编写单元测试 —— 将逻辑与表现分离
- 在代码注释中记录每个功能实现了哪个设计文档
- 不要使用静态单例来管理游戏状态 —— 使用依赖注入

## 示例

**正确**（数据驱动）：

```gdscript
var damage: float = config.get_value("combat", "base_damage", 10.0)
var speed: float = stats_resource.movement_speed * delta
```

**错误**（硬编码）：

```gdscript
var damage: float = 25.0   # 违规：硬编码了玩法数值
var speed: float = 5.0      # 违规：不是来自配置，没有使用 delta
```
