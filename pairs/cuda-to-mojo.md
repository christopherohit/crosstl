# CrossTL translation matrix: CUDA to Mojo

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native CUDA probe whose feature Mojo has too straight to Mojo, and mojo checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.5 %: 276 supported, 7 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>7 gaps: 7 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.mojo-refused: MojoRefusal: Mojo workgroup-shared scalar 'cell': only shared arrays have a Mojo spelling, a stack_allocation in AddressSpace.SHARED` (3): `atomic-add`, `atomic-compare-exchange`, `atomic-min-max`
- `project.translate.mojo-lowering-unsupported: MojoLoweringRefused: Mojo cannot lower N construct: function: call to 'sign', a built-in function of another shading language that Mojo does not define and the program does not declare (target mojo) [project.translate.mojo-lowering-unsupported]`: `roundf`
- `project.translate.rule-inexpressible: RuleInexpressibleError: __cgl_libm_cos on a N-bit floating-point operand has no helper for mojo: the helper takes binary32 values only (target mojo) [project.translate.rule-inexpressible]`: `cos`
- `project.translate.rule-inexpressible: RuleInexpressibleError: __cgl_libm_sin on a N-bit floating-point operand has no helper for mojo: the helper takes binary32 values only (target mojo) [project.translate.rule-inexpressible]`: `sin`
- `project.translate.rule-inexpressible: RuleInexpressibleError: __cgl_round_away on a N-bit floating-point operand has no helper for mojo: the helper takes binary32 values only (target mojo) [project.translate.rule-inexpressible]`: `round`

</details>
