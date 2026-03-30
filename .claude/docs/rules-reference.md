# 特定路径规则

在匹配路径中编辑文件时，会自动执行 `.claude/rules/` 中的规则：

| 规则文件 | 路径模式 | 强制执行 |
| ---- | ---- | ---- |
| `gameplay-code.md` | `src/gameplay/**` | 数据驱动的数值，使用 delta time，没有 UI 引用 |
| `engine-code.md` | `src/core/**` | 热路径零分配，线程安全，API 稳定性 |
| `ai-code.md` | `src/ai/**` | 性能预算，可调试性，数据驱动的参数 |
| `network-code.md` | `src/networking/**` | 服务器权威，版本化消息，安全性 |
| `ui-code.md` | `src/ui/**` | 不拥有游戏状态，为本地化做好准备，无障碍性 |
| `design-docs.md` | `design/gdd/**` | 必需的 8 个部分，公式格式，边缘情况 |
| `narrative.md` | `design/narrative/**` | 传说一致性，角色语音，正典级别 |
| `data-files.md` | `assets/data/**` | JSON 有效性，命名约定，schema 规则 |
| `test-standards.md` | `tests/**` | 测试命名，覆盖率要求，测试夹具模式 |
| `prototype-code.md` | `prototypes/**` | 放宽标准，必需有 README，记录假设 |
| `shader-code.md` | `assets/shaders/**` | 命名约定，性能目标，跨平台规则 |
