# Various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `JWFloatMax`　·　菜单 `jamesWalker55`

![Float Maximum · 接线图](art/node-011.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-12"></a>

### Float Minimum

工作流标识 `JWFloatMin`　·　菜单 `jamesWalker55`

![Float Minimum · 接线图](art/node-012.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-13"></a>

### Float Multiply

工作流标识 `JWFloatMul`　·　菜单 `jamesWalker55`

![Float Multiply · 接线图](art/node-013.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-14"></a>

### Float Subtract

工作流标识 `JWFloatSub`　·　菜单 `jamesWalker55`

![Float Subtract · 接线图](art/node-014.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-15"></a>

### Float to Integer

工作流标识 `JWFloatToInteger`　·　菜单 `jamesWalker55`

![Float to Integer · 接线图](art/node-015.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 必填 | `mode` | `COMBO` | `round` / `floor` / `ceiling` |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-16"></a>

### Float to String

工作流标识 `JWFloatToString`　·　菜单 `jamesWalker55`

![Float to String · 接线图](art/node-016.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 必填 | `format_string` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-17"></a>

### Get Image Batch Count

工作流标识 `JWImageBatchCount`　·　菜单 `jamesWalker55`

![Get Image Batch Count · 接线图](art/node-017.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 输出 1 | `INT` | `INT` | 整数 |

<a name="node-18"></a>

### Image Contrast

工作流标识 `JWImageContrast`　·　菜单 `jamesWalker55`

![Image Contrast · 接线图](art/node-018.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `factor` | `FLOAT` | 0.0 ～ 2.0 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-19"></a>

### Image Crop to Closest SDXL Resolution

工作流标识 `JWImageCropToClosestSDXLResolution`　·　菜单 `jamesWalker55`

![Image Crop to Closest SDXL Resolution · 接线图](art/node-019.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |
| 输出 2 | `WIDTH` | `INT` | 整数 |
| 输出 3 | `HEIGHT` | `INT` | 整数 |

<a name="node-20"></a>

### Image Extract From Batch

工作流标识 `JWImageExtractFromBatch`　·　菜单 `jamesWalker55`

![Image Extract From Batch · 接线图](art/node-020.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `index` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)　·　[下一页](ports-03.md)
