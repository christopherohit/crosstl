# CrossTL translation matrix: Mojo to SPIR-V

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Mojo probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. The compute probes of its language constructs also ran on a runtime, compared with SPIR-V's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 91.7 %: 231 supported, 10 refused, 11 wrong, 0 untested.

## Gaps

<details>
<summary>21 gaps: 10 refused, 11 wrong</summary>

Wrong, by cause:

- `on vulkan-lavapipe, the translation computes different results from the native probe` (7): `aggregate-inout-parameter`, `conditional-side-effect`, `indexed-compound-assignment`, `inout-argument-lvalues`, `inout-parameter`, `out-parameter-forwarding`, `void-return`
- `the translation loses BuiltIn.LocalInvocationIndex` (2): `local-invocation-index`, `local-invocation-index-in-helper`
- `the translation loses BuiltIn.NumSubgroups` (2): `num-subgroups`, `num-subgroups-in-helper`

Refused, by diagnostic:

- `project.translate.vulkan-builtin-unsupported: SPIRVBuiltinLoweringError: Cannot lower call to '<feature>' to SPIR-V: it takes a floating-point value and an output operand` (2): `frexp`, `modf`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'materialize[output](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `reserved-global-name`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'spread4(x).shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `call-result-access`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'table[(N - k)].shuffle[N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `constant-vector-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo construct: the parameterized Mojo call 'v.shuffle[N, N, N, N](...)' has no CrossGL form in the importer (target cgl) [project.translate.mojo-import-unsupported]`: `swizzle`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the Mojo method call 'Layout.row_major(...)' has no CrossGL form in the importer; the Mojo method call 'LayoutTensor[DType.float32, N, MutAnyOrigin, address_space = AddressSpace.SHARED].stack_allocation(...)' has no CrossGL form in the importer (target cgl`: `shared-2d-array`
- `project.translate.mojo-import-unsupported: MojoImportRefused: CrossGL cannot represent N Mojo constructs: the parameterized Mojo call '(v * N.N).shuffle[N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call 'v.shuffle[N, N, N, N](...)' has no CrossGL form in the importer; the parameterized Mojo call '(v + N).shuffle[N, N](...)' has no Cr`: `expression-swizzle`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N construct: function call 'deposit' requires float* storage buffer type for argument outp passed to parameter outp: got float[] (target vulkan) [project.translate.vulkan-lowering-unsupported]`: `buffer-in-helper`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: function call 'grow' requires float* storage buffer type for argument outp + i passed to parameter x: got float[]; function call 'grow' requires float* storage buffer type for argument outp + i passed to parameter x: got float[] (target vulkan) [project.translate.vu`: `buffer-element-argument`

</details>
