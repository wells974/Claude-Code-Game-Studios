# 钩子: post-merge-asset-validation (合并后资产验证)

## 触发器 (Trigger)

在任何包含对 `assets/` 目录进行更改并合并到 `develop` 或 `main` 分支的操作之后运行。

## 目的 (Purpose)

验证合并分支中的所有资产是否符合命名约定、大小预算和格式要求。防止不合规的资产在集成分支上累积。

## 实现 (Implementation)

```bash
#!/bin/bash
# 合并后钩子: 资产验证
# 根据项目标准检查合并的资产

MERGED_ASSETS=$(git diff --name-only HEAD@{1} HEAD | grep -E '^assets/')

if [ -z "$MERGED_ASSETS" ]; then
    exit 0
fi

EXIT_CODE=0
WARNINGS=""

for file in $MERGED_ASSETS; do
    filename=$(basename "$file")

    # 检查命名约定 (小写并带有下划线)
    if echo "$filename" | grep -qE '[A-Z[:space:]-]'; then
        WARNINGS="$WARNINGS\n命名: $file -- 必须是小写并带有下划线"
        EXIT_CODE=1
    fi

    # 检查纹理尺寸 (必须是 2 的幂次方)
    if [[ "$file" == *.png || "$file" == *.jpg ]]; then
        # 需要 ImageMagick
        if command -v identify &> /dev/null; then
            dims=$(identify -format "%w %h" "$file" 2>/dev/null)
            if [ -n "$dims" ]; then
                w=$(echo "$dims" | cut -d' ' -f1)
                h=$(echo "$dims" | cut -d' ' -f2)
                if (( (w & (w-1)) != 0 || (h & (h-1)) != 0 )); then
                    WARNINGS="$WARNINGS\n尺寸: $file -- 尺寸 ${w}x${h} 不是 2 的幂次方"
                fi
            fi
        fi
    fi

    # 检查文件大小预算
    size=$(stat -f%z "$file" 2>/dev/null || stat -c%s "$file" 2>/dev/null)
    if [ -n "$size" ]; then
        # 纹理: 最大 4MB
        if [[ "$file" == assets/art/* ]] && [ "$size" -gt 4194304 ]; then
            WARNINGS="$WARNINGS\n预算: $file -- ${size} 字节超过了 4MB 的纹理预算"
            EXIT_CODE=1
        fi
        # 音频: 音乐最大 10MB，SFX 最大 512KB
        if [[ "$file" == assets/audio/sfx* ]] && [ "$size" -gt 524288 ]; then
            WARNINGS="$WARNINGS\n预算: $file -- ${size} 字节超过了 512KB 的 SFX 预算"
        fi
    fi
done

if [ -n "$WARNINGS" ]; then
    echo "=== 资产验证报告 ==="
    echo -e "$WARNINGS"
    echo "================================"
    echo "运行 /asset-audit 获取完整报告。"
fi

exit $EXIT_CODE
```

## 智能体集成 (Agent Integration)

当此钩子报告问题时：
1. 对于命名违规：手动修复或调用 `art-director` (美术总监) 获取指导
2. 对于大小违规：调用 `technical-artist` (技术美术) 获取优化建议
3. 对于全面审计：运行 `/asset-audit` 技能
