# ComfyUI-JakeUpgrade · 接线图册

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Orbit Lists to Orbit Poses JK🐉](#node-11) | `OrbitLists to OrbitPoses JK` | 1 / 0 | `ORBIT_CAMPOSES` |
| [Orbit Poses JK🐉](#node-12) | `Orbit Poses JK` | 5 / 0 | `ORBIT_CAMPOSES` |
| [Orbit Poses to Orbit Lists JK🐉](#node-13) | `OrbitPoses to OrbitLists JK` | 1 / 0 | `ORBIT_CAMPOSES` |
| [Apply Control Net JK🐉](#node-14) | `CR Apply ControlNet JK` | 6 / 4 | `CONDITIONING` |
| [Apply Multi-Control Net Adv JK🐉](#node-15) | `CR Apply Multi-ControlNet Adv JK` | 3 / 3 | `CONDITIONING` |
| [Control Net Loader JK🐉](#node-16) | `CR ControlNet Loader JK` | 2 / 0 | `CONTROL_NET` |
| [Multi-Control Net Param Stack JK🐉](#node-17) | `CR Multi-ControlNet Param Stack JK` | 25 / 12 | `CONTROL_NET_STACK` · `BOOLEAN` |

<a name="node-11"></a>

### Orbit Lists to Orbit Poses JK🐉

工作流标识 `OrbitLists to OrbitPoses JK`　·　菜单 `🐉 JK/🕒 3D`

```mermaid
flowchart LR
    N["Orbit Lists to Orbit Poses JK"]
    A["orbit_lists · ORBIT_CAMPOSES"] -->|必填| N
    N -->|输出| Z["orbit_camposes · ORBIT_CAMPOSES"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `orbit_lists` | `ORBIT_CAMPOSES` | — |
| 输出 1 | `orbit_camposes` | `ORBIT_CAMPOSES` | — |

<a name="node-12"></a>

### Orbit Poses JK🐉

工作流标识 `Orbit Poses JK`　·　菜单 `🐉 JK/🕒 3D`

```mermaid
flowchart LR
    N["Orbit Poses JK"]
    A["orbitpose_preset · COMBO<br/>azimuths · STRING<br/>elevations · STRING<br/>radius · STRING<br/>另有 1 项"] -->|必填| N
    N -->|输出| Z["orbit_lists · ORBIT_CAMPOSES<br/>orbit_camposes · ORBIT_CAMPOSES"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `orbitpose_preset` | `COMBO` | 下拉选项 |
| 必填 | `azimuths` | `STRING` | 文本 |
| 必填 | `elevations` | `STRING` | 文本 |
| 必填 | `radius` | `STRING` | 文本 |
| 必填 | `center` | `STRING` | 文本 |
| 输出 1 | `orbit_lists` | `ORBIT_CAMPOSES` | — |
| 输出 2 | `orbit_camposes` | `ORBIT_CAMPOSES` | — |

<a name="node-13"></a>

### Orbit Poses to Orbit Lists JK🐉

工作流标识 `OrbitPoses to OrbitLists JK`　·　菜单 `🐉 JK/🕒 3D`

```mermaid
flowchart LR
    N["Orbit Poses to Orbit Lists JK"]
    A["orbit_camposes · ORBIT_CAMPOSES"] -->|必填| N
    N -->|输出| Z["orbit_lists · ORBIT_CAMPOSES"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `orbit_camposes` | `ORBIT_CAMPOSES` | — |
| 输出 1 | `orbit_lists` | `ORBIT_CAMPOSES` | — |

<a name="node-14"></a>

### Apply Control Net JK🐉

工作流标识 `CR Apply ControlNet JK`　·　菜单 `🐉 JK/🕹️ ControlNet`

```mermaid
flowchart LR
    N["Apply Control Net JK"]
    A["base_positive · CONDITIONING<br/>base_negative · CONDITIONING<br/>effective_mask · BOOLEAN<br/>strength · FLOAT<br/>另有 2 项"] -->|必填| N
    B["image · IMAGE<br/>mask · MASK<br/>vae · VAE<br/>control_net · CONTROL_NET"] -->|可选| N
    N -->|输出| Z["base_pos · CONDITIONING<br/>base_neg · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_positive` | `CONDITIONING` | 条件数据 |
| 必填 | `base_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `effective_mask` | `BOOLEAN` | 布尔值 |
| 必填 | `strength` | `FLOAT` | 0.0 ～ 10.0 |
| 必填 | `start_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `image` | `IMAGE` | 图像批次 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `control_net` | `CONTROL_NET` | 控制网络 |
| 输出 1 | `base_pos` | `CONDITIONING` | 条件数据 |
| 输出 2 | `base_neg` | `CONDITIONING` | 条件数据 |

<a name="node-15"></a>

### Apply Multi-Control Net Adv JK🐉

工作流标识 `CR Apply Multi-ControlNet Adv JK`　·　菜单 `🐉 JK/🕹️ ControlNet`

```mermaid
flowchart LR
    N["Apply Multi-Control Net Adv JK"]
    A["base_positive · CONDITIONING<br/>base_negative · CONDITIONING<br/>effective_mask · BOOLEAN"] -->|必填| N
    B["mask · MASK<br/>vae · VAE<br/>controlnet_stack · CONTROL_NET_STACK"] -->|可选| N
    N -->|输出| Z["base_pos · CONDITIONING<br/>base_neg · CONDITIONING"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `base_positive` | `CONDITIONING` | 条件数据 |
| 必填 | `base_negative` | `CONDITIONING` | 条件数据 |
| 必填 | `effective_mask` | `BOOLEAN` | 布尔值 |
| 可选 | `mask` | `MASK` | 遮罩 |
| 可选 | `vae` | `VAE` | 图像编解码器 |
| 可选 | `controlnet_stack` | `CONTROL_NET_STACK` | — |
| 输出 1 | `base_pos` | `CONDITIONING` | 条件数据 |
| 输出 2 | `base_neg` | `CONDITIONING` | 条件数据 |

<a name="node-16"></a>

### Control Net Loader JK🐉

工作流标识 `CR ControlNet Loader JK`　·　菜单 `🐉 JK/🕹️ ControlNet`

```mermaid
flowchart LR
    N["Control Net Loader JK"]
    A["control_net_name · COMBO<br/>union_type · COMBO"] -->|必填| N
    N -->|输出| Z["CONTROL_NET"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_net_name` | `COMBO` | 下拉选项 |
| 必填 | `union_type` | `COMBO` | 下拉选项 |
| 输出 1 | `CONTROL_NET` | `CONTROL_NET` | 控制网络 |

<a name="node-17"></a>

### Multi-Control Net Param Stack JK🐉

工作流标识 `CR Multi-ControlNet Param Stack JK`　·　菜单 `🐉 JK/🕹️ ControlNet`

```mermaid
flowchart LR
    N["Multi-Control Net Param Stack JK"]
    A["control_switch · BOOLEAN<br/>ControlNet_Unit_0 · BOOLEAN<br/>controlnet_strength_0 · FLOAT<br/>start_percent_0 · FLOAT<br/>另有 21 项"] -->|必填| N
    B["controlnet_0 · CONTROL_NET<br/>image_0 · IMAGE<br/>controlnet_1 · CONTROL_NET<br/>image_1 · IMAGE<br/>另有 8 项"] -->|可选| N
    N -->|输出| Z["CONTROLNET_STACK · CONTROL_NET_STACK<br/>ContrlNet_Switch · BOOLEAN<br/>ContrlNet0_Switch · BOOLEAN<br/>ContrlNet1_Switch · BOOLEAN<br/>另有 4 项"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `control_switch` | `BOOLEAN` | 布尔值 |
| 必填 | `ControlNet_Unit_0` | `BOOLEAN` | 布尔值 |
| 必填 | `controlnet_strength_0` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `start_percent_0` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent_0` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `ControlNet_Unit_1` | `BOOLEAN` | 布尔值 |
| 必填 | `controlnet_strength_1` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `start_percent_1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent_1` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `ControlNet_Unit_2` | `BOOLEAN` | 布尔值 |
| 必填 | `controlnet_strength_2` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `start_percent_2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent_2` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `ControlNet_Unit_3` | `BOOLEAN` | 布尔值 |
| 必填 | `controlnet_strength_3` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `start_percent_3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent_3` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `ControlNet_Unit_4` | `BOOLEAN` | 布尔值 |
| 必填 | `controlnet_strength_4` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `start_percent_4` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent_4` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `ControlNet_Unit_5` | `BOOLEAN` | 布尔值 |
| 必填 | `controlnet_strength_5` | `FLOAT` | -10.0 ～ 10.0 |
| 必填 | `start_percent_5` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end_percent_5` | `FLOAT` | 0.0 ～ 1.0 |
| 可选 | `controlnet_0` | `CONTROL_NET` | 控制网络 |
| 可选 | `image_0` | `IMAGE` | 图像批次 |
| 可选 | `controlnet_1` | `CONTROL_NET` | 控制网络 |
| 可选 | `image_1` | `IMAGE` | 图像批次 |
| 可选 | `controlnet_2` | `CONTROL_NET` | 控制网络 |
| 可选 | `image_2` | `IMAGE` | 图像批次 |
| 可选 | `controlnet_3` | `CONTROL_NET` | 控制网络 |
| 可选 | `image_3` | `IMAGE` | 图像批次 |
| 可选 | `controlnet_4` | `CONTROL_NET` | 控制网络 |
| 可选 | `image_4` | `IMAGE` | 图像批次 |
| 可选 | `controlnet_5` | `CONTROL_NET` | 控制网络 |
| 可选 | `image_5` | `IMAGE` | 图像批次 |
| 输出 1 | `CONTROLNET_STACK` | `CONTROL_NET_STACK` | — |
| 输出 2 | `ContrlNet_Switch` | `BOOLEAN` | 布尔值 |
| 输出 3 | `ContrlNet0_Switch` | `BOOLEAN` | 布尔值 |
| 输出 4 | `ContrlNet1_Switch` | `BOOLEAN` | 布尔值 |
| 输出 5 | `ContrlNet2_Switch` | `BOOLEAN` | 布尔值 |
| 输出 6 | `ContrlNet3_Switch` | `BOOLEAN` | 布尔值 |
| 输出 7 | `ContrlNet4_Switch` | `BOOLEAN` | 布尔值 |
| 输出 8 | `ContrlNet5_Switch` | `BOOLEAN` | 布尔值 |

[返回节点索引](../README.md#catalog)　·　[上一页](ports-01.md)
