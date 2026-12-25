# CrossTL translation matrix: Rust to SPIR-V

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature SPIR-V has too straight to SPIR-V, and spirv-val checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.2 %: 479 supported, 8 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>9 gaps: 8 refused, 1 wrong</summary>

Wrong, by cause:

- `line N: OpLoad Result Type <id> 'N[%_arr_uint_int_1]' does not match Pointer <id> 'N[%gl_SampleMaskIn]'s type.`: `sample-mask-input`

Refused, by diagnostic:

- `project.translate.vulkan-geometry-stream-unsupported: GeometryStreamUnsupportedError: geometry entry point parameter '<probe>' (no system value) is neither the input primitive, the output stream, SV_GSInstanceID nor SV_PrimitiveID; vulkan geometry shaders write vertices through stage outputs and EmitVertex() (target vulkan) [project.translate.vulkan-geometry-stream-unsupported]` (3): `emit_stream_vertex`, `end_primitive`, `end_stream_primitive`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]` (2): `texel-buffer`, `texture-1d-array`
- `project.translate.vulkan-geometry-stream-unsupported: GeometryStreamUnsupportedError: geometry entry point parameter '<probe>' (no system value) is neither the input primitive, the output stream, SV_GSInstanceID nor SV_PrimitiveID; vulkan geometry shaders write vertices through stage outputs and EmitVertex() (target vulkan) [project.translate.vulkan-geometry-stream-unsupported]`: `emit_vertex`
- `project.translate.vulkan-lowering-unsupported: SpirvLoweringRefused: SPIR-V cannot lower N constructs: Unknown type None, using float as default; Could not find member zx in float; Unknown type None, using float as default; Could not find member zx in float; Could not find member y in float; Operand of '*' has no value: d.y (target vulkan) [project.translate.vulkan-l`: `expression-swizzle`
- `project.translate.vulkan-unsized-array-unsupported: UnsizedArrayUnsupportedError: unsized array '<probe>' is a parameter: only a storage buffer's last member or an array of resources may omit its element count (HLSL allows unsized arrays only for resources, MSL array bounds are constant expressions, and GLSL and WGSL allow runtime-sized arrays only as the last member of a storage blo`: `buffer-in-helper`

</details>
