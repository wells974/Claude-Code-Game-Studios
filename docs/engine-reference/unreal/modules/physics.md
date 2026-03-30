# 虚幻引擎 5.7 - 物理与碰撞 (Physics & Collision)

**最后验证日期:** 2026-02-13

## 核心系统：Chaos 物理 (Chaos Physics)

在 UE5 中，**Chaos** 已经完全取代了 PhysX，成为默认且唯一的物理引擎。

### 关键组件
1. **碰撞组件 (Collision Components):** `USphereComponent`, `UBoxComponent`, `UCapsuleComponent`
2. **物理材质 (Physical Materials):** 定义摩擦力(friction)、恢复系数(restitution/bounciness)和密度(density)。
3. **碰撞通道 (Collision Channels):** 对象类型（例如，WorldStatic, Pawn）和追踪通道（例如，Visibility, Camera）。
4. **碰撞响应 (Collision Responses):** 忽略(Ignore), 重叠(Overlap), 阻挡(Block)。

## C++ 中的碰撞响应 (Collision Responses)

```cpp
// 1. 创建组件
CollisionComp = CreateDefaultSubobject<USphereComponent>(TEXT("SphereComp"));
CollisionComp->InitSphereRadius(5.0f);

// 2. 设置碰撞配置文件或特定响应
CollisionComp->SetCollisionProfileName(TEXT("Projectile"));
// 或者手动设置：
CollisionComp->SetCollisionEnabled(ECollisionEnabled::QueryOnly);
CollisionComp->SetCollisionObjectType(ECC_WorldDynamic);
CollisionComp->SetCollisionResponseToAllChannels(ECR_Ignore);
CollisionComp->SetCollisionResponseToChannel(ECC_Pawn, ECR_Overlap);

// 3. 绑定委托 (Delegates)
CollisionComp->OnComponentBeginOverlap.AddDynamic(this, &AMyProjectile::OnOverlapBegin);
CollisionComp->OnComponentHit.AddDynamic(this, &AMyProjectile::OnHit);
```

## 射线投射 / 追踪 (Raycasting / Tracing)

### 1. 线追踪 (Line Trace)
```cpp
FHitResult HitResult;
FVector Start = GetActorLocation();
FVector End = Start + (GetActorForwardVector() * 1000.f);

FCollisionQueryParams QueryParams;
QueryParams.AddIgnoredActor(this); // 忽略自身
QueryParams.bTraceComplex = true;  // 追踪复杂的碰撞（针对多边形）

bool bHit = GetWorld()->LineTraceSingleByChannel(
    HitResult,
    Start,
    End,
    ECC_Visibility, // 追踪通道
    QueryParams
);

if (bHit)
{
    AActor* HitActor = HitResult.GetActor();
    DrawDebugLine(GetWorld(), Start, HitResult.ImpactPoint, FColor::Green, false, 2.0f);
}
```

### 2. 形状追踪 (Shape Trace - 扫掠 / Sweeps)
用于投射有体积的东西（例如，近战攻击，厚的激光）。
```cpp
// 使用 SphereTraceSingleByChannel (球体追踪) 代替 LineTrace
```

## UE 5 现代物理特性 (5.7)

### 1. 异步物理 (Async Physics)
- 物理现在可以在与游戏线程(Game Thread)分离的独立固定时间步(fixed-timestep)线程上运行。
- 提供更具确定性的物理行为，这对于载具和基于物理的平台游戏至关重要。
- 必须在项目设置中启用: `Tick Physics Async`。

### 2. 网络物理预测 (Networked Physics Prediction)
- UE 5 的网络预测系统(Network Prediction system)建立在 Chaos 之上，以允许物理对象（像载具）由客户端预测并在服务器上回滚。

### 3. Chaos 破坏 (Chaos Destruction)
- 取代了 Apex Destruction。
- 使用 **Geometry Collections (几何体集合)** 将网格体分解成碎片。
- 在编辑器中使用 **Fracture Mode (破裂模式)** 工具配置它们如何破裂。

## 最佳实践

- **查询 vs 物理 (Query vs Physics):** 
  - `QueryOnly` (仅查询): 用于触发器和射线投射（开销低）。
  - `PhysicsOnly` (仅物理): 仅用于模拟物理（布娃娃，掉落的物体）。
  - `QueryAndPhysics`: 开销最高。仅在物体既需要被追踪又需要模拟物理时使用。
- **复杂的 vs 简单的 (Complex vs Simple):** 
  - 始终为移动的对象使用简单的碰撞体（盒子，胶囊体）。
  - 仅将复杂的碰撞体（每个多边形）用于静态环境网格体。
- **碰撞通道:** 在 `Project Settings > Engine > Collision` 中创建自定义对象通道(Object Channels)和追踪通道(Trace Channels)，而不是重用默认通道（这会导致混乱）。
