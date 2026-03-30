# settings.local.json 模板

创建 `.claude/settings.local.json` 以进行**不应**提交到版本控制的个人覆盖设置。将其添加到 `.gitignore` 中。

## settings.local.json 示例

```json
{
  "permissions": {
    "allow": [
      "Bash(git *)",
      "Bash(npm *)",
      "Read",
      "Glob",
      "Grep"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(git push --force *)"
    ]
  }
}
```

## 权限模式

Claude Code 支持不同的权限模式。游戏开发建议：

### 开发期间（默认）
使用 **normal mode**（正常模式） — Claude 在运行大多数命令前会询问。这对于生产代码来说是最安全的。

### 原型制作期间
使用带有有限范围的 **auto-accept mode**（自动接受模式） — 在丢弃式代码上进行更快的迭代。
仅在 `prototypes/` 目录中工作时使用此模式。

### 代码审查期间
使用 **read-only**（只读）权限 — Claude 可以读取和搜索文件，但不能修改它们。

## 本地自定义钩子

您可以在 `settings.local.json` 中添加个人钩子，以扩展（而不是覆盖）项目钩子。例如，在构建完成时添加通知：

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'echo 会话结束于 $(date)'",
            "timeout": 5
          }
        ]
      }
    ]
  }
}
```
