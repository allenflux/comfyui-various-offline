# Various · Node reference

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `JWIntegerAdd` · Menu `jamesWalker55`

![Integer Add · wiring diagram](../docs-cn/art/node-041.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Required | `b` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-42"></a>

### Integer Divide

Workflow ID `JWIntegerDiv` · Menu `jamesWalker55`

![Integer Divide · wiring diagram](../docs-cn/art/node-042.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Required | `b` | `INT` | Integer |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-43"></a>

### Integer Maximum

Workflow ID `JWIntegerMax` · Menu `jamesWalker55`

![Integer Maximum · wiring diagram](../docs-cn/art/node-043.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Required | `b` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-44"></a>

### Integer Minimum

Workflow ID `JWIntegerMin` · Menu `jamesWalker55`

![Integer Minimum · wiring diagram](../docs-cn/art/node-044.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Required | `b` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-45"></a>

### Integer Multiply

Workflow ID `JWIntegerMul` · Menu `jamesWalker55`

![Integer Multiply · wiring diagram](../docs-cn/art/node-045.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Required | `b` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-46"></a>

### Integer Subtract

Workflow ID `JWIntegerSub` · Menu `jamesWalker55`

![Integer Subtract · wiring diagram](../docs-cn/art/node-046.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `INT` | Integer |
| Required | `b` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-47"></a>

### Integer to Float

Workflow ID `JWIntegerToFloat` · Menu `jamesWalker55`

![Integer to Float · wiring diagram](../docs-cn/art/node-047.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `INT` | Integer |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-48"></a>

### Integer to String

Workflow ID `JWIntegerToString` · Menu `jamesWalker55`

![Integer to String · wiring diagram](../docs-cn/art/node-048.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `INT` | Integer |
| Required | `format_string` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-49"></a>

### Join Mask Sequence

Workflow ID `JWMaskSequenceJoin` · Menu `jamesWalker55`

![Join Mask Sequence · wiring diagram](../docs-cn/art/node-049.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask_sequence_1` | `MASK_SEQUENCE` | — |
| Required | `mask_sequence_2` | `MASK_SEQUENCE` | — |
| Output 1 | `MASK_SEQUENCE` | `MASK_SEQUENCE` | — |

<a name="node-50"></a>

### Load Images From String

Workflow ID `JWLoadImagesFromString` · Menu `jamesWalker55`

![Load Images From String · wiring diagram](../docs-cn/art/node-050.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `paths` | `STRING` | Text |
| Required | `ignore_missing_images` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-04.md) · [Next](ports-06.md)
