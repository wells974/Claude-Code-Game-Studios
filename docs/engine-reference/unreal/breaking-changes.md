# 虚幻引擎 5.7 — 破坏性更改

**最后验证日期:** 2026-02-13

此文档跟踪了从旧版本（如 UE 5.0-5.4，LLM 可能接受过这些数据的训练）到 **UE 5.7** 的重大 API 更改和弃用。

---

## 严重级别 (Critical)

如果 LLM 建议这些，代码将无法编译或会出现严重错误。

### 1. 级联粒子系统 (Cascade Particle Systems) 现已完全移除
- **旧 (≤ 5.3):** `UParticleSystemComponent` 用于粒子效果。
- **新 (5.4+):** 必须使用 `UNiagaraComponent`。级联相关的头文件和类已从核心引擎中移除。
- **LLM 陷阱:** LLM 经常默认使用 `UParticleSystemComponent`，因为它在较早的教程中无处不在。

### 2. 传统输入绑定 (Legacy Input Bindings) 已弃用
- **旧 (≤ 5.0):** `PlayerInputComponent->BindAction()` 和 `BindAxis()`。
- **新 (5.1+):** 增强输入系统 (Enhanced Input System) 是默认的。必须使用 `UEnhancedInputComponent->BindAction()` 和 `UInputAction` 资源。
- **LLM 陷阱:** LLM 仍然会在 C++ 角色设置中写传统的按键绑定。这将在未来的版本中停止工作，并且不推荐用于新项目。

### 3. TSharedPtr 换成了 TObjectPtr 用于 UObjects
- **旧 (≤ 4.27):** 原始指针 (`AActor*`) 或特定情况下的智能指针用于 UPROPERTY()。
- **新 (5.0+):** `TObjectPtr<AActor>` 现在是引擎代码中 UObjects 的标准，以实现更好的类型安全和惰性加载。
- **LLM 陷阱:** LLM 在定义组件时仍然严重依赖原始指针。

---

## 警告级别 (Warning)

代码可能会编译，但在 UE 5.7 中不是最佳实践或使用已弃用的系统。

### 1. 材质节点: 传统材质 vs Substrate (基础材质)
- **旧 (≤ 5.4):** 标准的基础颜色/粗糙度/金属度输出节点。
- **新 (5.5+):** 启用了 Substrate (在 5.7 中可用于生产环境)，材质使用 "Substrate Slab" 和混合节点。
- **LLM 陷阱:** LLM 将假设传统的材质图工作流。如果项目启用了 Substrate，这些说明将是不准确的。

### 2. 世界构建: 世界构成 (World Composition) 换成了 世界分区 (World Partition)
- **旧 (≤ 4.27):** 用于流式传输的传统世界构成或关卡流式传输体积。
- **新 (5.0+):** 世界分区 (World Partition) 是用于大型世界的标准。关卡使用网格和数据层(Data Layers)自动流式传输。
- **LLM 陷阱:** LLM 可能会建议使用 `LoadStreamLevel` 节点，而不是设置数据层。

### 3. 动画: 重定向
- **旧 (≤ 5.0):** 传统的重定向管理器。
- **新 (5.1+):** IK Rig 和 IK Retargeter 资源。
- **LLM 陷阱:** 关于如何在骨骼之间共享动画的说明将完全过时。

---

## 提示级别 (Notice)

新功能或更优的做事方式。

### 1. 光照: Megalights (巨型光照)
- **新 (5.5+):** Megalights 允许在几乎没有性能损失的情况下放置数百万个动态光源（甚至带有阴影）。
- **LLM 陷阱:** LLM 会建议严格限制动态光源数量以提升性能，这在旧版本中是正确的，但在启用 Megalights 时不再适用。

### 2. 几何体: Nanite
- **新 (5.0+):** Nanite 允许使用电影级质量的高多边形网格模型而无需手动 LOD。
- **LLM 陷阱:** LLM 会建议烘焙低多边形 LOD 和使用法线贴图，而 UE5 的最佳实践通常是直接导入高多边形网格并启用 Nanite。

### 3. 音频: MetaSounds
- **新 (5.0+):** 用于程序化音频的 MetaSounds 取代了用于复杂逻辑的 Sound Cues。
- **LLM 陷阱:** LLM 默认会建议创建 Sound Cues 和使用旧的基于节点的音频逻辑，而不是推荐 MetaSounds。
