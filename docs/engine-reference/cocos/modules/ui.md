# Cocos Creator 3.8.8 — UI 模块参考

**最后验证日期:** 2026-03-30

## 概述

Cocos Creator 3.8 的 UI 体系核心组合为：

- `Canvas`
- `UITransform`
- `Widget`
- `SafeArea`

配合 `screen` 事件可构建较稳定的跨分辨率 UI。

## 推荐布局方式

### 根节点

- 主 UI 场景以 `Canvas` 为根；
- 所有可点击节点保留 `UITransform`；
- 自适配优先 `Widget`；
- 刘海屏 / 挖孔屏适配优先 `SafeArea`。

### `SafeArea` 适用场景

`SafeArea` 主要用于：

- 顶层 UI 交互区域；
- iPhone X 一类异形屏；
- Android / iOS 真机安全区域适配。

它会自动利用 `Widget` 与安全区域信息做布局。

## `Widget` 使用规则

### 对齐与拉伸

`Widget` 可以：

- 锚到父节点四边；
- 锚到水平 / 垂直中心；
- 通过左右 / 上下同时约束实现拉伸；
- 在父节点是场景根时对齐到 `visibleRect`。

### 运行时注意事项

`Align Mode = ALWAYS` 时，`Widget` 会在每帧末尾重算节点位置 / 尺寸，因此：

- 直接改 `node.position` / `width` / `height` 可能会被重置；
- 需要动画或脚本驱动时，优先切成 `ONCE`；
- 或直接修改 `Widget` 自身的 `top` / `bottom` / `left` / `right`。

## 分辨率与屏幕变化

### 屏幕变化监听

3.8 推荐用 `screen` 统一监听：

- `window-resize`
- `fullscreen-change`
- `orientation-change`

UI 不应依赖手写轮询检查窗口尺寸。

## 适配建议

- 横屏 / 竖屏切换时，只重算必要布局；
- 顶层 HUD 与弹窗区分开，避免全量重排；
- Android 大屏和异形屏必须真机验证；
- 不要把 SafeArea 当成唯一适配手段，它只解决“安全区域”，不替代完整布局策略。

## 常见陷阱

- 所有节点都开 `Widget.ALWAYS`，导致运行时动画冲突；
- 忘记为可交互 2D 节点保留 `UITransform`；
- 用 SafeArea 适配了手机，却没验证平板 / 大屏；
- UI 变化响应仍靠 `setInterval` 或手动轮询窗口大小。

**来源:**

- https://docs.cocos.com/creator/3.8/manual/en/ui-system/components/editor/widget.html
- https://docs.cocos.com/creator/3.8/manual/en/ui-system/components/editor/safearea.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-screen.html
- https://docs.cocos.com/creator/3.8/manual/en/index.html
