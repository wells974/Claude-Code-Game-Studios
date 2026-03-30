# Cocos Creator 3.8.8 — 输入模块参考

**最后验证日期:** 2026-03-30

## 概述

Cocos Creator 3.8 的输入系统分为三层：

- **全局输入**：`input`
- **节点输入**：`Node.EventType.*`
- **屏幕事件**：`screen`

### 全局输入

`input` 是当前推荐的全局输入入口，支持：

- 鼠标
- 触摸
- 键盘
- DeviceMotion

`systemEvent` 已弃用，不应在新代码中继续使用。

## 全局输入示例

```ts
import { _decorator, Component, input, Input, EventKeyboard, KeyCode } from 'cc';
const { ccclass } = _decorator;

@ccclass('GlobalInput')
export class GlobalInput extends Component {
  onEnable() {
    input.on(Input.EventType.KEY_DOWN, this.onKeyDown, this);
  }

  onDisable() {
    input.off(Input.EventType.KEY_DOWN, this.onKeyDown, this);
  }

  private onKeyDown(event: EventKeyboard) {
    if (event.keyCode === KeyCode.SPACE) {
      // jump
    }
  }
}
```

## 节点输入

节点事件适合 UI 树内的交互：

```ts
node.on(Node.EventType.TOUCH_START, this.onTouchStart, this);
```

注意：

- 节点触摸依赖 `UITransform`；
- 节点事件主要用于 **2D UI 节点**；
- 不再推荐使用字符串事件名，如 `'mouse-down'`。

## 屏幕事件

3.8.0 引入 `screen` 对象，支持：

- `window-resize`
- `fullscreen-change`
- `orientation-change`（3.8.3 起）

这类事件适合：

- 横竖屏切换响应
- 全屏状态同步
- UI 重新布局

## 3D 物体点击 / 触摸

3D 物体不走 UI 节点点击判定，应使用相机射线：

```ts
import { Camera, EventTouch, Input, PhysicsSystem, geometry, input } from 'cc';
```

流程是：

1. 从屏幕坐标生成 ray；
2. 调用 `PhysicsSystem.instance.raycast(...)`；
3. 从命中结果里判断目标节点。

## 常见陷阱

- 继续使用 `systemEvent`；
- 注册了全局输入却不在 `onDisable` / `onDestroy` 中解绑；
- 误以为 3D 物体也能直接靠 `Node.EventType.TOUCH_START` 处理点击；
- 忘记把屏幕变化监听从轮询改成 `screen` 事件。

**来源:**

- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-input.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-node.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-screen.html
