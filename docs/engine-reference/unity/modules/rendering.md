# Unity 6.3 — 渲染模块参考

**最后验证日期:** 2026-02-13
**知识差距:** LLM 的训练数据基于 Unity 2022 LTS；Unity 6 具有重大的渲染更改

---

## 概述

Unity 6.3 LTS 使用 **可编程渲染管线 (Scriptable Render Pipelines, SRP)** 作为现代渲染架构：
- **URP (通用渲染管线, Universal Render Pipeline)**: 跨平台、对移动端友好（推荐）
- **HDRP (高清渲染管线, High Definition Render Pipeline)**: 高端 PC/主机、照片级真实感
- **内置管线 (Built-in Pipeline)**: 已弃用，新项目应避免使用

---

## 2022 LTS 的主要变化

### RenderGraph API (Unity 6+)
自定义渲染通道现在使用 RenderGraph 而不是 CommandBuffer：

```csharp
// ✅ Unity 6+ (RenderGraph)
public override void RecordRenderGraph(RenderGraph renderGraph, ContextContainer frameData) {
    using var builder = renderGraph.AddRasterRenderPass<PassData>("MyPass", out var passData);
    builder.SetRenderFunc((PassData data, RasterGraphContext ctx) => {
        // 渲染命令
    });
}

// ❌ 旧版 (CommandBuffer - 仍然可用但已弃用)
public override void Execute(ScriptableRenderContext context, ref RenderingData data) { }
```

### GPU Resident Drawer (Unity 6+)
自动批处理，大幅减少绘制调用 (draw call)：

```csharp
// 在 URP Asset 设置中启用:
// Rendering > GPU Resident Drawer = Enabled
// 自动批处理数千个对象，CPU 开销极小
```

---

## URP 快速参考

### 创建 URP Asset
1. `Assets > Create > Rendering > URP Asset (with Universal Renderer)`
2. 分配给 `Project Settings > Graphics > Scriptable Render Pipeline Settings`

### URP 渲染器功能 (Renderer Features)
添加自定义渲染通道：

```csharp
using UnityEngine.Rendering.Universal;

public class OutlineRendererFeature : ScriptableRendererFeature {
    OutlineRenderPass pass;

    public override void Create() {
        pass = new OutlineRenderPass();
    }

    public override void AddRenderPasses(ScriptableRenderer renderer, ref RenderingData data) {
        renderer.EnqueuePass(pass);
    }
}
```

---

## 材质与着色器 (Materials & Shaders)

### Shader Graph (可视化着色器编辑器)
Unity 6 的 Shader Graph 可用于所有类型的着色器生产：

```csharp
// 创建: Assets > Create > Shader Graph > URP > Lit Shader Graph
// 无需代码，基于节点的可视化编辑
```

### HLSL 自定义着色器 (URP)

```hlsl
// URP 光照着色器模板
Shader "Custom/URPLit" {
    Properties {
        _BaseColor ("Base Color", Color) = (1,1,1,1)
    }
    SubShader {
        Tags { "RenderType"="Opaque" "RenderPipeline"="UniversalPipeline" }

        Pass {
            Name "ForwardLit"
            Tags { "LightMode"="UniversalForward" }

            HLSLPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"

            struct Attributes {
                float4 positionOS : POSITION;
            };

            struct Varyings {
                float4 positionCS : SV_POSITION;
            };

            Varyings vert(Attributes input) {
                Varyings output;
                output.positionCS = TransformObjectToHClip(input.positionOS.xyz);
                return output;
            }

            half4 frag(Varyings input) : SV_Target {
                return half4(1, 0, 0, 1); // 红色
            }
            ENDHLSL
        }
    }
}
```

---

## 光照 (Lighting)

### 烘焙光照 (Unity 6 Progressive Lightmapper)

```csharp
// 标记对象为静态: Inspector > Static > Contribute GI
// 烘焙: Window > Rendering > Lighting > Generate Lighting
```

### 实时光源 (URP)

```csharp
// 主光源 (Directional): 由 URP 自动处理
// 附加光源: 受限于 URP Asset 中的 "Additional Lights" 设置

// 在着色器中检查光源数量:
int lightCount = GetAdditionalLightsCount();
```

---

## 后期处理 (Post-Processing)

### 体积系统 (Volume System - Unity 6+)

```csharp
using UnityEngine.Rendering;
using UnityEngine.Rendering.Universal;

// 将 Volume 组件添加到 GameObject
// 添加 Volume Profile 资产
// 配置效果: 泛光 (Bloom)、颜色分级 (Color Grading)、景深 (Depth of Field) 等。

// 脚本访问:
Volume volume = GetComponent<Volume>();
if (volume.profile.TryGet<Bloom>(out var bloom)) {
    bloom.intensity.value = 2.5f;
}
```

---

## 性能优化 (Performance)

### SRP Batcher (自动批处理)

```csharp
// 启用: URP Asset > Advanced > SRP Batcher = Enabled
// 批处理使用相同着色器变体的绘制调用（CPU 开销最小）
```

### GPU 实例化 (GPU Instancing)

```csharp
// 材质: 勾选 "Enable GPU Instancing" 复选框
// 批处理相同的网格（相同的材质 + 网格）

Graphics.RenderMeshInstanced(
    new RenderParams(material),
    mesh,
    0,
    matrices // NativeArray<Matrix4x4>
);
```

### 遮挡剔除 (Occlusion Culling)

```csharp
// Window > Rendering > Occlusion Culling
// 烘焙静态几何体的遮挡数据
```

---

## 常见模式

### 自定义摄像机渲染

```csharp
// 获取 URP 摄像机数据
var cameraData = frameData.Get<UniversalCameraData>();
var camera = cameraData.camera;

// 访问渲染目标
var colorTarget = cameraData.renderer.cameraColorTargetHandle;
```

### 屏幕空间效果 (Screen-Space Effects)

```csharp
// 创建 ScriptableRendererFeature
// 在特定点注入通道: AfterRenderingOpaques, AfterRenderingTransparents 等。
```

---

## 调试 (Debugging)

### 帧调试器 (Frame Debugger)
- `Window > Analysis > Frame Debugger`
- 逐步查看绘制调用，检查状态

### 渲染调试器 (Rendering Debugger - Unity 6+)
- `Window > Analysis > Rendering Debugger`
- 实时查看 URP 设置、过度绘制 (overdraw)、光照

---

## 来源
- https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@17.0/manual/index.html
- https://docs.unity3d.com/6000.0/Documentation/Manual/render-pipelines.html