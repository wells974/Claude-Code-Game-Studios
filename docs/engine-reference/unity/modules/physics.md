# Unity 6.3 — 物理模块参考

**最后验证日期:** 2026-02-13
**知识差距:** Unity 6 物理改进，求解器更改

---

## 概述

Unity 6.3 使用 **PhysX 5.1**（从 2022 LTS 中的 PhysX 4.x 改进而来）：
- 更好的求解器稳定性
- 性能提升
- 增强的碰撞检测

---

## 2022 LTS 的主要变化

### 默认求解器迭代次数增加
Unity 6 增加了默认求解器迭代次数，以获得更好的稳定性：

```csharp
// 默认从 6 次增加到 8 次迭代
Physics.defaultSolverIterations = 8; // 如果依赖旧行为，请检查
```

### 增强的碰撞检测

```csharp
// ✅ Unity 6: 改进的连续碰撞检测 (CCD)
rigidbody.collisionDetectionMode = CollisionDetectionMode.ContinuousDynamic;
// 更好地处理快速移动的物体
```

---

## 核心物理组件

### 刚体 (Rigidbody)

```csharp
// ✅ 最佳实践: 使用 AddForce，而不是直接写入速度
Rigidbody rb = GetComponent<Rigidbody>();
rb.AddForce(Vector3.forward * 10f, ForceMode.Impulse);

// ❌ 避免: 直接赋值速度（可能导致不稳定）
rb.velocity = new Vector3(0, 10, 0); // 仅在必要时使用
```

### 碰撞体 (Colliders)

```csharp
// 基础碰撞体: Box, Sphere, Capsule（性能消耗最低）
// 网格碰撞体 (Mesh colliders): 性能消耗大，仅用于静态几何体

// ✅ 复合碰撞体（多个基础碰撞体） > 单个网格碰撞体
```

---

## 射线投射 (Raycasting)

### 高效的射线投射 (避免内存分配)

```csharp
// ✅ 无分配的射线投射
if (Physics.Raycast(origin, direction, out RaycastHit hit, maxDistance)) {
    Debug.Log($"命中: {hit.collider.name}");
}

// ✅ 多次命中（无分配）
RaycastHit[] results = new RaycastHit[10];
int hitCount = Physics.RaycastNonAlloc(origin, direction, results, maxDistance);
for (int i = 0; i < hitCount; i++) {
    Debug.Log($"命中 {i}: {results[i].collider.name}");
}

// ❌ 避免: RaycastAll（每次调用都会分配数组）
RaycastHit[] hits = Physics.RaycastAll(origin, direction); // GC 分配！
```

### 使用 LayerMask 进行选择性射线投射

```csharp
// ✅ 使用 LayerMask 过滤碰撞
int layerMask = 1 << LayerMask.NameToLayer("Enemy");
Physics.Raycast(origin, direction, out RaycastHit hit, maxDistance, layerMask);
```

---

## 物理查询 (Physics Queries)

### OverlapSphere (检查附近的物体)

```csharp
// ✅ 无分配版本
Collider[] results = new Collider[10];
int count = Physics.OverlapSphereNonAlloc(center, radius, results);
for (int i = 0; i < count; i++) {
    // 处理 results[i]
}
```

### SphereCast (具有厚度的射线投射)

```csharp
// 对角色控制器很有用
if (Physics.SphereCast(origin, radius, direction, out RaycastHit hit, maxDistance)) {
    // 带有球形射线的命中物体
}
```

---

## 碰撞事件 (Collision Events)

### OnCollisionEnter / Stay / Exit

```csharp
void OnCollisionEnter(Collision collision) {
    // 在碰撞开始时触发
    Debug.Log($"与 {collision.gameObject.name} 碰撞");

    // 访问接触点
    foreach (ContactPoint contact in collision.contacts) {
        Debug.DrawRay(contact.point, contact.normal, Color.red, 2f);
    }
}
```

### OnTriggerEnter / Stay / Exit

```csharp
void OnTriggerEnter(Collider other) {
    // 触发器碰撞体 (Is Trigger = true)
    if (other.CompareTag("Pickup")) {
        Destroy(other.gameObject);
    }
}
```

---

## 角色控制器 (Character Controllers)

### CharacterController 组件

```csharp
CharacterController controller = GetComponent<CharacterController>();

// ✅ 带碰撞检测的移动
Vector3 move = transform.forward * speed * Time.deltaTime;
controller.Move(move);

// 手动施加重力
if (!controller.isGrounded) {
    velocity.y += Physics.gravity.y * Time.deltaTime;
}
controller.Move(velocity * Time.deltaTime);
```

---

## 物理材质 (Physics Materials)

### 摩擦力与弹性 (Friction & Bounciness)

```csharp
// 创建: Assets > Create > Physic Material
// 分配给碰撞体: Collider > Material

// PhysicMaterial 设置:
// - Dynamic Friction (动态摩擦力): 0.6 (滑动摩擦)
// - Static Friction (静态摩擦力): 0.6 (启动摩擦)
// - Bounciness (弹性): 0.0 - 1.0
// - Friction Combine (摩擦力合并方式): Average(平均), Minimum(最小), Maximum(最大), Multiply(相乘)
// - Bounce Combine (弹性合并方式): Average(平均), Minimum(最小), Maximum(最大), Multiply(相乘)
```

---

## 关节 (Joints)

### 固定关节 (Fixed Joint - 连接两个刚体)

```csharp
FixedJoint joint = gameObject.AddComponent<FixedJoint>();
joint.connectedBody = otherRigidbody;
```

### 铰链关节 (Hinge Joint - 门、轮子)

```csharp
HingeJoint hinge = gameObject.AddComponent<HingeJoint>();
hinge.axis = Vector3.up; // 旋转轴
hinge.useLimits = true;
hinge.limits = new JointLimits { min = -90, max = 90 };
```

---

## 性能优化

### 物理层碰撞矩阵 (Physics Layer Collision Matrix)
`Edit > Project Settings > Physics > Layer Collision Matrix`
- 禁用层之间不必要的碰撞检查
- 巨大的性能提升

### 固定时间步长 (Fixed Timestep)
`Edit > Project Settings > Time > Fixed Timestep`
- 默认: 0.02（50 FPS 物理）
- 越低 = 越精确，CPU 成本越高
- 尽可能匹配游戏的目标帧率

### 简化的碰撞几何体
- 优先使用基础碰撞体（box, sphere, capsule）而不是网格碰撞体
- 在构建时而不是运行时烘焙网格碰撞体

---

## 常见模式

### 地面检查 (角色控制器)

```csharp
bool IsGrounded() {
    float rayLength = 0.1f;
    return Physics.Raycast(transform.position, Vector3.down, rayLength);
}
```

### 施加爆炸力

```csharp
void ApplyExplosion(Vector3 explosionPos, float radius, float force) {
    Collider[] colliders = Physics.OverlapSphere(explosionPos, radius);
    foreach (Collider hit in colliders) {
        Rigidbody rb = hit.GetComponent<Rigidbody>();
        if (rb != null) {
            rb.AddExplosionForce(force, explosionPos, radius);
        }
    }
}
```

---

## 调试 (Debugging)

### 物理调试器 (Physics Debugger - Unity 6+)
- `Window > Analysis > Physics Debugger`
- 可视化碰撞体、接触点、查询

### Gizmos

```csharp
void OnDrawGizmos() {
    Gizmos.color = Color.red;
    Gizmos.DrawWireSphere(transform.position, detectionRadius);
}
```

---

## 来源
- https://docs.unity3d.com/6000.0/Documentation/Manual/PhysicsOverview.html
- https://docs.unity3d.com/ScriptReference/Physics.html