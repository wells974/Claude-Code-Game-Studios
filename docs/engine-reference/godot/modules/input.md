# Godot 输入 — 快速参考

最后验证日期: 2026-02-12 | 引擎版本: Godot 4.6

## 自 ~4.3 (LLM 知识截止日期) 以来的变化

### 4.6 更改
- **双焦点系统 (Dual-focus system)**: 鼠标/触摸焦点现在与键盘/手柄焦点分离
  - 视觉反馈因输入方法而异
  - 自定义焦点实现可能需要更新
- **选择模式快捷键更改**: “选择模式 (Select Mode)”现在是 `v` 键；旧模式重命名为“变换模式 (Transform Mode)”（`q` 键）

### 4.5 更改
- **SDL3 手柄驱动**: 将手柄处理委托给 SDL 库，以获得更好的跨平台支持
- **递归禁用 Control**: 可以通过单一属性禁用整个节点层次结构的鼠标/焦点交互

### 4.3 更改（在训练数据中）
- **InputEventShortcut**: 用于菜单快捷键的专用事件类型（可选）

## 当前 API 模式

### 输入动作 (Input Actions - 未更改)
```gdscript
func _physics_process(delta: float) -> void:
    var input_dir: Vector2 = Input.get_vector(
        &"move_left", &"move_right", &"move_forward", &"move_back"
    )
    if Input.is_action_just_pressed(&"jump"):
        jump()
```

### 输入事件 (Input Events - 未更改)
```gdscript
func _unhandled_input(event: InputEvent) -> void:
    if event is InputEventMouseButton:
        if event.button_index == MOUSE_BUTTON_LEFT and event.pressed:
            handle_click(event.position)
    elif event is InputEventKey:
        if event.keycode == KEY_ESCAPE and event.pressed:
            toggle_pause()
```

### 焦点管理 (Focus Management - 4.6 已更改)
```gdscript
# 鼠标/触摸 和 键盘/手柄 的焦点现在是【分离】的
# 视觉样式可能会根据当前处于活动状态的输入方法而有所不同
# 如果你有自定义的焦点绘制逻辑，请测试这两种输入方法

# 标准方法仍然有效:
func _ready() -> void:
    %StartButton.grab_focus()  # 键盘/手柄焦点

# 但请注意: 在 4.6 中，鼠标悬停焦点 != 键盘焦点
```

### 手柄 (Gamepad - 4.5+ 使用 SDL3 后端)
```gdscript
# API 未变，但 SDL3 提供了:
# - 跨平台更好的设备检测
# - 改进的震动支持
# - 更一致的按键映射

func _input(event: InputEvent) -> void:
    if event is InputEventJoypadButton:
        if event.button_index == JOY_BUTTON_A and event.pressed:
            confirm_selection()
```

## 常见错误
- 未同时测试鼠标和键盘的焦点路径（4.6 中的双焦点系统）
- 假设 `grab_focus()` 会影响鼠标焦点（在 4.6 中，它只影响键盘/手柄焦点）
- 在热路径 (hot paths) 中，为动作名称使用字符串字面量而不是 `StringName` (`&"action"`)