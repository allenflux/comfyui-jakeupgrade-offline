# ComfyUI-JakeUpgrade · 接线图册

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `Random Beats JK`　·　菜单 `🐉 JK/⏳ Experiment`

```mermaid
flowchart LR
    N["Random Beats JK"]
    A["count · INT<br/>X_start · INT<br/>X_end · INT<br/>Y_start · INT<br/>另有 5 项"] -->|必填| N
    N -->|输出| Z["BEATSTEXT · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `count` | `INT` | 整数 |
| 必填 | `X_start` | `INT` | 整数 |
| 必填 | `X_end` | `INT` | 整数 |
| 必填 | `Y_start` | `INT` | 整数 |
| 必填 | `Y_end` | `INT` | 整数 |
| 必填 | `Z_start` | `INT` | 整数 |
| 必填 | `Z_end` | `INT` | 整数 |
| 必填 | `max_items_per_count` | `INT` | 整数 |
| 必填 | `max_items_odds` | `INT` | 0 ～ 10 |
| 输出 1 | `BEATSTEXT` | `STRING` | 文本 |

<a name="node-2"></a>

### Cut Audio Cuts JK🐉

工作流标识 `Cut Audio Cuts JK`　·　菜单 `🐉 JK/🎻 Audio`

```mermaid
flowchart LR
    N["Cut Audio Cuts JK"]
    A["audio · AUDIO<br/>scene_cuts · SCENECUTS"] -->|必填| N
    N -->|输出| Z["audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio` | `AUDIO` | 音频 |
| 必填 | `scene_cuts` | `SCENECUTS` | — |
| 输出 1 | `audio` | `AUDIO` | 音频 |

<a name="node-3"></a>

### Cut Audio Index JK🐉

工作流标识 `Cut Audio Index JK`　·　菜单 `🐉 JK/🎻 Audio`

```mermaid
flowchart LR
    N["Cut Audio Index JK"]
    A["audio · AUDIO<br/>scene_cuts · SCENECUTS<br/>index · INT"] -->|必填| N
    N -->|输出| Z["audio · AUDIO"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio` | `AUDIO` | 音频 |
| 必填 | `scene_cuts` | `SCENECUTS` | — |
| 必填 | `index` | `INT` | -1 ～ 100 |
| 输出 1 | `audio` | `AUDIO` | 音频 |

<a name="node-4"></a>

### Cut Audio JK🐉

工作流标识 `Cut Audio JK`　·　菜单 `🐉 JK/🎻 Audio`

```mermaid
flowchart LR
    N["Cut Audio JK"]
    A["start_time · FLOAT<br/>end_time · FLOAT<br/>add_start_mute · BOOLEAN<br/>add_end_mute · BOOLEAN"] -->|必填| N
    B["audio · AUDIO"] -->|可选| N
    N -->|输出| Z["audio · AUDIO<br/>duration · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `start_time` | `FLOAT` | -10000.0 ～ 10000.0 |
| 必填 | `end_time` | `FLOAT` | 0.1 ～ 10000.0 |
| 必填 | `add_start_mute` | `BOOLEAN` | 布尔值 |
| 必填 | `add_end_mute` | `BOOLEAN` | 布尔值 |
| 可选 | `audio` | `AUDIO` | 音频 |
| 输出 1 | `audio` | `AUDIO` | 音频 |
| 输出 2 | `duration` | `FLOAT` | 浮点数 |

<a name="node-5"></a>

### Cut Audio Loop JK🐉

工作流标识 `Cut Audio Loop JK`　·　菜单 `🐉 JK/🎻 Audio`

```mermaid
flowchart LR
    N["Cut Audio Loop JK"]
    A["audio · AUDIO<br/>fps · INT<br/>segment_frame_count · INT<br/>overlap_frame_count · INT<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["audio · AUDIO<br/>duration · FLOAT<br/>start · FLOAT<br/>end · FLOAT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `audio` | `AUDIO` | 音频 |
| 必填 | `fps` | `INT` | 1 ～ 120 |
| 必填 | `segment_frame_count` | `INT` | 1 ～ 1000 |
| 必填 | `overlap_frame_count` | `INT` | 4 ～ 100 |
| 必填 | `index` | `INT` | 0 ～ 100 |
| 输出 1 | `audio` | `AUDIO` | 音频 |
| 输出 2 | `duration` | `FLOAT` | 浮点数 |
| 输出 3 | `start` | `FLOAT` | 浮点数 |
| 输出 4 | `end` | `FLOAT` | 浮点数 |

<a name="node-6"></a>

### Apply LoRA Stack JK🐉

工作流标识 `CR Apply LoRA Stack JK`　·　菜单 `🐉 JK/💊 LoRA`

```mermaid
flowchart LR
    N["Apply LoRA Stack JK"]
    A["model · MODEL<br/>clip · CLIP<br/>lora_stack · LORA_STACK"] -->|必填| N
    N -->|输出| Z["MODEL<br/>CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `clip` | `CLIP` | 文本编码器 |
| 必填 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |
| 输出 2 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-7"></a>

### Apply LoRA Stack Model Only JK🐉

工作流标识 `CR Apply LoRA Stack Model Only JK`　·　菜单 `🐉 JK/💊 LoRA`

```mermaid
flowchart LR
    N["Apply LoRA Stack Model Only JK"]
    A["model · MODEL<br/>lora_stack · LORA_STACK"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-8"></a>

### LoRA Stack JK🐉

工作流标识 `CR LoRA Stack JK`　·　菜单 `🐉 JK/💊 LoRA`

```mermaid
flowchart LR
    N["LoRA Stack JK"]
    A["input_mode · COMBO<br/>lora_1 · BOOLEAN<br/>lora_name_1 · COMBO<br/>model_weight_1 · FLOAT<br/>另有 22 项"] -->|必填| N
    B["lora_stack · LORA_STACK<br/>lora_prompt · STRING<br/>lora_metadata · STRING"] -->|可选| N
    N -->|输出| Z["LORA_STACK<br/>LORA_PROMPT · STRING<br/>LORA_MetaData · STRING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `input_mode` | `COMBO` | 下拉选项 |
| 必填 | `lora_1` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_1` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_2` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_2` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_3` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_3` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_4` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_4` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_5` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_5` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_6` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_6` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_6` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `clip_weight_6` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `save_hash` | `BOOLEAN` | 布尔值 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 可选 | `lora_prompt` | `STRING` | 文本 |
| 可选 | `lora_metadata` | `STRING` | 文本 |
| 输出 1 | `LORA_STACK` | `LORA_STACK` | — |
| 输出 2 | `LORA_PROMPT` | `STRING` | 文本 |
| 输出 3 | `LORA_MetaData` | `STRING` | 文本 |

<a name="node-9"></a>

### LoRA Stack Model Only JK🐉

工作流标识 `CR LoRA Stack Model Only JK`　·　菜单 `🐉 JK/💊 LoRA`

```mermaid
flowchart LR
    N["LoRA Stack Model Only JK"]
    A["lora_1 · BOOLEAN<br/>lora_name_1 · COMBO<br/>model_weight_1 · FLOAT<br/>lora_2 · BOOLEAN<br/>另有 14 项"] -->|必填| N
    B["lora_stack · LORA_STACK"] -->|可选| N
    N -->|输出| Z["LORA_STACK"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `lora_1` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_1` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_2` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_2` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_3` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_3` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_4` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_4` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_5` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_5` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `lora_6` | `BOOLEAN` | 布尔值 |
| 必填 | `lora_name_6` | `COMBO` | 下拉选项 |
| 必填 | `model_weight_6` | `FLOAT` | -10.0 ～ 10.0 |
| 可选 | `lora_stack` | `LORA_STACK` | — |
| 输出 1 | `LORA_STACK` | `LORA_STACK` | — |

<a name="node-10"></a>

### Get Orbit Poses From List JK🐉

工作流标识 `Get OrbitPoses From List JK`　·　菜单 `🐉 JK/🕒 3D`

```mermaid
flowchart LR
    N["Get Orbit Poses From List JK"]
    A["original_orbit_camera_poses · ORBIT_CAMPOSES<br/>indexes · STRING"] -->|必填| N
    N -->|输出| Z["ORBIT_CAMPOSES"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `original_orbit_camera_poses` | `ORBIT_CAMPOSES` | — |
| 必填 | `indexes` | `STRING` | 文本 |
| 输出 1 | `ORBIT_CAMPOSES` | `ORBIT_CAMPOSES` | — |

[返回节点索引](../README.md#catalog)　·　[下一页](ports-02.md)
