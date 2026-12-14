<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="Various · 从图像批次中抽帧并裁剪画幅"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/158-jw-resize.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

为工作流提供数值运算、类型转换和图像批次处理。可以读取批次长度、按序号抽帧，或把画面裁到合适的 SDXL 分辨率后继续采样。

## 使用示例

![载入图像批次 → 读取批次长度 → 按序号提取单帧 → 裁到合适的画幅](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **1.0.3**　·　**66** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-various-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Apply Mask Sequence to Latent**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply Mask Sequence to Latent](docs-cn/ports-01.md#node-1) | `JWMaskSequenceApplyToLatent` | 2 / 0 | `LATENT` |
| [Batch Load Image Sequence](docs-cn/ports-01.md#node-2) | `JWLoadImageSequence` | 4 / 0 | `IMAGE` |
| [Batch Load Image Sequence With Stop Index](docs-cn/ports-01.md#node-3) | `JWLoadImageSequenceWithStopIndex` | 5 / 0 | `IMAGE` |
| [Batch Save Image Sequence](docs-cn/ports-01.md#node-4) | `JWSaveImageSequence` | 4 / 0 | 执行终点 |
| [Datetime String](docs-cn/ports-01.md#node-5) | `JWDatetimeString` | 1 / 0 | `STRING` |
| [Extract Image Sequence From Batch](docs-cn/ports-01.md#node-6) | `JWImageSequenceExtractFromBatch` | 4 / 0 | `IMAGE` |
| [Float](docs-cn/ports-01.md#node-7) | `JWFloat` | 1 / 0 | `FLOAT` |
| [Float Absolute Value](docs-cn/ports-01.md#node-8) | `JWFloatAbsolute` | 1 / 0 | `FLOAT` |
| [Float Add](docs-cn/ports-01.md#node-9) | `JWFloatAdd` | 2 / 0 | `FLOAT` |
| [Float Divide](docs-cn/ports-01.md#node-10) | `JWFloatDiv` | 2 / 0 | `FLOAT` |
| [Float Maximum](docs-cn/ports-02.md#node-11) | `JWFloatMax` | 2 / 0 | `FLOAT` |
| [Float Minimum](docs-cn/ports-02.md#node-12) | `JWFloatMin` | 2 / 0 | `FLOAT` |
| [Float Multiply](docs-cn/ports-02.md#node-13) | `JWFloatMul` | 2 / 0 | `FLOAT` |
| [Float Subtract](docs-cn/ports-02.md#node-14) | `JWFloatSub` | 2 / 0 | `FLOAT` |
| [Float to Integer](docs-cn/ports-02.md#node-15) | `JWFloatToInteger` | 2 / 0 | `INT` |
| [Float to String](docs-cn/ports-02.md#node-16) | `JWFloatToString` | 2 / 0 | `STRING` |
| [Get Image Batch Count](docs-cn/ports-02.md#node-17) | `JWImageBatchCount` | 1 / 0 | `INT` |
| [Image Contrast](docs-cn/ports-02.md#node-18) | `JWImageContrast` | 2 / 0 | `IMAGE` |
| [Image Crop to Closest SDXL Resolution](docs-cn/ports-02.md#node-19) | `JWImageCropToClosestSDXLResolution` | 2 / 0 | `IMAGE` · `INT` |
| [Image Extract From Batch](docs-cn/ports-02.md#node-20) | `JWImageExtractFromBatch` | 2 / 0 | `IMAGE` |
| [Image Flip](docs-cn/ports-03.md#node-21) | `JWImageFlip` | 2 / 0 | `IMAGE` |
| [Image Levels](docs-cn/ports-03.md#node-22) | `JWImageLevels` | 3 / 0 | `IMAGE` |
| [Image Load RGB](docs-cn/ports-03.md#node-23) | `JWImageLoadRGB` | 1 / 0 | `IMAGE` |
| [Image Load RGB From Clipboard](docs-cn/ports-03.md#node-24) | `JWImageLoadRGBFromClipboard` | 0 / 0 | `IMAGE` |
| [Image Load RGB If Exists](docs-cn/ports-03.md#node-25) | `JWImageLoadRGBIfExists` | 2 / 0 | `IMAGE` |
| [Image Load RGBA](docs-cn/ports-03.md#node-26) | `JWImageLoadRGBA` | 1 / 0 | `IMAGE` · `MASK` |
| [Image Load RGBA From Clipboard](docs-cn/ports-03.md#node-27) | `JWImageLoadRGBA From Clipboard` | 0 / 0 | `IMAGE` · `MASK` |
| [Image Mix](docs-cn/ports-03.md#node-28) | `JWImageMix` | 4 / 0 | `IMAGE` |
| [Image Resize](docs-cn/ports-03.md#node-29) | `JWImageResize` | 4 / 0 | `IMAGE` |
| [Image Resize by Factor](docs-cn/ports-03.md#node-30) | `JWImageResizeByFactor` | 3 / 0 | `IMAGE` |
| [Image Resize by Longer Side](docs-cn/ports-04.md#node-31) | `JWImageResizeByLongerSide` | 3 / 0 | `IMAGE` |
| [Image Resize by Shorter Side](docs-cn/ports-04.md#node-32) | `JWImageResizeByShorterSide` | 3 / 0 | `IMAGE` |
| [Image Resize to Closest SDXL Resolution](docs-cn/ports-04.md#node-33) | `JWImageResizeToClosestSDXLResolution` | 2 / 0 | `IMAGE` · `INT` |
| [Image Resize to Megapixels](docs-cn/ports-04.md#node-34) | `JWImageResizeToMegapixels` | 4 / 0 | `IMAGE` · `INT` |
| [Image Resize to Square](docs-cn/ports-04.md#node-35) | `JWImageResizeToSquare` | 3 / 0 | `IMAGE` |
| [Image Saturation](docs-cn/ports-04.md#node-36) | `JWImageSaturation` | 2 / 0 | `IMAGE` |
| [Image Save To Path](docs-cn/ports-04.md#node-37) | `JWImageSaveToPath` | 3 / 0 | 执行终点 |
| [Image Stack Channels](docs-cn/ports-04.md#node-38) | `JWImageStackChannels` | 2 / 0 | `IMAGE` |
| [Integer](docs-cn/ports-04.md#node-39) | `JWInteger` | 1 / 0 | `INT` |
| [Integer Absolute Value](docs-cn/ports-04.md#node-40) | `JWIntegerAbsolute` | 1 / 0 | `INT` |
| [Integer Add](docs-cn/ports-05.md#node-41) | `JWIntegerAdd` | 2 / 0 | `INT` |
| [Integer Divide](docs-cn/ports-05.md#node-42) | `JWIntegerDiv` | 2 / 0 | `FLOAT` |
| [Integer Maximum](docs-cn/ports-05.md#node-43) | `JWIntegerMax` | 2 / 0 | `INT` |
| [Integer Minimum](docs-cn/ports-05.md#node-44) | `JWIntegerMin` | 2 / 0 | `INT` |
| [Integer Multiply](docs-cn/ports-05.md#node-45) | `JWIntegerMul` | 2 / 0 | `INT` |
| [Integer Subtract](docs-cn/ports-05.md#node-46) | `JWIntegerSub` | 2 / 0 | `INT` |
| [Integer to Float](docs-cn/ports-05.md#node-47) | `JWIntegerToFloat` | 1 / 0 | `FLOAT` |
| [Integer to String](docs-cn/ports-05.md#node-48) | `JWIntegerToString` | 2 / 0 | `STRING` |
| [Join Mask Sequence](docs-cn/ports-05.md#node-49) | `JWMaskSequenceJoin` | 2 / 0 | `MASK_SEQUENCE` |
| [Load Images From String](docs-cn/ports-05.md#node-50) | `JWLoadImagesFromString` | 2 / 0 | `IMAGE` |
| [Loop Image Sequence](docs-cn/ports-06.md#node-51) | `JWLoopImageSequence` | 2 / 0 | `IMAGE` |
| [Mask Like Image Size](docs-cn/ports-06.md#node-52) | `JWMaskLikeImageSize` | 2 / 0 | `MASK` |
| [Mask Resize](docs-cn/ports-06.md#node-53) | `JWMaskResize` | 4 / 0 | `MASK` |
| [Mask Sequence From Mask](docs-cn/ports-06.md#node-54) | `JWMaskSequenceFromMask` | 2 / 0 | `MASK_SEQUENCE` |
| [RAFT Estimate](docs-cn/ports-06.md#node-55) | `RAFTEstimate` | 2 / 0 | `RAFT_FLOW` |
| [RAFT Flow to Image](docs-cn/ports-06.md#node-56) | `RAFTFlowToImage` | 1 / 0 | `IMAGE` |
| [RAFT Load Flow from EXR Channels](docs-cn/ports-06.md#node-57) | `RAFTLoadFlowFromEXRChannels` | 5 / 0 | `RAFT_FLOW` |
| [String](docs-cn/ports-06.md#node-58) | `JWString` | 1 / 0 | `STRING` |
| [String (Multiline)](docs-cn/ports-06.md#node-59) | `JWStringMultiline` | 1 / 0 | `STRING` |
| [String Concatenate](docs-cn/ports-06.md#node-60) | `JWStringConcat` | 2 / 0 | `STRING` |
| [String Get Line](docs-cn/ports-07.md#node-61) | `JWStringGetLine` | 2 / 0 | `STRING` |
| [String Replace](docs-cn/ports-07.md#node-62) | `JWStringReplace` | 3 / 0 | `STRING` |
| [String Split](docs-cn/ports-07.md#node-63) | `JWStringSplit` | 3 / 0 | `STRING` |
| [String to Float](docs-cn/ports-07.md#node-64) | `JWStringToFloat` | 1 / 0 | `FLOAT` |
| [String to Integer](docs-cn/ports-07.md#node-65) | `JWStringToInteger` | 1 / 0 | `INT` |
| [String Unescape](docs-cn/ports-07.md#node-66) | `JWStringUnescape` | 1 / 0 | `STRING` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-various-offline

Offline-ready, memory-guarded repackaging of [comfyui-various](https://github.com/jamesWalker55/comfyui-various) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`19` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
