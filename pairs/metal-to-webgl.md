# CrossTL translation matrix: Metal to WebGL

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature WebGL has too straight to WebGL, and glslangValidator checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 100.0 %: 15 supported, 0 refused, 0 wrong, 3 untested.

## Gaps

<details>
<summary>3 untested: function 3</summary>

- `metal is not installed to check the uniform-shaped metal probe` (3): `dfdx`, `dfdy`, `fwidth`

</details>
