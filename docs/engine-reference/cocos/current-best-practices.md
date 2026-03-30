# Cocos Creator 3.8.8 — 当前最佳实践

**最后验证日期:** 2026-03-30

这些实践用于约束 Cocos Creator 3.8.8 项目的默认实现方式，避免继续沿用 2.x 或早期 3.x 的旧模式。

## 项目设置

### 默认使用 TypeScript

- 新项目优先用 **TypeScript** 写组件和工具层；
- JavaScript 仅用于历史兼容或极小型脚本；
- 组件入口统一从 `cc` 模块显式导入，不依赖全局对象。

```ts
import { _decorator, Component, Node } from 'cc';
const { ccclass, property } = _decorator;

@ccclass('PlayerController')
export class PlayerController extends Component {
  @property(Node)
  target: Node | null = null;
}
```

### 场景与资源按功能拆分为 Asset Bundle

- 常驻启动资源保留在 `resources` 或主包；
- 大型 UI、关卡、剧情、商店内容拆分为独立 bundle；
- 预加载后按引用计数释放，避免把整局游戏都塞进主包。

## 组件生命周期

### 按职责使用生命周期函数

- `onLoad`：建立引用、读取静态配置；
- `onEnable`：注册输入、事件、计时器；
- `start`：依赖其他组件已初始化后的启动逻辑；
- `onDisable` / `onDestroy`：解绑监听，释放运行时状态。

```ts
import { _decorator, Component, input, Input, EventKeyboard } from 'cc';
const { ccclass } = _decorator;

@ccclass('InputBinder')
export class InputBinder extends Component {
  onEnable() {
    input.on(Input.EventType.KEY_DOWN, this.onKeyDown, this);
  }

  onDisable() {
    input.off(Input.EventType.KEY_DOWN, this.onKeyDown, this);
  }

  private onKeyDown(event: EventKeyboard) {
    // ...
  }
}
```

## 输入与事件

### 全局输入用 `input`，节点交互用 `Node.EventType`

- 键盘、触摸、鼠标、重力感应等全局输入统一走 `input`；
- UI 点击 / 触摸使用节点事件；
- 3D 物体命中检测不要依赖 UI 节点事件，改用相机射线 + `PhysicsSystem.raycast`。

### 3.8 项目优先接入 `screen` 事件

- 窗口尺寸变化、全屏变化、横竖屏切换统一监听 `screen`；
- UI 适配不要靠手写轮询。

## 资源管理

### 统一使用 `assetManager`

- 加载：`resources.load` / `bundle.load` / `assetManager.loadAny`
- 释放：`assetManager.releaseAsset`
- 场景切换：结合 bundle 与引用计数做释放

```ts
resources.load('ui/hud', Prefab, (err, prefab) => {
  if (err || !prefab) {
    return;
  }

  const hud = instantiate(prefab);
  this.node.addChild(hud);
});
```

### 不再新增 `loader` 代码

- 旧项目即使暂时兼容运行，也不要再继续往 `loader.*` 路径上加新逻辑；
- 所有新功能一律建立在 `assetManager` 之上。

## UI

### 默认组合：Canvas + UITransform + Widget + SafeArea

- 主 UI 根节点挂 `Canvas`；
- 交互节点保留 `UITransform`；
- 布局适配优先 `Widget`；
- 刘海屏 / 异形屏优先 `SafeArea`。

### `Widget` 的 `ALWAYS` 不是动画友好模式

`Widget` 处于 `ALWAYS` 模式时会在运行时持续重算位置 / 尺寸。需要脚本或动画改位置时：

1. 切成 `ONCE`；
2. 或直接改 `Widget` 的 `top` / `bottom` / `left` / `right`。

## 渲染

### 新项目优先 Builtin Render Pipeline

- 3.8.4 之后的 **Builtin Render Pipeline** 已基于新的 CRP 机制；
- 大多数项目先用 Builtin，再按需复制内置实现做定制；
- 不建议再以旧的实验性自定义渲染管线作为正式项目基础。

### 相机后处理走 `BuiltinPipelineSettings`

- 相机级别的输出、抗锯齿、Bloom、FXAA 等配置集中在相机节点；
- 渲染规则和后处理不要散落在多个脚本里拼装。

## 动画

### 选对动画工具

- **UI / 轻交互动画**：Tween 或 Animation 组件；
- **角色状态切换 / 混合树**：Marionette / Animation Graph；
- **骨骼驱动与程序式姿态**：Procedural Animation、Spine、DragonBones、Skeletal Animation。

### 使用 3.8.4+ 的 Tween 能力

3.8.4 起可直接使用 `id`、`reverse`、`union`、`timeScale`、`pause`、`resume` 等接口，减少自写 Tween 包装器。

## 物理

### 3D 控制器优先 Character Controller

- 人物移动如果更接近“可控角色”而不是“纯物理对象”，优先用 Character Controller；
- 角色控制器默认**不带重力**，需要自行模拟；
- 不要把 Character Controller 和 RigidBody 混挂在同一节点上。

### 高速物体要检查 CCD

- 子弹、快速运动的小物件要验证 `Continuous Collision Detection`；
- 3D 点击检测统一走相机射线。

## 平台发布

### Android 原生链路按 3.8 要求升级

- JDK 17
- Android Gradle Plugin 8.0.2
- Android Studio Flamingo

不要假设 3.7 或更早生成的 `native/engine/android` 可以直接沿用。

### Web / 小游戏环境要做平台回归

- 音频自动播放、全屏、横竖屏、输入焦点、SafeArea、资源缓存都需要真机验证；
- WebSocketServer 不是所有平台 / 模式都可用。

**来源:**

- https://docs.cocos.com/creator/3.8/manual/zh/index.html
- https://docs.cocos.com/creator/3.8/manual/zh/scripting/life-cycle-callbacks.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-input.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-screen.html
- https://docs.cocos.com/creator/3.8/manual/en/asset/asset-manager-upgrade-guide.html
- https://docs.cocos.com/creator/3.8/manual/en/render-pipeline/overview.html
- https://docs.cocos.com/creator/3.8/manual/en/render-pipeline/use-builtin-pipeline.html
- https://docs.cocos.com/creator/3.8/manual/en/tween/tween-interface.html
- https://docs.cocos.com/creator/3.8/manual/en/physics/character-controller/index.html
- https://docs.cocos.com/creator/3.8/manual/en/release-notes/upgrade-3.8-android.html
