# CrossTL translation matrix: OpenCL C to Rust

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native OpenCL C probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime, compared with Rust's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 96.1 %: 244 supported, 2 refused, 8 wrong, 1 untested.

## Gaps

<details>
<summary>10 gaps: 2 refused, 8 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from rust-gpu, the translation computes different results from the native probe` (7): `sampled-texture`, `texture-1d`, `texture-1d-array`, `texture-2d-array`, `texture-3d`, `texture-argument`, `texture-in-helper`
- `the translation loses OpTypeSampler`: `shared-sampler`

Refused, by diagnostic:

- `project.translate.opencl-printf-value-unsupported: OpenCLPrintfValueUnsupportedError: OpenCL C printf returns an int (N, or -N on failure), and CrossGL printf, the Vulkan debug print, returns nothing, so its result cannot be read [project.translate.opencl-printf-value-unsupported]`: `printf`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'distance' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `distance`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: Hypot not supported yet`: `hypot`

</details>
