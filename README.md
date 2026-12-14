<h1 align="center"><img width="100%" src="docs-cn/art/header.svg" alt="JakeUpgrade · 将多组模型和权重组合成可复用的配置"></h1>

<p align="center"><a href="#catalog"><img src="docs-cn/art/catalog.svg" alt="节点索引" width="144"></a>　<a href="#install"><img src="docs-cn/art/setup.svg" alt="安装指南" width="144"></a>　<a href="https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/055-orbit-camera-poses.json"><img src="docs-cn/art/example.svg" alt="示例工作流" width="144"></a></p>

将多个 LoRA 和 ControlNet 配置整理成可复用的参数组。还提供音频分段、循环切片和环绕相机位姿工具，方便准备多镜头素材。

## 使用示例

![选择多组微调模型 → 设置各自权重 → 组合成模型参数组 → 应用参数组并采样](docs-cn/art/workflow.svg)

<a name="install"></a>

## 安装与定位

接口参考版本 **2.7.9**　·　**17** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

配置好对应的 Registry 后，执行以下命令。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfyui-jakeupgrade-offline@2.7.9 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Random Beats JK🐉**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。实线表示必填输入或输出，虚线表示可选输入。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Random Beats JK🐉](docs-cn/ports-01.md#node-1) | `Random Beats JK` | 9 / 0 | `STRING` |
| [Cut Audio Cuts JK🐉](docs-cn/ports-01.md#node-2) | `Cut Audio Cuts JK` | 2 / 0 | `AUDIO` |
| [Cut Audio Index JK🐉](docs-cn/ports-01.md#node-3) | `Cut Audio Index JK` | 3 / 0 | `AUDIO` |
| [Cut Audio JK🐉](docs-cn/ports-01.md#node-4) | `Cut Audio JK` | 4 / 1 | `AUDIO` · `FLOAT` |
| [Cut Audio Loop JK🐉](docs-cn/ports-01.md#node-5) | `Cut Audio Loop JK` | 5 / 0 | `AUDIO` · `FLOAT` |
| [Apply LoRA Stack JK🐉](docs-cn/ports-01.md#node-6) | `CR Apply LoRA Stack JK` | 3 / 0 | `MODEL` · `CLIP` |
| [Apply LoRA Stack Model Only JK🐉](docs-cn/ports-01.md#node-7) | `CR Apply LoRA Stack Model Only JK` | 2 / 0 | `MODEL` |
| [LoRA Stack JK🐉](docs-cn/ports-01.md#node-8) | `CR LoRA Stack JK` | 26 / 3 | `LORA_STACK` · `STRING` |
| [LoRA Stack Model Only JK🐉](docs-cn/ports-01.md#node-9) | `CR LoRA Stack Model Only JK` | 18 / 1 | `LORA_STACK` |
| [Get Orbit Poses From List JK🐉](docs-cn/ports-01.md#node-10) | `Get OrbitPoses From List JK` | 2 / 0 | `ORBIT_CAMPOSES` |
| [Orbit Lists to Orbit Poses JK🐉](docs-cn/ports-02.md#node-11) | `OrbitLists to OrbitPoses JK` | 1 / 0 | `ORBIT_CAMPOSES` |
| [Orbit Poses JK🐉](docs-cn/ports-02.md#node-12) | `Orbit Poses JK` | 5 / 0 | `ORBIT_CAMPOSES` |
| [Orbit Poses to Orbit Lists JK🐉](docs-cn/ports-02.md#node-13) | `OrbitPoses to OrbitLists JK` | 1 / 0 | `ORBIT_CAMPOSES` |
| [Apply Control Net JK🐉](docs-cn/ports-02.md#node-14) | `CR Apply ControlNet JK` | 6 / 4 | `CONDITIONING` |
| [Apply Multi-Control Net Adv JK🐉](docs-cn/ports-02.md#node-15) | `CR Apply Multi-ControlNet Adv JK` | 3 / 3 | `CONDITIONING` |
| [Control Net Loader JK🐉](docs-cn/ports-02.md#node-16) | `CR ControlNet Loader JK` | 2 / 0 | `CONTROL_NET` |
| [Multi-Control Net Param Stack JK🐉](docs-cn/ports-02.md#node-17) | `CR Multi-ControlNet Param Stack JK` | 25 / 12 | `CONTROL_NET_STACK` · `BOOLEAN` |

## 参考资料

[打包说明](PACKAGING.md)　 / 　[许可协议](LICENSE)　 / 　[原版说明](#original)

<a name="original"></a>

## 原版说明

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
