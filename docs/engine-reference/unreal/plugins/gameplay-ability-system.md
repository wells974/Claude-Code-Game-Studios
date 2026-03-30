# 游戏能力系统 (Gameplay Ability System - GAS)

**最后验证日期:** 2026-02-13

## 概述
GAS 是虚幻引擎内置的一个高度可扩展的框架，用于构建属性、能力和交互系统。它被广泛应用于具有复杂角色状态的 RPG、MOBA 和动作游戏中。

**关键优势:**
- 原生支持多人游戏（自动处理预测、复制和回滚）。
- 高度模块化（能力是独立于角色的单独类）。
- 数据驱动（很容易在不改变代码的情况下平衡属性）。

## 核心组件

### 1. `UAbilitySystemComponent` (ASC)
- 桥梁。所有需要使用能力或拥有属性的 Actor 都必须拥有此组件。

### 2. `UGameplayAbility` (能力)
- 定义了一个特定的动作（例如，“火球术”，“冲刺”，“治疗”）。
- 处理冷却时间、资源消耗（法力值/体力值）和逻辑。
- 可以在 C++ 或蓝图中编写。

### 3. `UAttributeSet` (属性集)
- 保存数值数据（例如，Health/生命值，MaxHealth/最大生命值，Mana/法力值，Damage/伤害值）。
- 处理属性更改前后的逻辑（例如，将生命值限制在 0 和最大生命值之间）。

### 4. `UGameplayEffect` (游戏效果 - GE)
- 改变属性的数据驱动资源。
- **Instant (瞬时):** 立即改变属性（例如，受到 10 点伤害）。
- **Duration (持续):** 改变属性一段时间（例如，速度提升 5 秒）。
- **Infinite (无限):** 永久应用直到被移除（例如，装备带有护甲加成的物品）。

### 5. `FGameplayTag` (游戏标签)
- 层次化的名称（例如，`Status.Stunned`，`Event.Movement.Jump`）。
- GAS 大量使用标签。如果玩家拥有 `Status.Stunned` 标签，他们可能无法激活带有 `Block.Status.Stunned` 标签的能力。

## C++ 设置示例

### 1. 将其添加到你的 Character (角色) 类
```cpp
// MyCharacter.h
#include "AbilitySystemInterface.h"

UCLASS()
class AMyCharacter : public ACharacter, public IAbilitySystemInterface
{
    GENERATED_BODY()

public:
    AMyCharacter();

    // 必须实现此接口
    virtual UAbilitySystemComponent* GetAbilitySystemComponent() const override;

protected:
    UPROPERTY(VisibleAnywhere, BlueprintReadOnly, Category = "Abilities")
    class UAbilitySystemComponent* AbilitySystemComponent;

    UPROPERTY()
    class UMyAttributeSet* AttributeSet;
};
```

### 2. 定义属性集 (Attribute Set)
```cpp
// MyAttributeSet.h
#include "AttributeSet.h"
#include "AbilitySystemComponent.h"

// 辅助宏，用于生成 Getter 和 Setter
#define ATTRIBUTE_ACCESSORS(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_PROPERTY_GETTER(ClassName, PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_GETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_SETTER(PropertyName) \
    GAMEPLAYATTRIBUTE_VALUE_INITTER(PropertyName)

UCLASS()
class UMyAttributeSet : public UAttributeSet
{
    GENERATED_BODY()

public:
    UPROPERTY(BlueprintReadOnly, Category = "Attributes")
    FGameplayAttributeData Health;
    ATTRIBUTE_ACCESSORS(UMyAttributeSet, Health)

    // 在属性改变前被调用 (适合用于限制范围，如 clamp)
    virtual void PreAttributeChange(const FGameplayAttribute& Attribute, float& NewValue) override;
};
```

### 3. 授予能力 (Granting an Ability)
```cpp
// MyCharacter.cpp (通常在服务器上完成)
void AMyCharacter::GrantAbility(TSubclassOf<UGameplayAbility> AbilityClass)
{
    if (HasAuthority() && AbilitySystemComponent)
    {
        AbilitySystemComponent->GiveAbility(FGameplayAbilitySpec(AbilityClass, 1, INDEX_NONE, this));
    }
}
```

## 现代工作流 (UE 5.7)

- **避免在 C++ 中硬编码标签:** 始终在编辑器（项目设置）中定义 Gameplay Tags，并在 C++ 中通过 `FGameplayTag::RequestGameplayTag(FName("Your.Tag.Name"))` 或暴露的 UPROPERTY 来请求它们。
- **使用 Gameplay Effect Execution Calculations (执行计算):** 对于超越简单加法/乘法的复杂伤害公式（例如，考虑护甲类型、暴击），创建自定义的 `UGameplayEffectExecutionCalculation` 类。
- **蓝图中的能力:** 通常最好在 C++ 中编写你的核心 `UGameplayAbility` 类，然后在蓝图中扩展它们以进行视觉特效(VFX)、音频和动画通知(Anim Notify)的时间调整。
