# Cocos Creator 3.8.8 — 弃用的 API

**最后验证日期:** 2026-03-30

此表用于快速查找 Cocos Creator 3.x 中不推荐继续使用的接口与替代方案。
格式：**不要使用 X** → **请使用 Y**

## 资源管理

| 弃用 / 旧模式 | 替代方案 | 备注 |
|---|---|---|
| `loader.loadRes` | `resources.load` | 资源目录加载 |
| `loader.loadResDir` | `resources.loadDir` | 目录加载 |
| `loader.loadResArray` | `resources.load` + 批处理 / `bundle.load` | 按资源或 bundle 组织 |
| `loader.release` | `assetManager.releaseAsset` | 只接受资源对象本身 |
| `loader.releaseAll` | `assetManager.releaseAll` | 全局释放 |
| `loader.addDownloadHandlers` | `assetManager.downloader.register` | 下载阶段扩展 |
| `loader.addLoadHandlers` | `assetManager.parser.register` | 解析阶段扩展 |
| `loader.assetLoader` / `loader.md5Pipe` / `loader.subPackPipe` | `assetManager.transformPipeline` | 统一到新管线 |
| `macro.DOWNLOAD_MAX_CONCURRENT` | `assetManager.downloader.maxConcurrency` 或 `assetManager.presets['default'].maxConcurrency` | 下载并发控制 |
| `LoadingItems` | `Task` | 资源管线对象模型变化 |
| `Pipeline`（旧资源管线） | `AssetManager.Pipeline` | 新的资源处理管线 |

## 输入与事件

| 弃用 / 旧模式 | 替代方案 | 备注 |
|---|---|---|
| `systemEvent` | `input` | 3.4 起推荐迁移 |
| `node.on('mouse-down', ...)` | `node.on(Node.EventType.MOUSE_DOWN, ...)` | 避免字符串事件名 |
| 手写窗口轮询监听 resize / orientation | `screen.on(...)` | 统一用屏幕事件系统 |

## WebSocket

| 弃用 / 旧模式 | 替代方案 | 备注 |
|---|---|---|
| `WebSocketServer.ondata` | `WebSocketServer.onmessage` | 3.7.0 后弃用 |

## 快速迁移示例

### `loader` → `assetManager`

```ts
// ❌ 旧写法
loader.release(texture);

// ✅ 新写法
assetManager.releaseAsset(texture);
```

### `systemEvent` → `input`

```ts
// ❌ 旧写法
systemEvent.on(SystemEvent.EventType.KEY_DOWN, this.onKeyDown, this);

// ✅ 新写法
input.on(Input.EventType.KEY_DOWN, this.onKeyDown, this);
```

### 事件字符串 → 枚举

```ts
// ❌ 不推荐
node.on('touch-start', this.onTouchStart, this);

// ✅ 推荐
node.on(Node.EventType.TOUCH_START, this.onTouchStart, this);
```

## 迁移备注

- `assetManager.releaseAsset` 不再接受数组、UUID 或 URL，释放时传资源对象本身；
- `loader.setAutoRelease*` 一类旧接口不再是推荐管理方式，改用场景自动释放与引用计数；
- 当 `Widget` 处于 `ALWAYS` 模式时，运行时直接改节点位置 / 尺寸容易被重置，应该修改 `Widget` 自身属性或切到 `ONCE`。

**来源:**

- https://docs.cocos.com/creator/3.8/manual/en/asset/asset-manager-upgrade-guide.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-input.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-node.html
- https://docs.cocos.com/creator/3.8/manual/en/advanced-topics/websocket-server.html
