# 虚幻引擎 5.7 - 渲染与视觉 (Rendering & Visuals)

**最后验证日期:** 2026-02-13

## UE5 核心渲染支柱

在 5.7 中，虚幻引擎默认采用全动态、延迟渲染管线。**不再需要烘焙光照。**

### 1. Lumen (动态全局光照与反射)
- 实时计算光线反弹和反射。
- **最佳实践:** 
  - 墙壁要有厚度（单面墙会导致光线泄漏）。
  - 对内部发光的物体使用自发光材质(Emissive materials)，但如果是作为主要光源，仍然要放置实际的点光源/聚光灯（因为自发光在 Lumen 中的噪点较多）。
  - 在 `PostProcessVolume` 中调整 Lumen 质量设置。

### 2. Nanite (虚拟化几何体)
- 在没有传统 LOD (细节级别) 的情况下渲染具有数百万个多边形的网格体。
- **支持的内容:** 静态网格体、样条网格体、实例化网格体、刚性网格体动画。
- **UE 5.5+ 中新增支持的内容:** 骨骼网格体 (Skeletal Meshes) 现在可以启用 Nanite！
- **最佳实践:** 
  - 导入源高多边形网格体 (ZBrush, 摄影测量数据)，并直接启用 Nanite。
  - 不要为启用了 Nanite 的网格体烘焙法线贴图（直接使用实际几何体）。

### 3. Megalights (巨型光照 - UE 5.5+)
- 允许在场景中放置**数以万计**的投射阴影的动态光源，而性能几乎没有下降。
- 它对光源使用类似 Nanite 的虚拟化系统。
- **启用方法:** `Project Settings > Engine > Rendering > Megalights = Enabled`
- **对工作流的影响:** 关卡设计师不再需要担心每个区域受到太多动态光源重叠的限制。

### 4. Substrate (基础材质 - UE 5.7 中生产就绪)
- 取代了默认的 UE4 材质系统（基础颜色/粗糙度/金属度节点）。
- 允许将不同的表面“薄片(slabs)”（例如，金属上的清漆，织物上的污垢）进行物理上精确的混合。
- **启用方法:** `Project Settings > Engine > Substrate > Enable Substrate`
- *注意: 如果禁用了 Substrate，传统的材质系统仍然完全受支持。*

## 后期处理 (Post Processing)

使用 `PostProcessVolume` (设置为 "Infinite Extent / 无限范围" 以实现全局效果) 来控制：
- **曝光 (Exposure):** 默认情况下，UE5 具有模拟人眼的自动曝光 (Auto Exposure / Eye Adaptation)。为了更容易地调整光照，你可以通过将 Min EV100 和 Max EV100 设置为相同的值来锁定曝光。
- **颜色分级 (Color Grading):** 调整对比度、饱和度、色调。
- **景深 (Depth of Field):** 控制模糊。

## 粒子系统：Niagara

Cascade 已被弃用。只使用 **Niagara**。

```cpp
// 在 C++ 中生成 Niagara 粒子
#include "NiagaraFunctionLibrary.h"
#include "NiagaraComponent.h"

UNiagaraComponent* FXComp = UNiagaraFunctionLibrary::SpawnSystemAtLocation(
    GetWorld(), 
    MyNiagaraSystem, 
    GetActorLocation(), 
    GetActorRotation()
);

if (FXComp)
{
    // 将参数传递给 Niagara (例如，改变颜色或大小)
    FXComp->SetVariableFloat(FName("SpawnRate"), 500.f);
}
```

## 性能优化提示 (5.7)

- 尽量避免使用半透明 (Translucency)（这是延迟渲染管线中开销最大的部分）。
- 使用**渲染资源查看器 (Render Resource Viewer)** 检查纹理内存(VRAM)使用情况。
- **控制台变量:** 
  - `stat fps` (帧率)
  - `stat unit` (查找瓶颈: Game/游戏逻辑, Draw/绘制调用, GPU/图形处理)
  - `stat gpu` (详细的 GPU 耗时分解)
  - `r.ScreenPercentage` (在不改变 UI 分辨率的情况下降低内部渲染分辨率)
