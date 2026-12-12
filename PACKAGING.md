# Packaging & Hardening Summary — `comfyui-jakeupgrade-offline`

| Field | Value |
| --- | --- |
| Package Name | `comfyui-jakeupgrade-offline` |
| Version | `2.7.6` |
| PublisherId | `thirdparty` |
| Upstream Source | `https://github.com/jakechai/ComfyUI-JakeUpgrade` (`unknown`) |
| Python Files Modified | `5` / `84` |
| OOM Preflight Call Sites Guarded | `20` |
| HuggingFace Calls Hardened (`local_files_only=True`) | `0` |
| Runtime `pip` Calls Neutralized | `3` |
| `torch.cuda.empty_cache()` Guarded | `0` |
| Top-Level `PromptServer.instance` Guarded | `0` |
| Remote Web Assets Localized | `lil-gui.umd.js` |
| Built-in Offline Fallbacks | `none required` |
| Non-Runtime Bloat / Cache Files Stripped | `2` |
| Syntax Check (`compile` all `.py`) | **PASS** (`0` compiled, `0` pre-existing upstream non-Py3 skipped) |
| Public Safety Scan | **PASS** (0 internal paths/domains/tokens) |
| Live ComfyUI Acceptance | Deferred to batch real-GPU-host verification |
