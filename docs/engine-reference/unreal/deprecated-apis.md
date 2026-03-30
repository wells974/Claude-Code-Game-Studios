# 虚幻引擎 5.7 — 弃用的 API

**最后验证日期:** 2026-02-13

此表用于快速查找弃用的 API 及其替代方案。
格式: **不要使用 X** → **请使用 Y**

---

## 输入 (Input)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `InputComponent->BindAction()` | Enhanced Input `BindAction()` | 新输入系统 |
| `InputComponent->BindAxis()` | Enhanced Input `BindAxis()` | 新输入系统 |
| `PlayerController->GetInputAxisValue()` | Enhanced Input Action Values | 新输入系统 |

**迁移方法:** 安装 Enhanced Input 插件，创建 Input Actions (输入操作) 和 Input Mapping Contexts (输入映射上下文)。

---

## 渲染 (Rendering)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| 传统材质节点 | Substrate 材质节点 | Substrate 在 5.7 中已可用于生产环境 |
| 正向渲染 (Forward shading, 默认) | 延迟渲染 (Deferred) + Lumen | Lumen 是 UE5 中的默认选项 |
| 旧的光照工作流 | Lumen 全局光照 | 实时 GI (全局光照) |

---

## 世界构建 (World Building)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| UE4 世界构成 (World Composition) | 世界分区 (World Partition, UE5) | 用于流式传输大型世界 |
| 关卡流式传输体积 (Level Streaming Volumes) | 世界分区数据层 (World Partition Data Layers) | 更好的关卡流式传输 |

---

## 动画 (Animation)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| 旧的动画重定向 | IK Rig + IK Retargeter | UE5 重定向系统 |
| 传统的控制绑定 (Legacy control rig) | Control Rig 2.0 | 生产就绪的绑定系统 |

---

## 玩法 (Gameplay)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `UGameplayStatics::LoadStreamLevel()` | 世界分区流式传输 | 使用数据层 (Data Layers) |
| 硬编码的输入绑定 | Enhanced Input 系统 | 可重新绑定、模块化的输入 |

---

## Niagara (VFX / 视觉特效)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| Cascade 粒子系统 | Niagara | Cascade 已被完全弃用 |

---

## 音频 (Audio)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| 旧的混音器 (Audio mixer) | MetaSounds | 程序化音频系统 |
| Sound Cue (用于复杂逻辑) | MetaSounds | 更强大，基于节点 |

---

## 网络 (Networking)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| `DOREPLIFETIME()` (基础版) | `DOREPLIFETIME_CONDITION()` | 条件复制以优化性能 |

---

## C++ 脚本 (C++ Scripting)

| 弃用 API | 替代方案 | 备注 |
|------------|-------------|-------|
| 用于 UObjects 的 `TSharedPtr<T>` | `TObjectPtr<T>` | UE5 类型安全的指针 |
| 手动 RTTI 检查 | `Cast<T>()` / `IsA<T>()` | 类型安全的转换 |

---

## 快速迁移模式

### 输入示例
```cpp
// ❌ 弃用
void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) {
    PlayerInputComponent->BindAction("Jump", IE_Pressed, this, &ACharacter::Jump);
}

// ✅ Enhanced Input (增强输入)
#include "EnhancedInputComponent.h"

void AMyCharacter::SetupPlayerInputComponent(UInputComponent* PlayerInputComponent) {
    UEnhancedInputComponent* EIC = Cast<UEnhancedInputComponent>(PlayerInputComponent);
    if (EIC) {
        EIC->BindAction(JumpAction, ETriggerEvent::Started, this, &ACharacter::Jump);
    }
}
```

### 材质示例
```cpp
// ❌ 弃用: 传统材质
// 使用标准的材质图 (仍然有效但不推荐)

// ✅ Substrate 材质
// 启用: Project Settings > Engine > Substrate > Enable Substrate
// 在材质编辑器中使用 Substrate 节点
```

### 世界分区示例
```cpp
// ❌ 弃用: 关卡流式传输体积
// 手动加载/卸载关卡

// ✅ 世界分区 (World Partition)
// 启用: World Settings > Enable World Partition
// 使用数据层 (Data Layers) 进行流式传输
```

### 粒子系统示例
```cpp
// ❌ 弃用: Cascade
UParticleSystemComponent* PSC = CreateDefaultSubobject<UParticleSystemComponent>(TEXT("Particles"));

// ✅ Niagara
UNiagaraComponent* NiagaraComp = CreateDefaultSubobject<UNiagaraComponent>(TEXT("Niagara"));
```

### 音频示例
```cpp
// ❌ 弃用: 用于复杂逻辑的 Sound Cue
// 使用 Sound Cue 编辑器节点

// ✅ MetaSounds
// 创建 MetaSound Source 资源，使用基于节点的音频
```

---

## 总结: UE 5.7 技术栈

| 功能 | 请使用 (2026) | 避免使用 (传统) |
|---------|------------------|----------------------|
| **输入** | Enhanced Input | 传统的输入绑定 |
| **材质** | Substrate | 传统的材质系统 |
| **光照** | Lumen + Megalights | 光照贴图 (Lightmaps) + 数量受限的光源 |
| **粒子** | Niagara | Cascade |
| **音频** | MetaSounds | Sound Cue (用于逻辑) |
| **世界流式传输** | 世界分区 (World Partition) | 世界构成 (World Composition) |
| **动画重定向** | IK Rig + Retargeter | 旧的重定向系统 |
| **几何体** | Nanite (高多边形) | 标准的静态网格体 LOD |

---

**参考来源:**
- https://docs.unrealengine.com/5.7/en-US/deprecated-and-removed-features/
- https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-7-release-notes
