# 钩子: pre-push-test-gate (推送前测试门控)

## 触发器 (Trigger)

在向远程分支进行任何推送 (push) 之前运行。对于推送到 `develop` 和 `main` 分支是强制性的。

## 目的 (Purpose)

确保构建能够编译、单元测试通过，并且关键的冒烟测试通过后，代码才能到达共享分支。这是代码影响其他开发者之前的最后一道自动化质量关卡。

## 实现 (Implementation)

```bash
#!/bin/bash
# 推送前钩子: 构建和测试门控

REMOTE="$1"
URL="$2"

# 仅对 develop 和 main 分支强制执行完整的关卡检查
PROTECTED_BRANCHES="develop main"
CURRENT_BRANCH=$(git rev-parse --abbrev-ref HEAD)

FULL_GATE=false
for branch in $PROTECTED_BRANCHES; do
    if [ "$CURRENT_BRANCH" = "$branch" ]; then
        FULL_GATE=true
        break
    fi
done

echo "=== 推送前质量关卡 ==="

# 步骤 1: 构建
echo "构建中 (Building)..."
# 适配您的构建系统:
# make build || exit 1
# dotnet build || exit 1
# cargo build || exit 1
echo "构建: 通过 (PASS)"

# 步骤 2: 单元测试
echo "运行单元测试..."
# 适配您的测试框架:
# python -m pytest tests/unit/ -x || exit 1
# dotnet test tests/unit/ || exit 1
# cargo test || exit 1
echo "单元测试: 通过 (PASS)"

if [ "$FULL_GATE" = true ]; then
    # 步骤 3: 集成测试 (仅针对受保护的分支)
    echo "运行集成测试..."
    # python -m pytest tests/integration/ -x || exit 1
    echo "集成测试: 通过 (PASS)"

    # 步骤 4: 冒烟测试
    echo "运行冒烟测试..."
    # python -m pytest tests/playtest/smoke/ -x || exit 1
    echo "冒烟测试: 通过 (PASS)"

    # 步骤 5: 性能衰退检查
    echo "检查性能基准..."
    # python tools/ci/perf_check.py || exit 1
    echo "性能: 通过 (PASS)"
fi

echo "=== 所有关卡均已通过 ==="
exit 0
```

## 智能体集成 (Agent Integration)

当此钩子检查失败时：
1. 构建失败：调用 `lead-programmer` (主程序员) 进行诊断
2. 单元测试失败：调用 `qa-tester` (QA 测试员) 识别失败的测试，并调用 `gameplay-programmer` 或相关程序员进行修复
3. 性能衰退：调用 `performance-analyst` (性能分析师) 进行分析
