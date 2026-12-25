# CrossTL translation matrix: CUDA to Rust

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native CUDA probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime, compared with Rust's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.6 %: 272 supported, 1 refused, 0 wrong, 2 untested.

## Gaps

<details>
<summary>1 gaps: 1 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.rust-refused: RustRefusal: type: spirv-std's glam has no vector of u8 (Vec4<u8>); rust-gpu shaders have f32, f64, i32, u32 and bool vectors`: `unorm-storage-image`

</details>

<details>
<summary>2 untested: function 2</summary>

- `the target's own probe is rejected: error: Hypot not supported yet` (2): `hypot`, `hypotf`

</details>
