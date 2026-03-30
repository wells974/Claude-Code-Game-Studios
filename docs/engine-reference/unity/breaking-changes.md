# Unity 6.3 LTS — 破坏性更改

**最后验证日期:** 2026-02-13

本文档跟踪了 Unity 2022 LTS（可能在模型训练数据中）和 Unity 6.3 LTS（当前版本）之间破坏性的 API 更改和行为差异。按风险级别组织。

## 高风险 (HIGH RISK) — 将会破坏现有代码

### Entities/DOTS API 彻底改革
**版本:** Entities 1.0+ (Unity 6.0+)

```csharp
// ❌ 旧 (Unity 6 之前, GameObjectEntity 模式)
public class HealthComponent : ComponentData {
    public float Value;
}

// ✅ 新 (Unity 6+, IComponentData)
public struct HealthComponent : IComponentData {
    public float Value;
}

// ❌ 旧: ComponentSystem
public class DamageSystem : ComponentSystem { }

// ✅ 新: ISystem (非托管的, 兼容 Burst)
public partial struct DamageSystem : ISystem {
    public void OnCreate(ref SystemState state) { }
    public void OnUpdate(ref SystemState state) { }
}
```

**迁移:** 遵循 Unity 的 ECS 迁移指南。需要进行重大的架构更改。

---

### 输入系统 — 旧版 Input 被弃用
**版本:** Unity 6.0+

```csharp
// ❌ 旧: Input 类 (已弃用)
if (Input.GetKeyDown(KeyCode.Space)) { }

// ✅ 新: Input System 包
using UnityEngine.InputSystem;
if (Keyboard.current.spaceKey.wasPressedThisFrame) { }
```

**迁移:** 安装 Input System 包，将所有 `Input.*` 调用替换为新的 API。

---

### URP/HDRP Renderer Feature API 更改
**版本:** Unity 6.0+

```csharp
// ❌ 旧: ScriptableRenderPass.Execute 签名
public override void Execute(ScriptableRenderContext context, ref RenderingData data)

// ✅ 新: 使用 RenderGraph API
public override void RecordRenderGraph(RenderGraph renderGraph, ContextContainer frameData)
```

**迁移:** 更新自定义渲染通道以使用 RenderGraph API。

---

## 中等风险 (MEDIUM RISK) — 行为更改

### Addressables — 资产加载返回值
**版本:** Unity 6.2+

现在，资产加载失败默认会抛出异常，而不是返回 null。
添加适当的异常处理或使用 `TryLoad` 变体。

```csharp
// ❌ 旧: 失败时静默返回 null
var handle = Addressables.LoadAssetAsync<Sprite>("key");
var sprite = handle.Result; // 如果失败则为 null

// ✅ 新: 失败时抛出异常，使用 try/catch 或 TryLoad
try {
    var handle = Addressables.LoadAssetAsync<Sprite>("key");
    var sprite = await handle.Task;
} catch (Exception e) {
    Debug.LogError($"Failed to load: {e}");
}
```

---

### 物理 — 默认解算器迭代次数更改
**版本:** Unity 6.0+

增加了默认解算器迭代次数(solver iterations)以获得更好的稳定性。
如果你依赖旧的行为，请检查 `Physics.defaultSolverIterations`。

---

## 低风险 (LOW RISK) — 弃用（仍可运行）

### UGUI (旧版 UI)
**状态:** 已弃用但受支持
**替代方案:** UI Toolkit

UGUI 仍然可以工作，但建议新项目使用 UI Toolkit。

---

### 旧版粒子系统 (Legacy Particle System)
**状态:** 已弃用
**替代方案:** Visual Effect Graph (VFX Graph)

---

### 旧版动画系统 (Old Animation System)
**状态:** 已弃用
**替代方案:** Animator Controller (Mecanim)

---

## 特定平台的破坏性更改

### WebGL
- **Unity 6.0+**: WebGPU 现在是默认选项（提供 WebGL 2.0 后备方案）
- 更新着色器以兼容 WebGPU

### Android
- **Unity 6.0+**: 最低 API 级别提升至 24 (Android 7.0)

### iOS
- **Unity 6.0+**: 最低部署目标提升至 iOS 13

---

## 迁移检查清单

从 2022 LTS 升级到 Unity 6.3 LTS 时：

- [ ] 审计所有 DOTS/ECS 代码（可能需要完全重写）
- [ ] 将 `Input` 类替换为 Input System 包
- [ ] 将自定义渲染通道更新为 RenderGraph API
- [ ] 为 Addressables 调用添加异常处理
- [ ] 测试物理行为（解算器迭代次数已更改）
- [ ] 考虑将新 UI 从 UGUI 迁移到 UI Toolkit
- [ ] 更新 WebGL 着色器以支持 WebGPU
- [ ] 验证最低平台版本（Android/iOS）

---

**来源:**
- https://docs.unity3d.com/6000.0/Documentation/Manual/upgrade-guides.html
- https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/upgrade-guide.html
