# Cocos Creator 3.8.8 — 破坏性更改

**最后验证日期:** 2026-03-30

本文档记录在 Cocos Creator 3.x 旧模式与 3.8.8 当前建议之间，最容易导致项目出错的 API 和工程行为变化。

## 高风险 (HIGH RISK) — 会直接破坏旧代码或旧工程

### `loader` 工作流应迁移到 `assetManager`
**影响范围:** 资源加载、释放、子包、自定义下载管线

`loader.loadRes`、`loader.loadResDir`、`loader.release` 等旧接口已不再推荐，官方升级指南要求迁移到 `assetManager`、`resources` 和 `Asset Bundle`。

```ts
// ❌ 旧写法
loader.loadRes('ui/main', Prefab, (err, prefab) => {
  // ...
});

// ✅ 新写法
resources.load('ui/main', Prefab, (err, prefab) => {
  // ...
});
```

```ts
// ❌ 旧写法
loader.release(texture);

// ✅ 新写法
assetManager.releaseAsset(texture);
```

**迁移要点:**

- 加载改用 `resources.load` / `resources.loadDir` / `bundle.load`；
- 释放改用 `assetManager.releaseAsset` / `assetManager.releaseAll`；
- 子包升级为 `Asset Bundle`；
- `loader.assetLoader`、`loader.md5Pipe`、`loader.subPackPipe` 不再作为直接扩展点使用。

---

### 3.8.4 起渲染管线切到新的 CRP / Builtin 体系
**影响范围:** 自定义渲染管线、后处理、自定义 camera 渲染设置

从 3.8.4 开始，Cocos Creator 提供新的可定制渲染管线 (CRP)，且内置管线也基于同一机制。老的实验性自定义管线文档仍存在，但不建议作为正式项目基础。

**迁移建议:**

- 新项目优先使用 **Builtin Render Pipeline**；
- 需要定制时，复制内置管线示例到项目内迭代；
- 不要继续围绕旧的实验性 `custom-pipeline` 路径做长期架构投资。

---

### Android 原生工程升级到 3.8 需要新工具链
**影响范围:** 已生成的 Android 原生工程、CI 构建机

官方升级指南要求：

- Android Gradle Plugin 升到 `8.0.2`
- JDK 升到 `17`
- Android Studio 升到 Flamingo (`2022.2.1`)

旧版 Android 工程如果直接复用 3.7 或更早的配置，通常会在 Gradle 或 JDK 兼容性上失败。

## 中风险 (MEDIUM RISK) — 行为差异明显，容易出现隐性 bug

### 全局输入对象应从 `systemEvent` 迁到 `input`
**影响范围:** 键鼠、触摸、加速度输入

从 3.4 起 `input` 成为推荐入口，`systemEvent` 已弃用。二者的回调签名和优先级模型并不完全一样，直接替换时要检查回调参数。

```ts
// ❌ 旧写法
systemEvent.on(SystemEvent.EventType.TOUCH_START, this.onTouchStart, this);

// ✅ 新写法
input.on(Input.EventType.TOUCH_START, this.onTouchStart, this);
```

---

### 3.8.0 起支持 `screen` 全局屏幕事件
**影响范围:** 分辨率适配、横竖屏切换、全屏状态

3.8.0 引入 `screen` 对象，3.8.3 又补充了 `orientation-change`。如果项目仍通过自定义轮询或平台私有桥接监听窗口变化，可以改成统一的事件流。

---

### 3.8.4 起 Tween 接口扩展
**影响范围:** 自定义动画封装、工具库类型定义

3.8.4 开始，Tween 新增 / 强化了 `reverse`、`id`、`union`、`timeScale`、`pause`、`resume`、`start(time)`、`duration` 等接口。

如果项目里有自写的 Tween 包装器、类型声明或链式工具函数，需要重新核对接口能力和行为。

## 低风险 (LOW RISK) — 仍可运行，但建议尽快修正

### 节点事件不再推荐直接写事件名字符串

```ts
// ❌ 不推荐
node.on('mouse-down', this.onMouseDown, this);

// ✅ 推荐
node.on(Node.EventType.MOUSE_DOWN, this.onMouseDown, this);
```

---

### `WebSocketServer.ondata` 已弃用

自 3.7.0 以后，`WebSocketServer` 的 `ondata` 回调已弃用，推荐统一改用 `onmessage`。

## 迁移检查清单

- [ ] 把所有 `loader.*` 迁移到 `assetManager` / `resources` / `Asset Bundle`
- [ ] 把全局输入入口从 `systemEvent` 迁到 `input`
- [ ] 把节点事件字符串替换为 `Node.EventType.*`
- [ ] 检查 Android 原生构建机是否已切到 JDK 17 + AGP 8.0.2
- [ ] 自定义渲染逻辑改以 3.8.4+ 的 Builtin / CRP 体系为基础
- [ ] 检查自定义 Tween 工具是否兼容 3.8.4+ 接口
- [ ] 如果使用 `WebSocketServer`，将 `ondata` 改成 `onmessage`

**来源:**

- https://docs.cocos.com/creator/3.8/manual/en/asset/asset-manager-upgrade-guide.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-input.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-screen.html
- https://docs.cocos.com/creator/3.8/manual/en/render-pipeline/overview.html
- https://docs.cocos.com/creator/3.8/manual/en/release-notes/upgrade-3.8-android.html
- https://docs.cocos.com/creator/3.8/manual/en/tween/tween-interface.html
- https://docs.cocos.com/creator/3.8/manual/en/advanced-topics/websocket-server.html
