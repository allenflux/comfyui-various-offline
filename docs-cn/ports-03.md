# Various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `JWImageFlip`　·　菜单 `jamesWalker55`

![Image Flip · 接线图](art/node-021.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `direction` | `COMBO` | `horizontal` / `vertical` |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-22"></a>

### Image Levels

工作流标识 `JWImageLevels`　·　菜单 `jamesWalker55`

![Image Levels · 接线图](art/node-022.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `min` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `max` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-23"></a>

### Image Load RGB

工作流标识 `JWImageLoadRGB`　·　菜单 `jamesWalker55`

![Image Load RGB · 接线图](art/node-023.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-24"></a>

### Image Load RGB From Clipboard

工作流标识 `JWImageLoadRGBFromClipboard`　·　菜单 `jamesWalker55`

![Image Load RGB From Clipboard · 接线图](art/node-024.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-25"></a>

### Image Load RGB If Exists

工作流标识 `JWImageLoadRGBIfExists`　·　菜单 `jamesWalker55`

![Image Load RGB If Exists · 接线图](art/node-025.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `default` | `IMAGE` | 图像批次 |
| 必填 | `path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-26"></a>

### Image Load RGBA

工作流标识 `JWImageLoadRGBA`　·　菜单 `jamesWalker55`

![Image Load RGBA · 接线图](art/node-026.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-27"></a>

### Image Load RGBA From Clipboard

工作流标识 `JWImageLoadRGBA From Clipboard`　·　菜单 `jamesWalker55`

![Image Load RGBA From Clipboard · 接线图](art/node-027.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `MASK` | `MASK` | 遮罩 |

<a name="node-28"></a>

### Image Mix

工作流标识 `JWImageMix`　·　菜单 `jamesWalker55`

![Image Mix · 接线图](art/node-028.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `blend_type` | `COMBO` | 下拉选项 |
| 必填 | `factor` | `FLOAT` | 0 ～ 1 |
| 必填 | `image_a` | `IMAGE` | 图像批次 |
| 必填 | `image_b` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-29"></a>

### Image Resize

工作流标识 `JWImageResize`　·　菜单 `jamesWalker55`

![Image Resize · 接线图](art/node-029.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `height` | `INT` | 0 ～ 99999 |
| 必填 | `width` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-30"></a>

### Image Resize by Factor

工作流标识 `JWImageResizeByFactor`　·　菜单 `jamesWalker55`

![Image Resize by Factor · 接线图](art/node-030.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `factor` | `FLOAT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-02.md)　·　[下一页](ports-04.md)
