# Various · 接线图册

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

![String Get Line · 接线图](art/node-061.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source` | `STRING` | 文本 |
| 必填 | `line_index` | `INT` | 整数 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-62"></a>

### String Replace

工作流标识 `JWStringReplace`　·　菜单 `jamesWalker55`

![String Replace · 接线图](art/node-062.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `source` | `STRING` | 文本 |
| 必填 | `to_replace` | `STRING` | 文本 |
| 必填 | `replace_with` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-63"></a>

### String Split

工作流标识 `JWStringSplit`　·　菜单 `jamesWalker55`

![String Split · 接线图](art/node-063.svg)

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

![String to Float · 接线图](art/node-064.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-65"></a>

### String to Integer

工作流标识 `JWStringToInteger`　·　菜单 `jamesWalker55`

![String to Integer · 接线图](art/node-065.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-66"></a>

### String Unescape

工作流标识 `JWStringUnescape`　·　菜单 `jamesWalker55`

![String Unescape · 接线图](art/node-066.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-06.md)
