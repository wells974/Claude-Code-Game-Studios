# 虚幻引擎 5.7 - 音频 (Audio)

**最后验证日期:** 2026-02-13

## 核心系统

1. **MetaSounds**
   - **UE5 的标准音频系统**。
   - 基于节点的程序化音频（类似于材质编辑器，但用于声音）。
   - 取代了 Sound Cues 用于大多数复杂的音频逻辑。
   - 极其强大的合成、动态参数和精确到采样的时序(sample-accurate timing)功能。

2. **Sound Waves (声音波形文件)**
   - 基础音频资产 (.wav)。
   - 可以被 MetaSounds 或旧版 Sound Cues 引用。

3. **Audio Components (音频组件)**
   - 附加到 Actor 上，用于在 3D 空间中播放声音。
   - 可以在运行时设置 MetaSound 参数。

## 现代工作流 (5.7)

### 1. 从 Sound Cues 迁移
- **不要**在新逻辑中使用 Sound Cues。
- **请使用** MetaSound Sources (用于单个声音) 或 MetaSound Patches (用于可重用的逻辑)。

### 2. 与 MetaSounds 交互 (C++)
你可以将参数传递给正在播放的 MetaSound：

```cpp
// 播放 MetaSound
UAudioComponent* AudioComp = UGameplayStatics::SpawnSoundAtLocation(this, MyMetaSound, GetActorLocation());

// 设置参数（必须与 MetaSound 图表中的输入名称匹配）
if (AudioComp)
{
    AudioComp->SetFloatParameter(FName("Intensity"), 0.8f);
    AudioComp->SetBoolParameter(FName("IsIndoors"), true);
}
```

### 3. 音频调制 (Audio Modulation)
- 用于混音 (mixing) 和总线 (buses)。
- 取代了旧的 Sound Classes 和 Sound Mixes。
- 创建 **Modulation Control Buses** 来全局控制参数（例如，主音量、环境音音量）。

### 4. 空间化 (Spatialization)
- 使用 **Attenuation Settings (衰减设置)** 资源来定义声音如何随距离衰减。
- UE5 支持原生的双耳(binaural)空间化和第三方插件 (例如，Google Resonance, Steam Audio)。

## 最佳实践

- **合并声音:** 避免播放太多重叠的独立声音。
- **并发(Concurrency)设置:** 使用 Concurrency 资源来限制可以同时播放的相同声音的数量（防止音频出现毛刺/爆音）。
- **缓存:** 谨慎使用音频内存；对于不常用的长音频使用流式传输(streaming)。
