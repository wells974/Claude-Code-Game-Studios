# Cocos Creator 3.8.8 — 物理模块参考

**最后验证日期:** 2026-03-30

## 概述

Cocos Creator 3.8 的物理体系包含：

- 2D Physics
- 3D Physics
- Physics Event
- Raycast / Geometry Cast
- Continuous Collision Detection
- Character Controller

## 基础选择

### 2D 与 3D 分开建模

- 2D 项目使用 2D 刚体、2D Collider、2D Contact Callback；
- 3D 项目使用 3D Collider、Rigidbody、Raycast；
- 不要把 2D / 3D 物理 API 混在同一层抽象里。

### 使用 Group / Mask 管理碰撞矩阵

碰撞过滤要在系统设计阶段明确：

- 玩家
- 敌人
- 场景静态体
- 投射物
- 交互触发器

避免把“谁能碰谁”写死在脚本 if/else 里。

## Character Controller

Character Controller 是 3.8 的重点新增能力，适合“角色控制”而不是“纯物理模拟”。

### 使用条件

- 仅在 **Bullet** 和 **PhysX** 后端可用；
- 支持 Box / Capsule Character Controller；
- 默认不施加重力，需要自己模拟。

### 驱动示例

```ts
import { CharacterController, Vec3 } from 'cc';

const movement = new Vec3(1, 0, 0);
const controller = this.node.getComponent(CharacterController);
controller?.move(movement);
```

### 注意事项

- 不要把 `CharacterController` 与 `RigidBody` 混挂在同一节点；
- 角色控制器之间没有完整的物理交互语义；
- 需要判断站地时，用 `isGrounded`。

## 3D 交互与检测

### 点击 / 触摸 3D 物体使用射线检测

- 从 Camera 生成 ray；
- 调用 `PhysicsSystem.instance.raycast(...)`；
- 在 `raycastResults` 里筛选目标节点。

### 高速运动物体检查 CCD

- 子弹、快速刚体默认要测试是否穿透；
- 正式战斗项目要在性能与准确性之间做权衡。

## 常见陷阱

- 用动态刚体硬写角色移动，再去对抗楼梯 / 坡度 / 卡边问题；
- 忘记后端限制，结果 Character Controller 在错误物理后端下失效；
- 不解绑碰撞或触发监听；
- 3D 点击仍试图复用 UI 节点触摸逻辑。

**来源:**

- https://docs.cocos.com/creator/3.8/manual/en/physics/
- https://docs.cocos.com/creator/3.8/manual/en/physics/character-controller/index.html
- https://docs.cocos.com/creator/3.8/manual/en/engine/event/event-input.html
