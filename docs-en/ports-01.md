# Various · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Mask Sequence to Latent](#node-1) | `JWMaskSequenceApplyToLatent` | 2 / 0 | `LATENT` |
| [Batch Load Image Sequence](#node-2) | `JWLoadImageSequence` | 4 / 0 | `IMAGE` |
| [Batch Load Image Sequence With Stop Index](#node-3) | `JWLoadImageSequenceWithStopIndex` | 5 / 0 | `IMAGE` |
| [Batch Save Image Sequence](#node-4) | `JWSaveImageSequence` | 4 / 0 | Output node |
| [Datetime String](#node-5) | `JWDatetimeString` | 1 / 0 | `STRING` |
| [Extract Image Sequence From Batch](#node-6) | `JWImageSequenceExtractFromBatch` | 4 / 0 | `IMAGE` |
| [Float](#node-7) | `JWFloat` | 1 / 0 | `FLOAT` |
| [Float Absolute Value](#node-8) | `JWFloatAbsolute` | 1 / 0 | `FLOAT` |
| [Float Add](#node-9) | `JWFloatAdd` | 2 / 0 | `FLOAT` |
| [Float Divide](#node-10) | `JWFloatDiv` | 2 / 0 | `FLOAT` |

<a name="node-1"></a>

### Apply Mask Sequence to Latent

Workflow ID `JWMaskSequenceApplyToLatent` · Menu `jamesWalker55`

![Apply Mask Sequence to Latent · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `samples` | `LATENT` | Latent samples |
| Required | `mask_sequence` | `MASK_SEQUENCE` | — |
| Output 1 | `LATENT` | `LATENT` | Latent samples |

<a name="node-2"></a>

### Batch Load Image Sequence

Workflow ID `JWLoadImageSequence` · Menu `jamesWalker55`

![Batch Load Image Sequence · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `path_pattern` | `STRING` | Text |
| Required | `start_index` | `INT` | Integer |
| Required | `frame_count` | `INT` | Integer |
| Required | `ignore_missing_images` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-3"></a>

### Batch Load Image Sequence With Stop Index

Workflow ID `JWLoadImageSequenceWithStopIndex` · Menu `jamesWalker55`

![Batch Load Image Sequence With Stop Index · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `path_pattern` | `STRING` | Text |
| Required | `start_index` | `INT` | 0 to 999999 |
| Required | `stop_index` | `INT` | 1 to 999999 |
| Required | `inclusive` | `COMBO` | Dropdown |
| Required | `ignore_missing_images` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-4"></a>

### Batch Save Image Sequence

Workflow ID `JWSaveImageSequence` · Menu `jamesWalker55`

![Batch Save Image Sequence · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `path_pattern` | `STRING` | Text |
| Required | `start_index` | `INT` | Integer |
| Required | `overwrite` | `COMBO` | Dropdown |

This node can serve as a workflow output.

<a name="node-5"></a>

### Datetime String

Workflow ID `JWDatetimeString` · Menu `jamesWalker55`

![Datetime String · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `format` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-6"></a>

### Extract Image Sequence From Batch

Workflow ID `JWImageSequenceExtractFromBatch` · Menu `jamesWalker55`

![Extract Image Sequence From Batch · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `i_start` | `INT` | Integer |
| Required | `i_stop` | `INT` | Integer |
| Required | `inclusive` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-7"></a>

### Float

Workflow ID `JWFloat` · Menu `jamesWalker55`

![Float · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-8"></a>

### Float Absolute Value

Workflow ID `JWFloatAbsolute` · Menu `jamesWalker55`

![Float Absolute Value · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-9"></a>

### Float Add

Workflow ID `JWFloatAdd` · Menu `jamesWalker55`

![Float Add · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-10"></a>

### Float Divide

Workflow ID `JWFloatDiv` · Menu `jamesWalker55`

![Float Divide · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

[Node index](nodes.md) · [Next](ports-02.md)
