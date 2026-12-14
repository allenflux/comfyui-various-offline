# Various · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Loop Image Sequence](#node-51) | `JWLoopImageSequence` | 2 / 0 | `IMAGE` |
| [Mask Like Image Size](#node-52) | `JWMaskLikeImageSize` | 2 / 0 | `MASK` |
| [Mask Resize](#node-53) | `JWMaskResize` | 4 / 0 | `MASK` |
| [Mask Sequence From Mask](#node-54) | `JWMaskSequenceFromMask` | 2 / 0 | `MASK_SEQUENCE` |
| [RAFT Estimate](#node-55) | `RAFTEstimate` | 2 / 0 | `RAFT_FLOW` |
| [RAFT Flow to Image](#node-56) | `RAFTFlowToImage` | 1 / 0 | `IMAGE` |
| [RAFT Load Flow from EXR Channels](#node-57) | `RAFTLoadFlowFromEXRChannels` | 5 / 0 | `RAFT_FLOW` |
| [String](#node-58) | `JWString` | 1 / 0 | `STRING` |
| [String (Multiline)](#node-59) | `JWStringMultiline` | 1 / 0 | `STRING` |
| [String Concatenate](#node-60) | `JWStringConcat` | 2 / 0 | `STRING` |

<a name="node-51"></a>

### Loop Image Sequence

工作流标识 `JWLoopImageSequence`　·　菜单 `jamesWalker55`

![Loop Image Sequence · 接线图](art/node-051.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `target_frames` | `INT` | 整数 |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-52"></a>

### Mask Like Image Size

工作流标识 `JWMaskLikeImageSize`　·　菜单 `jamesWalker55`

![Mask Like Image Size · 接线图](art/node-052.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image` | `IMAGE` | 图像批次 |
| 必填 | `value` | `FLOAT` | 0.0 ～ 1.0 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-53"></a>

### Mask Resize

工作流标识 `JWMaskResize`　·　菜单 `jamesWalker55`

![Mask Resize · 接线图](art/node-053.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `height` | `INT` | 0 ～ 99999 |
| 必填 | `width` | `INT` | 0 ～ 99999 |
| 必填 | `interpolation_mode` | `COMBO` | 下拉选项 |
| 输出 1 | `MASK` | `MASK` | 遮罩 |

<a name="node-54"></a>

### Mask Sequence From Mask

工作流标识 `JWMaskSequenceFromMask`　·　菜单 `jamesWalker55`

![Mask Sequence From Mask · 接线图](art/node-054.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `mask` | `MASK` | 遮罩 |
| 必填 | `batch_size` | `INT` | 整数 |
| 输出 1 | `MASK_SEQUENCE` | `MASK_SEQUENCE` | — |

<a name="node-55"></a>

### RAFT Estimate

工作流标识 `RAFTEstimate`　·　菜单 `jamesWalker55`

![RAFT Estimate · 接线图](art/node-055.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `image_a` | `IMAGE` | 图像批次 |
| 必填 | `image_b` | `IMAGE` | 图像批次 |
| 输出 1 | `RAFT_FLOW` | `RAFT_FLOW` | — |

<a name="node-56"></a>

### RAFT Flow to Image

工作流标识 `RAFTFlowToImage`　·　菜单 `jamesWalker55`

![RAFT Flow to Image · 接线图](art/node-056.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `raft_flow` | `RAFT_FLOW` | — |
| 输出 1 | `IMAGE` | `IMAGE` | 图像批次 |

<a name="node-57"></a>

### RAFT Load Flow from EXR Channels

工作流标识 `RAFTLoadFlowFromEXRChannels`　·　菜单 `jamesWalker55`

![RAFT Load Flow from EXR Channels · 接线图](art/node-057.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `path` | `STRING` | 文本 |
| 必填 | `x_channel` | `COMBO` | 下拉选项 |
| 必填 | `y_channel` | `COMBO` | 下拉选项 |
| 必填 | `invert_x` | `COMBO` | 下拉选项 |
| 必填 | `invert_y` | `COMBO` | 下拉选项 |
| 输出 1 | `RAFT_FLOW` | `RAFT_FLOW` | — |

<a name="node-58"></a>

### String

工作流标识 `JWString`　·　菜单 `jamesWalker55`

![String · 接线图](art/node-058.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-59"></a>

### String (Multiline)

工作流标识 `JWStringMultiline`　·　菜单 `jamesWalker55`

![String (Multiline) · 接线图](art/node-059.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `text` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

<a name="node-60"></a>

### String Concatenate

工作流标识 `JWStringConcat`　·　菜单 `jamesWalker55`

![String Concatenate · 接线图](art/node-060.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `a` | `STRING` | 文本 |
| 必填 | `b` | `STRING` | 文本 |
| 输出 1 | `STRING` | `STRING` | 文本 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-05.md)　·　[下一页](ports-07.md)
