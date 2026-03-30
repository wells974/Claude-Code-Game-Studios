# 虚幻引擎 5.7 — 当前最佳实践

**最后验证日期:** 2026-02-13

LLM 的训练数据中可能不存在的现代 UE5 模式。
这些是截至 UE 5.7 可用于生产环境的建议。

---

## 项目设置 (Project Setup)

### 对于新项目使用 UE 5.7
- 最新功能: Megalights, 生产就绪的 Substrate 和 PCG
- 更好的性能和稳定性

### 选择正确的渲染功能
- **Lumen**: 实时全局光照 (推荐用于大多数项目)
- **Nanite**: 用于高多边形网格的虚拟化几何体 (推荐用于细节丰富的环境)
- **Megalights**: 数百万个动态光源 (推荐用于复杂光照)
- **Substrate**: 模块化材质系统 (推荐用于新项目)

---

## C++ 编码 (C++ Coding)

### 使用现代 C++ 功能 (UE5.7 中的 C++20)

```cpp
// ✅ 使用 TObjectPtr<T> (UE5 类型安全指针)
UPROPERTY()
TObjectPtr<UStaticMeshComponent> MeshComp;

// ✅ 结构化绑定 (Structured bindings)
if (auto [bSuccess, Value] = TryGetValue(); bSuccess) {
    // 使用 Value
}

// ✅ 概念和约束 (Concepts and constraints, C++20)
template<typename T>
concept Damageable = requires(T t, float damage) {
    { t.TakeDamage(damage) } -> std::same_as<void>;
};
```

### 使用 UPROPERTY() 进行垃圾回收

```cpp
// ✅ UPROPERTY 确保垃圾回收器(GC)不会删除它
UPROPERTY()
TObjectPtr<AActor> MyActor;

// ❌ 原始指针可能会变成悬空指针(dangling pointer)
AActor* MyActor; // 危险！可能会被垃圾回收
```

### 使用 UFUNCTION() 暴露给蓝图

```cpp
// ✅ 可在蓝图中调用
UFUNCTION(BlueprintCallable, Category="Combat")
void TakeDamage(float Damage);

// ✅ 可在蓝图中实现 (作为事件)
UFUNCTION(BlueprintImplementableEvent, Category="Combat")
void OnDeath();
```

---

## 蓝图最佳实践 (Blueprint Best Practices)

### C++ vs 蓝图 的使用场景

- **C++**: 核心游戏系统，对性能要求高的代码，底层引擎交互
- **蓝图**: 快速原型开发，内容创建，数据驱动的逻辑，设计师工作流

### 蓝图性能提示

```cpp
// ✅ 谨慎使用 Event Tick (事件 Tick，开销大)
// 优先使用计时器(timers)或事件(events)

// ✅ 使用蓝图原生化 (Blueprint Nativization) (蓝图 → C++)
// Project Settings > Packaging > Blueprint Nativization

// ✅ 缓存频繁访问的组件
// 不要每帧都调用 GetComponent
```

---

## 渲染 (Rendering, UE 5.7)

### 使用 Lumen 进行全局光照

```cpp
// 启用: Project Settings > Engine > Rendering > Dynamic Global Illumination Method = Lumen
// 实时 GI，无需烘焙光照贴图 (推荐)
```

### 使用 Nanite 处理高多边形网格

```cpp
// 在静态网格体上启用: Details > Nanite Settings > Enable Nanite Support
// 自动为数百万个三角形生成 LOD (推荐用于高细节网格)
```

### 使用 Megalights 处理复杂光照 (UE 5.5+)

```cpp
// 启用: Project Settings > Engine > Rendering > Megalights = Enabled
// 以极小的开销支持数百万个动态光源
```

### 使用 Substrate 材质 (5.7 中已生产就绪)

```cpp
// 启用: Project Settings > Engine > Substrate > Enable Substrate
// 模块化、物理精确的材质 (推荐用于新项目)
```

---

## 增强输入系统 (Enhanced Input System)

### 设置 Enhanced Input

```cpp
// 1. 创建 Input Action (输入操作, 例如 IA_Jump)
// 2. 创建 Input Mapping Context (输入映射上下文, 例如 IMC_Default)
// 3. 添加映射: IA_Jump → Space Bar (空格键)

// C++ 设置:
#include "EnhancedInputComponent.h"
#include "EnhancedInputSubsystems.h"

void AMyCharacter::BeginPlay() {
    Super::BeginPlay();

    if (APlayerController* PC = Cast<APlayerController>(GetController())) {
        if (UEnhancedInputLocalPlayerSubsystem* Subsystem =
            ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PC->GetLocalPlayer())) {
            Subsystem->AddMappingContext(DefaultMappingContext, 0);
        }
    }
}

void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) {
    UEnhancedInputComponent* EIC = Cast<UEnhancedInputComponent>(PlayerInputComponent);
    EIC->BindAction(JumpAction, ETriggerEvent::Started, this, &ACharacter::Jump);
    EIC->BindAction(MoveAction, ETriggerEvent::Triggered, this, &AMyCharacter::Move);
}

void AMyCharacter::Move(const FInputActionValue& Value) {
    FVector2D MoveVector = Value.Get<FVector2D>();
    AddMovementInput(GetActorForwardVector(), MoveVector.Y);
    AddMovementInput(GetActorRightVector(), MoveVector.X);
}
```

---

## 游戏能力系统 (Gameplay Ability System - GAS)

### 使用 GAS 处理复杂玩法

```cpp
// ✅ 将 GAS 用于: 能力(Abilities)、增益(buffs)、伤害计算、冷却时间
// 模块化、可扩展、支持多人游戏

// 安装: 启用 "Gameplay Abilities" 插件

// 能力示例:
UCLASS()
class UGA_Fireball : public UGameplayAbility {
    GENERATED_BODY()

public:
    virtual void ActivateAbility(...) override {
        // 能力逻辑
        SpawnFireball();
        CommitAbility(); // 提交消耗/冷却时间
    }
};
```

---

## 世界分区 (World Partition, 用于大世界)

### 对开放世界使用 World Partition

```cpp
// 启用: World Settings > Enable World Partition
// 根据玩家位置自动流式加载世界单元格 (cells)

// 数据层 (Data Layers): 组织内容 (例如, "玩法", "音频", "光照")
// 运行时数据层: 在运行时加载/卸载
```

---

## Niagara (VFX / 视觉特效)

### 使用 Niagara (而不是 Cascade)

```cpp
// 创建: Content Browser > Right Click > FX > Niagara System
// GPU 加速的、基于节点的粒子系统 (推荐)

// 生成粒子:
UNiagaraComponent* NiagaraComp = UNiagaraFunctionLibrary::SpawnSystemAtLocation(
    GetWorld(),
    ExplosionSystem,
    GetActorLocation()
);
```

---

## MetaSounds (音频)

### 使用 MetaSounds 进行程序化音频

```cpp
// 创建: Content Browser > Right Click > Sounds > MetaSound Source
// 基于节点的音频，取代了用于复杂逻辑的 Sound Cue (推荐)

// 播放 MetaSound:
UAudioComponent* AudioComp = UGameplayStatics::SpawnSound2D(
    GetWorld(),
    MetaSoundSource
);
```

---

## 复制 (Replication, 多人游戏)

### 服务器权威模式 (Server-Authoritative Pattern)

```cpp
// ✅ 客户端发送输入，服务器验证并复制(replicate)
UFUNCTION(Server, Reliable)
void Server_Move(FVector Direction);

void AMyCharacter::Server_Move_Implementation(FVector Direction) {
    // 服务器验证并应用移动
    AddMovementInput(Direction);
}

// ✅ 复制重要状态
UPROPERTY(Replicated)
int32 Health;

void AMyCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const {
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    DOREPLIFETIME(AMyCharacter, Health);
}
```

---

## 性能优化 (Performance Optimization)

### 使用对象池 (Object Pooling)

```cpp
// ✅ 重用对象而不是使用 生成(Spawn)/销毁(Destroy)
TArray<AActor*> ProjectilePool;

AActor* GetPooledProjectile() {
    for (AActor* Proj : ProjectilePool) {
        if (!Proj->IsActive()) {
            Proj->SetActive(true);
            return Proj;
        }
    }
    // 池已耗尽，生成新的
    return SpawnNewProjectile();
}
```

### 使用实例化静态网格体 (Instanced Static Meshes)

```cpp
// ✅ 层次化实例化静态网格体组件 (HISM)
// 在一个绘制调用 (draw call) 中渲染数千个相同的网格体
UHierarchicalInstancedStaticMeshComponent* HISM = CreateDefaultSubobject<UHierarchicalInstancedStaticMeshComponent>(TEXT("Trees"));
for (int i = 0; i < 1000; i++) {
    HISM->AddInstance(FTransform(RandomLocation));
}
```

---

## 调试 (Debugging)

### 使用日志 (Logging)

```cpp
// ✅ 结构化日志
UE_LOG(LogTemp, Warning, TEXT("Player health: %d"), Health);

// 自定义日志类别
DECLARE_LOG_CATEGORY_EXTERN(LogMyGame, Log, All);
DEFINE_LOG_CATEGORY(LogMyGame);
UE_LOG(LogMyGame, Error, TEXT("Critical error!"));
```

### 使用可视化日志 (Visual Logger)

```cpp
// ✅ 可视化调试
#include "VisualLogger/VisualLogger.h"

UE_VLOG_SEGMENT(this, LogTemp, Log, StartPos, EndPos, FColor::Red, TEXT("Raycast"));
UE_VLOG_LOCATION(this, LogTemp, Log, TargetLocation, 50.f, FColor::Green, TEXT("Target"));
```

---

## 总结: UE 5.7 推荐技术栈

| 功能 | 请使用 (2026) | 备注 |
|---------|------------------|-------|
| **光照** | Lumen + Megalights | 实时 GI, 数百万光源 |
| **几何体** | Nanite | 高多边形网格, 自动 LOD |
| **材质** | Substrate | 模块化, 物理精确 |
| **输入** | Enhanced Input | 可重新绑定, 模块化 |
| **视觉特效** | Niagara | GPU 加速 |
| **音频** | MetaSounds | 程序化音频 |
| **世界流式传输**| World Partition | 大型开放世界 |
| **玩法** | Gameplay Ability System | 复杂的能力, 增益 |

---

**参考来源:**
- https://docs.unrealengine.com/5.7/en-US/
- https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-7-release-notes
