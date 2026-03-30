# Unity 6.3 LTS — 弃用的 API

**最后验证日期:** 2026-02-13

此表用于快速查找弃用的 API 及其替代方案。
格式: **不要使用 X** → **请使用 Y**

---

## 输入 (Input)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `Input.GetKey()` | `Keyboard.current[Key.X].isPressed` | 新 Input System |
| `Input.GetKeyDown()` | `Keyboard.current[Key.X].wasPressedThisFrame` | 新 Input System |
| `Input.GetMouseButton()` | `Mouse.current.leftButton.isPressed` | 新 Input System |
| `Input.GetAxis()` | `InputAction` 回调 | 新 Input System |
| `Input.mousePosition` | `Mouse.current.position.ReadValue()` | 新 Input System |

**迁移:** 安装 `com.unity.inputsystem` 包。

---

## 用户界面 (UI)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `Canvas` (UGUI) | `UIDocument` (UI Toolkit) | UI Toolkit 现在已生产就绪 |
| `Text` 组件 | `TextMeshPro` 或 UI Toolkit `Label` | 更好的渲染，更少的绘制调用 |
| `Image` 组件 | 带有背景的 UI Toolkit `VisualElement` | 更灵活的样式 |

**迁移:** UGUI 仍然可以工作，但建议新项目使用 UI Toolkit。

---

## DOTS/Entities

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `ComponentSystem` | `ISystem` (非托管的) | Entities 1.0+ 完全重写 |
| `JobComponentSystem` | 使用 `IJobEntity` 的 `ISystem` | 兼容 Burst |
| `GameObjectEntity` | 纯 ECS 工作流 | 没有 GameObject 转换 |
| `EntityManager.CreateEntity()` (旧签名) | `EntityManager.CreateEntity(EntityArchetype)` | 显式原型 (archetype) |
| `ComponentDataFromEntity<T>` | `ComponentLookup<T>` | Entities 1.0+ 重命名 |

**迁移:** 参见 Entities 包迁移指南。需要进行重大重构。

---

## 渲染 (Rendering)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `CommandBuffer.DrawMesh()` | RenderGraph API | URP/HDRP 渲染通道 |
| `OnPreRender()` / `OnPostRender()` | `RenderPipelineManager` 回调 | SRP 兼容性 |
| `Camera.SetReplacementShader()` | 自定义渲染通道 | SRP 不支持 |

---

## 物理 (Physics)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `Physics.RaycastAll()` | `Physics.RaycastNonAlloc()` | 避免 GC (垃圾回收) 分配 |
| `Rigidbody.velocity` (直接写入) | `Rigidbody.AddForce()` | 更好的物理稳定性 |

---

## 资产加载 (Asset Loading)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `Resources.Load()` | Addressables | 更好的内存控制，异步加载 |
| 同步资产加载 | `Addressables.LoadAssetAsync()` | 非阻塞 |

---

## 动画 (Animation)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| 旧版 Animation 组件 | Animator Controller | Mecanim 系统 |
| `Animation.Play()` | `Animator.Play()` | 状态机控制 |

---

## 粒子 (Particles)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| 旧版 Particle System | Visual Effect Graph (VFX Graph) | GPU 加速，性能更高 |

---

## 脚本 (Scripting)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `WWW` 类 | `UnityWebRequest` | 现代的异步网络 |
| `Application.LoadLevel()` | `SceneManager.LoadScene()` | 场景管理 |

---

## 特定平台 (Platform-Specific)

### WebGL
| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| WebGL 1.0 | WebGL 2.0 或 WebGPU | Unity 6+ 默认为 WebGPU |

---

## 快速迁移模式

### 输入示例
```csharp
// ❌ 弃用
if (Input.GetKeyDown(KeyCode.Space)) {
    Jump();
}

// ✅ 新 Input System
using UnityEngine.InputSystem;
if (Keyboard.current.spaceKey.wasPressedThisFrame) {
    Jump();
}
```

### 资产加载示例
```csharp
// ❌ 弃用
var prefab = Resources.Load<GameObject>("Enemies/Goblin");

// ✅ Addressables
var handle = Addressables.LoadAssetAsync<GameObject>("Enemies/Goblin");
await handle.Task;
var prefab = handle.Result;
```

### UI 示例
```csharp
// ❌ 弃用 (UGUI)
GetComponent<Text>().text = "Score: 100";

// ✅ TextMeshPro
GetComponent<TextMeshProUGUI>().text = "Score: 100";

// ✅ UI Toolkit
rootVisualElement.Q<Label>("score-label").text = "Score: 100";
```

---

**来源:**
- https://docs.unity3d.com/6000.0/Documentation/Manual/deprecated-features.html
- https://docs.unity3d.com/Packages/com.unity.inputsystem@1.11/manual/Migration.html
