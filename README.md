# Various

简体中文 · [English](README.en.md)

## 简介

为工作流提供数值运算、类型转换和图像批次处理。

**主要功能**

- 按索引提取批次中的指定图像
- 按最接近的 SDXL 画幅比例裁剪和缩放
- 支持数值运算和数据类型转换

<details>
<summary>常用参数的可选值</summary>

- [Image Crop to Closest SDXL Resolution](docs-cn/ports-02.md#node-19) · `interpolation_mode`  
  `bicubic` · `bilinear` · `nearest` · `nearest exact`

</details>

<a name="catalog"></a>

[查看全部 66 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>按序号抽帧并裁剪画面</summary>

从图像批次中选取单帧时，先读取批次长度，再按序号提取目标画面。接下来可以裁到最接近的目标画幅，作为后续采样的输入。

相关节点　[Get Image Batch Count](docs-cn/ports-02.md#node-17) · [Image Extract From Batch](docs-cn/ports-02.md#node-20) · [Image Crop to Closest SDXL Resolution](docs-cn/ports-02.md#node-19)

![按序号抽帧并裁剪画面](docs-cn/art/workflow.svg)

![Get Image Batch Count 接线图](docs-cn/art/node-017.svg)

</details>

<details>
<summary>双线性缩小图像</summary>

用 `bilinear` 插值将 `96 × 64` 图像的宽高都缩至原来的 `75%`。

示例节点　[Image Resize](docs-cn/ports-03.md#node-29)

![双线性缩小图像](docs-cn/art/node-029.svg)

</details>

## ComfyUI 工作流

[双线性缩小图像 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/158-jw-resize.json)

预览图尺寸应为 `72 × 48` 像素。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-various-offline@1.0.3 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Image Extract From Batch`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md)

<a name="original"></a>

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
