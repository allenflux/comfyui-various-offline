# Various · Node reference

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `JWLoopImageSequence` · Menu `jamesWalker55`

![Loop Image Sequence · wiring diagram](../docs-cn/art/node-051.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `images` | `IMAGE` | Image batch |
| Required | `target_frames` | `INT` | Integer |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-52"></a>

### Mask Like Image Size

Workflow ID `JWMaskLikeImageSize` · Menu `jamesWalker55`

![Mask Like Image Size · wiring diagram](../docs-cn/art/node-052.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image` | `IMAGE` | Image batch |
| Required | `value` | `FLOAT` | 0.0 to 1.0 |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-53"></a>

### Mask Resize

Workflow ID `JWMaskResize` · Menu `jamesWalker55`

![Mask Resize · wiring diagram](../docs-cn/art/node-053.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `height` | `INT` | 0 to 99999 |
| Required | `width` | `INT` | 0 to 99999 |
| Required | `interpolation_mode` | `COMBO` | Dropdown |
| Output 1 | `MASK` | `MASK` | Mask |

<a name="node-54"></a>

### Mask Sequence From Mask

Workflow ID `JWMaskSequenceFromMask` · Menu `jamesWalker55`

![Mask Sequence From Mask · wiring diagram](../docs-cn/art/node-054.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `mask` | `MASK` | Mask |
| Required | `batch_size` | `INT` | Integer |
| Output 1 | `MASK_SEQUENCE` | `MASK_SEQUENCE` | — |

<a name="node-55"></a>

### RAFT Estimate

Workflow ID `RAFTEstimate` · Menu `jamesWalker55`

![RAFT Estimate · wiring diagram](../docs-cn/art/node-055.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `image_a` | `IMAGE` | Image batch |
| Required | `image_b` | `IMAGE` | Image batch |
| Output 1 | `RAFT_FLOW` | `RAFT_FLOW` | — |

<a name="node-56"></a>

### RAFT Flow to Image

Workflow ID `RAFTFlowToImage` · Menu `jamesWalker55`

![RAFT Flow to Image · wiring diagram](../docs-cn/art/node-056.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `raft_flow` | `RAFT_FLOW` | — |
| Output 1 | `IMAGE` | `IMAGE` | Image batch |

<a name="node-57"></a>

### RAFT Load Flow from EXR Channels

Workflow ID `RAFTLoadFlowFromEXRChannels` · Menu `jamesWalker55`

![RAFT Load Flow from EXR Channels · wiring diagram](../docs-cn/art/node-057.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `path` | `STRING` | Text |
| Required | `x_channel` | `COMBO` | Dropdown |
| Required | `y_channel` | `COMBO` | Dropdown |
| Required | `invert_x` | `COMBO` | Dropdown |
| Required | `invert_y` | `COMBO` | Dropdown |
| Output 1 | `RAFT_FLOW` | `RAFT_FLOW` | — |

<a name="node-58"></a>

### String

Workflow ID `JWString` · Menu `jamesWalker55`

![String · wiring diagram](../docs-cn/art/node-058.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-59"></a>

### String (Multiline)

Workflow ID `JWStringMultiline` · Menu `jamesWalker55`

![String (Multiline) · wiring diagram](../docs-cn/art/node-059.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `text` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

<a name="node-60"></a>

### String Concatenate

Workflow ID `JWStringConcat` · Menu `jamesWalker55`

![String Concatenate · wiring diagram](../docs-cn/art/node-060.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `a` | `STRING` | Text |
| Required | `b` | `STRING` | Text |
| Output 1 | `STRING` | `STRING` | Text |

[Node index](nodes.md) · [Previous](ports-05.md) · [Next](ports-07.md)
