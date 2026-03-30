# Godot UI — 快速参考

最后验证日期: 2026-02-12 | 引擎版本: Godot 4.6

## 自 ~4.3 (LLM 知识截止日期) 以来的变化

### 4.6 更改
- **双焦点系统 (Dual-focus system)**: 鼠标/触摸焦点现在与键盘/手柄焦点**分离**
  - 视觉反馈因输入方法而异
  - 自定义焦点实现可能需要更新
- **TabContainer**: Tab 属性现在可以直接在 Inspector 中编辑
- **TileMapLayer 场景图块旋转**: 场景图块 (Scene tiles) 可以像图集图块 (atlas tiles) 一样进行旋转

### 4.5 更改
- **FoldableContainer**: 用于可折叠部分的新手风琴式 UI 节点
- **递归禁用 Control 行为**: 可通过单一属性禁用整个节点层次结构的鼠标/焦点交互
- **屏幕阅读器支持**: Control 节点与 AccessKit 集成
- **实时翻译预览**: 在编辑器中测试不同的语言区域
- **`RichTextLabel.push_meta`**: 添加了可选的 `tooltip` 参数（来自 4.4）

### 4.4 更改
- **`GraphEdit.connect_node`**: 添加了可选的 `keep_alive` 参数

## 当前 API 模式

### 主题与样式 (Theme and Style - 4.6)
```gdscript
# 编辑器默认使用新的“现代 (Modern)”主题
# 对于游戏 UI，像以前一样使用自定义主题:
var theme := Theme.new()
theme.set_color(&"font_color", &"Label", Color.WHITE)
theme.set_font_size(&"font_size", &"Label", 24)
```

### 焦点管理 (Focus Management - 4.6 已更改)
```gdscript
# 键盘/手柄焦点 (grab_focus 仍然有效)
func _ready() -> void:
    %StartButton.grab_focus()

# 重点: 在 4.6 中，鼠标悬停与键盘焦点是分离的
# 两者可以同时在不同的控件上处于活动状态
# 请务必使用鼠标和键盘/手柄来测试你的 UI

# 焦点相邻节点 (未更改)
%Button1.focus_neighbor_bottom = %Button2.get_path()
%Button1.focus_neighbor_right = %Button3.get_path()
```

### FoldableContainer (4.5 — 新增)
```gdscript
# 手风琴式的可折叠容器
# 作为你想使其可折叠的内容的父节点添加
# 点击标题时，子节点会显示/隐藏
# 通过编辑器属性或代码进行配置
```

### 递归禁用 (Recursive Disable - 4.5 — 新增)
```gdscript
# 禁用整个层次结构的所有鼠标/焦点交互
# 用于禁用整个菜单部分非常有用
%SettingsPanel.mouse_filter = Control.MOUSE_FILTER_IGNORE
# 在 4.5+ 中，这可以递归传播给子节点
```

### 本地化就绪的 UI (最佳实践)
```gdscript
# 对所有可见的字符串使用 tr()
label.text = tr("MENU_START_GAME")

# 为标签使用自动换行 (文本长度因语言而异)
label.autowrap_mode = TextServer.AUTOWRAP_WORD_SMART

# 使用编辑器中的实时翻译预览进行测试 (4.5+)
```

## 常见错误
- 假设 `grab_focus()` 会影响鼠标焦点（在 4.6 中仅影响键盘/手柄焦点）
- 升级到 4.6 后，没有同时使用鼠标和手柄测试 UI
- 硬编码字符串，而不是使用 `tr()` 进行本地化
- 没有使用 `FoldableContainer` 来实现可折叠 UI（4.5 中新增，比自定义实现更简洁）