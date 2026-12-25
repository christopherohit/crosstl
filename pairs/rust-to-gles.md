# CrossTL translation matrix: Rust to GLSL ES

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Rust probe whose feature GLSL ES has too straight to GLSL ES, and glslangValidator checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 98.2 %: 437 supported, 5 refused, 3 wrong, 5 untested.

## Gaps

<details>
<summary>8 gaps: 5 refused, 3 wrong</summary>

Wrong, by cause:

- `'[]' : tessellation-control per-vertex output l-value must be indexed with gl_InvocationID`: `tessellation-control`
- `'[]' : tessellation-control per-vertex output l-value must be indexed with gl_InvocationID`: `tessellation-patch-vertices`
- `'non-opaque uniforms outside a block' : not allowed when using GLSL for Vulkan`: `descriptor-set`

Refused, by diagnostic:

- `project.translate.opengl-aggregate-initializer-invalid: OpenGLAggregateInitializerError: OpenGL aggregate initializer for 'float' cannot be lowered: the destination is not a struct, fixed array, vector, or matrix`: `expression-swizzle`
- `project.translate.opengl-geometry-stream-unsupported: GeometryStreamUnsupportedError: geometry entry point parameter '<probe>' (no system value) is neither the input primitive, the output stream, SV_GSInstanceID nor SV_PrimitiveID; opengl geometry shaders write vertices through stage outputs and EmitVertex() (target opengl) [project.translate.opengl-geometry-stream-unsupported]`: `emit_vertex`
- `project.translate.opengl-geometry-stream-unsupported: GeometryStreamUnsupportedError: geometry entry point parameter '<probe>' (no system value) is neither the input primitive, the output stream, SV_GSInstanceID nor SV_PrimitiveID; opengl geometry shaders write vertices through stage outputs and EmitVertex() (target opengl) [project.translate.opengl-geometry-stream-unsupported]`: `end_primitive`
- `project.translate.opengl-unsized-array-unsupported: UnsizedArrayUnsupportedError: unsized array '<probe>' is a parameter: only a storage buffer's last member or an array of resources may omit its element count (HLSL allows unsized arrays only for resources, MSL array bounds are constant expressions, and GLSL and WGSL allow runtime-sized arrays only as the last member of a storage blo`: `buffer-in-helper`
- `project.translate.rust-import-unsupported: RustImportRefused: CrossGL cannot represent N Rust construct: inline assembly 'asm!' is written for one instruction set, and CrossGL has no inline assembly (target cgl) [project.translate.rust-import-unsupported]`: `texel-buffer`

</details>

<details>
<summary>5 untested: graphics 3, type 2</summary>

- `the target's own probe is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_EXT_clip_cull_distance` (2): `clip-distance`, `cull-distance`
- `the target's own probe is rejected: ERROR: 0:10: '64-bit integer' : not supported with this profile: es`: `int64`
- `the target's own probe is rejected: ERROR: 0:10: '64-bit unsigned integer' : not supported with this profile: es`: `uint64`
- `the target's own probe is rejected: ERROR: 0:2: '#extension' : extension not supported: GL_OES_viewport_array`: `viewport-index`

</details>
