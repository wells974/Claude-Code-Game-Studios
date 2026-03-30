---
paths:
  - "assets/shaders/**"
---

# 着色器代码标准

`assets/shaders/` 中的所有着色器文件必须遵循这些标准，以保持视觉质量、性能和跨平台兼容性。

## 命名约定
- 文件命名：`[类型]_[类别]_[名称].[扩展名]`
  - `spatial_env_water.gdshader` (Godot)
  - `SG_Env_Water` (Unity Shader Graph)
  - `M_Env_Water` (Unreal Material)
- 使用能表明材质用途的描述性名称
- 添加着色器类型前缀：`spatial_`、`canvas_`、`particles_`、`post_`

## 代码质量
- 所有统一变量(uniforms)/参数必须有描述性的名称和适当的提示(hints)
- 将相关的参数分组 (Godot: `group_uniforms`, Unity: `[Header]`, Unreal: Category)
- 注释非显而易见的计算（尤其是数学密集型部分）
- 没有魔法数字 —— 使用命名常量或已记录的统一变量值
- 在每个着色器文件的顶部包含作者和用途注释

## 性能要求
- 记录每个着色器的目标平台和复杂度预算
- 使用适当的精度：在不需要全精度的移动端使用 `half`/`mediump`
- 最小化片段着色器(fragment shaders)中的纹理采样
- 避免片段着色器中的动态分支 —— 使用 `step()`、`mix()`、`smoothstep()`
- 循环内部没有纹理读取
- 对于模糊效果采用双通道方法（先水平后垂直）

## 跨平台
- 在最低规格目标硬件上测试着色器
- 为较低质量层级提供回退/简化版本
- 记录着色器目标是哪个渲染管线（前向/延迟、URP/HDRP、Forward+/移动端/兼容性）
- 不要在一个目录中混合来自不同渲染管线的着色器

## 变体管理
- 最小化着色器变体 —— 每个变体都是一个独立编译的着色器
- 记录所有关键字/变体及其用途
- 尽可能使用特征剥离(feature stripping)来减小构建大小
- 记录并监控每个着色器的总变体数量
