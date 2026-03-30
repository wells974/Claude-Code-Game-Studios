# 可用技能 (Slash 命令)

| 命令 | 用途 |
|---------|---------|
| `/start` | 首次入职引导 — 询问您当前的阶段，然后引导您到正确的工作流 |
| `/design-review` | 审查游戏设计文档的完整性和一致性 |
| `/code-review` | 对文件或更改集进行架构级代码审查 |
| `/playtest-report` | 生成结构化的游戏测试报告模板 |
| `/balance-check` | 分析游戏平衡数据并标记异常值 |
| `/sprint-plan` | 生成或更新冲刺计划 |
| `/bug-report` | 创建结构化的错误报告 |
| `/architecture-decision` | 创建架构决策记录 (ADR) |
| `/asset-audit` | 审计资产是否符合命名、大小和管线规范 |
| `/milestone-review` | 审查里程碑进度并生成状态报告 |
| `/onboard` | 为新的贡献者或智能体生成入职上下文 |
| `/prototype` | 搭建丢弃式原型的框架，以测试机制或技术方案 |
| `/release-checklist` | 为当前构建生成并验证预发布检查表 |
| `/changelog` | 从 git 提交记录和冲刺数据自动生成更新日志 |
| `/retrospective` | 运行结构化的冲刺或里程碑回顾 |
| `/estimate` | 生成带有复杂度和风险分解的结构化工作量预估 |
| `/hotfix` | 带有审计追踪的紧急修复工作流，绕过正常的冲刺流程 |
| `/tech-debt` | 扫描、跟踪、确定优先级，并报告整个代码库中的技术债务 |
| `/scope-check` | 根据原始计划分析功能或冲刺范围，标记范围蔓延 |
| `/localize` | 本地化工作流：扫描硬编码字符串、提取、验证翻译 |
| `/perf-profile` | 结构化的性能分析，识别瓶颈并提出建议 |
| `/project-stage-detect` | 自动分析项目状态，检测阶段，识别差距，并推荐后续步骤 |
| `/reverse-document` | 从现有实现中生成设计或架构文档（从代码反向推导） |
| `/team-combat` | 协调战斗团队：游戏设计师 + 玩法程序员 + AI程序员 + 技术美术 + 声音设计师 + QA测试员 |
| `/team-narrative` | 协调叙事团队：叙事总监 + 编剧 + 世界构建师 + 关卡设计师 |
| `/team-ui` | 协调 UI 团队：UX设计师 + UI程序员 + 美术总监 |
| `/team-release` | 协调发布团队：发布经理 + QA主管 + DevOps工程师 + 制作人 |
| `/team-polish` | 协调打磨团队：性能分析师 + 技术美术 + 声音设计师 + QA测试员 |
| `/team-audio` | 协调音频团队：音频总监 + 声音设计师 + 技术美术 + 玩法程序员 |
| `/team-level` | 协调关卡团队：关卡设计师 + 叙事总监 + 世界构建师 + 美术总监 + 系统设计师 + QA测试员 |
| `/launch-checklist` | 完成跨所有部门的发布准备情况验证 |
| `/patch-notes` | 从 git 历史记录和内部数据生成面向玩家的补丁说明 |
| `/brainstorm` | 使用专业工作室的方法（MDA，SDT，Bartle，动词优先）进行引导式构思 |
| `/gate-check` | 验证在开发阶段之间推进的准备情况 (通过 PASS / 有隐患 CONCERNS / 失败 FAIL) |
| `/map-systems` | 将游戏概念分解为系统，映射依赖关系，确定设计顺序优先级，指导各个系统的 GDD 编写 |
| `/design-system` | 带有交叉引用和增量写入功能的，针对单个游戏系统的引导式、逐节 GDD 编写 |
| `/setup-engine` | 配置引擎和版本，检测知识差距，填充具备版本感知能力的参考文档 |
