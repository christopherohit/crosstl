# CrossTL translation matrix: Metal to WGSL

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature WGSL has too straight to WGSL, and naga checked the result. The compute probes of its language constructs also ran on a runtime, compared with WGSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.6 %: 359 supported, 9 refused, 0 wrong, 1 untested.

## Gaps

<details>
<summary>9 gaps: 9 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.wgsl-foreign-builtin-call: WGSLForeignBuiltinCallError: WGSL target cannot lower the call to atomicThreadFence(): atomicThreadFence is a built-in function of another language, and WGSL declares no built-in function of that name (target wgsl) [project.translate.wgsl-foreign-builtin-call]` (7): `atomic_exchange`, `atomic_fetch_add`, `atomic_fetch_and`, `atomic_fetch_or`, `atomic_fetch_xor`, `atomic_load`, `atomic_store`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target splits the layer out of the textureLod() coordinate of an array texture, which reads the coordinate twice; assign the coordinate to a local variable first` (2): `texture-2d-array`, `texture-cube-array`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `simd_is_first`

</details>
