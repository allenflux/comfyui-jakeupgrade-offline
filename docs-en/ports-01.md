# JakeUpgrade · Node reference

[Node index](nodes.md) · [Next](ports-02.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Random Beats JK🐉](#node-1) | `Random Beats JK` | 9 / 0 | `STRING` |
| [Cut Audio Cuts JK🐉](#node-2) | `Cut Audio Cuts JK` | 2 / 0 | `AUDIO` |
| [Cut Audio Index JK🐉](#node-3) | `Cut Audio Index JK` | 3 / 0 | `AUDIO` |
| [Cut Audio JK🐉](#node-4) | `Cut Audio JK` | 4 / 1 | `AUDIO` · `FLOAT` |
| [Cut Audio Loop JK🐉](#node-5) | `Cut Audio Loop JK` | 5 / 0 | `AUDIO` · `FLOAT` |
| [Apply LoRA Stack JK🐉](#node-6) | `CR Apply LoRA Stack JK` | 3 / 0 | `MODEL` · `CLIP` |
| [Apply LoRA Stack Model Only JK🐉](#node-7) | `CR Apply LoRA Stack Model Only JK` | 2 / 0 | `MODEL` |
| [LoRA Stack JK🐉](#node-8) | `CR LoRA Stack JK` | 26 / 3 | `LORA_STACK` · `STRING` |
| [LoRA Stack Model Only JK🐉](#node-9) | `CR LoRA Stack Model Only JK` | 18 / 1 | `LORA_STACK` |
| [Get Orbit Poses From List JK🐉](#node-10) | `Get OrbitPoses From List JK` | 2 / 0 | `ORBIT_CAMPOSES` |

<a name="node-1"></a>

### Random Beats JK🐉

Workflow ID `Random Beats JK` · Menu `🐉 JK/⏳ Experiment`

![Random Beats JK🐉 · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `count` | `INT` | Integer |
| Required | `X_start` | `INT` | Integer |
| Required | `X_end` | `INT` | Integer |
| Required | `Y_start` | `INT` | Integer |
| Required | `Y_end` | `INT` | Integer |
| Required | `Z_start` | `INT` | Integer |
| Required | `Z_end` | `INT` | Integer |
| Required | `max_items_per_count` | `INT` | Integer |
| Required | `max_items_odds` | `INT` | 0 to 10 |
| Output 1 | `BEATSTEXT` | `STRING` | Text |

<a name="node-2"></a>

### Cut Audio Cuts JK🐉

Workflow ID `Cut Audio Cuts JK` · Menu `🐉 JK/🎻 Audio`

![Cut Audio Cuts JK🐉 · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio` | `AUDIO` | Audio |
| Required | `scene_cuts` | `SCENECUTS` | — |
| Output 1 | `audio` | `AUDIO` | Audio |

<a name="node-3"></a>

### Cut Audio Index JK🐉

Workflow ID `Cut Audio Index JK` · Menu `🐉 JK/🎻 Audio`

![Cut Audio Index JK🐉 · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio` | `AUDIO` | Audio |
| Required | `scene_cuts` | `SCENECUTS` | — |
| Required | `index` | `INT` | -1 to 100 |
| Output 1 | `audio` | `AUDIO` | Audio |

<a name="node-4"></a>

### Cut Audio JK🐉

Workflow ID `Cut Audio JK` · Menu `🐉 JK/🎻 Audio`

![Cut Audio JK🐉 · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `start_time` | `FLOAT` | -10000.0 to 10000.0 |
| Required | `end_time` | `FLOAT` | 0.1 to 10000.0 |
| Required | `add_start_mute` | `BOOLEAN` | Boolean |
| Required | `add_end_mute` | `BOOLEAN` | Boolean |
| Optional | `audio` | `AUDIO` | Audio |
| Output 1 | `audio` | `AUDIO` | Audio |
| Output 2 | `duration` | `FLOAT` | Float |

<a name="node-5"></a>

### Cut Audio Loop JK🐉

Workflow ID `Cut Audio Loop JK` · Menu `🐉 JK/🎻 Audio`

![Cut Audio Loop JK🐉 · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `audio` | `AUDIO` | Audio |
| Required | `fps` | `INT` | 1 to 120 |
| Required | `segment_frame_count` | `INT` | 1 to 1000 |
| Required | `overlap_frame_count` | `INT` | 4 to 100 |
| Required | `index` | `INT` | 0 to 100 |
| Output 1 | `audio` | `AUDIO` | Audio |
| Output 2 | `duration` | `FLOAT` | Float |
| Output 3 | `start` | `FLOAT` | Float |
| Output 4 | `end` | `FLOAT` | Float |

<a name="node-6"></a>

### Apply LoRA Stack JK🐉

Workflow ID `CR Apply LoRA Stack JK` · Menu `🐉 JK/💊 LoRA`

![Apply LoRA Stack JK🐉 · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `clip` | `CLIP` | Text encoder |
| Required | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |
| Output 2 | `CLIP` | `CLIP` | Text encoder |

<a name="node-7"></a>

### Apply LoRA Stack Model Only JK🐉

Workflow ID `CR Apply LoRA Stack Model Only JK` · Menu `🐉 JK/💊 LoRA`

![Apply LoRA Stack Model Only JK🐉 · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-8"></a>

### LoRA Stack JK🐉

Workflow ID `CR LoRA Stack JK` · Menu `🐉 JK/💊 LoRA`

![LoRA Stack JK🐉 · wiring diagram](../docs-cn/art/node-008.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `input_mode` | `COMBO` | Dropdown |
| Required | `lora_1` | `BOOLEAN` | Boolean |
| Required | `lora_name_1` | `COMBO` | Dropdown |
| Required | `model_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_2` | `BOOLEAN` | Boolean |
| Required | `lora_name_2` | `COMBO` | Dropdown |
| Required | `model_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_3` | `BOOLEAN` | Boolean |
| Required | `lora_name_3` | `COMBO` | Dropdown |
| Required | `model_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_4` | `BOOLEAN` | Boolean |
| Required | `lora_name_4` | `COMBO` | Dropdown |
| Required | `model_weight_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_5` | `BOOLEAN` | Boolean |
| Required | `lora_name_5` | `COMBO` | Dropdown |
| Required | `model_weight_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_6` | `BOOLEAN` | Boolean |
| Required | `lora_name_6` | `COMBO` | Dropdown |
| Required | `model_weight_6` | `FLOAT` | -10.0 to 10.0 |
| Required | `clip_weight_6` | `FLOAT` | -10.0 to 10.0 |
| Required | `save_hash` | `BOOLEAN` | Boolean |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Optional | `lora_prompt` | `STRING` | Text |
| Optional | `lora_metadata` | `STRING` | Text |
| Output 1 | `LORA_STACK` | `LORA_STACK` | — |
| Output 2 | `LORA_PROMPT` | `STRING` | Text |
| Output 3 | `LORA_MetaData` | `STRING` | Text |

<a name="node-9"></a>

### LoRA Stack Model Only JK🐉

Workflow ID `CR LoRA Stack Model Only JK` · Menu `🐉 JK/💊 LoRA`

![LoRA Stack Model Only JK🐉 · wiring diagram](../docs-cn/art/node-009.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `lora_1` | `BOOLEAN` | Boolean |
| Required | `lora_name_1` | `COMBO` | Dropdown |
| Required | `model_weight_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_2` | `BOOLEAN` | Boolean |
| Required | `lora_name_2` | `COMBO` | Dropdown |
| Required | `model_weight_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_3` | `BOOLEAN` | Boolean |
| Required | `lora_name_3` | `COMBO` | Dropdown |
| Required | `model_weight_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_4` | `BOOLEAN` | Boolean |
| Required | `lora_name_4` | `COMBO` | Dropdown |
| Required | `model_weight_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_5` | `BOOLEAN` | Boolean |
| Required | `lora_name_5` | `COMBO` | Dropdown |
| Required | `model_weight_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `lora_6` | `BOOLEAN` | Boolean |
| Required | `lora_name_6` | `COMBO` | Dropdown |
| Required | `model_weight_6` | `FLOAT` | -10.0 to 10.0 |
| Optional | `lora_stack` | `LORA_STACK` | — |
| Output 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-10"></a>

### Get Orbit Poses From List JK🐉

Workflow ID `Get OrbitPoses From List JK` · Menu `🐉 JK/🕒 3D`

![Get Orbit Poses From List JK🐉 · wiring diagram](../docs-cn/art/node-010.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `original_orbit_camera_poses` | `ORBIT_CAMPOSES` | — |
| Required | `indexes` | `STRING` | Text |
| Output 1 | `ORBIT_CAMPOSES` | `ORBIT_CAMPOSES` | — |

[Node index](nodes.md) · [Next](ports-02.md)
