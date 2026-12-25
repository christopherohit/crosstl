# CrossTL translation matrix: Slang to Rust

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Slang probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 92.5 %: 434 supported, 32 refused, 3 wrong, 0 untested.

## Gaps

<details>
<summary>35 gaps: 32 refused, 3 wrong</summary>

Wrong, by cause:

- `Before SPIR-V N.N, Index must be a constant instruction`: `QuadReadLaneAt`
- `error[E0405]: cannot find trait 'IArithmetic' in this scope`: `generic-function`
- `error[E0425]: cannot find type 'float16_t' in this scope`: `half`

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out); stage: geometry entry point '<probe>' takes parameters or returns a value; rust-gpu o` (7): `geometry-input-lines`, `geometry-input-lines-adjacency`, `geometry-input-triangles`, `geometry-input-triangles-adjacency`, `geometry-invocations`, `geometry-output-line-strip`, `geometry-output-triangle-strip`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'f16vec2' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (4): `f32tof16_`, `unpackHalf2x16ToHalf`, `unpackSnorm2x16ToHalf`, `unpackUnorm2x16ToHalf`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]` (3): `task-local-invocation-index`, `task-payload-array`, `task-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: '<feature>' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]` (2): `IsHelperLane`, `helper-invocation`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'f16vec4' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `unpackSnorm4x8ToHalf`, `unpackUnorm4x8ToHalf`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: atomic: atomicCompSwap on a f32 location has no spirv_std atomic (target rust) [project.translate.rust-lowering-unsupported]`: `InterlockedCompareExchangeFloatBitwise`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]`: `DispatchMesh`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'ReportHitOptix' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `ReportHitOptix`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]`: `task`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'half2' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `asfloat16`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: built-in SV_PointCoord is not a rust-gpu fragment input (target rust) [project.translate.rust-lowering-unsupported]`: `point-coordinate`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: type imageBuffer<...>: built-in type template with no Rust spelling (target rust) [project.translate.rust-lowering-unsupported]`: `storage-texel-buffer`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_closest_hit entry point '<probe>': 'CallShader' hands on 'payload', which is the incoming_ray_payload variable; ray tracing: 'CallShader' takes the shader index as a constant generic parameter of execute_callable, which needs an integer literal (target r`: `CallShader`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: a geometry stage names one input primitive (layout(points|lines|... ) in), one output primitive and max_vertices (layout(points|line_strip|triangle_strip, max_vertices = N) out); stage: geometry entry point '<probe>' takes parameters or returns a value; rust-gpu o`: `geometry`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedAddF16x2 has no CrossGL atomic operation (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedAddF16x2`
- `project.translate.slang-import-unsupported: SlangImportRefused: CrossGL cannot represent N Slang construct: Slang InterlockedCompareStoreFloatBitwise needs a float location (target cgl) [project.translate.slang-import-unsupported]`: `InterlockedCompareStoreFloatBitwise`
- `project.translate.structured-layout-unsupported: StructuredLayoutUnsupportedError: buffer_dimensions with a stride output: the buffer outp declares no buffer layout, and the rust buffer rules are not modelled (target rust) [project.translate.structured-layout-unsupported]`: `runtime-array-length`
- `project.translate.undeclared-function: UndeclaredFunctionError: function 'concat' is not declared: it is neither a CrossGL built-in function nor a function, structure method, type or callable value of the program (target rust) [project.translate.undeclared-function]`: `concat`
- `project.translate.workgroup-uniform-load-unsupported: WorkgroupUniformLoadError: workgroupUniformLoad: '<probe>' is not a shared variable declared at program or stage scope for rust (target rust) [project.translate.workgroup-uniform-load-unsupported]`: `workgroupUniformLoad`

</details>
