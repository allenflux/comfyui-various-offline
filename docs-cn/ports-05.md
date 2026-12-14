# comfyui-various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Integer Add](#node-41) | `JWIntegerAdd` | 2 / 0 | `INT` |
| [Integer Divide](#node-42) | `JWIntegerDiv` | 2 / 0 | `FLOAT` |
| [Integer Maximum](#node-43) | `JWIntegerMax` | 2 / 0 | `INT` |
| [Integer Minimum](#node-44) | `JWIntegerMin` | 2 / 0 | `INT` |
| [Integer Multiply](#node-45) | `JWIntegerMul` | 2 / 0 | `INT` |
| [Integer Subtract](#node-46) | `JWIntegerSub` | 2 / 0 | `INT` |
| [Integer to Float](#node-47) | `JWIntegerToFloat` | 1 / 0 | `FLOAT` |
| [Integer to String](#node-48) | `JWIntegerToString` | 2 / 0 | `STRING` |
| [Join Mask Sequence](#node-49) | `JWMaskSequenceJoin` | 2 / 0 | `MASK_SEQUENCE` |
| [Load Images From String](#node-50) | `JWLoadImagesFromString` | 2 / 0 | `IMAGE` |

<a name="node-41"></a>

### Integer Add

工作流标识 `JWIntegerAdd`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer Add"]
    A["a · INT<br/>b · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-42"></a>

### Integer Divide

工作流标识 `JWIntegerDiv`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer Divide"]
    A["a · INT<br/>b · INT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-43"></a>

### Integer Maximum

工作流标识 `JWIntegerMax`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer Maximum"]
    A["a · INT<br/>b · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-44"></a>

### Integer Minimum

工作流标识 `JWIntegerMin`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer Minimum"]
    A["a · INT<br/>b · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-45"></a>

### Integer Multiply

工作流标识 `JWIntegerMul`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer Multiply"]
    A["a · INT<br/>b · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-46"></a>

### Integer Subtract

工作流标识 `JWIntegerSub`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer Subtract"]
    A["a · INT<br/>b · INT"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `INT` | 整数 |
| 必填 | `b` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-47"></a>

### Integer to Float

工作流标识 `JWIntegerToFloat`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer to Float"]
    A["value · INT"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `INT` | 整数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-48"></a>

### Integer to String

工作流标识 `JWIntegerToString`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Integer to String"]
    A["value · INT<br/>format_string · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `INT` | 整数 |
| 必填 | `format_string` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-49"></a>

### Join Mask Sequence

工作流标识 `JWMaskSequenceJoin`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Join Mask Sequence"]
    A["mask_sequence_1 · MASK_SEQUENCE<br/>mask_sequence_2 · MASK_SEQUENCE"] -->|必填| N
    N -->|输出| Z["MASK_SEQUENCE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask_sequence_1` | `MASK_SEQUENCE` | — |
| 必填 | `mask_sequence_2` | `MASK_SEQUENCE` | — |
| 输出 1 | `MASK_SEQUENCE` | `MASK_SEQUENCE` | — |

<a name="node-50"></a>

### Load Images From String

工作流标识 `JWLoadImagesFromString`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["Load Images From String"]
    A["paths · STRING<br/>ignore_missing_images · COMBO"] -->|必填| N
    N -->|输出| Z["IMAGE"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `paths` | `STRING` | 文本 |
| 必填 | `ignore_missing_images` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-04.md)　·　[下一页](ports-06.md)
