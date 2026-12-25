# CrossTL translation matrix: Rust to HLSL

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature HLSL has too straight to HLSL, and dxc checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 97.4 %: 495 supported, 10 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>13 gaps: 10 refused, 3 wrong</summary>

Wrong, by cause:

- `validation errors`: `stencil-export`
- `no member named 'sample_depth_reference_with' in 'Texture2D<vector<float, 4> >'`: `Image::sample_depth_reference_with(bias)`
- `the translation loses Decoration.DescriptorSet`: `descriptor-set`

Refused, by diagnostic:

- `project.translate.directx-refused: DirectXRefusal: DirectX geometry stage parameters must include an HLSL stream output parameter: PointStream<T>, LineStream<T>, or TriangleStream<T>` (2): `emit_vertex`, `end_primitive`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]` (2): `texel-buffer`, `texture-1d-array`
- `project.translate.directx-aggregate-initializer-invalid: DirectXAggregateInitializerError: DirectX aggregate initializer for 'float' expects at most N elements, got N`: `expression-swizzle`
- `project.translate.directx-lowering-unsupported: DirectXLoweringRefused: DirectX cannot lower N construct: local declaration: the type of 'm' is not written and cannot be inferred from its initializer (target directx) [project.translate.directx-lowering-unsupported]`: `enum-constant`
- `project.translate.directx-refused: DirectXRefusal: DirectX fragment stage SV_Coverage parameter 'mask' must be scalar uint, or the one-word int, int[N] or uint[N] coverage input`: `sample-mask`
- `project.translate.directx-unsized-array-unsupported: UnsizedArrayUnsupportedError: unsized array '<probe>' is a parameter: only a storage buffer's last member or an array of resources may omit its element count (HLSL allows unsized arrays only for resources, MSL array bounds are constant expressions, and GLSL and WGSL allow runtime-sized arrays only as the last member of a storage blo`: `buffer-in-helper`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: the macro 'spirv_std::debug_printf!' has no CrossGL translation: its expansion is not known to the importer (target cgl) [project.translate.rust-import-unsupported]`: `debug_printf!`
- `project.translate.unresolved-source-type: DirectXUnresolvedSourceTypeError: DirectX translation could not resolve source type metadata for storage image resource argument 'img' used by operation 'imageStore' in function '<probe>'. Declare or annotate the source resource type before translating to DirectX.`: `storage-texel-buffer`

</details>
