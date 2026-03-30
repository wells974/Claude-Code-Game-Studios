# Common UI 插件 (虚幻引擎 5.7)

**最后验证日期:** 2026-02-13

## 概述
Common UI 是一个随引擎提供的插件，专为具有深度菜单系统和需要健壮跨平台（PC/主机/移动端）输入路由的游戏而设计。

它解决了标准 UMG 中最困难的问题：
1. 正确地路由控制器焦点(Controller Focus)
2. 管理 UI 层的堆栈（例如，在另一个菜单之上打开一个菜单）
3. 显示特定于平台的按钮图标（例如，“按 X 跳跃”中的 X 会根据连接的手柄动态改变）

## 核心组件

### 1. `UCommonUserWidget`
取代了用于复杂 UI 的 `UUserWidget`。
- **优点:** 能够感知自己在激活小部件树(Active Widget Tree)中的位置，可以自行处理停用(deactivation)逻辑。

### 2. `UCommonButtonBase`
取代了标准的 `UButton`。
- **优点:** 不只是“被点击”。它有诸如“被选中(Selected)”、“未被选中(Deselected)”、“被悬停(Hovered)”等状态。
- 它自动处理特定于手柄的焦点状态。

### 3. `UCommonActivatableWidget`
所有可以“被推送(pushed)”到屏幕上的主要菜单屏幕（主菜单、物品栏、暂停菜单）的基类。
- **功能:** 处理输入捕获。当它处于活动状态时，它可以拦截游戏输入或将其传递给它下面的内容。

### 4. `UCommonActivatableWidgetStack`
管理屏幕层级的容器。
- 如果你推送了一个“设置(Settings)”屏幕，堆栈会自动停用它下面的“主菜单(Main Menu)”，确保输入只流向最顶层的激活小部件。

## 现代工作流

### 1. 启用插件
`Edit > Plugins > UI > 启用 "Common UI"`

### 2. C++ 设置示例
```cpp
// 你的基础菜单类
#include "CommonActivatableWidget.h"

UCLASS()
class UMyMainMenu : public UCommonActivatableWidget
{
    GENERATED_BODY()

protected:
    virtual void NativeOnActivated() override;
    virtual void NativeOnDeactivated() override;

    // 获取对 Common UI 按钮的引用
    UPROPERTY(meta = (BindWidget))
    class UCommonButtonBase* StartGameButton;
    
    UFUNCTION()
    void OnStartClicked();
};
```

### 3. 在蓝图中创建按钮样式
你不需要为每个按钮单独设置样式，而是创建一个定义外观（颜色、声音、填充）的 `CommonButtonStyle` 资源。所有 Common Buttons 都会引用这个样式，使得在整个游戏中更新 UI 变得容易。

### 4. 输入路由 (Input Routing)
- 使用 `CommonActivatableWidget` 上的 **GetDesiredInputConfig**。
- 这允许你指定当这个菜单打开时：
  - 鼠标是否可见？
  - 输入是否只去 UI？或者去 UI 和游戏？

## 何时使用它

- **必须使用:** 任何打算在主机上发布，或者在 PC 上完全支持游戏手柄导航的游戏。
- **必须使用:** 具有堆叠菜单的游戏（例如，RPG 游戏中有嵌套的物品栏、制作、设置界面）。
- **可选 (可能有点大材小用):** 只有一个简单的主菜单且主要用鼠标操作的纯 PC 游戏。但即便如此，它也提供了一个很好的框架。
