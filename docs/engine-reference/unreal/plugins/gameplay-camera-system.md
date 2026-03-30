# 玩法摄像机系统 (Gameplay Camera System)

**最后验证日期:** 2026-02-13

## 概述
在 UE 5.5 中引入并在此后不断改进，**Gameplay Camera System (玩法摄像机系统)** 是用于创建动态、行为驱动型摄像机的现代方式。

它旨在取代传统的 `PlayerCameraManager` 和旧有的组件驱动方法。

## 核心概念

### 1. 摄像机模式 (Camera Modes)
定义摄像机在特定情况下的行为（例如，“探索”、“战斗”、“瞄准”）。
- 你不再需要编写复杂的 C++ 逻辑来在跟随摄像机和越肩摄像机之间进行插值(interpolate)。
- 你可以创建单独的摄像机模式资源并在它们之间混合(blend)。

### 2. 摄像机节点图 (Camera Node Graph)
摄像机模式使用类似蓝图或 Niagara 的基于节点的图表来构建。
- **驱动器 (Drivers):** 控制摄像机应该看什么（例如，跟随角色）。
- **修饰器 (Modifiers):** 调整结果（例如，添加屏幕抖动，根据速度调整 FOV）。
- **混合器 (Blenders):** 组合多个摄像机模式（例如，当按下瞄准键时，平滑过渡到“瞄准”模式）。

### 3. 摄像机组件 (Camera Component)
- 新系统使用 `UGameplayCameraComponent`，而不是标准的 `UCameraComponent`。
- 它管理当前处于活动状态的摄像机模式和混合状态。

## 现代工作流 (UE 5.7)

### 1. 启用插件
必须启用 `Gameplay Camera` 插件。

### 2. 创建摄像机模式
1. 在内容浏览器(Content Browser)中，创建一个新的 **Camera Mode (摄像机模式)** 资源。
2. 打开它并使用节点图来定义其行为：
   - 添加一个 **Follow (跟随)** 节点以跟踪目标。
   - 添加一个 **Boom (摇臂)** 节点以保持距离并处理碰撞。
   - 添加一个 **Look At (注视)** 节点（可选）以将摄像机聚焦在特定对象上。

### 3. C++ 示例：切换模式
```cpp
// AMyCharacter.cpp
#include "GameplayCameraComponent.h"

void AMyCharacter::BeginAiming()
{
    if (GameplayCameraComponent)
    {
        // Pushing 模式会将其添加到堆栈中。
        // 系统会自动处理从当前模式到新模式的混合。
        GameplayCameraComponent->PushCameraMode(AimingCameraModeClass);
    }
}

void AMyCharacter::EndAiming()
{
    if (GameplayCameraComponent)
    {
        // 移除模式，退回到之前的模式
        GameplayCameraComponent->PopCameraMode(AimingCameraModeClass);
    }
}
```

## 何时使用它

- **应该使用:** 适用于大多数具有复杂摄像机需求（例如，探索、战斗、锁定、过场动画混合）的新 3D 游戏（第三人称、自上而下）。
- **可能不需要:** 适用于不需要摄像机逻辑的简单 2D 游戏或纯第一人称游戏（简单的附加摄像机可能就足够了）。
- **旧项目:** 如果一个项目已经严重依赖 `PlayerCameraManager`，请权衡迁移成本。对于新系统，强烈建议使用它。
