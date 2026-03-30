# Unity 6.3 — 动画模块参考

**最后验证日期:** 2026-02-13
**知识差距:** Unity 6 的动画改进，时间轴 (Timeline) 增强功能

---

## 概述

Unity 6.3 动画系统：
- **Animator Controller (Mecanim)**: 基于状态机的系统（推荐使用）
- **Timeline (时间轴)**: 电影级序列，过场动画
- **Animation Rigging (动画绑定)**: 程序化运行时动画
- **Legacy Animation (旧版动画)**: 已弃用，避免使用

---

## 相比 2022 LTS 的主要变化

### Animation Rigging 包 (在 Unity 6 中生产就绪)

```csharp
// 安装: Package Manager > Animation Rigging
// 运行时 IK (反向运动学)，瞄准约束，程序化动画
```

### Timeline (时间轴) 改进
- 更好的性能
- 更多轨道类型
- 改进的信号系统

---

## Animator Controller (Mecanim)

### 基本设置

```csharp
// 创建: Assets > Create > Animator Controller
// 添加到 GameObject: Add Component > Animator
// 分配 Controller: Animator > Controller = 你的AnimatorController
```

### 状态过渡 (State Transitions)

```csharp
Animator animator = GetComponent<Animator>();

// ✅ 触发过渡 (Trigger)
animator.SetTrigger("Jump");

// ✅ 布尔参数 (Bool)
animator.SetBool("IsRunning", true);

// ✅ 浮点数参数 (用于混合树 Blend Trees)
animator.SetFloat("Speed", currentSpeed);

// ✅ 整数参数 (Integer)
animator.SetInteger("WeaponType", 2);
```

### 动画层 (Animation Layers)
- **Base Layer (基础层)**: 默认动画（移动）
- **Override Layers (覆盖层)**: 替换基础层（例如，切换武器）
- **Additive Layers (叠加层)**: 添加在基础层之上（例如，呼吸，瞄准偏移）

```csharp
// 设置层权重 (0-1)
animator.SetLayerWeight(1, 0.5f); // 50% 混合
```

---

## 混合树 (Blend Trees)

### 1D 混合树 (速度混合)

```csharp
// 待机 (Speed = 0) → 行走 (Speed = 0.5) → 奔跑 (Speed = 1.0)
animator.SetFloat("Speed", moveSpeed);
```

### 2D 混合树 (方向移动)

```csharp
// X 轴: 平移 (-1 到 1)
// Y 轴: 前进/后退 (-1 到 1)
animator.SetFloat("MoveX", input.x);
animator.SetFloat("MoveY", input.y);
```

---

## 动画事件 (Animation Events)

### 从动画剪辑触发事件

```csharp
// 在 Animation 窗口中添加: 右键点击时间轴 > Add Animation Event (添加动画事件)
// GameObject 上必须有匹配的方法：

public void OnFootstep() {
    // 播放脚步声
    AudioSource.PlayClipAtPoint(footstepClip, transform.position);
}

public void OnAttackHit() {
    // 造成伤害
    DealDamageInFrontOfPlayer();
}
```

---

## 根运动 (Root Motion)

### 通过动画控制角色移动

```csharp
Animator animator = GetComponent<Animator>();
animator.applyRootMotion = true; // 根据动画移动角色

void OnAnimatorMove() {
    // 自定义根运动处理
    transform.position += animator.deltaPosition;
    transform.rotation *= animator.deltaRotation;
}
```

---

## Animation Rigging (Unity 6+)

### IK (反向运动学)

```csharp
// 安装: Package Manager > Animation Rigging
// 添加: Rig Builder 组件 + Rig GameObject

// 双骨骼 IK (Two Bone IK) (手臂/腿部)
// - 添加 Two Bone IK Constraint
// - 分配 Tip (手/脚), Mid (肘/膝), Root (肩/髋)
// - 设置 Target (手/脚应该到达的位置)

// 运行时控制:
TwoBoneIKConstraint ikConstraint = rig.GetComponentInChildren<TwoBoneIKConstraint>();
ikConstraint.data.target = targetTransform;
ikConstraint.weight = 1f; // 0-1 混合权重
```

### 瞄准约束 (Aim Constraint / Look At)

```csharp
// 角色注视目标
MultiAimConstraint aimConstraint = rig.GetComponentInChildren<MultiAimConstraint>();
aimConstraint.data.sourceObjects[0] = new WeightedTransform(targetTransform, 1f);
```

---

## Timeline (用于过场动画)

### Timeline 基本设置

```csharp
// 创建: Assets > Create > Timeline
// 添加到 GameObject: Add Component > Playable Director
// 分配 Timeline: Playable Director > Playable = 你的Timeline
// 从脚本播放:
PlayableDirector director = GetComponent<PlayableDirector>();
director.Play();
```

### Timeline 轨道 (Tracks)
- **Activation Track (激活轨道)**: 启用/禁用 GameObject
- **Animation Track (动画轨道)**: 在 Animator 上播放动画
- **Audio Track (音频轨道)**: 同步音频播放
- **Cinemachine Track (摄像机轨道)**: 摄像机移动
- **Signal Track (信号轨道)**: 在特定时间触发事件

### 信号系统 (事件)

```csharp
// 创建信号资源: Assets > Create > Signals > Signal
// 向 Timeline 轨道添加 Signal Emitter (信号发射器)
// 向 GameObject 添加 Signal Receiver (信号接收器) 组件

public class CutsceneEvents : MonoBehaviour {
    public void OnDialogueStart() {
        // 由信号触发
    }
}
```

---

## 动画播放控制

### 直接播放动画 (不使用状态机)

```csharp
// ✅ CrossFade (平滑过渡)
animator.CrossFade("Attack", 0.2f); // 0.2秒过渡时间

// ✅ Play (瞬间切换)
animator.Play("Idle");

// ❌ 避免使用: 旧版 Animation 组件
Animation anim = GetComponent<Animation>(); // 已弃用
```

---

## 动画曲线 (Animation Curves)

### 自定义属性动画

```csharp
// 在 Animation 窗口中: Add Property > Custom Component > Your Script > Your Float

public class WeaponTrail : MonoBehaviour {
    public float trailIntensity; // 由动画剪辑控制

    void Update() {
        // 强度由动画曲线控制
        trailRenderer.startWidth = trailIntensity;
    }
}
```

---

## 性能优化

### 剔除 (Culling)
- `Animator > Culling Mode`:
  - **Always Animate**: 始终更新（开销大）
  - **Cull Update Transforms**: 当在屏幕外时停止更新骨骼（推荐）
  - **Cull Completely**: 当在屏幕外时完全停止所有动画

### LOD (细节级别)
- 为远处的角色使用更简单的动画
- 为 LOD 网格体减少骨架的骨骼数量

---

## 常见模式

### 检查动画是否完成

```csharp
AnimatorStateInfo stateInfo = animator.GetCurrentAnimatorStateInfo(0);
if (stateInfo.IsName("Attack") && stateInfo.normalizedTime >= 1.0f) {
    // 攻击动画已完成
}
```

### 覆盖动画速度

```csharp
animator.speed = 1.5f; // 150% 速度
```

### 获取当前动画名称

```csharp
AnimatorClipInfo[] clipInfo = animator.GetCurrentAnimatorClipInfo(0);
string currentClip = clipInfo[0].clip.name;
```

---

## 调试

### Animator 窗口
- `Window > Animation > Animator`
- 可视化状态机，查看活动状态

### Animation 窗口
- `Window > Animation > Animation`
- 编辑动画剪辑，添加事件

---

## 来源
- https://docs.unity3d.com/6000.0/Documentation/Manual/AnimationOverview.html
- https://docs.unity3d.com/Packages/com.unity.animation.rigging@1.3/manual/index.html
- https://docs.unity3d.com/Packages/com.unity.timeline@1.8/manual/index.html