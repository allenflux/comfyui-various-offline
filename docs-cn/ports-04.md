# Various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Image Resize by Longer Side](#node-31) | `JWImageResizeByLongerSide` | 3 / 0 | `IMAGE` |
| [Image Resize by Shorter Side](#node-32) | `JWImageResizeByShorterSide` | 3 / 0 | `IMAGE` |
| [Image Resize to Closest SDXL Resolution](#node-33) | `JWImageResizeToClosestSDXLResolution` | 2 / 0 | `IMAGE` · `INT` |
| [Image Resize to Megapixels](#node-34) | `JWImageResizeToMegapixels` | 4 / 0 | `IMAGE` · `INT` |
| [Image Resize to Square](#node-35) | `JWImageResizeToSquare` | 3 / 0 | `IMAGE` |
| [Image Saturation](#node-36) | `JWImageSaturation` | 2 / 0 | `IMAGE` |
| [Image Save To Path](#node-37) | `JWImageSaveToPath` | 3 / 0 | 执行终点 |
| [Image Stack Channels](#node-38) | `JWImageStackChannels` | 2 / 0 | `IMAGE` |
| [Integer](#node-39) | `JWInteger` | 1 / 0 | `INT` |
| [Integer Absolute Value](#node-40) | `JWIntegerAbsolute` | 1 / 0 | `INT` |

<a name="node-31"></a>

### Image Resize by Longer Side

工作流标识 `JWImageResizeByLongerSide`　·　菜单 `jamesWalker55`

![Image Resize by Longer Side · 接线图](art/node-031.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-32"></a>

### Image Resize by Shorter Side

工作流标识 `JWImageResizeByShorterSide`　·　菜单 `jamesWalker55`

![Image Resize by Shorter Side · 接线图](art/node-032.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-33"></a>

### Image Resize to Closest SDXL Resolution

工作流标识 `JWImageResizeToClosestSDXLResolution`　·　菜单 `jamesWalker55`

![Image Resize to Closest SDXL Resolution · 接线图](art/node-033.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `WIDTH` | `INT` | 整数 |
| 输出 3 | `HEIGHT` | `INT` | 整数 |

<a name="node-34"></a>

### Image Resize to Megapixels

工作流标识 `JWImageResizeToMegapixels`　·　菜单 `jamesWalker55`

![Image Resize to Megapixels · 接线图](art/node-034.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `megapixels` | `FLOAT` | 0.01 ～ 99999.0 |
| 必填 | `divisible_by` | `INT` | 1 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `WIDTH` | `INT` | 整数 |
| 输出 3 | `HEIGHT` | `INT` | 整数 |

<a name="node-35"></a>

### Image Resize to Square

工作流标识 `JWImageResizeToSquare`　·　菜单 `jamesWalker55`

![Image Resize to Square · 接线图](art/node-035.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `size` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-36"></a>

### Image Saturation

工作流标识 `JWImageSaturation`　·　菜单 `jamesWalker55`

![Image Saturation · 接线图](art/node-036.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `factor` | `FLOAT` | 0.0 ～ 2.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-37"></a>

### Image Save To Path

工作流标识 `JWImageSaveToPath`　·　菜单 `jamesWalker55`

![Image Save To Path · 接线图](art/node-037.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `overwrite` | `COMBO` | 下拉选项 |

可作为工作流执行终点。

<a name="node-38"></a>

### Image Stack Channels

工作流标识 `JWImageStackChannels`　·　菜单 `jamesWalker55`

![Image Stack Channels · 接线图](art/node-038.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_a` | `IMAGE` | 图像批次 |
| 必填 | `image_b` | `IMAGE` | 图像批次 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-39"></a>

### Integer

工作流标识 `JWInteger`　·　菜单 `jamesWalker55`

![Integer · 接线图](art/node-039.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-40"></a>

### Integer Absolute Value

工作流标识 `JWIntegerAbsolute`　·　菜单 `jamesWalker55`

![Integer Absolute Value · 接线图](art/node-040.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `INT` | 整数 |
| 输出 1 | `INT` | `INT` | 整数 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-03.md)　·　[下一页](ports-05.md)
