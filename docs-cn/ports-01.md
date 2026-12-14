# Various · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply Mask Sequence to Latent](#node-1) | `JWMaskSequenceApplyToLatent` | 2 / 0 | `LATENT` |
| [Batch Load Image Sequence](#node-2) | `JWLoadImageSequence` | 4 / 0 | `IMAGE` |
| [Batch Load Image Sequence With Stop Index](#node-3) | `JWLoadImageSequenceWithStopIndex` | 5 / 0 | `IMAGE` |
| [Batch Save Image Sequence](#node-4) | `JWSaveImageSequence` | 4 / 0 | 执行终点 |
| [Datetime String](#node-5) | `JWDatetimeString` | 1 / 0 | `STRING` |
| [Extract Image Sequence From Batch](#node-6) | `JWImageSequenceExtractFromBatch` | 4 / 0 | `IMAGE` |
| [Float](#node-7) | `JWFloat` | 1 / 0 | `FLOAT` |
| [Float Absolute Value](#node-8) | `JWFloatAbsolute` | 1 / 0 | `FLOAT` |
| [Float Add](#node-9) | `JWFloatAdd` | 2 / 0 | `FLOAT` |
| [Float Divide](#node-10) | `JWFloatDiv` | 2 / 0 | `FLOAT` |

<a name="node-1"></a>

### Apply Mask Sequence to Latent

工作流标识 `JWMaskSequenceApplyToLatent`　·　菜单 `jamesWalker55`

![Apply Mask Sequence to Latent · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `samples` | `LATENT` | 潜空间样本 |
| 必填 | `mask_sequence` | `MASK_SEQUENCE` | — |
| 输出 1 | `LATENT` | `LATENT` | 潜空间样本 |

<a name="node-2"></a>

### Batch Load Image Sequence

工作流标识 `JWLoadImageSequence`　·　菜单 `jamesWalker55`

![Batch Load Image Sequence · 接线图](art/node-002.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path_pattern` | `STRING` | 文本 |
| 必填 | `start_index` | `INT` | 整数 |
| 必填 | `frame_count` | `INT` | 整数 |
| 必填 | `ignore_missing_images` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-3"></a>

### Batch Load Image Sequence With Stop Index

工作流标识 `JWLoadImageSequenceWithStopIndex`　·　菜单 `jamesWalker55`

![Batch Load Image Sequence With Stop Index · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path_pattern` | `STRING` | 文本 |
| 必填 | `start_index` | `INT` | 0 ～ 999999 |
| 必填 | `stop_index` | `INT` | 1 ～ 999999 |
| 必填 | `inclusive` | `COMBO` | 下拉选项 |
| 必填 | `ignore_missing_images` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-4"></a>

### Batch Save Image Sequence

工作流标识 `JWSaveImageSequence`　·　菜单 `jamesWalker55`

![Batch Save Image Sequence · 接线图](art/node-004.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `path_pattern` | `STRING` | 文本 |
| 必填 | `start_index` | `INT` | 整数 |
| 必填 | `overwrite` | `COMBO` | 下拉选项 |

可作为工作流执行终点。

<a name="node-5"></a>

### Datetime String

工作流标识 `JWDatetimeString`　·　菜单 `jamesWalker55`

![Datetime String · 接线图](art/node-005.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `format` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-6"></a>

### Extract Image Sequence From Batch

工作流标识 `JWImageSequenceExtractFromBatch`　·　菜单 `jamesWalker55`

![Extract Image Sequence From Batch · 接线图](art/node-006.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `i_start` | `INT` | 整数 |
| 必填 | `i_stop` | `INT` | 整数 |
| 必填 | `inclusive` | `COMBO` | 下拉选项 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-7"></a>

### Float

工作流标识 `JWFloat`　·　菜单 `jamesWalker55`

![Float · 接线图](art/node-007.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-8"></a>

### Float Absolute Value

工作流标识 `JWFloatAbsolute`　·　菜单 `jamesWalker55`

![Float Absolute Value · 接线图](art/node-008.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `value` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-9"></a>

### Float Add

工作流标识 `JWFloatAdd`　·　菜单 `jamesWalker55`

![Float Add · 接线图](art/node-009.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

<a name="node-10"></a>

### Float Divide

工作流标识 `JWFloatDiv`　·　菜单 `jamesWalker55`

![Float Divide · 接线图](art/node-010.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `FLOAT` | 浮点数 |
| 必填 | `b` | `FLOAT` | 浮点数 |
| 输出 1 | `FLOAT` | `FLOAT` | 浮点数 |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
