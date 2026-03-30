# 钩子输入/输出 Schema (Schema)

本文档记录了每个 Claude Code 钩子在每次事件类型时，通过标准输入 (stdin) 接收的 JSON 载荷 (payloads)。

## PreToolUse (工具使用前)

在工具执行之前触发。可以**允许 (allow)** (退出状态 0) 或**阻止 (block)** (退出状态 2)。

### PreToolUse: Bash

```json
{
  "tool_name": "Bash",
  "tool_input": {
    "command": "git commit -m 'feat: add player health system'",
    "description": "Commit changes with message",
    "timeout": 120000
  }
}
```

### PreToolUse: Write (写入)

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "src/gameplay/health.gd",
    "content": "extends Node\n..."
  }
}
```

### PreToolUse: Edit (编辑)

```json
{
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "src/gameplay/health.gd",
    "old_string": "var health = 100",
    "new_string": "var health: int = 100"
  }
}
```

### PreToolUse: Read (读取)

```json
{
  "tool_name": "Read",
  "tool_input": {
    "file_path": "src/gameplay/health.gd"
  }
}
```

## PostToolUse (工具使用后)

在工具执行完成后触发。**不能阻止 (Cannot block)**（阻止时的退出状态码会被忽略）。标准错误 (Stderr) 消息将作为警告显示。

### PostToolUse: Write (写入)

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "assets/data/enemy_stats.json",
    "content": "{\"goblin\": {\"health\": 50}}"
  },
  "tool_output": "File written successfully"
}
```

### PostToolUse: Edit (编辑)

```json
{
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "assets/data/enemy_stats.json",
    "old_string": "\"health\": 50",
    "new_string": "\"health\": 75"
  },
  "tool_output": "File edited successfully"
}
```

## SubagentStart (子智能体启动)

当通过 Task (任务) 工具生成子智能体时触发。

```json
{
  "agent_name": "game-designer",
  "model": "sonnet",
  "description": "Design the combat healing mechanic"
}
```

## SessionStart (会话开始)

当 Claude Code 会话开始时触发。**没有标准输入 (No stdin input)** — 钩子只是运行，其标准输出 (stdout) 将作为上下文显示给 Claude。

## PreCompact (压缩前)

在上下文窗口压缩之前触发。**没有标准输入 (No stdin input)** — 钩子运行以在发生压缩之前保存状态。

## Stop (停止)

当 Claude Code 会话结束时触发。**没有标准输入 (No stdin input)** — 钩子运行以进行清理和记录。

## 退出状态码参考

| 退出状态码 | 含义 | 适用的事件 |
|-----------|---------|-------------------|
| 0 | 允许 (Allow) / 成功 (Success) | 所有事件 |
| 2 | 阻止 (Block) (stderr 显示给 Claude) | 仅限 PreToolUse |
| 其他 | 被视为错误，工具继续执行 | 所有事件 |

## 注意事项

- 钩子通过**标准输入 (stdin)** (管道) 接收 JSON。使用 `INPUT=$(cat)` 进行捕获。
- 如果可用，使用 `jq` 进行解析；为了跨平台兼容性，可以退而使用 `grep`。
- 在 Windows 上，`grep -P` (Perl 正则表达式) 通常不可用。请改用 `grep -E` (POSIX 扩展)。
- Windows 上的路径分隔符可能是 `\`。在比较路径时，请使用 `sed 's|\\|/|g'` 进行规范化。
