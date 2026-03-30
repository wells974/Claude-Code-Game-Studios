# Cocos Creator 3.8.8 — 版本参考

| 字段 | 值 |
|-------|-------|
| **引擎版本** | Cocos Creator 3.8.8 |
| **发布时间** | 2025-01-14 |
| **项目固定日期** | 2026-03-30 |
| **最后文档验证日期** | 2026-03-30 |
| **LLM 知识截止日期** | 2025 年 5 月 |
| **风险等级** | 中 (MEDIUM) — Cocos Creator 3.8 位于模型知识边界附近，且 3.8.4+ 引入了新的渲染与平台差异 |

## 知识差距警告

Cocos Creator 3.8.8 比较接近模型知识边界，尤其是以下主题最容易出现过时建议：

- 3.8.4 起新的 CRP / Builtin 渲染管线分层；
- 3.8.0 起的 `screen` 事件系统与 3.8.4 起增强的 Tween 接口；
- 3.8.6 之后的 WebGPU / 旧管线兼容性差异；
- 3.8 Android 工程升级与 3.8.8 的平台补丁（离屏 MSAA、16 KB Page Size）。

在建议 Cocos Creator API、工程结构或平台发布方案之前，优先交叉检查本目录中的 `breaking-changes.md`、`deprecated-apis.md` 与相关 `modules/*.md`。

## 3.8 LTS 关注范围

| 范围 | 关键版本 | 重点 |
|------|----------|------|
| **渲染** | 3.8.4+ | 新的可定制渲染管线 (CRP)，内置管线切到统一机制 |
| **动画** | 3.8.0+ / 3.8.4+ | 程序式动画、Tween 接口扩展 |
| **事件 / UI** | 3.8.0+ | `screen` 屏幕事件、SafeArea 与 Widget 适配 |
| **物理** | 3.8.0+ | Character Controller，后端依赖 Bullet / PhysX |
| **平台** | 3.8.0+ / 3.8.8 | Android 原生工程升级、16 KB Page Size、离屏 MSAA |

## 建议的默认技术判断

- **主要语言:** TypeScript
- **兼容语言:** JavaScript
- **推荐工程风格:** Node / Component 组件化、Prefab 驱动、Asset Bundle 拆包
- **优先平台:** Web、移动端、小游戏、多平台 2D / 2.5D、轻量 3D

## 经过验证的来源

- 官方手册首页: https://docs.cocos.com/creator/3.8/manual/zh/index.html
- 官方 API 根目录: https://docs.cocos.com/creator/3.8/api/zh/
- 生命周期回调: https://docs.cocos.com/creator/3.8/manual/zh/scripting/life-cycle-callbacks.html
- Cocos 引擎 3.8.8 发布页: https://github.com/cocos/cocos-engine/releases/tag/3.8.8
- 官方更新日志页: https://www.cocos.com/update
