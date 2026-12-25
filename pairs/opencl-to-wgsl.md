# CrossTL translation matrix: OpenCL C to WGSL

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature WGSL has too straight to WGSL, and naga checked the result. The compute probes of its language constructs also ran on a runtime, compared with WGSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.1 %: 234 supported, 1 refused, 6 wrong, 0 untested.

## Gaps

<details>
<summary>7 gaps: 1 refused, 6 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from naga, the translation computes different results from the native probe` (5): `sampled-texture`, `texture-1d`, `texture-3d`, `texture-argument`, `texture-in-helper`
- `the translation loses OpTypeSampler`: `shared-sampler`

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target splits the layer out of the texelFetch() coordinate of an array texture, which reads the coordinate twice; assign the coordinate to a local variable first`: `texture-2d-array`

</details>
