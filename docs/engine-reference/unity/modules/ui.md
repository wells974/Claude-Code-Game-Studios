# Unity 6.3 — UI 模块参考

**最后验证日期:** 2026-02-13
**知识差距:** Unity 6 UI Toolkit 现已可在生产环境中用于运行时 UI

---

## 概述

Unity 6 UI 系统：
- **UI Toolkit** (推荐): 现代、高性能、类似 HTML/CSS（在 Unity 6 中达到生产可用标准）
- **UGUI (Canvas)**: 传统系统，仍然支持，但不推荐用于新项目
- **IMGUI**: 仅限编辑器使用，已弃用用于运行时 UI

---

## UI Toolkit (现代 UI)

### 设置 UI 文档 (UI Document)

1. 创建 UXML（UI 结构）:
   - `Assets > Create > UI Toolkit > UI Document`
2. 创建 USS（样式）:
   - `Assets > Create > UI Toolkit > StyleSheet`
3. 添加到场景:
   - `GameObject > UI Toolkit > UI Document`
   - 将 UXML 分配给 `UIDocument > Source Asset`

---

### UXML (UI 结构)

```xml
<!-- MainMenu.uxml -->
<ui:UXML xmlns:ui="UnityEngine.UIElements">
    <ui:VisualElement class="container">
        <ui:Label text="主菜单" class="title" />
        <ui:Button name="play-button" text="开始" />
        <ui:Button name="settings-button" text="设置" />
        <ui:Button name="quit-button" text="退出" />
    </ui:VisualElement>
</ui:UXML>
```

---

### USS (样式)

```css
/* MainMenu.uss */
.container {
    flex-direction: column;
    align-items: center;
    justify-content: center;
    width: 100%;
    height: 100%;
    background-color: rgb(30, 30, 30);
}

.title {
    font-size: 48px;
    color: white;
    margin-bottom: 20px;
}

Button {
    width: 200px;
    height: 50px;
    margin: 10px;
    font-size: 24px;
}

Button:hover {
    background-color: rgb(100, 150, 200);
}
```

---

### C# 脚本 (UI Toolkit)

```csharp
using UnityEngine;
using UnityEngine.UIElements;

public class MainMenu : MonoBehaviour {
    void OnEnable() {
        var root = GetComponent<UIDocument>().rootVisualElement;

        // 通过名称查询元素
        var playButton = root.Q<Button>("play-button");
        var settingsButton = root.Q<Button>("settings-button");
        var quitButton = root.Q<Button>("quit-button");

        // 注册回调
        playButton.clicked += OnPlayClicked;
        settingsButton.clicked += OnSettingsClicked;
        quitButton.clicked += Application.Quit;
    }

    void OnPlayClicked() {
        Debug.Log("点击了开始");
        // 加载游戏场景
    }

    void OnSettingsClicked() {
        Debug.Log("点击了设置");
        // 打开设置菜单
    }
}
```

---

### 常见 UI 元素

```csharp
// Label (文本显示)
var label = root.Q<Label>("score-label");
label.text = "分数: 100";

// Button (按钮)
var button = root.Q<Button>("submit-button");
button.clicked += OnSubmit;

// TextField (文本输入)
var textField = root.Q<TextField>("name-input");
string playerName = textField.value;

// Toggle (复选框)
var toggle = root.Q<Toggle>("music-toggle");
bool isMusicEnabled = toggle.value;

// Slider (滑动条)
var slider = root.Q<Slider>("volume-slider");
float volume = slider.value; // 0-1

// DropdownField (下拉菜单)
var dropdown = root.Q<DropdownField>("difficulty-dropdown");
dropdown.choices = new List<string> { "简单", "普通", "困难" };
dropdown.value = "普通";
```

---

### 动态创建 UI (不使用 UXML)

```csharp
void CreateUI() {
    var root = GetComponent<UIDocument>().rootVisualElement;

    // 创建元素
    var container = new VisualElement();
    container.AddToClassList("container");

    var label = new Label("你好，UI Toolkit！");
    var button = new Button(() => Debug.Log("被点击了")) { text = "点我" };

    container.Add(label);
    container.Add(button);
    root.Add(container);
}
```

---

### USS Flexbox 布局

```css
/* 水平布局 */
.horizontal {
    flex-direction: row;
}

/* 垂直布局 (默认) */
.vertical {
    flex-direction: column;
}

/* 子元素居中 */
.centered {
    align-items: center;
    justify-content: center;
}

/* 间距 */
.spaced {
    justify-content: space-between;
}
```

---

## UGUI (传统 Canvas UI)

### 基础设置 (在 Unity 6 中仍然可用)

```csharp
// GameObject > UI > Canvas (创建 Canvas, EventSystem)

// UI 元素:
// - Text (使用 TextMeshPro 替代)
// - Button
// - Image
// - Slider
// - Toggle
// - InputField
```

---

### UGUI 脚本

```csharp
using UnityEngine;
using UnityEngine.UI;
using TMPro; // TextMeshPro

public class LegacyUI : MonoBehaviour {
    public TextMeshProUGUI scoreText;
    public Button playButton;
    public Slider volumeSlider;

    void Start() {
        // 更新文本
        scoreText.text = "分数: 100";

        // 按钮点击
        playButton.onClick.AddListener(OnPlayClicked);

        // 滑动条值改变
        volumeSlider.onValueChanged.AddListener(OnVolumeChanged);
    }

    void OnPlayClicked() {
        Debug.Log("点击了开始");
    }

    void OnVolumeChanged(float value) {
        AudioListener.volume = value;
    }
}
```

---

### TextMeshPro (更好的文本渲染)

```csharp
// 安装: Window > TextMeshPro > Import TMP Essential Resources

// 使用 TMP_Text 替代 Unity 的 Text 组件
using TMPro;

public TextMeshProUGUI tmpText;
tmpText.text = "高质量文本";
tmpText.fontSize = 24;
tmpText.color = Color.white;
```

---

## Canvas 设置 (UGUI)

### 渲染模式 (Render Modes)

```csharp
// Screen Space - Overlay: UI 渲染在所有内容之上（不需要摄像机）
// Screen Space - Camera: UI 由特定摄像机渲染（允许特效）
// World Space: 3D 世界中的 UI（例如，浮动血条）
```

### Canvas Scaler (响应式 UI)

```csharp
// UI 缩放模式 (UI Scale Mode):
// - Constant Pixel Size: UI 元素具有固定的像素大小
// - Scale With Screen Size: 根据参考分辨率缩放 UI (推荐)
// - Constant Physical Size: UI 元素具有固定的物理大小 (厘米)

// 示例: Scale With Screen Size
// 参考分辨率 (Reference Resolution): 1920x1080
// 屏幕匹配模式 (Screen Match Mode): Match Width Or Height (0.5 = 平衡)
```

---

## 布局组 (Layout Groups - UGUI)

### 水平布局组 (Horizontal Layout Group)

```csharp
// 自动水平排列子元素
// 添加: GameObject > Add Component > Horizontal Layout Group
```

### 垂直布局组 (Vertical Layout Group)

```csharp
// 自动垂直排列子元素
```

### 网格布局组 (Grid Layout Group)

```csharp
// 将子元素排列在网格中
```

---

## 性能对比 (UI Toolkit vs UGUI)

### UI Toolkit 的优势
- ✅ 渲染速度更快 (保留模式 retained mode)
- ✅ 更适合包含许多元素的复杂 UI
- ✅ 更容易设计样式 (类似 CSS)
- ✅ 更适合动态 UI

### UGUI 的优势
- ✅ 更成熟，文档广泛
- ✅ 与 Unity 编辑器集成更好
- ✅ 对初学者更友好

---

## 常见模式

### 血条 (UI Toolkit)

```csharp
var healthBar = root.Q<VisualElement>("health-bar");
healthBar.style.width = new StyleLength(new Length(healthPercent, LengthUnit.Percent));
```

### 血条 (UGUI)

```csharp
public Image healthBarImage;

void UpdateHealth(float percent) {
    healthBarImage.fillAmount = percent; // 0-1
}
```

---

### 淡入/淡出 (UI Toolkit)

```csharp
IEnumerator FadeIn(VisualElement element, float duration) {
    float elapsed = 0f;
    while (elapsed < duration) {
        elapsed += Time.deltaTime;
        element.style.opacity = Mathf.Lerp(0f, 1f, elapsed / duration);
        yield return null;
    }
}
```

---

## 调试 (Debugging)

### UI Toolkit 调试器
- `Window > UI Toolkit > Debugger`
- 检查元素层级、样式、布局

### UGUI Event System 调试器
- 在 Hierarchy 中选择 EventSystem
- Inspector 显示当前活动的输入模块、射线投射信息

---

## 来源
- https://docs.unity3d.com/6000.0/Documentation/Manual/UIElements.html
- https://docs.unity3d.com/Packages/com.unity.ui@2.0/manual/index.html
- https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/index.html