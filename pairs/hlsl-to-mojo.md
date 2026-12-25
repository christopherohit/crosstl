# CrossTL translation matrix: HLSL to Mojo

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native HLSL probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.1 %: 225 supported, 2 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>2 gaps: 2 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.mojo-refused: MojoRefusal: Mojo has no append or consume buffer: AppendStructuredBuffer obj needs a hidden element counter, and structured-buffer counters are not available in Mojo, whose kernels receive buffers as plain pointers`: `AppendStructuredBuffer.Append`
- `project.translate.mojo-refused: MojoRefusal: Unsupported Mojo buffer counter call buffer_increment_counter on RWStructuredBuffer obj; structured-buffer counters are not available in Mojo, whose kernels receive buffers as plain pointers`: `RWStructuredBuffer.IncrementCounter`

</details>
