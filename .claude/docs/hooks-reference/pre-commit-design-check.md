# 钩子: pre-commit-design-check (提交前设计检查)

## 触发器 (Trigger)

在任何修改了 `design/` 或 `assets/data/` 目录中文件的提交 (commit) 操作之前运行。

## 目的 (Purpose)

确保设计文档和游戏数据文件在进入版本控制之前保持一致性和完整性。在缺失章节、损坏的交叉引用和无效数据传播之前捕捉到它们。

## 实现 (Implementation)

```bash
#!/bin/bash
# 提交前钩子: 设计文档和游戏数据验证
# 放置在 .git/hooks/pre-commit 中或通过您的钩子管理器进行配置

DESIGN_FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '^design/')
DATA_FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '^assets/data/')

EXIT_CODE=0

# 检查设计文档是否包含必需的章节
if [ -n "$DESIGN_FILES" ]; then
    for file in $DESIGN_FILES; do
        if [[ "$file" == *.md ]]; then
            # 检查 GDD 文档中的必需章节
            if [[ "$file" == design/gdd/* ]]; then
                for section in "Overview" "Detailed" "Edge Cases" "Dependencies" "Acceptance Criteria"; do
                    if ! grep -qi "$section" "$file"; then
                        echo "错误: $file 缺少必需的章节: $section"
                        EXIT_CODE=1
                    fi
                done
            fi
        fi
    done
fi

# 验证 JSON 数据文件
if [ -n "$DATA_FILES" ]; then
    for file in $DATA_FILES; do
        if [[ "$file" == *.json ]]; then
            # 寻找可用的 Python 命令
            PYTHON_CMD=""
            for cmd in python python3 py; do
                if command -v "$cmd" >/dev/null 2>&1; then
                    PYTHON_CMD="$cmd"
                    break
                fi
            done
            if [ -n "$PYTHON_CMD" ] && ! "$PYTHON_CMD" -m json.tool "$file" > /dev/null 2>&1; then
                echo "错误: $file 不是有效的 JSON"
                EXIT_CODE=1
            fi
        fi
    done
fi

exit $EXIT_CODE
```

## 智能体集成 (Agent Integration)

当此钩子检查失败时，提交者应该：
1. 对于缺失的设计章节：调用 `game-designer` (游戏设计师) 智能体来完成该文档
2. 对于无效的 JSON：调用 `tools-programmer` (工具程序员) 智能体或手动修复
