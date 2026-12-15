# JakeUpgrade

简体中文 · [English](README.en.md)

## 简介

将多个 LoRA 和 ControlNet 配置整理成可复用的参数组。

**主要功能**

- 单个参数组提供六个 LoRA 槽位，还可接入已有参数组
- 分别设置每组 LoRA 的模型权重和 CLIP 权重
- 可输出 LoRA 提示词、元数据和文件哈希

<details>
<summary>常用参数的可选值</summary>

- [LoRA Stack JK🐉](docs-cn/ports-01.md#node-8) · `input_mode`  
  `model_only` · `advanced`

</details>

<a name="catalog"></a>

[查看全部 17 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>组合多组微调模型及权重</summary>

把多组微调模型及各自的权重存入同一组参数，换场景时可以直接复用。制作环绕镜头时，还能从列表中选取相机位姿。

相关节点　[LoRA Stack JK🐉](docs-cn/ports-01.md#node-8) · [Apply LoRA Stack JK🐉](docs-cn/ports-01.md#node-6)

![组合多组微调模型及权重](docs-cn/art/workflow.svg)

![LoRA Stack JK🐉 接线图](docs-cn/art/node-008.svg)

</details>

<details>
<summary>自定义环绕相机位姿</summary>

用 `Custom` 模式配对方位角 `15.0,35.0` 与仰角 `1.0,2.0`，两个机位的半径均为 `4.0`。

示例节点　[Orbit Poses JK🐉](docs-cn/ports-02.md#node-12)

![自定义环绕相机位姿](docs-cn/art/node-012.svg)

</details>

## ComfyUI 工作流

[自定义环绕相机位姿 · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/055-orbit-camera-poses.json)

预览文本应包含 `35.0`。

[在 SDXL 中组合 LoRA 与 ControlNet · JSON](Workflow/ComfyUI/Main/imgen/JK_workflow_imgen_SDXL.json) · [在 FLUX 中配置多组控制条件 · JSON](Workflow/ComfyUI/Main/imgen/JK_workflow_imgen_Flux.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-jakeupgrade-offline@2.7.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `LoRA Stack JK🐉`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-jakeupgrade-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-JakeUpgrade](https://github.com/jakechai/ComfyUI-JakeUpgrade) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`20` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `3` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `0` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: lil-gui.umd.js; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
