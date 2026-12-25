# CrossTL translation matrix: Mojo to HIP

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Mojo probe whose feature HIP has too straight to HIP, and hipcc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 96.6 %: 230 supported, 6 refused, 2 wrong, 0 untested.

## Gaps

<details>
<summary>8 gaps: 6 refused, 2 wrong</summary>

Wrong, by cause:

- `type 'float2' (aka 'HIP_vector_type<float, 2>') does not provide a subscript operator`: `nested-member-assignment`
- `type 'float4' (aka 'HIP_vector_type<float, 4>') does not provide a subscript operator`: `struct-vector-member`

Refused, by diagnostic:

- `project.translate.hip-lowering-unsupported: HipLoweringRefused: HIP cannot lower N construct: <feature>: it takes N value and N output operands (target hip) [project.translate.hip-lowering-unsupported]` (2): `frexp`, `modf`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'materialize[output](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `reserved-global-name`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'spread4(x).shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `call-result-access`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'table[(N - k)].shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-vector-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the Mojo method call 'Layout.row_major(...)' has no CrossGL form in the importer; the Mojo method call 'LayoutTensor[DType.float32, N, MutAnyOrigin, address_space = AddressSpace.SHARED].stack_allocation(...)' has no CrossGL form in the importer (target cgl`: `shared-2d-array`

</details>
