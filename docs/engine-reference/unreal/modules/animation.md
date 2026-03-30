# 虚幻引擎 5.7 - 动画 (Animation)

**最后验证日期:** 2026-02-13

## 核心系统

1. **动画蓝图 (Animation Blueprints)**
   - 动画逻辑和混合(blending)的基础。
   - 使用 **状态机 (State Machines)** 处理一般运动。
   - 使用 **动画图表 (Anim Graph)** 节点（混合空间(Blend Spaces), 骨骼控制(Skeletal Controls)）。

2. **蒙太奇 (Montages)**
   - 包含部分、通知(notifies)和插槽(slots)的预先设定的动画序列。
   - 非常适合攻击、装弹、受击反应。
   - 可以在 C++ 或蓝图中播放（例如，`PlayAnimMontage`）。

3. **动画通知 (Anim Notifies) / 通知状态 (Notify States)**
   - 在动画的特定点触发事件（例如，脚步声，生成粒子）。
   - **Notify (通知):** 瞬间事件。
   - **Notify State (通知状态):** 持续的事件（例如，武器碰撞的开启/关闭）。

## UE 5 现代工作流 (5.7)

### 1. 运动变形 (Motion Warping)
动态调整动画以匹配目标（例如，金库跳跃越过不同高度的墙）。
- 在角色上启用 `MotionWarpingComponent`。
- 在动画序列中添加运动变形通知状态。
- 在 C++ / 蓝图中更新变形目标（位置/旋转）。

### 2. Control Rig 2.0
引擎内程序化动画和 IK（反向运动学）。
- 取代了许多旧的动画图表骨骼控制。
- 用于：脚部 IK、动态瞄准、程序化调整。

### 3. 重定向 (Retargeting) (IK Rig / IK Retargeter)
在不同骨架之间共享动画（取代了旧的重定向管理器）。
- 创建 **IK Rig** 来定义骨骼链和解算器。
- 创建 **IK Retargeter** 将动画从源骨架映射到目标骨架。

## 性能最佳实践

- **快速路径 (Fast Path):** 启用动画蓝图的快速路径（避免在动画图表中执行复杂的蓝图逻辑，而是读取变量）。
- **更新速率优化 (Update Rate Optimization - URO):** 减少远处角色的动画更新频率。
- **工作线程 (Worker Threads):** 允许在多线程上进行动画更新。

## C++ 示例: 播放蒙太奇 (Play Montage)

```cpp
// AMyCharacter.cpp
void AMyCharacter::PlayAttackAnimation()
{
    if (AttackMontage && GetMesh() && GetMesh()->GetAnimInstance())
    {
        GetMesh()->GetAnimInstance()->Montage_Play(AttackMontage, 1.f);
    }
}
```
