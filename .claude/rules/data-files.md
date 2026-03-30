---
paths:
  - "assets/data/**"
---

# 数据文件规则

- 所有 JSON 文件必须是有效的 JSON —— 损坏的 JSON 会阻塞整个构建管线
- 文件命名：仅使用小写字母和下划线，遵循 `[系统]_[名称].json` 模式
- 每个数据文件都必须有记录的 schema（JSON Schema 或记录在相应的设计文档中）
- 数值必须包含注释或配套文档来解释这些数字的含义
- 使用一致的键命名：JSON 文件内的键使用 camelCase（小驼峰命名法）
- 不允许存在孤立的数据条目 —— 每个条目都必须被代码或另一个数据文件引用
- 进行破坏性的 schema 更改时，需对数据文件进行版本控制
- 为所有可选字段包含合理的默认值

## 示例

**正确** 的命名和结构 (`combat_enemies.json`):

```json
{
  "goblin": {
    "baseHealth": 50,
    "baseDamage": 8,
    "moveSpeed": 3.5,
    "lootTable": "loot_goblin_common"
  },
  "goblin_chief": {
    "baseHealth": 150,
    "baseDamage": 20,
    "moveSpeed": 2.8,
    "lootTable": "loot_goblin_rare"
  }
}
```

**错误** (`EnemyData.json`):

```json
{
  "Goblin": { "hp": 50 }
}
```

违规项：大写文件名、大写键名、没有遵循 `[系统]_[名称]` 模式、缺少必填字段。
