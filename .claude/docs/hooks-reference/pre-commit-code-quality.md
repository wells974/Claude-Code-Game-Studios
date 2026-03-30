# 钩子: pre-commit-code-quality (提交前代码质量检查)

## 触发器 (Trigger)

在任何修改了 `src/` 目录中文件的提交 (commit) 操作之前运行。

## 目的 (Purpose)

在代码进入版本控制之前强制执行编码标准。捕捉样式违规、缺失的文档、过于复杂的方法以及本应由数据驱动却被硬编码的数值。

## 实现 (Implementation)

```bash
#!/bin/bash
# 提交前钩子: 代码质量检查
# 根据您的语言和工具调整具体的检查项

CODE_FILES=$(git diff --cached --name-only --diff-filter=ACM | grep -E '^src/')

EXIT_CODE=0

if [ -n "$CODE_FILES" ]; then
    for file in $CODE_FILES; do
        # 检查玩法代码中硬编码的魔法数字
        if [[ "$file" == src/gameplay/* ]]; then
            # 查找可能属于平衡性数值的数字字面量
            # 根据您的语言调整正则表达式
            if grep -nE '(damage|health|speed|rate|chance|cost|duration)[[:space:]]*[:=][[:space:]]*[0-9]+' "$file"; then
                echo "警告: $file 可能包含硬编码的玩法数值。请使用数据文件。"
                # 仅警告，不阻断
            fi
        fi

        # 检查没有分配人的 TODO/FIXME
        if grep -nE '(TODO|FIXME|HACK)[^(]' "$file"; then
            echo "警告: $file 中有未标记负责人的 TODO/FIXME。请使用 TODO(name) 格式。"
        fi

        # 运行特定语言的代码检查器 (Linter) (取消注释合适的行)
        # 对于 GDScript: gdlint "$file" || EXIT_CODE=1
        # 对于 C#: dotnet format --check "$file" || EXIT_CODE=1
        # 对于 C++: clang-format --dry-run -Werror "$file" || EXIT_CODE=1
    done

    # 运行受修改系统影响的单元测试
    # 取消注释并根据您的测试框架进行调整
    # python -m pytest tests/unit/ -x --quiet || EXIT_CODE=1
fi

exit $EXIT_CODE
```

## 智能体集成 (Agent Integration)

当此钩子检查失败时：
1. 对于样式违规：使用您的格式化程序自动修复，或调用 `lead-programmer` (主程序员)
2. 对于硬编码的数值：调用 `gameplay-programmer` (玩法程序员) 将这些数值外部化
3. 对于测试失败：调用 `qa-tester` (QA 测试员) 诊断问题，并由 `gameplay-programmer` 进行修复
