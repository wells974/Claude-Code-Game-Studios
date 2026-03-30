# Unity 6.3 — 音频模块参考

**最后验证日期:** 2026-02-13
**知识差距:** Unity 6 音频混音器的改进

---

## 概述

Unity 6.3 音频系统：
- **AudioSource (音频源)**: 在 GameObject 上播放声音
- **Audio Mixer (音频混音器)**: 混音，效果处理，动态混音
- **Spatial Audio (空间音频)**: 3D 定位声音

---

## 基本音频播放

### AudioSource 组件

```csharp
AudioSource audioSource = GetComponent<AudioSource>();

// ✅ 播放
audioSource.Play();

// ✅ 延迟播放
audioSource.PlayDelayed(0.5f); // 0.5 秒

// ✅ 播放一次 (不会中断当前声音)
audioSource.PlayOneShot(clip);

// ✅ 停止
audioSource.Stop();

// ✅ 暂停/恢复
audioSource.Pause();
audioSource.UnPause();
```

### 在特定位置播放声音 (静态方法)

```csharp
// ✅ 快速的 3D 声音播放 (播放完毕后自动销毁)
AudioSource.PlayClipAtPoint(clip, transform.position);

// ✅ 带有音量控制
AudioSource.PlayClipAtPoint(clip, transform.position, 0.7f);
```

---

## 3D 空间音频

### AudioSource 3D 设置

```csharp
AudioSource source = GetComponent<AudioSource>();

// 空间混合 (Spatial Blend): 0 = 2D, 1 = 3D
source.spatialBlend = 1.0f; // 完全 3D

// 多普勒效应 (Doppler effect - 基于速度的音高变化)
source.dopplerLevel = 1.0f;

// 距离衰减 (Distance attenuation)
source.minDistance = 1f;   // 在此距离内全音量
source.maxDistance = 50f;  // 超出此距离听不见
source.rolloffMode = AudioRolloffMode.Logarithmic; // 自然衰减
```

### 音量衰减曲线 (Rolloff Curves)
- **Logarithmic (对数)**: 自然，真实（推荐）
- **Linear (线性)**: 匀速减弱
- **Custom (自定义)**: 定义你自己的曲线

---

## Audio Mixer (高级混音)

### 设置音频混音器

1. `Assets > Create > Audio Mixer`
2. 打开混音器: `Window > Audio > Audio Mixer`
3. 创建组 (Groups): Master (主音量) > SFX (音效), Music (音乐), Dialogue (对话)

### 将 AudioSource 分配给混音器组

```csharp
using UnityEngine.Audio;

public AudioMixerGroup sfxGroup;

void Start() {
    AudioSource source = GetComponent<AudioSource>();
    source.outputAudioMixerGroup = sfxGroup; // 路由到 SFX 组
}
```

### 通过代码控制混音器

```csharp
using UnityEngine.Audio;

public AudioMixer audioMixer;

// ✅ 设置音量 (暴露的参数)
audioMixer.SetFloat("MusicVolume", -10f); // dB 分贝 (-80 到 0)

// ✅ 获取音量
audioMixer.GetFloat("MusicVolume", out float volume);

// 将线性值 (0-1) 转换为 dB (分贝)
float volumeDB = Mathf.Log10(volumeLinear) * 20f;
audioMixer.SetFloat("MusicVolume", volumeDB);
```

### 暴露混音器参数
在 Audio Mixer 窗口中：
1. 右键点击参数（例如，Volume / 音量）
2. 选择 "Expose 'Volume' to script" (将 'Volume' 暴露给脚本)
3. 在 "Exposed Parameters" (暴露的参数) 选项卡中重命名（例如，命名为 "MusicVolume"）

---

## 音频效果 (Audio Effects)

### 向混音器组添加效果

在 Audio Mixer 中：
- 点击组（例如，SFX）
- 点击 "Add Effect" (添加效果)
- 选择: Reverb (混响), Echo (回声), Low Pass (低通), High Pass (高通), Distortion (失真) 等。

### 对话期间降低音乐音量 (侧链闪避 / Sidechain Ducking)

```csharp
// 在 Audio Mixer 中设置:
// 1. 创建 "Duck Volume" (闪避音量) 快照 (snapshot)
// 2. 在该快照中降低音乐音量
// 3. 当播放对话时过渡到该快照

public AudioMixerSnapshot normalSnapshot;
public AudioMixerSnapshot duckedSnapshot;

public void PlayDialogue(AudioClip clip) {
    duckedSnapshot.TransitionTo(0.5f); // 0.5秒过渡时间
    audioSource.PlayOneShot(clip);
    Invoke(nameof(RestoreMusic), clip.length);
}

void RestoreMusic() {
    normalSnapshot.TransitionTo(1.0f); // 1秒过渡恢复
}
```

---

## 音频性能 (Audio Performance)

### 优化音频加载

```csharp
// 音频导入设置 (Inspector 检查器):
// - Load Type (加载类型):
//   - Decompress On Load (加载时解压): 适用于短剪辑 (SFX)，完全加载到内存
//   - Compressed In Memory (在内存中压缩): 适用于中等剪辑，在运行时解压（推荐）
//   - Streaming (流式传输): 适用于长剪辑 (音乐)，从磁盘流式传输
//
// - Compression Format (压缩格式):
//   - PCM: 未压缩，最高质量，最大尺寸
//   - ADPCM: 3.5倍压缩，非常适合 SFX (推荐用于 SFX)
//   - Vorbis/MP3: 高压缩，非常适合音乐 (推荐用于音乐)
```

### 预加载音频 (Preload Audio)

```csharp
// 播放前预加载音频剪辑（避免卡顿）
audioSource.clip.LoadAudioData();

// 检查是否已加载
if (audioSource.clip.loadState == AudioDataLoadState.Loaded) {
    audioSource.Play();
}
```

---

## 音乐系统 (Music Systems)

### 曲目之间的交叉淡入淡出 (Crossfade)

```csharp
public IEnumerator CrossfadeMusic(AudioSource from, AudioSource to, float duration) {
    float elapsed = 0f;
    to.Play();

    while (elapsed < duration) {
        elapsed += Time.deltaTime;
        float t = elapsed / duration;

        from.volume = Mathf.Lerp(1f, 0f, t);
        to.volume = Mathf.Lerp(0f, 1f, t);

        yield return null;
    }

    from.Stop();
}
```

### 无缝音乐循环

```csharp
// 音频导入设置:
// - 勾选 "Loop" 以实现无缝音乐循环
audioSource.loop = true;
```

---

## 常见模式

### 随机音高变化 (避免重复感)

```csharp
void PlaySoundWithVariation(AudioClip clip) {
    AudioSource source = GetComponent<AudioSource>();
    source.pitch = Random.Range(0.9f, 1.1f); // ±10% 音高变化
    source.PlayOneShot(clip);
}
```

### 脚步声 (从数组中随机选择)

```csharp
public AudioClip[] footstepClips;

void PlayFootstep() {
    AudioClip clip = footstepClips[Random.Range(0, footstepClips.Length)];
    AudioSource.PlayClipAtPoint(clip, transform.position, 0.5f);
}
```

### 检查声音是否正在播放

```csharp
if (audioSource.isPlaying) {
    // 声音当前正在播放
}
```

---

## 音频监听器 (Audio Listener)

### 单一监听器规则
- 一次只能有一个 `AudioListener` 处于激活状态
- 通常附加在主摄像机 (Main Camera) 上

```csharp
// 禁用多余的监听器
AudioListener listener = GetComponent<AudioListener>();
listener.enabled = false;
```

---

## 调试

### Audio 窗口
- `Window > Audio > Audio Mixer`
- 可视化电平，测试快照

### 音频设置
- `Edit > Project Settings > Audio`
- 全局音量，DSP 缓冲区大小，扬声器模式

---

## 来源
- https://docs.unity3d.com/6000.0/Documentation/Manual/Audio.html
- https://docs.unity3d.com/6000.0/Documentation/Manual/AudioMixer.html