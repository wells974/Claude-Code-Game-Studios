# 引擎参考文档

此目录包含针对本项目所用游戏引擎的精选、固定版本的文档快照。这些文件之所以存在，是因为 **大语言模型 (LLM) 的知识有截止日期**，而游戏引擎的更新非常频繁。

## 为什么需要这个目录

Claude 的训练数据有一个知识截止日期（目前是 2025 年 5 月）。像 Godot、Cocos Creator、Unity 和 Unreal 这样的游戏引擎会发布更新，引入破坏性的 API 更改、新功能和被弃用的模式。如果没有这些参考文件，智能体可能会建议过时的代码。

## 结构

每个引擎都有自己的目录：

```
<engine>/
├── VERSION.md              # 固定的版本、验证日期、知识差距窗口
├── breaking-changes.md     # 版本之间的 API 更改，按风险级别组织
├── deprecated-apis.md      # “不要使用 X → 请使用 Y” 查找表
├── current-best-practices.md  # 模型训练数据中没有的新最佳实践
└── modules/                # 每个子系统的快速参考（每个最多约 150 行）
    ├── rendering.md
    ├── physics.md
    └── ...
```

## 智能体如何使用这些文件

引擎专家智能体被指示：

1. 阅读 `VERSION.md` 以确认当前的引擎版本
2. 在建议任何引擎 API 之前检查 `deprecated-apis.md`
3. 查阅 `breaking-changes.md` 了解特定版本的注意事项
4. 为特定子系统的工作阅读相关的 `modules/*.md`

## 维护

### 何时更新

- 升级引擎版本后
- 当 LLM 模型更新时（新的知识截止日期）
- 运行 `/refresh-docs` 后（如果可用）
- 当你发现模型弄错了某个 API 时

### 如何更新

1. 使用新的引擎版本和日期更新 `VERSION.md`
2. 为版本过渡在 `breaking-changes.md` 中添加新条目
3. 将新弃用的 API 移入 `deprecated-apis.md`
4. 使用新模式更新 `current-best-practices.md`
5. 使用 API 更改更新相关的 `modules/*.md`
6. 在所有修改过的文件上设置“最后验证日期 (Last verified)”

### 质量规则

- 每个文件必须有一个“最后验证日期：YYYY-MM-DD”
- 保持模块文件在 150 行以内（上下文预算）
- 包含显示正确/错误模式的代码示例
- 链接到官方文档 URL 以供验证
- 仅记录与模型训练数据不同的内容
