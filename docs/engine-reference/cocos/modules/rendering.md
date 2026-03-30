# Cocos Creator 3.8.8 — 渲染模块参考

**最后验证日期:** 2026-03-30

## 概述

3.8.4 之后，Cocos Creator 的渲染建议需要按“两套世界”理解：

- **Builtin Render Pipeline**：当前正式项目的默认选择；
- **CRP (Customizable Render Pipeline)**：新的可定制渲染管线能力；
- **旧 experimental custom pipeline**：历史文档仍可见，但不建议作为正式项目长期方案。

## 推荐默认策略

### 新项目优先 Builtin

Builtin 管线已经基于 CRP 机制，支持：

- Forward Rendering
- MSAA
- 实时阴影
- Bloom / Color Grading / FXAA / FSR 等后处理

多数项目先用 Builtin，再围绕它做局部定制即可。

### 需要定制时，从 Builtin 复制起步

官方建议直接以内置管线源码为基础做复制和修改，而不是改引擎源码本体。

## 相机配置

### 每个 Camera 用 `BuiltinPipelineSettings` 管后处理

- 每台相机都可以有自己的输出行为和后处理配置；
- 这比把渲染特效散落在多个脚本里更稳定。

## 管线迁移重点

### 3.8.4 起的变化

- 引擎内置管线和用户自定义管线共享同一渲染机制；
- 渲染控制更统一，可扩展性更强；
- 旧管线思路不再是主路径。

### 3.8.6 之后的兼容性

官方更新说明提到：旧自定义渲染管线在新的 WebGPU 路径下不可继续使用。

如果项目已经做过自定义 WebGPU 渲染扩展，升级时必须专门回归。

## 实践建议

- 普通 2D / 3D 项目：Builtin；
- 需要精细渲染阶段控制：CRP；
- 真正需要自定义时，把自定义范围限制在可维护的后处理 / pass 编排层，而不是一开始就全盘自写。

## 常见陷阱

- 仍按旧 experimental custom pipeline 写新项目；
- 在没有回归 WebGPU / WebGL / 原生差异的前提下切换渲染路径；
- 把相机输出、后处理和特效参数散落在多个系统里，导致调试困难；
- 不按平台能力分级，移动端也强开高成本效果。

**来源:**

- https://docs.cocos.com/creator/3.8/manual/en/render-pipeline/overview.html
- https://docs.cocos.com/creator/3.8/manual/en/render-pipeline/use-builtin-pipeline.html
- https://docs.cocos.com/creator/3.8/manual/en/render-pipeline/write-render-pipeline.html
- https://docs.cocos.com/creator/3.8/manual/en/render-pipeline/custom-pipeline.html
- https://www.cocos.com/update
