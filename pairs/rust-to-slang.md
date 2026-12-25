# CrossTL translation matrix: Rust to Slang

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature Slang has too straight to Slang, and slangc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.8 %: 480 supported, 4 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>6 gaps: 4 refused, 2 wrong</summary>

Wrong, by cause:

- `error[E30013]: invalid subscript expression: no subscript declarations found for type 'initializer list'`: `expression-swizzle`
- `error[E30701]: type 'uint[N]' is not valid for system value semantic 'SV_Coverage'; expected 'uint'`: `sample-mask`

Refused, by diagnostic:

- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]` (2): `texel-buffer`, `texture-1d-array`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: the macro 'spirv_std::debug_printf!' has no CrossGL translation: its expansion is not known to the importer (target cgl) [project.translate.rust-import-unsupported]`: `debug_printf!`
- `project.translate.slang-refused: SlangRefusal: Unsupported gl_SampleMaskIn stage parameter semantic for Slang codegen; expected uint type`: `sample-mask-input`

</details>
