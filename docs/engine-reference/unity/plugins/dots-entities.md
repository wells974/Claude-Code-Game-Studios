# Unity 6.3 — DOTS / Entities (ECS)

**最后验证日期:** 2026-02-13
**状态:** 生产就绪 (Entities 1.3+, Unity 6.3 LTS)
**包:** `com.unity.entities` (Package Manager)

---

## 概述

**DOTS (Data-Oriented Technology Stack, 面向数据技术栈)** 是 Unity 的高性能 ECS (Entity Component System, 实体组件系统) 框架。它专为超大规模（数千到数万个实体）的游戏设计。

**何时使用 DOTS:**
- RTS 游戏 (数千个单位)
- 模拟系统 (人群、交通、物理)
- 程序化内容生成
- 对性能要求极高的系统

**何时不要使用 DOTS:**
- 小型游戏（开销不划算）
- 需要频繁更改结构的游戏玩法
- 大量使用 UnityEngine API 的情况（使用 MonoBehaviour 更简单）

**⚠️ 知识差距:** Entities 1.0+ (Unity 6) 是对 0.x 版本的完全重写。
许多关于 Entities 0.x 的教程现在已经过时。

---

## 安装

### 通过 Package Manager 安装

1. `Window > Package Manager`
2. Unity Registry > 搜索 "Entities"
3. 安装:
   - `Entities` (ECS 核心)
   - `Burst` (LLVM 编译器)
   - `Jobs` (自动安装)
   - `Mathematics` (SIMD 数学库)

---

## 核心概念

### 1. **实体 (Entity)**
- 轻量级 ID (整数)
- 没有行为，仅仅是一个标识符

### 2. **组件 (Component)**
- 仅包含数据（没有方法）
- 实现 `IComponentData` 的结构体 (Struct)

### 3. **系统 (System)**
- 操作组件的逻辑
- 实现 `ISystem` 的结构体

### 4. **原型 (Archetype)**
- 组件类型的唯一组合
- 具有相同组件的实体共享相同的原型

---

## 基础 ECS 模式

### 定义组件

```csharp
using Unity.Entities;
using Unity.Mathematics;

// ✅ 组件: 只有数据，没有方法
public struct Position : IComponentData {
    public float3 Value;
}

public struct Velocity : IComponentData {
    public float3 Value;
}
```

---

### 定义系统

```csharp
using Unity.Entities;
using Unity.Burst;

// ✅ 系统: 处理实体的逻辑
[BurstCompile]
public partial struct MovementSystem : ISystem {
    [BurstCompile]
    public void OnUpdate(ref SystemState state) {
        float deltaTime = SystemAPI.Time.DeltaTime;

        // 查询所有同时拥有 Position 和 Velocity 的实体
        foreach (var (transform, velocity) in
            SystemAPI.Query<RefRW<Position>, RefRO<Velocity>>()) {

            transform.ValueRW.Value += velocity.ValueRO.Value * deltaTime;
        }
    }
}
```

---

### 创建实体

```csharp
using Unity.Entities;
using Unity.Mathematics;

public partial class EntitySpawner : SystemBase {
    protected override void OnUpdate() {
        var em = EntityManager;

        // 创建实体
        Entity entity = em.CreateEntity();

        // 添加组件
        em.AddComponentData(entity, new Position { Value = float3.zero });
        em.AddComponentData(entity, new Velocity { Value = new float3(1, 0, 0) });
    }
}
```

---

## 混合 ECS (MonoBehaviour + ECS)

### Baker (将 GameObject 转换为 Entity)

```csharp
using Unity.Entities;
using UnityEngine;

public class PlayerAuthoring : MonoBehaviour {
    public float speed;
}

public class PlayerBaker : Baker<PlayerAuthoring> {
    public override void Bake(PlayerAuthoring authoring) {
        var entity = GetEntity(TransformUsageFlags.Dynamic);

        AddComponent(entity, new Position { Value = authoring.transform.position });
        AddComponent(entity, new Velocity { Value = new float3(authoring.speed, 0, 0) });
    }
}
```

**工作原理:**
1. 在编辑器中将 `PlayerAuthoring` 添加到 GameObject
2. Baker 会在运行时自动将其转换为 Entity
3. 该 Entity 具有 Position + Velocity 组件

---

## 查询 (Queries)

### 查询所有包含特定组件的实体

```csharp
foreach (var (position, velocity) in
    SystemAPI.Query<RefRW<Position>, RefRO<Velocity>>()) {

    position.ValueRW.Value += velocity.ValueRO.Value * deltaTime;
}
```

---

### 连同实体 ID 一起查询

```csharp
foreach (var (position, velocity, entity) in
    SystemAPI.Query<RefRW<Position>, RefRO<Velocity>>().WithEntityAccess()) {

    // 访问实体 ID
    Debug.Log($"实体: {entity}");
}
```

---

### 带过滤器的查询

```csharp
// 仅查询带有 "EnemyTag" 的实体
foreach (var position in
    SystemAPI.Query<RefRW<Position>>().WithAll<EnemyTag>()) {
    // 仅处理敌人
}
```

---

## Jobs (并行执行)

### IJobEntity (并行 Foreach)

```csharp
using Unity.Entities;
using Unity.Burst;

[BurstCompile]
public partial struct MovementJob : IJobEntity {
    public float DeltaTime;

    // Execute 为每个实体并行运行
    void Execute(ref Position position, in Velocity velocity) {
        position.Value += velocity.Value * DeltaTime;
    }
}

[BurstCompile]
public partial struct MovementSystem : ISystem {
    public void OnUpdate(ref SystemState state) {
        var job = new MovementJob {
            DeltaTime = SystemAPI.Time.DeltaTime
        };
        job.ScheduleParallel(); // 并行执行
    }
}
```

---

## Burst Compiler (性能提升)

### 启用 Burst

```csharp
using Unity.Burst;

[BurstCompile] // 比常规 C# 快 10-100 倍
public partial struct MySystem : ISystem {
    [BurstCompile]
    public void OnUpdate(ref SystemState state) {
        // Burst 编译的代码
    }
}
```

**Burst 限制:**
- 不允许托管引用 (managed references)（如类、字符串等）
- 仅支持可直接复制到内存 (blittable) 的类型（结构体、基本类型、Unity.Mathematics 类型）
- 不允许抛出异常

---

## 实体命令缓冲区 (Entity Command Buffers - 处理结构变化)

### 延迟结构变化

```csharp
using Unity.Entities;

public partial struct SpawnSystem : ISystem {
    public void OnUpdate(ref SystemState state) {
        var ecb = new EntityCommandBuffer(Allocator.Temp);

        // 延迟创建实体（不要在迭代期间修改结构）
        foreach (var spawner in SystemAPI.Query<Spawner>()) {
            Entity newEntity = ecb.CreateEntity();
            ecb.AddComponent(newEntity, new Position { Value = spawner.SpawnPos });
        }

        ecb.Playback(state.EntityManager); // 应用更改
        ecb.Dispose();
    }
}
```

---

## 动态缓冲区 (Dynamic Buffers - 类似数组的组件)

### 定义动态缓冲区

```csharp
public struct PathWaypoint : IBufferElementData {
    public float3 Position;
}
```

### 使用动态缓冲区

```csharp
// 向实体添加缓冲区
var buffer = EntityManager.AddBuffer<PathWaypoint>(entity);
buffer.Add(new PathWaypoint { Position = new float3(0, 0, 0) });
buffer.Add(new PathWaypoint { Position = new float3(10, 0, 0) });

// 查询缓冲区
foreach (var buffer in SystemAPI.Query<DynamicBuffer<PathWaypoint>>()) {
    foreach (var waypoint in buffer) {
        Debug.Log(waypoint.Position);
    }
}
```

---

## 标签 (Tags - 零大小组件)

### 定义标签

```csharp
public struct EnemyTag : IComponentData { } // 空组件 = 标签
```

### 使用标签进行过滤

```csharp
// 仅处理带有 EnemyTag 的实体
foreach (var position in
    SystemAPI.Query<RefRW<Position>>().WithAll<EnemyTag>()) {
    // 敌人特定逻辑
}
```

---

## 系统排序 (System Ordering)

### 显式排序

```csharp
[UpdateBefore(typeof(PhysicsSystem))]
public partial struct InputSystem : ISystem { }

[UpdateAfter(typeof(PhysicsSystem))]
public partial struct RenderSystem : ISystem { }
```

---

## 性能模式

### 块迭代 (Chunk Iteration - 最高性能)

```csharp
public void OnUpdate(ref SystemState state) {
    var query = SystemAPI.QueryBuilder().WithAll<Position, Velocity>().Build();

    var chunks = query.ToArchetypeChunkArray(Allocator.Temp);
    var positionType = state.GetComponentTypeHandle<Position>();
    var velocityType = state.GetComponentTypeHandle<Velocity>(true); // 只读

    foreach (var chunk in chunks) {
        var positions = chunk.GetNativeArray(ref positionType);
        var velocities = chunk.GetNativeArray(ref velocityType);

        for (int i = 0; i < chunk.Count; i++) {
            positions[i] = new Position {
                Value = positions[i].Value + velocities[i].Value * deltaTime
            };
        }
    }

    chunks.Dispose();
}
```

---

## 从 MonoBehaviour 迁移

```csharp
// ❌ 旧版: MonoBehaviour (面向对象 OOP)
public class Enemy : MonoBehaviour {
    public float speed;
    void Update() {
        transform.position += Vector3.forward * speed * Time.deltaTime;
    }
}

// ✅ 新版: DOTS (面向数据 ECS)
public struct EnemyData : IComponentData {
    public float Speed;
}

[BurstCompile]
public partial struct EnemyMovementSystem : ISystem {
    public void OnUpdate(ref SystemState state) {
        float dt = SystemAPI.Time.DeltaTime;
        foreach (var (transform, enemy) in
            SystemAPI.Query<RefRW<LocalTransform>, RefRO<EnemyData>>()) {
            transform.ValueRW.Position += new float3(0, 0, enemy.ValueRO.Speed * dt);
        }
    }
}
```

---

## 调试 (Debugging)

### 实体层级窗口 (Entities Hierarchy Window)

`Window > Entities > Hierarchy`

- 显示所有实体及其组件
- 按原型 (archetype)、组件类型过滤

### 实体分析器 (Entities Profiler)

`Window > Analysis > Profiler > Entities`

- 系统执行时间
- 每个原型的内存使用情况

---

## 来源
- https://docs.unity3d.com/Packages/com.unity.entities@1.3/manual/index.html
- https://docs.unity3d.com/Packages/com.unity.burst@1.8/manual/index.html
- https://learn.unity.com/tutorial/entity-component-system