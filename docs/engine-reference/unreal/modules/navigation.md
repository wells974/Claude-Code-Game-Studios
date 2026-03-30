# 虚幻引擎 5.7 - 导航与 AI (Navigation & AI)

**最后验证日期:** 2026-02-13

## 核心系统

1. **导航网格体 (NavMesh)**
   - **NavMesh Bounds Volume (导航网格体边界体积):** 定义生成导航网格体的区域。
   - **动态导航网格体 (Dynamic NavMesh):** 在运行时更新（例如，用于移动平台或程序化关卡）。

2. **行为树 (Behavior Trees) & 黑板 (Blackboards)**
   - **行为树:** 用于决策的层次化状态机。
   - **黑板:** 存储行为树使用的数据（键/值对，例如“TargetActor”, “IsInvestigating”）。

3. **环境查询系统 (Environment Query System - EQS)**
   - 用于向环境提出问题（例如，“给我一个靠近玩家但在掩体后面的位置”）。

4. **AI 感知 (AI Perception)**
   - 视觉(Sight)、听觉(Hearing)、伤害(Damage)感知，取代了旧的 PawnSensing 组件。

## 现代工作流 (5.7)

### 1. 世界分区与导航 (World Partition & Navigation)
- 在大型开放世界中，导航数据作为 World Partition 的一部分被**流式传输**。
- 不要在巨大的世界上构建一个单一的静态导航网格体。使用数据区块 (Data Chunks)。

### 2. 质量规避 (Mass Avoidance / Detour)
- 使用 `CrowdManager` 处理密集的 AI 代理，以防止它们相互卡住。

### 3. StateTree (状态树 - UE5 新功能)
- StateTree 是比行为树更新、更通用的状态机系统。
- 虽然行为树仍然完全受支持且更常用于 AI，但 StateTree 在复杂的状态管理和动画逻辑中越来越受欢迎。
- *提示：除非项目特别要求使用 StateTree，否则默认使用行为树进行 AI 开发，因为它的教程生态系统更成熟。*

## C++ 示例：AI 感知设置

```cpp
// AMyAIController.cpp
#include "Perception/AIPerceptionComponent.h"
#include "Perception/AISenseConfig_Sight.h"

AMyAIController::AMyAIController()
{
    // 创建感知组件
    PerceptionComponent = CreateDefaultSubobject<UAIPerceptionComponent>(TEXT("PerceptionComponent"));

    // 配置视觉
    SightConfig = CreateDefaultSubobject<UAISenseConfig_Sight>(TEXT("Sight Config"));
    SightConfig->SightRadius = 2000.f;
    SightConfig->LoseSightRadius = 2500.f;
    SightConfig->PeripheralVisionAngleDegrees = 90.f;
    SightConfig->DetectionByAffiliation.bDetectEnemies = true;
    SightConfig->DetectionByAffiliation.bDetectNeutrals = true;
    SightConfig->DetectionByAffiliation.bDetectFriendlies = true;

    PerceptionComponent->ConfigureSense(*SightConfig);
    PerceptionComponent->SetDominantSense(SightConfig->GetSenseImplementation());

    // 绑定更新事件
    PerceptionComponent->OnTargetPerceptionUpdated.AddDynamic(this, &AMyAIController::OnTargetDetected);
}

void AMyAIController::OnTargetDetected(AActor* Actor, FAIStimulus const Stimulus)
{
    if (Stimulus.WasSuccessfullySensed())
    {
        // 发现目标！更新黑板。
        if (UBlackboardComponent* BB = GetBlackboardComponent())
        {
            BB->SetValueAsObject("TargetActor", Actor);
        }
    }
}
```

## 最佳实践

- **黑板键(Blackboard Keys):** 始终在 C++ 中将黑板键名称缓存为 `const FName`，避免在更新值时使用硬编码的字符串。
- **EQS 性能:** 将 EQS 查询设置为在多个帧上运行（时间切片），以避免由于复杂的空间计算导致帧率下降。
- **避免使用 Tick:** AI 逻辑应该由事件（感知、计时器）或行为树服务(Services)驱动，而不是通过每帧的 `Tick()`。
