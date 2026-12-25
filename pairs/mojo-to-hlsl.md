# CrossTL translation matrix: Mojo to HLSL

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Mojo probe whose feature HLSL has too straight to HLSL, and dxc checked the result. The compute probes of its language constructs also ran on a runtime, compared with HLSL's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 90.7 %: 206 supported, 10 refused, 11 wrong, 0 untested.

## Gaps

<details>
<summary>21 gaps: 10 refused, 11 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe as SPIR-V from dxc, the translation computes different results from the native probe` (8): `aggregate-inout-parameter`, `conditional-side-effect`, `indexed-compound-assignment`, `inout-argument-lvalues`, `inout-parameter`, `out-parameter-forwarding`, `struct-buffer-metal-vector`, `void-return`
- `the translation loses BuiltIn.LocalInvocationIndex` (2): `local-invocation-index`, `local-invocation-index-in-helper`
- `validation errors`: `loop-condition-call`

Refused, by diagnostic:

- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: <feature>: it takes a value and a second operand (target directx) [project.translate.directx-lowering-unsupported]` (2): `frexp`, `modf`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N constructs: local declaration: the type of 'a' is not written and cannot be inferred from its initializer; generation then failed: DirectX typed buffer atomic 'atomicAdd' requires int result context for int target: expected float (target directx) [project.translate.directx-low`: `atomic-add`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N constructs: local declaration: the type of 'a' is not written and cannot be inferred from its initializer; generation then failed: DirectX typed buffer atomic 'atomicLoad' requires int result context for int target: expected float (target directx) [project.translate.directx-lo`: `atomic-min-max`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'materialize[output](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `reserved-global-name`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'spread4(x).shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `call-result-access`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'table[(N - k)].shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-vector-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'v.shuffle[N, N, N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `swizzle`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the Mojo method call 'Layout.row_major(...)' has no CrossGL form in the importer; the Mojo method call 'LayoutTensor[DType.float32, N, MutAnyOrigin, address_space = AddressSpace.SHARED].stack_allocation(...)' has no CrossGL form in the importer (target cgl`: `shared-2d-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call '(v * N.N).shuffle[N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'v.shuffle[N, N, N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call '(v + N).shuffle[N, N](...)' has no Cr`: `expression-swizzle`

</details>
