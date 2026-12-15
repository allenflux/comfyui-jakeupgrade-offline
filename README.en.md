# JakeUpgrade

[简体中文](README.md) · English

## About

Group LoRA and ControlNet settings into reusable stacks. Additional nodes handle audio cuts, loops, and camera poses for orbital shots.

**Features**

- Use six LoRA slots per stack and chain existing stacks
- Set independent model and CLIP weights for each LoRA
- Export LoRA prompts and metadata with optional file hashes

<details>
<summary>Supported options for common parameters</summary>

- [LoRA Stack JK🐉](docs-en/ports-01.md#node-8) · `input_mode`  
  `model_only` · `advanced`

</details>

<a name="catalog"></a>

[Browse all 17 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Stack LoRAs with individual weights</summary>

1. Choose the LoRA models.
2. Set each model's weight.
3. Build a LoRA stack.
4. Apply the stack and sample.

Nodes · [LoRA Stack JK🐉](docs-en/ports-01.md#node-8) · [Apply LoRA Stack JK🐉](docs-en/ports-01.md#node-6)

![Stack LoRAs with individual weights (Chinese diagram)](docs-cn/art/workflow.svg)

![LoRA Stack JK🐉 wiring diagram](docs-cn/art/node-008.svg)

</details>

<details>
<summary>Custom camera orbit</summary>

The `Custom` preset pairs azimuths `15.0,35.0` with elevations `1.0,2.0` at a shared radius of `4.0`.

Example node · [Orbit Poses JK🐉](docs-en/ports-02.md#node-12)

![Custom camera orbit](docs-cn/art/node-012.svg)

</details>

## ComfyUI workflow

[Custom camera orbit · API JSON](https://github.com/allenflux/comfyui-workflow-checks/blob/main/workflows/055-orbit-camera-poses.json)

The preview should contain `35.0`.

[Combine LoRA and ControlNet in SDXL · JSON](Workflow/ComfyUI/Main/imgen/JK_workflow_imgen_SDXL.json) · [Configure multiple controls for FLUX · JSON](Workflow/ComfyUI/Main/imgen/JK_workflow_imgen_Flux.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-jakeupgrade-offline@2.7.9 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `LoRA Stack JK🐉`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
