# CLAUDE.local.md 模板

将此文件复制到项目根目录作为 `CLAUDE.local.md`，用于个人的偏好覆盖。
此文件在 .gitignore 中，不会被提交。

```markdown
# 个人偏好

## 模型偏好
- 更喜欢使用 gpt-5.4 处理复杂的设计任务
- 使用 gpt-5.1-codex-mini 进行快速查找和简单的编辑

## 工作流偏好
- 始终在代码更改后运行测试
- 在使用率达到 60% 时主动压缩上下文
- 在不相关的任务之间使用 /clear

## 本地环境
- Python 命令: python (或 py / python3)
- Shell: Windows 上的 Git Bash
- IDE: 带有 Claude Code 扩展的 VS Code

## 沟通风格
- 保持回复简洁
- 在所有代码引用中显示文件路径
- 简要解释架构决策

## 个人快捷方式
- 当我说 "review" 时，对最后更改的文件运行 /code-review
- 当我说 "status" 时，显示 git 状态 + 冲刺进度
```

## 设置

1. 将此模板复制到您的项目根目录：`cp .claude/docs/CLAUDE-local-template.md CLAUDE.local.md`
2. 根据您的偏好进行编辑
3. 验证 `CLAUDE.local.md` 是否在 `.gitignore` 中（Claude Code 会从项目根目录读取它）
