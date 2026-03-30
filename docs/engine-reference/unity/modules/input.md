# Unity 6.3 — 输入模块参考

**最后验证日期:** 2026-02-13
**知识差距:** 新输入系统 (Input System) 现在是 Unity 6 的默认选项；旧版输入系统 (Legacy Input) 已被弃用。

---

## 概述

Unity 6.3 输入系统：
- **Input System 包 (新)**: 跨平台，事件驱动，支持重绑定。✅ 推荐使用
- **Input Manager (旧)**: `Input.GetKey()` 等。❌ 已弃用

---

## 新 Input System 核心概念

1. **Input Actions 资产 (.inputactions)**: 定义操作（如 "Jump"）并将其映射到按键（如 "Space"）。
2. **Action Maps (操作映射)**: 操作的集合（例如 "Player" 映射, "UI" 映射）。
3. **Player Input 组件**: 处理动作和脚本之间的通信。

---

## 方法 1：使用 PlayerInput 组件 (基于事件)

最简单的入门方法。

1. 创建 Input Actions 资产 (`Create > Input Actions`)。
2. 添加动作（例如 "Move" 为 Vector2，"Jump" 为 Button）。
3. 将 `PlayerInput` 组件添加到你的玩家对象。
4. 在其中分配 Actions 资产。
5. 将 Behavior 设置为 "Invoke Unity Events"。

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerController : MonoBehaviour {
    private Vector2 moveInput;

    // 由 PlayerInput 的 "Move" 动作事件调用
    public void OnMove(InputAction.CallbackContext context) {
        moveInput = context.ReadValue<Vector2>();
    }

    // 由 PlayerInput 的 "Jump" 动作事件调用
    public void OnJump(InputAction.CallbackContext context) {
        if (context.performed) {
            // 执行跳跃
        }
    }

    void Update() {
        // 使用 moveInput 进行移动
        transform.Translate(new Vector3(moveInput.x, 0, moveInput.y) * Time.deltaTime);
    }
}
```

---

## 方法 2：生成 C# 类 (类型安全，无组件)

更适合复杂的项目。

1. 在 Input Actions 资产中，勾选 "Generate C# Class" (生成 C# 类)。
2. 点击 Apply (应用)。它会生成一个名为 `PlayerControls` 的脚本。

```csharp
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerController : MonoBehaviour {
    private PlayerControls controls;
    private Vector2 moveInput;

    void Awake() {
        controls = new PlayerControls();

        // 订阅事件
        controls.Player.Jump.performed += ctx => Jump();
        controls.Player.Jump.canceled += ctx => StopJump();
    }

    void OnEnable() {
        controls.Enable();
    }

    void OnDisable() {
        controls.Disable();
    }

    void Update() {
        // 轮询值
        moveInput = controls.Player.Move.ReadValue<Vector2>();
    }

    void Jump() {
        Debug.Log("Jump pressed!");
    }

    void StopJump() {
        Debug.Log("Jump released!");
    }
}
```

---

## 回调上下文状态 (CallbackContext States)

理解 `context.phase`:
- `started`: 按键刚刚被按下。
- `performed`: 动作已完成（按键完全按下）。
- `canceled`: 按键被释放。

```csharp
public void OnAttack(InputAction.CallbackContext context) {
    if (context.started) {
        // 开始蓄力攻击
    } else if (context.performed) {
        // 发动攻击
    } else if (context.canceled) {
        // 取消攻击
    }
}
```

---

## 直接设备读取 (无需 Actions 资产)

如果需要快速原型开发，你可以直接读取设备（不推荐用于最终的跨平台代码）。

```csharp
using UnityEngine.InputSystem;

void Update() {
    // 键盘
    if (Keyboard.current != null) {
        if (Keyboard.current.spaceKey.wasPressedThisFrame) { /* ... */ }
        if (Keyboard.current.wKey.isPressed) { /* ... */ }
    }

    // 鼠标
    if (Mouse.current != null) {
        if (Mouse.current.leftButton.wasPressedThisFrame) { /* ... */ }
        Vector2 mousePos = Mouse.current.position.ReadValue();
    }

    // 游戏手柄 (Gamepad)
    if (Gamepad.current != null) {
        if (Gamepad.current.buttonSouth.wasPressedThisFrame) { /* ... */ } // A / Cross
        Vector2 leftStick = Gamepad.current.leftStick.ReadValue();
    }
}
```

---

## 动作映射 (Action Maps) 控制

在不同的输入模式之间切换（例如，从在世界中移动切换到浏览菜单）。

```csharp
public void OpenInventory() {
    controls.Player.Disable();
    controls.UI.Enable();
}

public void CloseInventory() {
    controls.UI.Disable();
    controls.Player.Enable();
}
```

---

## 鼠标/光标控制

```csharp
// 锁定光标到屏幕中心（FPS 视角）
Cursor.lockState = CursorLockMode.Locked;

// 解锁并显示光标（菜单界面）
Cursor.lockState = CursorLockMode.None;
Cursor.visible = true;
```

---

## 处理器与交互器 (Processors & Interactions)

可以在 Input Actions 资产的检查器中设置：

- **Processors (处理器)**: 在值发送之前对其进行修改。
  - `Normalize Vector 2`: 确保对角线移动不会比直线移动快。
  - `Deadzone`: 忽略游戏手柄摇杆的微小移动。
  - `Invert Vector 2`: 反转 Y 轴用于飞行模拟等。
- **Interactions (交互器)**: 改变动作何时触发。
  - `Hold`: 必须按住按键 X 秒。
  - `Tap`: 快速按下和释放。
  - `Multi-tap`: 双击等。

---

## 来源
- https://docs.unity3d.com/Packages/com.unity.inputsystem@1.11/manual/index.html
- https://docs.unity3d.com/Packages/com.unity.inputsystem@1.11/manual/Migration.html