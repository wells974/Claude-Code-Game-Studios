# 激活的钩子 (Active Hooks)

钩子在 `.claude/settings.json` 中配置并自动触发：

| 钩子 | 事件 | 触发器 | 操作 |
| ---- | ----- | ------- | ------ |
| `validate-commit.sh` | PreToolUse (Bash) | `git commit` 命令 | 验证设计文档章节、JSON 数据文件、硬编码值、TODO 格式 |
| `validate-push.sh` | PreToolUse (Bash) | `git push` 命令 | 在推送到受保护分支 (develop/main) 时发出警告 |
| `validate-assets.sh` | PostToolUse (Write/Edit) | 资产文件更改 | 检查 `assets/` 目录中文件的命名约定和 JSON 有效性 |
| `session-start.sh` | SessionStart | 会话开始 | 加载冲刺上下文、里程碑、git 活动；检测并预览活动的会话状态文件以进行恢复 |
| `detect-gaps.sh` | SessionStart | 会话开始 | 检测新项目（建议运行 /start）以及当代码/原型存在时缺失文档的情况，建议运行 /reverse-document 或 /project-stage-detect |
| `pre-compact.sh` | PreCompact | 上下文压缩 | 在压缩之前将工作状态（active.md、修改的文件、进行中的设计文档）转储到对话中，以便在总结后保留这些信息 |
| `session-stop.sh` | Stop | 会话结束 | 总结成就并更新会话日志 |
| `log-agent.sh` | SubagentStart | 生成智能体 | 带有时间戳的所有子智能体调用审计追踪 |

钩子参考文档: `.claude/docs/hooks-reference/`
钩子输入模式 (Schema) 文档: `.claude/docs/hooks-reference/hook-input-schemas.md`
