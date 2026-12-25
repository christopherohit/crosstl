<!-- Written from coverage.json by tools/coverage/docs.py when the Coverage workflow publishes. Do not edit. -->

# WGSL

Measured on commit [`ee4c3ee`](https://github.com/CrossGL/crosstl/commit/ee4c3eef0515f27c54d095ddc6dc21ea39748b46) at 2026-12-25T11:52:45Z (CrossTL 3.9.2) by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). The Coverage workflow writes this page from `coverage.json` each time it publishes; [COVERAGE.md](../COVERAGE.md) defines each outcome. Score = supported / (supported + refused + wrong).

The [backend guide](https://github.com/CrossGL/crosstl/blob/main/docs/source/backends/wgsl.rst) describes how CrossTL translates WGSL.

| Direction | Score | Supported | Refused | Wrong | Untested | Executed | Reference tool |
|---|---:|---:|---:|---:|---:|---|---|
| output | 100.0 % | 417 | 0 | 0 | 1 | 374 on vulkan-lavapipe | naga (30.0.1) |
| input | 100.0 % | 417 | 0 | 0 | 1 | 378 on vulkan-lavapipe | naga (30.0.1) |

## Feature lists

- [Tint's WGSL built-in function definitions](https://github.com/google/dawn/blob/ff7c6960f62d4249f967a78448918eec21705a86/src/tint/lang/wgsl/wgsl.def), pinned at `ff7c6960f62d`

## By category

Each cell counts the supported features of a category over its supported, refused and wrong ones.

| Category | output | input |
|---|---:|---:|
| compute | 34/34 | 34/34 |
| control-flow | 56/56 | 56/56 |
| function | 145/145 | 145/145 |
| graphics | 16/16 | 16/16 |
| operator | 48/48 | 48/48 |
| resource | 59/59 | 59/59 |
| stage | 3/3 | 3/3 |
| type | 56/56 | 56/56 |

## Translation pairs

The cells of the translation matrix that translate WGSL straight to another language or another language straight to it, measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z. Each cell measures the features of the source's input row that the target has too, and its page lists the gaps.

| Source | Target | Score | Supported | Refused | Wrong | Untested | Executed |
|---|---|---:|---:|---:|---:|---:|---|
| WGSL | CUDA | [97.4 %](../pairs/wgsl-to-cuda.md) | 223 | 6 | 0 | 0 | compile-only |
| WGSL | GLSL ES | [100.0 %](../pairs/wgsl-to-gles.md) | 367 | 0 | 0 | 2 | compile-only |
| WGSL | GLSL | [100.0 %](../pairs/wgsl-to-glsl.md) | 377 | 0 | 0 | 1 | yes |
| WGSL | HIP | [97.4 %](../pairs/wgsl-to-hip.md) | 226 | 6 | 0 | 0 | compile-only |
| WGSL | HLSL | [100.0 %](../pairs/wgsl-to-hlsl.md) | 360 | 0 | 0 | 1 | yes |
| WGSL | Metal | [99.7 %](../pairs/wgsl-to-metal.md) | 358 | 0 | 1 | 1 | compile-only |
| WGSL | Mojo | [100.0 %](../pairs/wgsl-to-mojo.md) | 231 | 0 | 0 | 0 | compile-only |
| WGSL | Rust | [99.2 %](../pairs/wgsl-to-rust.md) | 355 | 3 | 0 | 1 | yes |
| WGSL | Slang | [100.0 %](../pairs/wgsl-to-slang.md) | 373 | 0 | 0 | 1 | yes |
| WGSL | SPIR-V | [100.0 %](../pairs/wgsl-to-spirv.md) | 378 | 0 | 0 | 1 | yes |
| WGSL | WebGL | [100.0 %](../pairs/wgsl-to-webgl.md) | 15 | 0 | 0 | 0 | compile-only |
| CUDA | WGSL | [100.0 %](../pairs/cuda-to-wgsl.md) | 234 | 0 | 0 | 0 | yes |
| GLSL ES | WGSL | [100.0 %](../pairs/gles-to-wgsl.md) | 367 | 0 | 0 | 2 | compile-only |
| GLSL | WGSL | [99.7 %](../pairs/glsl-to-wgsl.md) | 378 | 1 | 0 | 1 | yes |
| HIP | WGSL | [100.0 %](../pairs/hip-to-wgsl.md) | 236 | 0 | 0 | 0 | yes |
| HLSL | WGSL | [92.8 %](../pairs/hlsl-to-wgsl.md) | 427 | 33 | 0 | 1 | yes |
| Metal | WGSL | [97.6 %](../pairs/metal-to-wgsl.md) | 359 | 9 | 0 | 1 | yes |
| Mojo | WGSL | [91.8 %](../pairs/mojo-to-wgsl.md) | 213 | 6 | 13 | 0 | yes |
| OpenCL C | WGSL | [97.1 %](../pairs/opencl-to-wgsl.md) | 234 | 1 | 6 | 0 | yes |
| Rust | WGSL | [98.2 %](../pairs/rust-to-wgsl.md) | 379 | 5 | 2 | 1 | yes |
| Slang | WGSL | [99.2 %](../pairs/slang-to-wgsl.md) | 385 | 2 | 1 | 1 | yes |
| SPIR-V | WGSL | [99.7 %](../pairs/spirv-to-wgsl.md) | 376 | 1 | 0 | 1 | yes |
| WebGL | WGSL | [100.0 %](../pairs/webgl-to-wgsl.md) | 257 | 0 | 0 | 0 | compile-only |

## Gaps

A diagnostic drops its line numbers and writes the probe's own variables as `<probe>`, and one that several features share writes each feature's name as `<feature>`.

### Output

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`

### Input

Untested, by reason:

- `the probe itself is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroupElect`
