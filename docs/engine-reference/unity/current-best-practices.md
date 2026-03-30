# Unity 6.3 LTS — 当前最佳实践

**最后验证日期:** 2026-02-13

LLM 的训练数据中可能不存在的现代 Unity 6 模式。
这些是截至 Unity 6.3 LTS 可用于生产环境的建议。

---

## 项目设置

### 生产环境使用 Unity 6.3 LTS
- **Tech Stream** (6.4+): 最新功能，稳定性较低
- **LTS** (6.3): 生产就绪，2 年支持期（直至 2027 年 12 月）

### 选择正确的渲染管线
- **URP (通用渲染管线)**: 移动端，跨平台，性能良好 ✅ 推荐用于大多数游戏
- **HDRP (高清渲染管线)**: 高端 PC/主机，照片级真实感
- **Built-in (内置)**: 已弃用，避免在新项目中使用

---

## 脚本编写

### 使用 C# 9+ 功能 (Unity 6 支持 C# 9)

```csharp
// ✅ 用于数据的 Record 类型
public record PlayerData(string Name, int Level, float Health);

// ✅ 仅初始化的属性 (Init-only properties)
public class Config {
    public string GameMode { get; init; }
}

// ✅ 模式匹配 (Pattern matching)
var result = enemy switch {
    Boss boss => boss.Enrage(),
    Minion minion => minion.Flee(),
    _ => null
};
```

### 资产加载的 Async/Await

```csharp
// ✅ 现代的 async 模式
public async Task<GameObject> LoadEnemyAsync(string key) {
    var handle = Addressables.LoadAssetAsync<GameObject>(key);
    return await handle.Task;
}
```

### 使用源生成器进行序列化 (Unity 6+)

```csharp
// ✅ 源生成的序列化 (更快，反射更少)
[GenerateSerializer]
public partial struct PlayerStats : IComponentData {
    public int Health;
    public int Mana;
}
```

---

## DOTS/ECS (在 Unity 6.3 LTS 中生产就绪)

### 使用 ISystem (而不是 ComponentSystem)

```csharp
// ✅ 现代非托管 ISystem (兼容 Burst)
public partial struct MovementSystem : ISystem {
    public void OnCreate(ref SystemState state) { }

    public void OnUpdate(ref SystemState state) {
        foreach (var (transform, speed) in
            SystemAPI.Query<RefRW<LocalTransform>, RefRO<MoveSpeed>>()) {
            transform.ValueRW.Position += speed.ValueRO.Value * SystemAPI.Time.DeltaTime;
        }
    }
}
```

### 使用 IJobEntity 进行并行作业

```csharp
// ✅ IJobEntity (取代 IJobForEach)
[BurstCompile]
public partial struct DamageJob : IJobEntity {
    public float DeltaTime;

    void Execute(ref Health health, in DamageOverTime dot) {
        health.Value -= dot.DamagePerSecond * DeltaTime;
    }
}

// 调度作业
var job = new DamageJob { DeltaTime = SystemAPI.Time.DeltaTime };
job.ScheduleParallel();
```

---

## 输入 (Input)

### 使用 Input System 包 (而不是旧版 Input)

```csharp
// ✅ Input Actions (可重新绑定，跨平台)
using UnityEngine.InputSystem;

public class PlayerInput : MonoBehaviour {
    private PlayerControls controls;

    void Awake() {
        controls = new PlayerControls();
        controls.Gameplay.Jump.performed += ctx => Jump();
    }

    void OnEnable() => controls.Enable();
    void OnDisable() => controls.Disable();
}
```

在编辑器中创建 Input Actions 资产，通过检查器生成 C# 类。

---

## 用户界面 (UI)

### 运行时 UI 使用 UI Toolkit (在 Unity 6 中生产就绪)

```csharp
// ✅ UI Toolkit (在新项目中取代 UGUI)
using UnityEngine.UIElements;

public class MainMenu : MonoBehaviour {
    void OnEnable() {
        var root = GetComponent<UIDocument>().rootVisualElement;

        var playButton = root.Q<Button>("play-button");
        playButton.clicked += StartGame;

        var scoreLabel = root.Q<Label>("score");
        scoreLabel.text = $"High Score: {PlayerPrefs.GetInt("HighScore")}";
    }
}
```

**UXML** (UI 结构) + **USS** (样式) = 类似 HTML/CSS 的工作流。

---

## 资产管理

### 使用 Addressables (而不是 Resources)

```csharp
// ✅ Addressables (异步，内存效率高)
using UnityEngine.AddressableAssets;

public async Task SpawnEnemyAsync(string enemyKey) {
    var handle = Addressables.InstantiateAsync(enemyKey);
    var enemy = await handle.Task;

    // 清理：在销毁时释放
    Addressables.ReleaseInstance(enemy);
}
```

**优势:** 异步加载，远程内容分发，更好的内存控制。

---

## 渲染 (Rendering)

### 自定义通道使用 RenderGraph API (URP/HDRP)

```csharp
// ✅ RenderGraph API (Unity 6+)
public override void RecordRenderGraph(RenderGraph renderGraph, ContextContainer frameData) {
    using (var builder = renderGraph.AddRasterRenderPass<PassData>("My Pass", out var passData)) {
        // 设置通道
        builder.SetRenderFunc((PassData data, RasterGraphContext context) => {
            // 执行命令
        });
    }
}
```

**取代:** 旧的 `CommandBuffer.Execute()` 模式。

---

## 性能 (Performance)

### 使用 Burst 编译器 + 作业系统 (Jobs System)

```csharp
// ✅ 经 Burst 编译的作业 (巨大的性能提升)
[BurstCompile]
struct ParticleUpdateJob : IJobParallelFor {
    public NativeArray<float3> Positions;
    public NativeArray<float3> Velocities;
    public float DeltaTime;

    public void Execute(int index) {
        Positions[index] += Velocities[index] * DeltaTime;
    }
}

// 调度
var job = new ParticleUpdateJob {
    Positions = positions,
    Velocities = velocities,
    DeltaTime = Time.deltaTime
};
job.Schedule(positions.Length, 64).Complete();
```

比等效的 C# 代码快 **20-100倍**。

---

### 对重复对象使用 GPU Instancing

```csharp
// ✅ GPU Instancing (数千个对象，极少的绘制调用)
Graphics.RenderMeshInstanced(
    new RenderParams(material),
    mesh,
    0,
    matrices // NativeArray<Matrix4x4>
);
```

---

## 内存管理

### 使用 NativeContainers (不要在作业中使用托管数组)

```csharp
// ✅ NativeArray (无 GC，兼容 Burst)
NativeArray<int> data = new NativeArray<int>(1000, Allocator.TempJob);
// ... 在作业中使用
data.Dispose(); // 需要手动清理

// ✅ 或者使用 using 语句
using var data = new NativeArray<int>(1000, Allocator.TempJob);
// 自动释放
```

---

## 多人游戏 (Multiplayer)

### 使用 Netcode for GameObjects (官方)

```csharp
// ✅ Unity 的官方 netcode
using Unity.Netcode;

public class Player : NetworkBehaviour {
    private NetworkVariable<int> health = new NetworkVariable<int>(100);

    [ServerRpc]
    public void TakeDamageServerRpc(int damage) {
        health.Value -= damage;
    }
}
```

**取代:** UNet (已弃用), MLAPI (更名为 Netcode for GameObjects)。

---

## 测试 (Testing)

### 使用 Unity Test Framework (基于 NUnit)

```csharp
// ✅ 播放模式测试 (Play Mode Test)
[UnityTest]
public IEnumerator Player_TakesDamage_HealthDecreases() {
    var player = new GameObject().AddComponent<Player>();
    player.Health = 100;

    player.TakeDamage(25);
    yield return null; // 等待一帧

    Assert.AreEqual(75, player.Health);
}
```

---

## 调试 (Debugging)

### 使用日志最佳实践

```csharp
// ✅ 结构化日志 (Unity 6+)
using UnityEngine;

Debug.Log($"Player {playerName} scored {score} points");

// ✅ 用于调试代码的条件编译
#if UNITY_EDITOR || DEVELOPMENT_BUILD
    Debug.DrawRay(transform.position, direction, Color.red);
#endif
```

---

## 总结: Unity 6 技术栈

| 功能 | 请使用 (2026) | 避免使用 (传统) |
|---------|------------------|----------------------|
| **输入** | Input System 包 | `Input` 类 |
| **UI** | UI Toolkit | UGUI (Canvas) |
| **ECS** | ISystem + IJobEntity | ComponentSystem |
| **渲染** | URP + RenderGraph | Built-in (内置) 管线 |
| **资产** | Addressables | Resources |
| **作业** | Burst + IJobParallelFor | 协程处理繁重工作 |
| **多人** | Netcode for GameObjects | UNet |

---

**来源:**
- https://docs.unity3d.com/6000.0/Documentation/Manual/BestPracticeGuides.html
- https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/index.html
- https://docs.unity3d.com/Packages/com.unity.inputsystem@1.11/manual/index.html
