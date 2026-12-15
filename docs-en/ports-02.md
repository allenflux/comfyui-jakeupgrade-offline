# JakeUpgrade · Node reference

[Node index](nodes.md) · [Previous](ports-01.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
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

Workflow ID `OrbitLists to OrbitPoses JK` · Menu `🐉 JK/🕒 3D`

![Orbit Lists to Orbit Poses JK🐉 · wiring diagram](../docs-cn/art/node-011.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `orbit_lists` | `ORBIT_CAMPOSES` | — |
| Output 1 | `orbit_camposes` | `ORBIT_CAMPOSES` | — |

<a name="node-12"></a>

### Orbit Poses JK🐉

Workflow ID `Orbit Poses JK` · Menu `🐉 JK/🕒 3D`

![Orbit Poses JK🐉 · wiring diagram](../docs-cn/art/node-012.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `orbitpose_preset` | `COMBO` | Dropdown |
| Required | `azimuths` | `STRING` | Text |
| Required | `elevations` | `STRING` | Text |
| Required | `radius` | `STRING` | Text |
| Required | `center` | `STRING` | Text |
| Output 1 | `orbit_lists` | `ORBIT_CAMPOSES` | — |
| Output 2 | `orbit_camposes` | `ORBIT_CAMPOSES` | — |

<a name="node-13"></a>

### Orbit Poses to Orbit Lists JK🐉

Workflow ID `OrbitPoses to OrbitLists JK` · Menu `🐉 JK/🕒 3D`

![Orbit Poses to Orbit Lists JK🐉 · wiring diagram](../docs-cn/art/node-013.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `orbit_camposes` | `ORBIT_CAMPOSES` | — |
| Output 1 | `orbit_lists` | `ORBIT_CAMPOSES` | — |

<a name="node-14"></a>

### Apply Control Net JK🐉

Workflow ID `CR Apply ControlNet JK` · Menu `🐉 JK/🕹️ ControlNet`

![Apply Control Net JK🐉 · wiring diagram](../docs-cn/art/node-014.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_positive` | `CONDITIONING` | Conditioning |
| Required | `base_negative` | `CONDITIONING` | Conditioning |
| Required | `effective_mask` | `BOOLEAN` | Boolean |
| Required | `strength` | `FLOAT` | 0.0 to 10.0 |
| Required | `start_percent` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent` | `FLOAT` | 0.0 to 1.0 |
| Optional | `image` | `IMAGE` | Image batch |
| Optional | `mask` | `MASK` | Mask |
| Optional | `vae` | `VAE` | VAE |
| Optional | `control_net` | `CONTROL_NET` | ControlNet |
| Output 1 | `base_pos` | `CONDITIONING` | Conditioning |
| Output 2 | `base_neg` | `CONDITIONING` | Conditioning |

<a name="node-15"></a>

### Apply Multi-Control Net Adv JK🐉

Workflow ID `CR Apply Multi-ControlNet Adv JK` · Menu `🐉 JK/🕹️ ControlNet`

![Apply Multi-Control Net Adv JK🐉 · wiring diagram](../docs-cn/art/node-015.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `base_positive` | `CONDITIONING` | Conditioning |
| Required | `base_negative` | `CONDITIONING` | Conditioning |
| Required | `effective_mask` | `BOOLEAN` | Boolean |
| Optional | `mask` | `MASK` | Mask |
| Optional | `vae` | `VAE` | VAE |
| Optional | `controlnet_stack` | `CONTROL_NET_STACK` | — |
| Output 1 | `base_pos` | `CONDITIONING` | Conditioning |
| Output 2 | `base_neg` | `CONDITIONING` | Conditioning |

<a name="node-16"></a>

### Control Net Loader JK🐉

Workflow ID `CR ControlNet Loader JK` · Menu `🐉 JK/🕹️ ControlNet`

![Control Net Loader JK🐉 · wiring diagram](../docs-cn/art/node-016.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_net_name` | `COMBO` | Dropdown |
| Required | `union_type` | `COMBO` | Dropdown |
| Output 1 | `CONTROL_NET` | `CONTROL_NET` | ControlNet |

<a name="node-17"></a>

### Multi-Control Net Param Stack JK🐉

Workflow ID `CR Multi-ControlNet Param Stack JK` · Menu `🐉 JK/🕹️ ControlNet`

![Multi-Control Net Param Stack JK🐉 · wiring diagram](../docs-cn/art/node-017.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `control_switch` | `BOOLEAN` | Boolean |
| Required | `ControlNet_Unit_0` | `BOOLEAN` | Boolean |
| Required | `controlnet_strength_0` | `FLOAT` | -10.0 to 10.0 |
| Required | `start_percent_0` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent_0` | `FLOAT` | 0.0 to 1.0 |
| Required | `ControlNet_Unit_1` | `BOOLEAN` | Boolean |
| Required | `controlnet_strength_1` | `FLOAT` | -10.0 to 10.0 |
| Required | `start_percent_1` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent_1` | `FLOAT` | 0.0 to 1.0 |
| Required | `ControlNet_Unit_2` | `BOOLEAN` | Boolean |
| Required | `controlnet_strength_2` | `FLOAT` | -10.0 to 10.0 |
| Required | `start_percent_2` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent_2` | `FLOAT` | 0.0 to 1.0 |
| Required | `ControlNet_Unit_3` | `BOOLEAN` | Boolean |
| Required | `controlnet_strength_3` | `FLOAT` | -10.0 to 10.0 |
| Required | `start_percent_3` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent_3` | `FLOAT` | 0.0 to 1.0 |
| Required | `ControlNet_Unit_4` | `BOOLEAN` | Boolean |
| Required | `controlnet_strength_4` | `FLOAT` | -10.0 to 10.0 |
| Required | `start_percent_4` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent_4` | `FLOAT` | 0.0 to 1.0 |
| Required | `ControlNet_Unit_5` | `BOOLEAN` | Boolean |
| Required | `controlnet_strength_5` | `FLOAT` | -10.0 to 10.0 |
| Required | `start_percent_5` | `FLOAT` | 0.0 to 1.0 |
| Required | `end_percent_5` | `FLOAT` | 0.0 to 1.0 |
| Optional | `controlnet_0` | `CONTROL_NET` | ControlNet |
| Optional | `image_0` | `IMAGE` | Image batch |
| Optional | `controlnet_1` | `CONTROL_NET` | ControlNet |
| Optional | `image_1` | `IMAGE` | Image batch |
| Optional | `controlnet_2` | `CONTROL_NET` | ControlNet |
| Optional | `image_2` | `IMAGE` | Image batch |
| Optional | `controlnet_3` | `CONTROL_NET` | ControlNet |
| Optional | `image_3` | `IMAGE` | Image batch |
| Optional | `controlnet_4` | `CONTROL_NET` | ControlNet |
| Optional | `image_4` | `IMAGE` | Image batch |
| Optional | `controlnet_5` | `CONTROL_NET` | ControlNet |
| Optional | `image_5` | `IMAGE` | Image batch |
| Output 1 | `CONTROLNET_STACK` | `CONTROL_NET_STACK` | — |
| Output 2 | `ContrlNet_Switch` | `BOOLEAN` | Boolean |
| Output 3 | `ContrlNet0_Switch` | `BOOLEAN` | Boolean |
| Output 4 | `ContrlNet1_Switch` | `BOOLEAN` | Boolean |
| Output 5 | `ContrlNet2_Switch` | `BOOLEAN` | Boolean |
| Output 6 | `ContrlNet3_Switch` | `BOOLEAN` | Boolean |
| Output 7 | `ContrlNet4_Switch` | `BOOLEAN` | Boolean |
| Output 8 | `ContrlNet5_Switch` | `BOOLEAN` | Boolean |

[Node index](nodes.md) · [Previous](ports-01.md)
