# comfyui-various · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply Mask Sequence to Latent](#node-1) | `JWMaskSequenceApplyToLatent` | 2 / 0 | `LATENT` |
| [Batch Load Image Sequence](#node-2) | `JWLoadImageSequence` | 4 / 0 | `IMAGE` |
| [Batch Load Image Sequence With Stop Index](#node-3) | `JWLoadImageSequenceWithStopIndex` | 5 / 0 | `IMAGE` |
| [Batch Save Image Sequence](#node-4) | `JWSaveImageSequence` | 4 / 0 | 执行终点 |
| [Datetime String](#node-5) | `JWDatetimeString` | 1 / 0 | `STRING` |
| [Extract Image Sequence From Batch](#node-6) | `JWImageSequenceExtractFromBatch` | 4 / 0 | `IMAGE` |
| [Float](#node-7) | `JWFloat` | 1 / 0 | `FLOAT` |
| [Float Absolute Value](#node-8) | `JWFloatAbsolute` | 1 / 0 | `FLOAT` |
| [Float Add](#node-9) | `JWFloatAdd` | 2 / 0 | `FLOAT` |
| [Float Divide](#node-10) | `JWFloatDiv` | 2 / 0 | `FLOAT` |

<a name="node-1"></a>

### Apply Mask Sequence to Latent

工作流标识 `JWMaskSequenceApplyToLatent`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Apply Mask Sequence to Latent"]
    A["samples · LATENT<br/>mask_sequence · MASK_SEQUENCE"] -->|必填| N
    N -->|输出| Z["LATENT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `mask_sequence` | `MASK_SEQUENCE` | — |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-2"></a>

### Batch Load Image Sequence

工作流标识 `JWLoadImageSequence`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Batch Load Image Sequence"]
    A["path_pattern · STRING<br/>start_index · INT<br/>frame_count · INT<br/>ignore_missing_images · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path_pattern` | `STRING` | 文本 |
| 必填 | `start_index` | `INT` | 整数 |
| 必填 | `frame_count` | `INT` | 整数 |
| 必填 | `ignore_missing_images` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Batch Load Image Sequence With Stop Index

工作流标识 `JWLoadImageSequenceWithStopIndex`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Batch Load Image Sequence With Stop Index"]
    A["path_pattern · STRING<br/>start_index · INT<br/>stop_index · INT<br/>inclusive · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path_pattern` | `STRING` | 文本 |
| 必填 | `start_index` | `INT` | 0 ～ 999999 |
| 必填 | `stop_index` | `INT` | 1 ～ 999999 |
| 必填 | `inclusive` | `COMBO` | 下拉选项 |
| 必填 | `ignore_missing_images` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-4"></a>

### Batch Save Image Sequence

工作流标识 `JWSaveImageSequence`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Batch Save Image Sequence"]
    A["images · IMAGE<br/>path_pattern · STRING<br/>start_index · INT<br/>overwrite · COMBO"] -->|必填| N
    N --> Z["执行终点"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `path_pattern` | `STRING` | 文本 |
| 必填 | `start_index` | `INT` | 整数 |
| 必填 | `overwrite` | `COMBO` | 下拉选项 |

可作为工作流执行终点。

<a name="node-5"></a>

### Datetime String

工作流标识 `JWDatetimeString`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Datetime String"]
    A["format · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `format` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-6"></a>

### Extract Image Sequence From Batch

工作流标识 `JWImageSequenceExtractFromBatch`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Extract Image Sequence From Batch"]
    A["images · IMAGE<br/>i_start · INT<br/>i_stop · INT<br/>inclusive · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `i_start` | `INT` | 整数 |
| 必填 | `i_stop` | `INT` | 整数 |
| 必填 | `inclusive` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Float

工作流标识 `JWFloat`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float"]
    A["value · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-8"></a>

### Float Absolute Value

工作流标识 `JWFloatAbsolute`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float Absolute Value"]
    A["value · FLOAT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-9"></a>

### Float Add

工作流标识 `JWFloatAdd`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float Add"]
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

<a name="node-10"></a>

### Float Divide

工作流标识 `JWFloatDiv`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Float Divide"]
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

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
