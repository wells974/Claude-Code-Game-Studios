# Unity 6.3 — Cinemachine

**最后验证日期:** 2026-02-13
**状态:** 生产就绪
**包:** `com.unity.cinemachine` v3.0+ (Package Manager)

---

## 概述

**Cinemachine** 是 Unity 的虚拟摄像机系统，能够实现专业的、动态的摄像机行为，而无需手动编写脚本。它是 Unity 摄像机工作的行业标准。

**何时使用 Cinemachine:**
- 第三人称跟随摄像机
- 过场动画和电影级镜头
- 摄像机混合与过渡
- 动态摄像机取景
- 屏幕震动和摄像机特效

**⚠️ 知识差距:** Cinemachine 3.0 (Unity 6) 是对 2.x 版本的重大重写。
许多 API 名称和组件发生了变化。

---

## 安装

### 通过 Package Manager 安装

1. `Window > Package Manager`
2. Unity Registry > 搜索 "Cinemachine"
3. 安装 `Cinemachine` (版本 3.0+)

---

## 核心概念

### 1. **虚拟摄像机 (Virtual Cameras)**
- 定义摄像机行为（位置、旋转、镜头）
- 可以存在多个虚拟摄像机；同一时间只有一个是“活动的 (live)”

### 2. **Cinemachine Brain**
- 附加在主摄像机 (Main Camera) 上的组件
- 在虚拟摄像机之间进行混合
- 将虚拟摄像机的设置应用到 Unity 摄像机

### 3. **优先级 (Priorities)**
- 虚拟摄像机具有优先级值
- 优先级最高的摄像机为活动摄像机
- 当优先级改变时平滑混合

---

## 基础设置

### 1. 将 Cinemachine Brain 添加到主摄像机

```csharp
// 创建第一个虚拟摄像机时自动添加
// 或手动添加: Add Component > Cinemachine Brain
```

### 2. 创建虚拟摄像机

`GameObject > Cinemachine > Cinemachine Camera`

这会创建一个具有默认设置的 **CinemachineCamera** 游戏对象。

---

## 虚拟摄像机组件

### CinemachineCamera (Unity 6 / Cinemachine 3.0+)

```csharp
using Unity.Cinemachine;

public class CameraController : MonoBehaviour {
    public CinemachineCamera virtualCamera;

    void Start() {
        // 设置优先级（数值越高 = 激活状态）
        virtualCamera.Priority = 10;

        // 设置跟随目标
        virtualCamera.Follow = playerTransform;

        // 设置注视目标
        virtualCamera.LookAt = playerTransform;
    }
}
```

---

## 跟随模式 (Body 组件)

### 第三人称跟随 (3rd Person Follow - 轨道跟随)

```csharp
// 在 Inspector 中:
// CinemachineCamera > Body > 3rd Person Follow

// 配置:
// - Shoulder Offset (肩部偏移): (0.5, 0, 0) 用于越肩视角
// - Camera Distance (摄像机距离): 5.0
// - Vertical Damping (垂直阻尼): 0.5 (平滑上下移动)
```

### 构图变换 (Framing Transposer - 平滑跟随)

```csharp
// CinemachineCamera > Body > Position Composer

// 配置:
// - Screen Position (屏幕位置): 居中 (0.5, 0.5)
// - Dead Zone (死区): 如果目标在区域内，摄像机不移动
// - Damping (阻尼): 平滑跟随
```

### 硬锁定 (Hard Lock - 精确跟随)

```csharp
// CinemachineCamera > Body > Hard Lock to Target
// 摄像机完全匹配目标位置（没有偏移或阻尼）
```

---

## 瞄准模式 (Aim 组件)

### 构图器 (Composer - 框选目标)

```csharp
// CinemachineCamera > Aim > Composer

// 配置:
// - Tracked Object Offset (跟踪对象偏移): 瞄准目标的头部而不是脚部
// - Screen Position (屏幕位置): 目标在屏幕上出现的位置
// - Dead Zone (死区): 如果目标在区域内则不旋转摄像机
```

### 注视目标 (Look At Target)

```csharp
// CinemachineCamera > Aim > Rotate With Follow Target
// 摄像机旋转匹配目标旋转（例如：第一人称）
```

---

## 摄像机之间的混合 (Blending)

### 基于优先级的混合

```csharp
public CinemachineCamera normalCamera; // 优先级: 10
public CinemachineCamera aimCamera;    // 优先级: 5

void StartAiming() {
    // 将瞄准摄像机设置为更高优先级
    aimCamera.Priority = 15; // 现在处于活动状态
    // Brain 会自动从 normalCamera 混合到 aimCamera
}

void StopAiming() {
    aimCamera.Priority = 5; // 恢复正常
}
```

### 自定义混合时间

```csharp
// 创建自定义混合资产:
// Assets > Create > Cinemachine > Cinemachine Blender Settings

// 在 Cinemachine Brain 中:
// - Custom Blends = 你的资产
// - 为每对摄像机配置混合时间
```

---

## 摄像机震动 (Camera Shake)

### 脉冲源 (Impulse Source - 触发震动)

```csharp
using Unity.Cinemachine;

public class ExplosionShake : MonoBehaviour {
    public CinemachineImpulseSource impulseSource;

    void Explode() {
        // 触发摄像机震动
        impulseSource.GenerateImpulse();
    }
}
```

### 脉冲监听器 (Impulse Listener - 接收震动)

```csharp
// 添加到 CinemachineCamera:
// Add Component > CinemachineImpulseListener

// 脉冲监听器自动接收来自附近脉冲源的震动
```

---

## 自由视角摄像机 (第三人称带鼠标视角)

### Cinemachine Free Look

```csharp
// GameObject > Cinemachine > Cinemachine Free Look

// 创建 3 个绑定 (Top, Middle, Bottom)，基于垂直输入进行混合
// 配置:
// - Orbit Radius (轨道半径): 距目标的距离
// - Height Offset (高度偏移): 每个绑定的摄像机高度
// - X/Y Axis: 鼠标或摇杆输入
```

---

## 状态驱动摄像机 (基于 Animator)

### Cinemachine State-Driven Camera

```csharp
// GameObject > Cinemachine > Cinemachine State-Driven Camera

// 配置:
// - Animated Target: 带有 Animator 的角色
// - Layer: 要跟踪的 Animator 层
// - State: 为每个动画状态（Idle, Run, Jump 等）分配摄像机

// 摄像机会根据动画状态自动切换
```

---

## 轨道摄像机 (用于过场动画)

### Cinemachine Dolly Track

```csharp
// 1. 创建样条线 (Spline): GameObject > Cinemachine > Cinemachine Spline

// 2. 创建轨道摄像机:
//    GameObject > Cinemachine > Cinemachine Camera
//    Body > Spline Dolly
//    分配样条线

// 3. 在样条线上对推车位置进行动画处理 (Timeline 或脚本)
```

---

## 常见模式

### 第三人称跟随摄像机

```csharp
// CinemachineCamera
// - Follow: Player Transform
// - Body: 3rd Person Follow (肩部偏移, 距离: 5)
// - Aim: Composer (将玩家置于中心)
```

---

### 瞄准摄像机 (放大)

```csharp
// 正常摄像机 (优先级 10):
//   - Distance: 5.0

// 瞄准摄像机 (优先级 5):
//   - Distance: 2.0
//   - FOV: 更窄

// 脚本:
void StartAiming() {
    aimCamera.Priority = 15; // 混合到瞄准摄像机
}
```

---

### 过场动画摄像机序列

```csharp
// 使用 Timeline:
// 1. 创建 Timeline (Assets > Create > Timeline)
// 2. 添加 Cinemachine Track
// 3. 将虚拟摄像机作为片段(clips)添加
// 4. Timeline 会在摄像机之间自动混合
```

---

## 从 Cinemachine 2.x (Unity 2021) 迁移

### API 变更 (Unity 6 / Cinemachine 3.0)

```csharp
// ❌ 旧版 (Cinemachine 2.x):
CinemachineVirtualCamera vcam;
vcam.m_Follow = target;

// ✅ 新版 (Cinemachine 3.0+):
CinemachineCamera vcam;
vcam.Follow = target; // 更清晰的 API
```

**主要变更:**
- `CinemachineVirtualCamera` → `CinemachineCamera`
- `m_Follow`, `m_LookAt` → `Follow`, `LookAt` (移除 "m_" 前缀)
- 组件重命名以提高清晰度
- 更好的性能

---

## 性能提示

- 限制活动的虚拟摄像机数量（仅在需要时激活）
- 使用较低优先级的摄像机代替销毁/创建
- 当距离玩家很远时禁用虚拟摄像机

---

## 调试 (Debugging)

### Cinemachine 调试器

```csharp
// Window > Analysis > Cinemachine Debugger
// 显示活动摄像机、混合信息、镜头质量
```

---

## 来源
- https://docs.unity3d.com/Packages/com.unity.cinemachine@3.0/manual/index.html
- https://learn.unity.com/tutorial/cinemachine