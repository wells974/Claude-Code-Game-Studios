# Cocos Creator 3.8.8 — 网络模块参考

**最后验证日期:** 2026-03-30

## 概述

Cocos Creator 3.8 手册中的网络相关入口主要是：

- HTTP Request
- WebSocket Introduction
- WebSocket Client
- WebSocket Server
- Hot Update Tutorial / AssetManager for Hot Update

## HTTP

官方推荐直接使用标准 JavaScript `fetch`。

```ts
import { _decorator, Component } from 'cc';
const { ccclass } = _decorator;

@ccclass('HttpExample')
export class HttpExample extends Component {
  async start() {
    const response = await fetch('http://127.0.0.1:8080');
    const text = await response.text();
    console.log(text);
  }
}
```

实践建议：

- 请求层统一封装超时、重试、错误码转换；
- Web / 原生 / 小游戏平台分别验证跨域、证书和代理环境；
- 不要把业务逻辑直接散落在 `fetch(...).then(...)` 链中。

## WebSocket

### 客户端

- 原生环境支持标准 WebSocket 接口；
- Android / Windows 在 3.5 以前需要指定 CA 文件路径；
- 3.5 以后 Android 不再强制要求证书路径参数。

### 服务端

`WebSocketServer` 默认处于**功能裁剪关闭**状态，需要在项目设置中开启。

注意：

- 某些平台或模式下 `WebSocketServer` 可能不存在；
- `ondata` 已弃用，统一使用 `onmessage`。

## 热更新

Cocos 3.8 的热更新与资源分发建立在 **AssetManager** 之上：

- 资源版本化优先按 bundle 管理；
- 远程内容更新不要再走旧的 `loader` 子包逻辑；
- 首包、补丁包与 CDN 缓存策略要一起设计。

## 常见陷阱

- 继续沿用 `loader` 思路做资源热更；
- 假设 `WebSocketServer` 在所有平台都有；
- 原生与 Web 共享一套网络错误处理，却没有做平台差异回归；
- 没有给网络层做统一序列化 / 断线重连 / 心跳策略。

**来源:**

- https://docs.cocos.com/creator/3.8/manual/zh/advanced-topics/http.html
- https://docs.cocos.com/creator/3.8/manual/en/advanced-topics/websocket-introduction.html
- https://docs.cocos.com/creator/3.8/manual/en/advanced-topics/websocket.html
- https://docs.cocos.com/creator/3.8/manual/en/advanced-topics/websocket-server.html
- https://docs.cocos.com/creator/3.8/manual/en/index.html
