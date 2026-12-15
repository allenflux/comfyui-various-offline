# Various · Node reference

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Image Resize by Longer Side](#node-31) | `JWImageResizeByLongerSide` | 3 / 0 | `IMAGE` |
| [Image Resize by Shorter Side](#node-32) | `JWImageResizeByShorterSide` | 3 / 0 | `IMAGE` |
| [Image Resize to Closest SDXL Resolution](#node-33) | `JWImageResizeToClosestSDXLResolution` | 2 / 0 | `IMAGE` · `INT` |
| [Image Resize to Megapixels](#node-34) | `JWImageResizeToMegapixels` | 4 / 0 | `IMAGE` · `INT` |
| [Image Resize to Square](#node-35) | `JWImageResizeToSquare` | 3 / 0 | `IMAGE` |
| [Image Saturation](#node-36) | `JWImageSaturation` | 2 / 0 | `IMAGE` |
| [Image Save To Path](#node-37) | `JWImageSaveToPath` | 3 / 0 | Output node |
| [Image Stack Channels](#node-38) | `JWImageStackChannels` | 2 / 0 | `IMAGE` |
| [Integer](#node-39) | `JWInteger` | 1 / 0 | `INT` |
| [Integer Absolute Value](#node-40) | `JWIntegerAbsolute` | 1 / 0 | `INT` |

<a name="node-31"></a>

### Image Resize by Longer Side

Workflow ID `JWImageResizeByLongerSide` · Menu `jamesWalker55`

![Image Resize by Longer Side · wiring diagram](../docs-cn/art/node-031.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `size` | `INT` | 0 to 99999 |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-32"></a>

### Image Resize by Shorter Side

Workflow ID `JWImageResizeByShorterSide` · Menu `jamesWalker55`

![Image Resize by Shorter Side · wiring diagram](../docs-cn/art/node-032.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `size` | `INT` | 0 to 99999 |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-33"></a>

### Image Resize to Closest SDXL Resolution

Workflow ID `JWImageResizeToClosestSDXLResolution` · Menu `jamesWalker55`

![Image Resize to Closest SDXL Resolution · wiring diagram](../docs-cn/art/node-033.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `WIDTH` | `INT` | Integer |
| Output 3 | `HEIGHT` | `INT` | Integer |

<a name="node-34"></a>

### Image Resize to Megapixels

Workflow ID `JWImageResizeToMegapixels` · Menu `jamesWalker55`

![Image Resize to Megapixels · wiring diagram](../docs-cn/art/node-034.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `megapixels` | `FLOAT` | 0.01 to 99999.0 |
| Required | `divisible_by` | `INT` | 1 to 99999 |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `WIDTH` | `INT` | Integer |
| Output 3 | `HEIGHT` | `INT` | Integer |

<a name="node-35"></a>

### Image Resize to Square

Workflow ID `JWImageResizeToSquare` · Menu `jamesWalker55`

![Image Resize to Square · wiring diagram](../docs-cn/art/node-035.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `size` | `INT` | 0 to 99999 |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-36"></a>

### Image Saturation

Workflow ID `JWImageSaturation` · Menu `jamesWalker55`

![Image Saturation · wiring diagram](../docs-cn/art/node-036.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `factor` | `FLOAT` | 0.0 to 2.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-37"></a>

### Image Save To Path

Workflow ID `JWImageSaveToPath` · Menu `jamesWalker55`

![Image Save To Path · wiring diagram](../docs-cn/art/node-037.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `path` | `STRING` | Text |
| Required | `image` | `IMAGE` | Image batch |
| Required | `overwrite` | `COMBO` | Dropdown |

This node can serve as a workflow output.

<a name="node-38"></a>

### Image Stack Channels

Workflow ID `JWImageStackChannels` · Menu `jamesWalker55`

![Image Stack Channels · wiring diagram](../docs-cn/art/node-038.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_a` | `IMAGE` | Image batch |
| Required | `image_b` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-39"></a>

### Integer

Workflow ID `JWInteger` · Menu `jamesWalker55`

![Integer · wiring diagram](../docs-cn/art/node-039.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

<a name="node-40"></a>

### Integer Absolute Value

Workflow ID `JWIntegerAbsolute` · Menu `jamesWalker55`

![Integer Absolute Value · wiring diagram](../docs-cn/art/node-040.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `value` | `INT` | Integer |
| Output 1 | `INT` | `INT` | Integer |

[Node index](nodes.md) · [Previous](ports-03.md) · [Next](ports-05.md)
