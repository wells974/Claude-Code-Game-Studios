# Cocos Creator 3.8.8 — 动画模块参考

**最后验证日期:** 2026-03-30

## 概述

Cocos Creator 3.8 的动画栈可以分成四类：

- **Animation 组件**：关键帧、属性曲线、UI 动画；
- **Tween 系统**：轻量的链式补间，适合交互反馈；
- **Animation Graph / Marionette**：角色状态机、混合逻辑；
- **Procedural Animation**：3.8 的新增能力，用于姿态修正与运行时动画控制。

## 推荐用法

### UI / 轻交互动画：优先 Tween

```ts
import { _decorator, Component, tween, Vec3 } from 'cc';
const { ccclass } = _decorator;

@ccclass('ButtonPulse')
export class ButtonPulse extends Component {
  play() {
    tween(this.node)
      .to(0.12, { scale: new Vec3(1.06, 1.06, 1) })
      .to(0.10, { scale: new Vec3(1, 1, 1) })
      .start();
  }
}
```

3.8.4+ 可以直接利用：

- `id`
- `reverse`
- `union`
- `timeScale`
- `pause` / `resume`
- `start(time)`

### 复杂状态切换：优先 Animation Graph / Marionette

- 角色待机 / 跑动 / 攻击 / 受击等状态，不要全部写成多个 Tween；
- 需要混合、遮罩、状态迁移时，用 Animation Graph；
- 需要运行时姿态运算时，再打开 Procedural Animation。

### 传统关键帧动画：适合 UI 和中小复杂度对象

Animation 组件支持驱动节点和组件属性，也支持用户自定义脚本字段。

## 常见陷阱

### 直接改 `node.position.x` 不会可靠触发变换更新

Tween 文档特别提醒：不要依赖下面这种写法。

```ts
// ❌ 不推荐
this.node.position.x = 1;
```

应改成：

```ts
// ✅ 推荐
this.node.setPosition(1, this.node.position.y, this.node.position.z);
```

或者直接把 `Node` 作为 Tween 目标，让引擎内部走属性 setter。

### 复杂角色动画不要硬塞进 Animation 面板

官方建议：Animation 面板更适合与逻辑联动但复杂度较低的动画，例如 UI 动画。复杂角色动画优先用 Spine、DragonBones、模型骨骼动画或 Marionette。

## 选型建议

| 场景 | 推荐方案 |
|---|---|
| 按钮反馈、浮层进入退出 | Tween |
| 可编辑的 UI 关键帧动画 | Animation 组件 |
| 角色状态机、混合树 | Animation Graph / Marionette |
| 运行时姿态修正、程序化层 | Procedural Animation |
| 2D 骨骼动画 | Spine / DragonBones |

**来源:**

- https://docs.cocos.com/creator/3.8/manual/en/animation/
- https://docs.cocos.com/creator/3.8/manual/en/animation/animation-comp.html
- https://docs.cocos.com/creator/3.8/manual/en/tween/tween-interface.html
- https://docs.cocos.com/creator/3.8/manual/en/tween/tween-example
- https://docs.cocos.com/creator/3.8/manual/en/animation/marionette/procedural-animation/enabling.html
