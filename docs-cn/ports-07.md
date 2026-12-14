# comfyui-various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [String Get Line](#node-61) | `JWStringGetLine` | 2 / 0 | `STRING` |
| [String Replace](#node-62) | `JWStringReplace` | 3 / 0 | `STRING` |
| [String Split](#node-63) | `JWStringSplit` | 3 / 0 | `STRING` |
| [String to Float](#node-64) | `JWStringToFloat` | 1 / 0 | `FLOAT` |
| [String to Integer](#node-65) | `JWStringToInteger` | 1 / 0 | `INT` |
| [String Unescape](#node-66) | `JWStringUnescape` | 1 / 0 | `STRING` |

<a name="node-61"></a>

### String Get Line

工作流标识 `JWStringGetLine`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String Get Line"]
    A["source · STRING<br/>line_index · INT"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source` | `STRING` | 文本 |
| 必填 | `line_index` | `INT` | 整数 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-62"></a>

### String Replace

工作流标识 `JWStringReplace`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String Replace"]
    A["source · STRING<br/>to_replace · STRING<br/>replace_with · STRING"] -->|必填| N
    N -->|输出| Z["STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source` | `STRING` | 文本 |
| 必填 | `to_replace` | `STRING` | 文本 |
| 必填 | `replace_with` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-63"></a>

### String Split

工作流标识 `JWStringSplit`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String Split"]
    A["source · STRING<br/>split_by · STRING<br/>from_right · COMBO"] -->|必填| N
    N -->|输出| Z["STRING<br/>STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source` | `STRING` | 文本 |
| 必填 | `split_by` | `STRING` | 文本 |
| 必填 | `from_right` | `COMBO` | 下拉选项 |
| 输出 1 | `STRING` | `STRING` | 文本 |
| 输出 2 | `STRING` | `STRING` | 文本 |

<a name="node-64"></a>

### String to Float

工作流标识 `JWStringToFloat`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String to Float"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-65"></a>

### String to Integer

工作流标识 `JWStringToInteger`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String to Integer"]
    A["text · STRING"] -->|必填| N
    N -->|输出| Z["INT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-66"></a>

### String Unescape

工作流标识 `JWStringUnescape`　·　菜单 `jamesWalker55`

```mermaid
flowchart LR
    N["String Unescape"]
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

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)
