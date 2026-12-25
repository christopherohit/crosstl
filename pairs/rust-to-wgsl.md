# CrossTL translation matrix: Rust to WGSL

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature WGSL has too straight to WGSL, and naga checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.2 %: 379 supported, 5 refused, 2 wrong, 1 untested.

## Gaps

<details>
<summary>7 gaps: 5 refused, 2 wrong</summary>

Wrong, by cause:

- `expected ';', found "("`: `Image::sample_depth_reference_with(bias)`
- `the translation loses Decoration.Invariant`: `invariant-position`

Refused, by diagnostic:

- `project.translate.wgsl-refused: WGSLRefusal: WGSL target does not support CrossGL texture function textureCompareGrad yet` (2): `Image::sample_depth_reference_by_gradient`, `Image::sample_depth_reference_with(grad)`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target only lowers textureCompareLod() when the explicit LOD operand is literal N because textureSampleCompareLevel samples mip level N` (2): `Image::sample_depth_reference_by_lod`, `Image::sample_depth_reference_with(lod)`
- `project.translate.wgsl-refused: WGSLRefusal: WGSL target cannot infer a concrete type for local variable arr declared as void`: `expression-swizzle`

</details>

<details>
<summary>1 untested: function 1</summary>

- `the target's own probe is rejected: error: no definition in scope for identifier: 'subgroupElect'`: `subgroup_elect`

</details>
