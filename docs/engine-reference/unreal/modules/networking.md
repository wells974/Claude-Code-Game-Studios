# 虚幻引擎 5.7 - 网络 (Networking)

**最后验证日期:** 2026-02-13

## 核心系统：客户端-服务器架构 (Client-Server Architecture)

虚幻引擎使用权威服务器 (authoritative server) 模型。
- **服务器 (Server):** 模拟世界，做出决策，并将状态复制(replicate)给客户端。
- **客户端 (Client):** 向服务器发送输入，接收状态，并在本地进行预测。

### 谁拥有什么？(Ownership)
- **GameMode:** 仅存在于服务器上。包含核心游戏规则。
- **GameState:** 存在于服务器和所有客户端上。包含全局状态（例如，剩余时间，团队得分）。
- **PlayerController:** 存在于服务器和它所属的特定客户端上（其他客户端看不到它）。
- **PlayerState:** 存在于服务器和所有客户端上。包含玩家特定的数据（例如，玩家名称，个人得分，Ping值）。
- **Pawn/Character:** 存在于服务器和所有客户端上。

## 现代工作流 (5.7)

### 1. 属性复制 (Property Replication)
当状态在服务器上改变时，它会自动发送到客户端。

```cpp
// 1. 在头文件中用 Replicated 标记属性
UPROPERTY(ReplicatedUsing = OnRep_Health)
float Health;

// 2. 声明 RepNotify 函数 (当值到达客户端时调用)
UFUNCTION()
void OnRep_Health(float OldHealth); // 可选：传入旧值以比较变化

// 3. 在 CPP 文件中包含 Net/UnrealNetwork.h
#include "Net/UnrealNetwork.h"

// 4. 实现 GetLifetimeReplicatedProps
void AMyCharacter::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const
{
    Super::GetLifetimeReplicatedProps(OutLifetimeProps);
    
    // 基本复制
    DOREPLIFETIME(AMyCharacter, Health);
    
    // 现代最佳实践：条件复制 (节省带宽)
    // 仅复制给拥有此 Pawn 的客户端
    DOREPLIFETIME_CONDITION(AMyCharacter, Inventory, COND_OwnerOnly);
}
```

### 2. 远程过程调用 (Remote Procedure Calls - RPCs)
在网络中调用函数。

```cpp
// 在头文件中：

// 客户端请求服务器做某事 (Client -> Server)
UFUNCTION(Server, Reliable, WithValidation)
void Server_EquipWeapon(int32 WeaponId);

// 服务器告诉特定客户端做某事 (Server -> Owning Client)
UFUNCTION(Client, Reliable)
void Client_ShowDamageIndicator(float Amount, FVector Location);

// 服务器告诉所有人做某事 (Server -> All Clients)
// (用于不应基于属性绑定的瞬时事件，如爆炸)
UFUNCTION(NetMulticast, Unreliable)
void Multicast_PlayExplosionEffect(FVector Location);
```

```cpp
// 在 CPP 文件中，实现添加了 _Implementation 后缀的方法：
void AMyCharacter::Server_EquipWeapon_Implementation(int32 WeaponId)
{
    // 这个代码只在服务器上运行
    EquipWeapon(WeaponId);
}

// 可选的验证 (防止作弊)：
bool AMyCharacter::Server_EquipWeapon_Validate(int32 WeaponId)
{
    return WeaponId >= 0 && WeaponId < MaxWeapons;
}
```

### 3. Iris 网络系统 (Iris Network System - UE 5.1+)
Iris 是虚幻引擎新的、更快的复制系统。
- 在 5.7 中它越来越成熟，但传统的复制方式仍然受支持且被广泛使用。
- *如果需要支持海量玩家（例如大逃杀游戏），请考虑启用 Iris。*

## 最佳实践

- **永远不要信任客户端:** 客户端可以被黑客入侵。仅从客户端发送**意图**（“我想开火”），而不是**结果**（“我造成了 50 点伤害”）。
- **优先使用属性复制而不是 RPC:** 属性处理了后期加入(late-joiners)和数据包丢失(packet loss)的问题。如果你用 RPC 触发“开门”事件，10 秒后加入的玩家会看到门是关着的。如果门是复制的属性 `bIsOpen`，引擎会自动同步它。
- **使用可靠/不可靠(Reliable/Unreliable):** 
  - `Reliable`: 必须送达（例如，物品栏变化）。带宽开销大。
  - `Unreliable`: 丢了也没关系（例如，视觉特效触发器，频繁的位置更新）。
- **客户端预测 (Client-Side Prediction):** 不要等待服务器确认才播放动画或音效。在本地播放（预测），如果服务器不同意则进行纠正。
