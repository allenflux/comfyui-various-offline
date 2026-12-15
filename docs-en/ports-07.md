# Various · Node reference

[Node index](nodes.md) · [Previous](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [String Get Line](#node-61) | `JWStringGetLine` | 2 / 0 | `STRING` |
| [String Replace](#node-62) | `JWStringReplace` | 3 / 0 | `STRING` |
| [String Split](#node-63) | `JWStringSplit` | 3 / 0 | `STRING` |
| [String to Float](#node-64) | `JWStringToFloat` | 1 / 0 | `FLOAT` |
| [String to Integer](#node-65) | `JWStringToInteger` | 1 / 0 | `INT` |
| [String Unescape](#node-66) | `JWStringUnescape` | 1 / 0 | `STRING` |

<a name="node-61"></a>

### String Get Line

Workflow ID `JWStringGetLine` · Menu `jamesWalker55`

![String Get Line · wiring diagram](../docs-cn/art/node-061.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `source` | `STRING` | Text |
| Required | `line_index` | `INT` | Integer |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-62"></a>

### String Replace

Workflow ID `JWStringReplace` · Menu `jamesWalker55`

![String Replace · wiring diagram](../docs-cn/art/node-062.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `source` | `STRING` | Text |
| Required | `to_replace` | `STRING` | Text |
| Required | `replace_with` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-63"></a>

### String Split

Workflow ID `JWStringSplit` · Menu `jamesWalker55`

![String Split · wiring diagram](../docs-cn/art/node-063.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `source` | `STRING` | Text |
| Required | `split_by` | `STRING` | Text |
| Required | `from_right` | `COMBO` | Dropdown |
| Output 1 | `STRING` | `STRING` | Text |
| Output 2 | `STRING` | `STRING` | Text |

<a name="node-64"></a>

### String to Float

Workflow ID `JWStringToFloat` · Menu `jamesWalker55`

![String to Float · wiring diagram](../docs-cn/art/node-064.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-65"></a>

### String to Integer

Workflow ID `JWStringToInteger` · Menu `jamesWalker55`

![String to Integer · wiring diagram](../docs-cn/art/node-065.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-66"></a>

### String Unescape

Workflow ID `JWStringUnescape` · Menu `jamesWalker55`

![String Unescape · wiring diagram](../docs-cn/art/node-066.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-06.md)
