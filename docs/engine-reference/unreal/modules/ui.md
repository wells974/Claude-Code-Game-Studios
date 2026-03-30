# 虚幻引擎 5.7 - 用户界面 (UI / UMG)

**最后验证日期:** 2026-02-13

## 核心系统：UMG (Unreal Motion Graphics)

UMG 是基于 Slate（C++ UI 框架）构建的视觉 UI 创作工具。

### 核心组件
1. **UserWidget (用户小部件):** 所有 UMG 屏幕的基类。
2. **Canvas Panel (画布面板):** 允许通过锚点(Anchors)绝对定位子元素（最常用于 HUD）。
3. **Horizontal/Vertical Boxes (水平/垂直框):** 自动将其子元素排成一行或一列。
4. **Grid/Uniform Grid (网格/统一网格):** 将元素排列在行和列中（例如，物品栏）。
5. **Overlay (覆盖层):** 将元素相互堆叠。

## 现代工作流 (5.7)

### 1. Common UI 插件
在现代 UE5 项目中，强烈推荐使用 **Common UI**（甚至对于非跨平台游戏也是如此）。
- 它处理**焦点路由 (Focus Routing)**（游戏手柄导航的痛点）。
- 它管理**层叠 (Layering/Stacking)**（例如，在 HUD 之上打开菜单，自动暂停下面的输入）。
- 使用 `UCommonUserWidget` 和 `UCommonButtonBase` 而不是标准的 UMG 小部件。

### 2. C++ 与蓝图 (UMG) 结合的最佳实践

**规则：** 在 C++ 中编写逻辑，在蓝图中设计布局。

```cpp
// 1. 在 C++ 中创建你的基类
UCLASS()
class UMyInventoryUI : public UUserWidget
{
    GENERATED_BODY()

protected:
    // 2. 将 C++ 变量绑定到蓝图小部件
    // 变量名 MUST 完全匹配蓝图中的组件名！
    UPROPERTY(meta = (BindWidget))
    class UTextBlock* TitleText;

    UPROPERTY(meta = (BindWidget))
    class UButton* CloseButton;

    // 3. 在 NativeConstruct 中设置绑定
    virtual void NativeConstruct() override;
    
    UFUNCTION()
    void OnCloseButtonClicked();
};
```

```cpp
// 在 cpp 文件中
void UMyInventoryUI::NativeConstruct()
{
    Super::NativeConstruct();

    if (CloseButton)
    {
        CloseButton->OnClicked.AddDynamic(this, &UMyInventoryUI::OnCloseButtonClicked);
    }
}

void UMyInventoryUI::OnCloseButtonClicked()
{
    RemoveFromParent();
}
```

### 3. 显示/隐藏 UI 和输入模式

```cpp
// 显示 UI
UMyInventoryUI* InventoryWidget = CreateWidget<UMyInventoryUI>(GetWorld(), InventoryWidgetClass);
if (InventoryWidget)
{
    InventoryWidget->AddToViewport();
    
    // 切换到 UI 模式 (显示鼠标光标)
    APlayerController* PC = GetWorld()->GetFirstPlayerController();
    if (PC)
    {
        FInputModeUIOnly InputMode;
        InputMode.SetWidgetToFocus(InventoryWidget->TakeWidget());
        PC->SetInputMode(InputMode);
        PC->bShowMouseCursor = true;
    }
}
```

## 性能最佳实践

- **避免使用属性绑定 (Property Binding - Tick 函数):** 不要使用蓝图中的“Bind”下拉菜单来绑定文本/进度条。它每帧都会调用(Tick)。
- **使用事件驱动的 UI (Event-Driven UI):** 相反，当基础数据发生变化时，使用事件分发器(Event Dispatchers)或 C++ 委托(Delegates)来更新 UI。
- **失效框 (Invalidation Box):** 将很少改变的复杂 UI 包装在 `Invalidation Box` 中，以防止它们每帧都重新绘制。
- **合并画布 (Collapse Canvas):** 不要嵌套太深的画布面板；使用水平/垂直框来进行布局排列。
