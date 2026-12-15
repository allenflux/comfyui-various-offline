# Various · Node reference

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Image Flip](#node-21) | `JWImageFlip` | 2 / 0 | `IMAGE` |
| [Image Levels](#node-22) | `JWImageLevels` | 3 / 0 | `IMAGE` |
| [Image Load RGB](#node-23) | `JWImageLoadRGB` | 1 / 0 | `IMAGE` |
| [Image Load RGB From Clipboard](#node-24) | `JWImageLoadRGBFromClipboard` | 0 / 0 | `IMAGE` |
| [Image Load RGB If Exists](#node-25) | `JWImageLoadRGBIfExists` | 2 / 0 | `IMAGE` |
| [Image Load RGBA](#node-26) | `JWImageLoadRGBA` | 1 / 0 | `IMAGE` · `MASK` |
| [Image Load RGBA From Clipboard](#node-27) | `JWImageLoadRGBA From Clipboard` | 0 / 0 | `IMAGE` · `MASK` |
| [Image Mix](#node-28) | `JWImageMix` | 4 / 0 | `IMAGE` |
| [Image Resize](#node-29) | `JWImageResize` | 4 / 0 | `IMAGE` |
| [Image Resize by Factor](#node-30) | `JWImageResizeByFactor` | 3 / 0 | `IMAGE` |

<a name="node-21"></a>

### Image Flip

Workflow ID `JWImageFlip` · Menu `jamesWalker55`

![Image Flip · wiring diagram](../docs-cn/art/node-021.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `direction` | `COMBO` | `horizontal` / `vertical` |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-22"></a>

### Image Levels

Workflow ID `JWImageLevels` · Menu `jamesWalker55`

![Image Levels · wiring diagram](../docs-cn/art/node-022.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `min` | `FLOAT` | 0.0 to 1.0 |
| Required | `max` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-23"></a>

### Image Load RGB

Workflow ID `JWImageLoadRGB` · Menu `jamesWalker55`

![Image Load RGB · wiring diagram](../docs-cn/art/node-023.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `path` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-24"></a>

### Image Load RGB From Clipboard

Workflow ID `JWImageLoadRGBFromClipboard` · Menu `jamesWalker55`

![Image Load RGB From Clipboard · wiring diagram](../docs-cn/art/node-024.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-25"></a>

### Image Load RGB If Exists

Workflow ID `JWImageLoadRGBIfExists` · Menu `jamesWalker55`

![Image Load RGB If Exists · wiring diagram](../docs-cn/art/node-025.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `default` | `IMAGE` | Image batch |
| Required | `path` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-26"></a>

### Image Load RGBA

Workflow ID `JWImageLoadRGBA` · Menu `jamesWalker55`

![Image Load RGBA · wiring diagram](../docs-cn/art/node-026.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `path` | `STRING` | Text |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-27"></a>

### Image Load RGBA From Clipboard

Workflow ID `JWImageLoadRGBA From Clipboard` · Menu `jamesWalker55`

![Image Load RGBA From Clipboard · wiring diagram](../docs-cn/art/node-027.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Output 1 | `IMAGE` | `IMAGE` | Image batch |
| Output 2 | `MASK` | `MASK` | Mask |

<a name="node-28"></a>

### Image Mix

Workflow ID `JWImageMix` · Menu `jamesWalker55`

![Image Mix · wiring diagram](../docs-cn/art/node-028.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `blend_type` | `COMBO` | Dropdown |
| Required | `factor` | `FLOAT` | 0 to 1 |
| Required | `image_a` | `IMAGE` | Image batch |
| Required | `image_b` | `IMAGE` | Image batch |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-29"></a>

### Image Resize

Workflow ID `JWImageResize` · Menu `jamesWalker55`

![Image Resize · wiring diagram](../docs-cn/art/node-029.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `height` | `INT` | 0 to 99999 |
| Required | `width` | `INT` | 0 to 99999 |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-30"></a>

### Image Resize by Factor

Workflow ID `JWImageResizeByFactor` · Menu `jamesWalker55`

![Image Resize by Factor · wiring diagram](../docs-cn/art/node-030.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `factor` | `FLOAT` | 0 to 99999 |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

[Node index](nodes.md) · [Previous](ports-02.md) · [Next](ports-04.md)
