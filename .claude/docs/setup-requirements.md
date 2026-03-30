# 安装要求

此模板需要安装一些工具才能获得完整功能。
如果缺少工具，所有钩子都会优雅地失败 —— 没有任何东西会崩溃，但您将失去验证功能。

## 必需工具

| 工具 | 用途 | 安装链接 |
| ---- | ---- | ---- |
| **Git** | 版本控制，分支管理 | [git-scm.com](https://git-scm.com/) |
| **Claude Code** | AI 智能体 CLI | `npm install -g @anthropic-ai/claude-code` |

## 推荐工具

| 工具 | 使用者 | 用途 | 安装链接 |
| ---- | ---- | ---- | ---- |
| **jq** | 钩子 (8个中的4个) | 在提交/推送/资产/智能体钩子中进行 JSON 解析 | 见下文 |
| **Python 3** | 钩子 (8个中的2个) | 用于数据文件的 JSON 验证 | [python.org](https://www.python.org/) |
| **Bash** | 所有钩子 | Shell 脚本执行 | 包含在 Git for Windows 中 |

### 安装 jq

**Windows** (以下任意一种):
```
winget install jqlang.jq
choco install jq
scoop install jq
```

**macOS**:
```
brew install jq
```

**Linux**:
```
sudo apt install jq     # Debian/Ubuntu
sudo dnf install jq     # Fedora
sudo pacman -S jq       # Arch
```

## 平台说明

### Windows
- Git for Windows 包含了 **Git Bash**，它提供了 `settings.json` 中所有钩子使用的 `bash` 命令
- 确保 Git Bash 在您的系统 PATH 环境变量中（如果通过 Git 安装程序安装，默认就是这样的）
- 钩子使用 `bash .claude/hooks/[name].sh` 运行 — 这在 Windows 上可以工作，因为 Claude Code 通过可以找到 `bash.exe` 的 shell 来调用命令

### macOS / Linux
- Bash 是原生可用的
- 通过您的包管理器安装 `jq` 以获得完整的钩子支持

## 验证您的设置

运行以下命令来检查先决条件：

```bash
git --version          # 应该显示 git 版本
bash --version         # 应该显示 bash 版本
jq --version           # 应该显示 jq 版本 (可选)
python3 --version      # 应该显示 python 版本 (可选)
```

## 缺少可选工具会发生什么

| 缺少的工具 | 影响 |
| ---- | ---- |
| **jq** | 提交验证、推送保护、资产验证和智能体审计钩子会静默跳过它们的检查。提交和推送仍然可以进行。 |
| **Python 3** | 在提交和资产钩子中的 JSON 数据文件验证会被跳过。无效的 JSON 可以在没有警告的情况下被提交。 |
| **两者都缺** | 所有钩子仍然在没有错误的情况下执行 (退出状态 0)，但不提供任何验证。您在没有安全网的情况下运行。 |

## 推荐的 IDE

Claude Code 可以与任何编辑器配合使用，但该模板针对以下工具进行了优化：
- **VS Code** 带有 Claude Code 扩展
- **Cursor** (与 Claude Code 兼容)
- 基于终端的 Claude Code CLI
