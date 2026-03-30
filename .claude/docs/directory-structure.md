# 目录结构

```text
/
├── AGENTS.md                    # 主配置文件
├── .agents/                     # 技能定义
│   └── skills/                  # 斜杠命令 / 技能工作流
├── .claude/                     # 智能体定义、钩子、规则、文档
├── src/                         # 游戏源代码 (core, gameplay, ai, networking, ui, tools)
├── assets/                      # 游戏资产 (art, audio, vfx, shaders, data)
├── design/                      # 游戏设计文档 (gdd, narrative, levels, balance)
├── docs/                        # 技术文档 (architecture, api, postmortems)
│   └── engine-reference/        # 整理好的引擎 API 快照 (版本固定)
├── tests/                       # 测试套件 (unit, integration, performance, playtest)
├── tools/                       # 构建和管线工具 (ci, build, asset-pipeline)
├── prototypes/                  # 丢弃式原型 (与 src/ 隔离)
└── production/                  # 生产管理 (sprints, milestones, releases)
    ├── session-state/           # 短暂的会话状态 (active.md — 被 gitignore 忽略)
    └── session-logs/            # 会话审计追踪 (被 gitignore 忽略)
```
