# comfyui-various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Image Flip](#node-21) | `JWImageFlip` | 2 / 0 | `IMAGE` |
| [Image Levels](#node-22) | `JWImageLevels` | 3 / 0 | `IMAGE` |
| [Image Load RGB](#node-23) | `JWImageLoadRGB` | 1 / 0 | `IMAGE` |
| [Image Load RGB From Clipboard](#node-24) | `JWImageLoadRGBFromClipboard` | 0 / 0 | `IMAGE` |
| [Image Load RGB If Exists](#node-25) | `JWImageLoadRGBIfExists` | 2 / 0 | `IMAGE` |
| [Image Load RGBA](#node-26) | `JWImageLoadRGBA` | 1 / 0 | `IMAGE` · `MASK` |
| [Image Load RGBA From Clipboard](#node-27) | `JWImageLoadRGBA From Clipboard` | 0 / 0 | `IMAGE` · `MASK` |
| [Image Mix](#node-28) | `JWImageMix` | 4 / 0 | `IMAGE` |
| [Image Resize](#node-29) | `JWImageResize` | 4 / 0 | `IMAGE` |
| [Image Resize by Factor](#node-30) | `JWImageResizeByFactor` | 3 / 0 | `IMAGE` |

<a name="node-21"></a>

### Image Flip

工作流标识 `JWImageFlip`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Flip"]
    A["image · IMAGE<br/>direction · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `direction` | `COMBO` | `horizontal` / `vertical` |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-22"></a>

### Image Levels

工作流标识 `JWImageLevels`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Levels"]
    A["image · IMAGE<br/>min · FLOAT<br/>max · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `min` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `max` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-23"></a>

### Image Load RGB

工作流标识 `JWImageLoadRGB`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Load RGB"]
    A["path · STRING"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-24"></a>

### Image Load RGB From Clipboard

工作流标识 `JWImageLoadRGBFromClipboard`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Load RGB From Clipboard"]
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-25"></a>

### Image Load RGB If Exists

工作流标识 `JWImageLoadRGBIfExists`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Load RGB If Exists"]
    A["default · IMAGE<br/>path · STRING"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `default` | `IMAGE` | 图像批次 |
| 必填 | `path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-26"></a>

### Image Load RGBA

工作流标识 `JWImageLoadRGBA`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Load RGBA"]
    A["path · STRING"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-27"></a>

### Image Load RGBA From Clipboard

工作流标识 `JWImageLoadRGBA From Clipboard`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Load RGBA From Clipboard"]
    N -->|输出| Z["IMAGE<br/>MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-28"></a>

### Image Mix

工作流标识 `JWImageMix`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Mix"]
    A["blend_type · COMBO<br/>factor · FLOAT<br/>image_a · IMAGE<br/>image_b · IMAGE"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `blend_type` | `COMBO` | 下拉选项 |
| 必填 | `factor` | `FLOAT` | 0 ～ 1 |
| 必填 | `image_a` | `IMAGE` | 图像批次 |
| 必填 | `image_b` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-29"></a>

### Image Resize

工作流标识 `JWImageResize`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Resize"]
    A["image · IMAGE<br/>height · INT<br/>width · INT<br/>interpolation_mode · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `height` | `INT` | 0 ～ 99999 |
| 必填 | `width` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-30"></a>

### Image Resize by Factor

工作流标识 `JWImageResizeByFactor`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Resize by Factor"]
    A["image · IMAGE<br/>factor · FLOAT<br/>interpolation_mode · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `factor` | `FLOAT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
