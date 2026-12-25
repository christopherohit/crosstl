# CrossTL translation matrix: Rust to Metal

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature Metal has too straight to Metal, and metal checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.4 %: 412 supported, 8 refused, 3 wrong, 2 untested.

## Gaps

<details>
<summary>11 gaps: 8 refused, 3 wrong</summary>

Wrong, by cause:

- `'sample_mask' attribute cannot be applied to types`: `sample-mask`
- `type 'int' is not valid for attribute 'stencil'`: `stencil-export`
- `the translation loses Decoration.Invariant`: `invariant-position`

Refused, by diagnostic:

- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]` (2): `texel-buffer`, `texture-1d-array`
- `project.translate.metal-ast-node-unlowered: GeneratedAstTextError: the metal emitter has no lowering for an AST node and printed it instead of metal code: ConstructorNode(constructor_type=NamedType(name=Couple, generic_args=[]), arguments=N); (target metal) [project.translate.metal-ast-node-unlowered]`: `type-alias`
- `project.translate.metal-lowering-unsupported: MetalLoweringRefused: Metal cannot lower N construct: local declaration: the type of 'arr' is not written and cannot be inferred from its initializer (target metal) [project.translate.metal-lowering-unsupported]`: `expression-swizzle`
- `project.translate.metal-lowering-unsupported: MetalLoweringRefused: Metal cannot lower N construct: local declaration: the type of 'm' is not written and cannot be inferred from its initializer (target metal) [project.translate.metal-lowering-unsupported]`: `enum-constant`
- `project.translate.metal-refused: MetalRefusal: Conflicting Metal resource binding for '<probe>': buffer(N) overlaps 'tex' buffer(N)`: `unsized-array-of-textures`
- `project.translate.metal-stage-varying-link-unsupported: MetalVaryingLinkError: stage varying 'clip': a Metal [[clip_distance]] member is a float or a float array, not 'None' (target metal) [project.translate.metal-stage-varying-link-unsupported]`: `clip-distance`
- `project.translate.metal-unsized-array-unsupported: UnsizedArrayUnsupportedError: unsized array '<probe>' is a parameter: only a storage buffer's last member or an array of resources may omit its element count (HLSL allows unsized arrays only for resources, MSL array bounds are constant expressions, and GLSL and WGSL allow runtime-sized arrays only as the last member of a storage blo`: `buffer-in-helper`

</details>

<details>
<summary>2 untested: function 2</summary>

- `untested in the rust input row: the probe itself is rejected: error: saturating_add is not implemented yet`: `IVec3::saturating_add`
- `untested in the rust input row: the probe itself is rejected: error: saturating_sub is not implemented yet`: `IVec3::saturating_sub`

</details>
