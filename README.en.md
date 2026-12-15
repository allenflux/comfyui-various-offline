# Various

[简体中文](README.md) · English

## About

Count and extract frames from image batches, convert numeric values, and crop or resize images to common SDXL resolutions.

**Features**

- Image selection by batch index
- Cropping and resizing to the nearest SDXL aspect ratio
- Numeric operations and type conversion

<details>
<summary>Supported options for common parameters</summary>

- [Image Crop to Closest SDXL Resolution](docs-en/ports-02.md#node-19) · `interpolation_mode`  
  `bicubic` · `bilinear` · `nearest` · `nearest exact`

</details>

<a name="catalog"></a>

[Browse all 66 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Extract and crop a frame by index</summary>

1. Load an image batch.
2. Read the batch length.
3. Extract a frame by index.
4. Crop to the desired aspect ratio.

Nodes · [Get Image Batch Count](docs-en/ports-02.md#node-17) · [Image Extract From Batch](docs-en/ports-02.md#node-20) · [Image Crop to Closest SDXL Resolution](docs-en/ports-02.md#node-19)

![Extract and crop a frame by index (Chinese diagram)](docs-cn/art/workflow.svg)

![Get Image Batch Count wiring diagram](docs-cn/art/node-017.svg)

</details>

<details>
<summary>Downscale with bilinear interpolation</summary>

The `bilinear` interpolation mode scales both dimensions of a `96 × 64` image to `75%` of their original size.

Example node · [Image Resize](docs-en/ports-03.md#node-29)

![Downscale with bilinear interpolation](docs-cn/art/node-029.svg)

</details>

## ComfyUI workflow

[Downscale with bilinear interpolation · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/158-jw-resize.json)

The preview should measure `72 × 48` pixels.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-various-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Image Extract From Batch`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [Original documentation](README.md#original)
