# Various · Node reference

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `JWFloatMax` · Menu `jamesWalker55`

![Float Maximum · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-12"></a>

### Float Minimum

Workflow ID `JWFloatMin` · Menu `jamesWalker55`

![Float Minimum · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-13"></a>

### Float Multiply

Workflow ID `JWFloatMul` · Menu `jamesWalker55`

![Float Multiply · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-14"></a>

### Float Subtract

Workflow ID `JWFloatSub` · Menu `jamesWalker55`

![Float Subtract · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `FLOAT` | Float |
| Required | `b` | `FLOAT` | Float |
| Output 1 | `FLOAT` | `FLOAT` | Float |

<a name="node-15"></a>

### Float to Integer

Workflow ID `JWFloatToInteger` · Menu `jamesWalker55`

![Float to Integer · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `FLOAT` | Float |
| Required | `mode` | `COMBO` | `round` / `floor` / `ceiling` |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-16"></a>

### Float to String

Workflow ID `JWFloatToString` · Menu `jamesWalker55`

![Float to String · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `FLOAT` | Float |
| Required | `format_string` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-17"></a>

### Get Image Batch Count

Workflow ID `JWImageBatchCount` · Menu `jamesWalker55`

![Get Image Batch Count · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-18"></a>

### Image Contrast

Workflow ID `JWImageContrast` · Menu `jamesWalker55`

![Image Contrast · wiring diagram](../docs-cn/art/node-018.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `factor` | `FLOAT` | 0.0 to 2.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-19"></a>

### Image Crop to Closest SDXL Resolution

Workflow ID `JWImageCropToClosestSDXLResolution` · Menu `jamesWalker55`

![Image Crop to Closest SDXL Resolution · wiring diagram](../docs-cn/art/node-019.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `WIDTH` | `INT` | Integer |
| Output 3 | `HEIGHT` | `INT` | Integer |

<a name="node-20"></a>

### Image Extract From Batch

Workflow ID `JWImageExtractFromBatch` · Menu `jamesWalker55`

![Image Extract From Batch · wiring diagram](../docs-cn/art/node-020.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `index` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-01.md) · [Next](ports-03.md)
