# comfyui-various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Loop Image Sequence](#node-51) | `JWLoopImageSequence` | 2 / 0 | `IMAGE` |
| [Mask Like Image Size](#node-52) | `JWMaskLikeImageSize` | 2 / 0 | `MASK` |
| [Mask Resize](#node-53) | `JWMaskResize` | 4 / 0 | `MASK` |
| [Mask Sequence From Mask](#node-54) | `JWMaskSequenceFromMask` | 2 / 0 | `MASK_SEQUENCE` |
| [RAFT Estimate](#node-55) | `RAFTEstimate` | 2 / 0 | `RAFT_FLOW` |
| [RAFT Flow to Image](#node-56) | `RAFTFlowToImage` | 1 / 0 | `IMAGE` |
| [RAFT Load Flow from EXR Channels](#node-57) | `RAFTLoadFlowFromEXRChannels` | 5 / 0 | `RAFT_FLOW` |
| [String](#node-58) | `JWString` | 1 / 0 | `STRING` |
| [String (Multiline)](#node-59) | `JWStringMultiline` | 1 / 0 | `STRING` |
| [String Concatenate](#node-60) | `JWStringConcat` | 2 / 0 | `STRING` |

<a name="node-51"></a>

### Loop Image Sequence

工作流标识 `JWLoopImageSequence`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Loop Image Sequence"]
    A["images · IMAGE<br/>target_frames · INT"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `target_frames` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-52"></a>

### Mask Like Image Size

工作流标识 `JWMaskLikeImageSize`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Mask Like Image Size"]
    A["image · IMAGE<br/>value · FLOAT"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `value` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-53"></a>

### Mask Resize

工作流标识 `JWMaskResize`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Mask Resize"]
    A["mask · MASK<br/>height · INT<br/>width · INT<br/>interpolation_mode · COMBO"] -->|必填| N
    N -->|输出| Z["MASK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `height` | `INT` | 0 ～ 99999 |
| 必填 | `width` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-54"></a>

### Mask Sequence From Mask

工作流标识 `JWMaskSequenceFromMask`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Mask Sequence From Mask"]
    A["mask · MASK<br/>batch_size · INT"] -->|必填| N
    N -->|输出| Z["MASK_SEQUENCE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `batch_size` | `INT` | 整数 |
| 输出 1 | `MASK_SEQUENCE` | `MASK_SEQUENCE` | — |

<a name="node-55"></a>

### RAFT Estimate

工作流标识 `RAFTEstimate`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["RAFT Estimate"]
    A["image_a · IMAGE<br/>image_b · IMAGE"] -->|必填| N
    N -->|输出| Z["RAFT_FLOW"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_a` | `IMAGE` | 图像批次 |
| 必填 | `image_b` | `IMAGE` | 图像批次 |
| 输出 1 | `RAFT_FLOW` | `RAFT_FLOW` | — |

<a name="node-56"></a>

### RAFT Flow to Image

工作流标识 `RAFTFlowToImage`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["RAFT Flow to Image"]
    A["raft_flow · RAFT_FLOW"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `raft_flow` | `RAFT_FLOW` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-57"></a>

### RAFT Load Flow from EXR Channels

工作流标识 `RAFTLoadFlowFromEXRChannels`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["RAFT Load Flow from EXR Channels"]
    A["path · STRING<br/>x_channel · COMBO<br/>y_channel · COMBO<br/>invert_x · COMBO<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["RAFT_FLOW"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 必填 | `x_channel` | `COMBO` | 下拉选项 |
| 必填 | `y_channel` | `COMBO` | 下拉选项 |
| 必填 | `invert_x` | `COMBO` | 下拉选项 |
| 必填 | `invert_y` | `COMBO` | 下拉选项 |
| 输出 1 | `RAFT_FLOW` | `RAFT_FLOW` | — |

<a name="node-58"></a>

### String

工作流标识 `JWString`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-59"></a>

### String (Multiline)

工作流标识 `JWStringMultiline`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String (Multiline)"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-60"></a>

### String Concatenate

工作流标识 `JWStringConcat`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String Concatenate"]
    A["a · STRING<br/>b · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `STRING` | 文本 |
| 必填 | `b` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)
