# 虚幻引擎 5.7 - 输入 (Input)

**最后验证日期:** 2026-02-13

## 核心系统：增强输入 (Enhanced Input)

在 UE 5.1+ 中，**增强输入 (Enhanced Input)** 是默认且唯一的受支持方法。**传统的输入绑定 (Action/Axis mappings) 已被弃用。**

### 核心组件
1. **Input Action (输入操作 - UInputAction):** 概念性的操作（例如，“Jump/跳跃”, “Move/移动”）。它不知道它绑定到了什么按键。
2. **Input Mapping Context (输入映射上下文 - UInputMappingContext):** 将物理按键（例如，W/A/S/D，手柄摇杆）映射到输入操作的集合。
3. **Modifiers (修饰符):** 改变输入值（例如，死区(Deadzone)，取反(Negate)，调整大小(Swizzle)）。
4. **Triggers (触发器):** 决定操作何时触发（例如，按下(Pressed)，按住(Hold)，连按(Chorded Action)）。

## 现代工作流 (5.7)

### 1. 设置 C++ 头文件
需要 `EnhancedInput` 模块（在 `Build.cs` 中添加）。

```cpp
// MyCharacter.h
#pragma once
#include "CoreMinimal.h"
#include "GameFramework/Character.h"
#include "InputActionValue.h" // 增强输入所需
#include "MyCharacter.generated.h"

class UInputAction;
class UInputMappingContext;

UCLASS()
class AMyCharacter : public ACharacter
{
    GENERATED_BODY()

protected:
    // 在蓝图中分配这些资源
    UPROPERTY(EditDefaultsOnly, Category = "Input")
    UInputMappingContext* DefaultMappingContext;

    UPROPERTY(EditDefaultsOnly, Category = "Input")
    UInputAction* MoveAction;

    UPROPERTY(EditDefaultsOnly, Category = "Input")
    UInputAction* JumpAction;

    // 回调函数
    void Move(const FInputActionValue& Value);
    virtual void SetupPlayerInputComponent(class UInputComponent* PlayerInputComponent) override;
    virtual void BeginPlay() override;
};
```

### 2. 添加映射上下文 (BeginPlay)
在使用输入之前，必须将上下文添加到本地玩家的子系统中。

```cpp
// MyCharacter.cpp
#include "EnhancedInputSubsystems.h"
#include "EnhancedInputComponent.h"

void AMyCharacter::BeginPlay()
{
    Super::BeginPlay();

    // 添加输入映射上下文
    if (APlayerController* PlayerController = Cast<APlayerController>(Controller))
    {
        if (UEnhancedInputLocalPlayerSubsystem* Subsystem = ULocalPlayer::GetSubsystem<UEnhancedInputLocalPlayerSubsystem>(PlayerController->GetLocalPlayer()))
        {
            Subsystem->AddMappingContext(DefaultMappingContext, 0); // 0 是优先级
        }
    }
}
```

### 3. 绑定操作 (SetupPlayerInputComponent)
不要使用 `BindAction`/`BindAxis`，使用 `EnhancedInputComponent` 的方法。

```cpp
void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent)
{
    Super::SetupPlayerInputComponent(PlayerInputComponent);

    // 转换为 EnhancedInputComponent
    if (UEnhancedInputComponent* EnhancedInputComponent = CastChecked<UEnhancedInputComponent>(PlayerInputComponent))
    {
        // 绑定移动 (连续的，Triggered)
        EnhancedInputComponent->BindAction(MoveAction, ETriggerEvent::Triggered, this, &AMyCharacter::Move);

        // 绑定跳跃 (单次按下，Started)
        EnhancedInputComponent->BindAction(JumpAction, ETriggerEvent::Started, this, &ACharacter::Jump);
        EnhancedInputComponent->BindAction(JumpAction, ETriggerEvent::Completed, this, &ACharacter::StopJumping);
    }
}
```

### 4. 处理输入值
操作(Actions)可以返回 `bool`、`float`、`FVector2D` 或 `FVector`。

```cpp
void AMyCharacter::Move(const FInputActionValue& Value)
{
    // 输入是一个 Vector2D (例如，WASD 移动)
    FVector2D MovementVector = Value.Get<FVector2D>();

    if (Controller != nullptr)
    {
        // 找出向前的方向
        const FRotator Rotation = Controller->GetControlRotation();
        const FRotator YawRotation(0, Rotation.Yaw, 0);

        // 获取向前向量
        const FVector ForwardDirection = FRotationMatrix(YawRotation).GetUnitAxis(EAxis::X);
        // 获取向右向量
        const FVector RightDirection = FRotationMatrix(YawRotation).GetUnitAxis(EAxis::Y);

        // 增加移动输入
        AddMovementInput(ForwardDirection, MovementVector.Y);
        AddMovementInput(RightDirection, MovementVector.X);
    }
}
```

## 最佳实践
- **切换上下文:** 动态地添加/移除映射上下文（例如，当进入车辆时，移除 `步行_上下文`，添加 `驾驶_上下文`）。
- **优先级:** 赋予更具体的上下文更高的优先级，以覆盖基础控制。
- **触发器(Triggers):** 使用引擎内置的触发器（Hold, Tap, Pulse），而不是用 C++ 编写自定义的计时器逻辑。
