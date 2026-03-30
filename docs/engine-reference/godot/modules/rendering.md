# Godot 渲染 — 快速参考

最后验证日期: 2026-02-12 | 引擎版本: Godot 4.6

## 自 ~4.3 (LLM 知识截止日期) 以来的变化

### 4.6 更改
- **Windows 上的默认渲染后端是 D3D12**（以前是 Vulkan）
- **泛光 (Glow) 在色调映射 (tonemapping) 之前处理**（以前是在之后） — 采用屏幕混合模式
- **AgX 色调映射器**: 新增白点 (white point) 和对比度 (contrast) 控制
- **SSR 全面翻新**: 更好的真实感、视觉稳定性和性能

### 4.5 更改
- **着色器烘焙器 (Shader Baker)**: 预编译着色器以减少启动时间
- **SMAA 1x**: 新的抗锯齿选项（比 FXAA 更清晰，比 TAA 性能开销更低）
- **模板缓冲区 (Stencil buffer) 支持**: 支持选择性的几何遮罩/传送门效果
- **弯曲法线贴图 (Bent normal maps)**: 在法线贴图纹理中编码定向遮蔽
- **高光遮蔽 (Specular occlusion)**: 环境光遮蔽现在能正确地影响反射

### 4.4 更改
- **`RenderingDevice.draw_list_begin`**: 移除了许多参数；添加了可选的 `breadcrumb` 参数
- **着色器纹理类型**: 从 `Texture2D` 更改为 `Texture` 基类
- **粒子 `.restart()`**: 添加了可选的 `keep_seed` 参数

### 4.3 更改（在训练数据中）
- **Compositor 节点**: 使用 `Compositor` + `CompositorEffect` 构建后期处理链

## 当前 API 模式

### 后期处理 (Post-Processing - 4.3+)
```gdscript
# 使用 Compositor 节点 — 而不是手动构建视口着色器链 (viewport shader chains)
# 将 Compositor 作为 WorldEnvironment 或 Camera3D 的子节点添加
# 为每个后期处理步骤创建 CompositorEffect 资源
```

### 抗锯齿选项 (Anti-Aliasing Options - 4.6)
```
Project Settings (项目设置) → Rendering → Anti Aliasing:
- MSAA 2D/3D: 硬件 MSAA（质量好但开销大）
- Screen Space AA (屏幕空间 AA): FXAA（快但模糊）或 SMAA（清晰，开销适中） # SMAA 是 4.5 新增的
- TAA: 临时抗锯齿（质量最佳，但在快速移动时会有重影）
```

### 渲染后端选择 (Rendering Backend Selection - 4.6)
```
Project Settings (项目设置) → Rendering → Renderer:
- Forward+ (默认): 功能齐全，专注于桌面端
- Mobile: 针对移动端/低端设备优化，功能受限
- Compatibility: OpenGL 3.3 / WebGL 2，硬件支持最广泛

Windows 默认后端: D3D12（4.6 之前是 Vulkan）
```

## 常见错误
- 假设 Vulkan 是 Windows 上的默认后端（自 4.6 起是 D3D12）
- 使用手动视口链而不是 Compositor 进行后期处理
- 在着色器 uniform 类型中使用 `Texture2D`（自 4.4 起应使用 `Texture`）
- 对于包含许多着色器变体的项目，没有使用着色器烘焙器 (Shader Baker)