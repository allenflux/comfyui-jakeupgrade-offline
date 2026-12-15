# JakeUpgrade · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<details>
<summary>Jump to a menu</summary>

- [🐉 JK/⏳ Experiment](#group-1) (1)
- [🐉 JK/🎻 Audio](#group-2) (4)
- [🐉 JK/💊 LoRA](#group-3) (4)
- [🐉 JK/🕒 3D](#group-4) (4)
- [🐉 JK/🕹️ ControlNet](#group-5) (4)

</details>

<a name="group-1"></a>

### 🐉 JK/⏳ Experiment

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Random Beats JK🐉](ports-01.md#node-1) | `Random Beats JK` | 9 / 0 | `STRING` |

<a name="group-2"></a>

### 🐉 JK/🎻 Audio

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Cut Audio Cuts JK🐉](ports-01.md#node-2) | `Cut Audio Cuts JK` | 2 / 0 | `AUDIO` |
| [Cut Audio Index JK🐉](ports-01.md#node-3) | `Cut Audio Index JK` | 3 / 0 | `AUDIO` |
| [Cut Audio JK🐉](ports-01.md#node-4) | `Cut Audio JK` | 4 / 1 | `AUDIO` · `FLOAT` |
| [Cut Audio Loop JK🐉](ports-01.md#node-5) | `Cut Audio Loop JK` | 5 / 0 | `AUDIO` · `FLOAT` |

<a name="group-3"></a>

### 🐉 JK/💊 LoRA

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply LoRA Stack JK🐉](ports-01.md#node-6) | `CR Apply LoRA Stack JK` | 3 / 0 | `MODEL` · `CLIP` |
| [Apply LoRA Stack Model Only JK🐉](ports-01.md#node-7) | `CR Apply LoRA Stack Model Only JK` | 2 / 0 | `MODEL` |
| [LoRA Stack JK🐉](ports-01.md#node-8) | `CR LoRA Stack JK` | 26 / 3 | `LORA_STACK` · `STRING` |
| [LoRA Stack Model Only JK🐉](ports-01.md#node-9) | `CR LoRA Stack Model Only JK` | 18 / 1 | `LORA_STACK` |

<a name="group-4"></a>

### 🐉 JK/🕒 3D

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Get Orbit Poses From List JK🐉](ports-01.md#node-10) | `Get OrbitPoses From List JK` | 2 / 0 | `ORBIT_CAMPOSES` |
| [Orbit Lists to Orbit Poses JK🐉](ports-02.md#node-11) | `OrbitLists to OrbitPoses JK` | 1 / 0 | `ORBIT_CAMPOSES` |
| [Orbit Poses JK🐉](ports-02.md#node-12) | `Orbit Poses JK` | 5 / 0 | `ORBIT_CAMPOSES` |
| [Orbit Poses to Orbit Lists JK🐉](ports-02.md#node-13) | `OrbitPoses to OrbitLists JK` | 1 / 0 | `ORBIT_CAMPOSES` |

<a name="group-5"></a>

### 🐉 JK/🕹️ ControlNet

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply Control Net JK🐉](ports-02.md#node-14) | `CR Apply ControlNet JK` | 6 / 4 | `CONDITIONING` |
| [Apply Multi-Control Net Adv JK🐉](ports-02.md#node-15) | `CR Apply Multi-ControlNet Adv JK` | 3 / 3 | `CONDITIONING` |
| [Control Net Loader JK🐉](ports-02.md#node-16) | `CR ControlNet Loader JK` | 2 / 0 | `CONTROL_NET` |
| [Multi-Control Net Param Stack JK🐉](ports-02.md#node-17) | `CR Multi-ControlNet Param Stack JK` | 25 / 12 | `CONTROL_NET_STACK` · `BOOLEAN` |
