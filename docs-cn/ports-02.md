# comfyui-various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Float Maximum](#node-11) | `JWFloatMax` | 2 / 0 | `FLOAT` |
| [Float Minimum](#node-12) | `JWFloatMin` | 2 / 0 | `FLOAT` |
| [Float Multiply](#node-13) | `JWFloatMul` | 2 / 0 | `FLOAT` |
| [Float Subtract](#node-14) | `JWFloatSub` | 2 / 0 | `FLOAT` |
| [Float to Integer](#node-15) | `JWFloatToInteger` | 2 / 0 | `INT` |
| [Float to String](#node-16) | `JWFloatToString` | 2 / 0 | `STRING` |
| [Get Image Batch Count](#node-17) | `JWImageBatchCount` | 1 / 0 | `INT` |
| [Image Contrast](#node-18) | `JWImageContrast` | 2 / 0 | `IMAGE` |
| [Image Crop to Closest SDXL Resolution](#node-19) | `JWImageCropToClosestSDXLResolution` | 2 / 0 | `IMAGE` · `INT` |
| [Image Extract From Batch](#node-20) | `JWImageExtractFromBatch` | 2 / 0 | `IMAGE` |

<a name="node-11"></a>

### Float Maximum

工作流标识 `JWFloatMax`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float Maximum"]
    A["a · FLOAT<br/>b · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-12"></a>

### Float Minimum

工作流标识 `JWFloatMin`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float Minimum"]
    A["a · FLOAT<br/>b · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-13"></a>

### Float Multiply

工作流标识 `JWFloatMul`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float Multiply"]
    A["a · FLOAT<br/>b · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-14"></a>

### Float Subtract

工作流标识 `JWFloatSub`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float Subtract"]
    A["a · FLOAT<br/>b · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-15"></a>

### Float to Integer

工作流标识 `JWFloatToInteger`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float to Integer"]
    A["value · FLOAT<br/>mode · COMBO"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 必填 | `mode` | `COMBO` | `round` / `floor` / `ceiling` |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-16"></a>

### Float to String

工作流标识 `JWFloatToString`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float to String"]
    A["value · FLOAT<br/>format_string · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 必填 | `format_string` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-17"></a>

### Get Image Batch Count

工作流标识 `JWImageBatchCount`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Get Image Batch Count"]
    A["images · IMAGE"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-18"></a>

### Image Contrast

工作流标识 `JWImageContrast`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Contrast"]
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

<a name="node-19"></a>

### Image Crop to Closest SDXL Resolution

工作流标识 `JWImageCropToClosestSDXLResolution`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Crop to Closest SDXL Resolution"]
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

<a name="node-20"></a>

### Image Extract From Batch

工作流标识 `JWImageExtractFromBatch`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Image Extract From Batch"]
    A["images · IMAGE<br/>index · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `index` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
