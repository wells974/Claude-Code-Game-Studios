# Cocos Creator 3.8.8 — 音频模块参考

**最后验证日期:** 2026-03-30

## 概述

Cocos Creator 的音频系统围绕 **AudioSource** 组件工作。官方手册将音频模块划分为：

- Audio Assets
- AudioSource Component Reference
- AudioSource Playback Example
- Compatibility Notes

## 推荐架构

### 背景音乐与音效分层

- **BGM**：用常驻节点或场景级音频管理器统一控制；
- **SFX**：挂在玩法对象或临时音频节点上播放；
- **UI 音效**：集中由 UI 层或全局音频服务触发，避免每个按钮都自己管理一套状态。

### 按 bundle / 场景生命周期管理音频资源

- 大型音乐、语音、剧情音频放到独立 Asset Bundle；
- 离开场景或功能区时释放对应 clip 引用；
- 不要把整套音频资源长期留在主包。

## 基础示例

```ts
import { _decorator, AudioSource, Component } from 'cc';
const { ccclass, property } = _decorator;

@ccclass('BgmPlayer')
export class BgmPlayer extends Component {
  @property(AudioSource)
  bgm: AudioSource | null = null;

  onEnable() {
    this.bgm?.play();
  }

  onDisable() {
    this.bgm?.stop();
  }
}
```

## 实践建议

- 场景切换前，先明确哪些音频应继续播放、哪些需要停止；
- Web / 小游戏平台要做真机验证，特别是自动播放、焦点丢失与恢复；
- 音频开关、音量倍率统一走管理层，不要到处直接写 `volume = 0`。

## 常见陷阱

- 把背景音乐直接绑在临时场景节点上，导致切场景时意外停止；
- 不区分 BGM 和 SFX，导致静音设置难以维护；
- 不做平台回归，结果 Web 或小游戏环境下出现自动播放限制问题。

**来源:**

- https://docs.cocos.com/creator/3.8/manual/en/audio-system/overview.html
- https://docs.cocos.com/creator/3.8/manual/en/index.html
