# Engine Patches (`nxnative`)

All underlying Nintendo Switch to macOS translation, shader compilation, and runtime execution is powered by **nxnative** — full credit goes to its authors.

This directory contains the clean, opt-in C / Objective-C runtime tunables extracted from this build so they can be reviewed, reused, or submitted upstream via `git apply`.

## Included Patch

- **`0001-nvn-perf-and-40fps-tunables.patch`** (`dm/gfx/nvn/hle_nvn.c`, `dm/gfx/nvn/nvn_mtl.m`)
  - **40 FPS Present Cap (`DM_FPS_TARGET=40`):** Adds native 40 FPS target support in `g_present_cap` and `link_target_hz()`.
  - **Non-Blocking Sparse Overwrites (`DM_NVN_SPARSE_NOWAIT=1`):** Skips the synchronous `mtl_finish()` stall when sparse virtual pool mappings overwrite live pages.
  - **Texture Pool & Discovery Tunables:**
    - `DM_NVN_POOL_BUDGET_MB` / `DM_NVN_POOL_FRAME_MB` — override working-set and per-frame pool walk limits.
    - `DM_NVN_POOL_STANDIN=0` — disable stand-in textures on high-VRAM Macs.
    - `DM_NVN_POOL_PROBE_EVERY` / `DM_NVN_POOL_WARM_REG` — tune periodic and burst-triggered pool-mark discovery frames.
  - **Barrier & Segment Cut Tunables:**
    - `DM_NVN_BARRIER=aggressive` — overlap vertex work across `ORDER_PRIMITIVES_BIT` while keeping full barriers for indirect data.
    - `DM_NVN_RT_SUB_NOBAR=1` and `DM_NVN_CUT_COPY=0` — reduce forced command buffer segment cuts on buffer-to-texture copies and leading-target continuations.
    - Logs the compute shader key (`cs=<key>`) in `DM_NVN_GPUPROF` encoder diagnostics.

## Applying Upstream

```bash
git apply patches/0001-nvn-perf-and-40fps-tunables.patch
```

- `0002-metalfx-cut-detect.patch`: Opt-in MetalFX temporal camera-cut detector (`DM_NVN_DLSS_CUT_DETECT=1`) to prevent ghosting across scene cuts.
