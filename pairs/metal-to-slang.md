# CrossTL translation matrix: Metal to Slang

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Slang has too straight to Slang, and slangc checked the result. The compute probes of its language constructs also ran on a runtime, compared with Slang's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.5 %: 439 supported, 1 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>2 gaps: 1 refused, 1 wrong</summary>

Wrong, by cause:

- `the translation loses Decoration.Patch`: `tessellation-patch-input`

Refused, by diagnostic:

- `project.translate.slang-lowering-unsupported: SlangLoweringRefused: Slang cannot lower N construct: resource parameter '<probe>' is coherent: slangc allows no coherent or volatile parameter (E31201), so its accesses would lose that behaviour (target slang) [project.translate.slang-lowering-unsupported]`: `coherent-buffer`

</details>
