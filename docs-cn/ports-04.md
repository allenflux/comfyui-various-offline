# comfyui-various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Image Resize by Longer Side](#node-31) | `JWImageResizeByLongerSide` | 3 / 0 | `IMAGE` |
| [Image Resize by Shorter Side](#node-32) | `JWImageResizeByShorterSide` | 3 / 0 | `IMAGE` |
| [Image Resize to Closest SDXL Resolution](#node-33) | `JWImageResizeToClosestSDXLResolution` | 2 / 0 | `IMAGE` · `INT` |
| [Image Resize to Megapixels](#node-34) | `JWImageResizeToMegapixels` | 4 / 0 | `IMAGE` · `INT` |
| [Image Resize to Square](#node-35) | `JWImageResizeToSquare` | 3 / 0 | `IMAGE` |
| [Image Saturation](#node-36) | `JWImageSaturation` | 2 / 0 | `IMAGE` |
| [Image Save To Path](#node-37) | `JWImageSaveToPath` | 3 / 0 | 执行终点 |
| [Image Stack Channels](#node-38) | `JWImageStackChannels` | 2 / 0 | `IMAGE` |
| [Integer](#node-39) | `JWInteger` | 1 / 0 | `INT` |
| [Integer Absolute Value](#node-40) | `JWIntegerAbsolute` | 1 / 0 | `INT` |

<a name="node-31"></a>

### Image Resize by Longer Side

工作流标识 `JWImageResizeByLongerSide`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Resize by Longer Side"]
    A["image · IMAGE<br/>size · INT<br/>interpolation_mode · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-32"></a>

### Image Resize by Shorter Side

工作流标识 `JWImageResizeByShorterSide`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Resize by Shorter Side"]
    A["image · IMAGE<br/>size · INT<br/>interpolation_mode · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-33"></a>

### Image Resize to Closest SDXL Resolution

工作流标识 `JWImageResizeToClosestSDXLResolution`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Resize to Closest SDXL Resolution"]
    A["image · IMAGE<br/>interpolation_mode · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>WIDTH · INT<br/>HEIGHT · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `WIDTH` | `INT` | 整数 |
| 输出 3 | `HEIGHT` | `INT` | 整数 |

<a name="node-34"></a>

### Image Resize to Megapixels

工作流标识 `JWImageResizeToMegapixels`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Resize to Megapixels"]
    A["image · IMAGE<br/>megapixels · FLOAT<br/>divisible_by · INT<br/>interpolation_mode · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE<br/>WIDTH · INT<br/>HEIGHT · INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `megapixels` | `FLOAT` | 0.01 ～ 99999.0 |
| 必填 | `divisible_by` | `INT` | 1 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `WIDTH` | `INT` | 整数 |
| 输出 3 | `HEIGHT` | `INT` | 整数 |

<a name="node-35"></a>

### Image Resize to Square

工作流标识 `JWImageResizeToSquare`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Resize to Square"]
    A["image · IMAGE<br/>size · INT<br/>interpolation_mode · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-36"></a>

### Image Saturation

工作流标识 `JWImageSaturation`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Saturation"]
    A["image · IMAGE<br/>factor · FLOAT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `factor` | `FLOAT` | 0.0 ～ 2.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-37"></a>

### Image Save To Path

工作流标识 `JWImageSaveToPath`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Save To Path"]
    A["path · STRING<br/>image · IMAGE<br/>overwrite · COMBO"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `overwrite` | `COMBO` | 下拉选项 |

可作为工作流执行终点。

<a name="node-38"></a>

### Image Stack Channels

工作流标识 `JWImageStackChannels`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Stack Channels"]
    A["image_a · IMAGE<br/>image_b · IMAGE"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_a` | `IMAGE` | 图像批次 |
| 必填 | `image_b` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-39"></a>

### Integer

工作流标识 `JWInteger`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer"]
    A["value · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-40"></a>

### Integer Absolute Value

工作流标识 `JWIntegerAbsolute`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer Absolute Value"]
    A["value · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
