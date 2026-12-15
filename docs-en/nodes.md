# Various · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### jamesWalker55

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Mask Sequence to Latent](ports-01.md#node-1) | `JWMaskSequenceApplyToLatent` | 2 / 0 | `LATENT` |
| [Batch Load Image Sequence](ports-01.md#node-2) | `JWLoadImageSequence` | 4 / 0 | `IMAGE` |
| [Batch Load Image Sequence With Stop Index](ports-01.md#node-3) | `JWLoadImageSequenceWithStopIndex` | 5 / 0 | `IMAGE` |
| [Batch Save Image Sequence](ports-01.md#node-4) | `JWSaveImageSequence` | 4 / 0 | Output node |
| [Datetime String](ports-01.md#node-5) | `JWDatetimeString` | 1 / 0 | `STRING` |
| [Extract Image Sequence From Batch](ports-01.md#node-6) | `JWImageSequenceExtractFromBatch` | 4 / 0 | `IMAGE` |
| [Float](ports-01.md#node-7) | `JWFloat` | 1 / 0 | `FLOAT` |
| [Float Absolute Value](ports-01.md#node-8) | `JWFloatAbsolute` | 1 / 0 | `FLOAT` |
| [Float Add](ports-01.md#node-9) | `JWFloatAdd` | 2 / 0 | `FLOAT` |
| [Float Divide](ports-01.md#node-10) | `JWFloatDiv` | 2 / 0 | `FLOAT` |
| [Float Maximum](ports-02.md#node-11) | `JWFloatMax` | 2 / 0 | `FLOAT` |
| [Float Minimum](ports-02.md#node-12) | `JWFloatMin` | 2 / 0 | `FLOAT` |
| [Float Multiply](ports-02.md#node-13) | `JWFloatMul` | 2 / 0 | `FLOAT` |
| [Float Subtract](ports-02.md#node-14) | `JWFloatSub` | 2 / 0 | `FLOAT` |
| [Float to Integer](ports-02.md#node-15) | `JWFloatToInteger` | 2 / 0 | `INT` |
| [Float to String](ports-02.md#node-16) | `JWFloatToString` | 2 / 0 | `STRING` |
| [Get Image Batch Count](ports-02.md#node-17) | `JWImageBatchCount` | 1 / 0 | `INT` |
| [Image Contrast](ports-02.md#node-18) | `JWImageContrast` | 2 / 0 | `IMAGE` |
| [Image Crop to Closest SDXL Resolution](ports-02.md#node-19) | `JWImageCropToClosestSDXLResolution` | 2 / 0 | `IMAGE` · `INT` |
| [Image Extract From Batch](ports-02.md#node-20) | `JWImageExtractFromBatch` | 2 / 0 | `IMAGE` |
| [Image Flip](ports-03.md#node-21) | `JWImageFlip` | 2 / 0 | `IMAGE` |
| [Image Levels](ports-03.md#node-22) | `JWImageLevels` | 3 / 0 | `IMAGE` |
| [Image Load RGB](ports-03.md#node-23) | `JWImageLoadRGB` | 1 / 0 | `IMAGE` |
| [Image Load RGB From Clipboard](ports-03.md#node-24) | `JWImageLoadRGBFromClipboard` | 0 / 0 | `IMAGE` |
| [Image Load RGB If Exists](ports-03.md#node-25) | `JWImageLoadRGBIfExists` | 2 / 0 | `IMAGE` |
| [Image Load RGBA](ports-03.md#node-26) | `JWImageLoadRGBA` | 1 / 0 | `IMAGE` · `MASK` |
| [Image Load RGBA From Clipboard](ports-03.md#node-27) | `JWImageLoadRGBA From Clipboard` | 0 / 0 | `IMAGE` · `MASK` |
| [Image Mix](ports-03.md#node-28) | `JWImageMix` | 4 / 0 | `IMAGE` |
| [Image Resize](ports-03.md#node-29) | `JWImageResize` | 4 / 0 | `IMAGE` |
| [Image Resize by Factor](ports-03.md#node-30) | `JWImageResizeByFactor` | 3 / 0 | `IMAGE` |
| [Image Resize by Longer Side](ports-04.md#node-31) | `JWImageResizeByLongerSide` | 3 / 0 | `IMAGE` |
| [Image Resize by Shorter Side](ports-04.md#node-32) | `JWImageResizeByShorterSide` | 3 / 0 | `IMAGE` |
| [Image Resize to Closest SDXL Resolution](ports-04.md#node-33) | `JWImageResizeToClosestSDXLResolution` | 2 / 0 | `IMAGE` · `INT` |
| [Image Resize to Megapixels](ports-04.md#node-34) | `JWImageResizeToMegapixels` | 4 / 0 | `IMAGE` · `INT` |
| [Image Resize to Square](ports-04.md#node-35) | `JWImageResizeToSquare` | 3 / 0 | `IMAGE` |
| [Image Saturation](ports-04.md#node-36) | `JWImageSaturation` | 2 / 0 | `IMAGE` |
| [Image Save To Path](ports-04.md#node-37) | `JWImageSaveToPath` | 3 / 0 | Output node |
| [Image Stack Channels](ports-04.md#node-38) | `JWImageStackChannels` | 2 / 0 | `IMAGE` |
| [Integer](ports-04.md#node-39) | `JWInteger` | 1 / 0 | `INT` |
| [Integer Absolute Value](ports-04.md#node-40) | `JWIntegerAbsolute` | 1 / 0 | `INT` |
| [Integer Add](ports-05.md#node-41) | `JWIntegerAdd` | 2 / 0 | `INT` |
| [Integer Divide](ports-05.md#node-42) | `JWIntegerDiv` | 2 / 0 | `FLOAT` |
| [Integer Maximum](ports-05.md#node-43) | `JWIntegerMax` | 2 / 0 | `INT` |
| [Integer Minimum](ports-05.md#node-44) | `JWIntegerMin` | 2 / 0 | `INT` |
| [Integer Multiply](ports-05.md#node-45) | `JWIntegerMul` | 2 / 0 | `INT` |
| [Integer Subtract](ports-05.md#node-46) | `JWIntegerSub` | 2 / 0 | `INT` |
| [Integer to Float](ports-05.md#node-47) | `JWIntegerToFloat` | 1 / 0 | `FLOAT` |
| [Integer to String](ports-05.md#node-48) | `JWIntegerToString` | 2 / 0 | `STRING` |
| [Join Mask Sequence](ports-05.md#node-49) | `JWMaskSequenceJoin` | 2 / 0 | `MASK_SEQUENCE` |
| [Load Images From String](ports-05.md#node-50) | `JWLoadImagesFromString` | 2 / 0 | `IMAGE` |
| [Loop Image Sequence](ports-06.md#node-51) | `JWLoopImageSequence` | 2 / 0 | `IMAGE` |
| [Mask Like Image Size](ports-06.md#node-52) | `JWMaskLikeImageSize` | 2 / 0 | `MASK` |
| [Mask Resize](ports-06.md#node-53) | `JWMaskResize` | 4 / 0 | `MASK` |
| [Mask Sequence From Mask](ports-06.md#node-54) | `JWMaskSequenceFromMask` | 2 / 0 | `MASK_SEQUENCE` |
| [RAFT Estimate](ports-06.md#node-55) | `RAFTEstimate` | 2 / 0 | `RAFT_FLOW` |
| [RAFT Flow to Image](ports-06.md#node-56) | `RAFTFlowToImage` | 1 / 0 | `IMAGE` |
| [RAFT Load Flow from EXR Channels](ports-06.md#node-57) | `RAFTLoadFlowFromEXRChannels` | 5 / 0 | `RAFT_FLOW` |
| [String](ports-06.md#node-58) | `JWString` | 1 / 0 | `STRING` |
| [String (Multiline)](ports-06.md#node-59) | `JWStringMultiline` | 1 / 0 | `STRING` |
| [String Concatenate](ports-06.md#node-60) | `JWStringConcat` | 2 / 0 | `STRING` |
| [String Get Line](ports-07.md#node-61) | `JWStringGetLine` | 2 / 0 | `STRING` |
| [String Replace](ports-07.md#node-62) | `JWStringReplace` | 3 / 0 | `STRING` |
| [String Split](ports-07.md#node-63) | `JWStringSplit` | 3 / 0 | `STRING` |
| [String to Float](ports-07.md#node-64) | `JWStringToFloat` | 1 / 0 | `FLOAT` |
| [String to Integer](ports-07.md#node-65) | `JWStringToInteger` | 1 / 0 | `INT` |
| [String Unescape](ports-07.md#node-66) | `JWStringUnescape` | 1 / 0 | `STRING` |
