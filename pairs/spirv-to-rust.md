# CrossTL translation matrix: SPIR-V to Rust

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native SPIR-V probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. Its compute probes also ran on a runtime. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 93.3 %: 431 supported, 31 refused, 0 wrong, 0 untested.

## Gaps

<details>
<summary>31 gaps: 31 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: tessellation evaluation value '<feature>' is not an array of one value per control point; built-in: '<feature>' is used by name, and the rust-gpu output binds no entry-point parameter for it; stage interface: module-scope input '<feature>' is not passe` (8): `tessellation-domain-isolines`, `tessellation-domain-quads`, `tessellation-evaluation`, `tessellation-level-input`, `tessellation-point-mode`, `tessellation-spacing-fractional-even`, `tessellation-spacing-fractional-odd`, `tessellation-winding-cw`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: '<feature>' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]` (7): `geometry`, `geometry-input-lines`, `geometry-input-lines-adjacency`, `geometry-input-triangles`, `geometry-input-triangles-adjacency`, `geometry-output-line-strip`, `geometry-output-triangle-strip`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'payload' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]` (5): `any-hit`, `closest-hit`, `miss`, `ray-custom-attributes`, `ray-shader-record`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: tessellation control value '<feature>' is not an array of one value per control point; stage interface: module-scope input '<feature>' is not passed to an entry point; the rust-gpu output takes stage inputs and outputs as entry-point parameters only` (5): `tessellation-control`, `tessellation-control-point-mode`, `tessellation-control-spacing-fractional-even`, `tessellation-control-spacing-fractional-odd`, `tessellation-control-winding-ccw`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'attributes' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]`: `ray-reported-attributes`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: global: 'data' is written, and rust-gpu has no mutable statics (target rust) [project.translate.rust-lowering-unsupported]`: `callable`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_generation entry point '<probe>': 'CallShader' hands on a value that is not a variable; global: 'data' is written, and rust-gpu has no mutable statics; ray tracing: 'CallShader' hands on '?', which is not a ray tracing entry parameter of the function (ta`: `ray-callable-data`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: ray tracing: ray_generation entry point '<probe>': 'TraceRay' hands on a value that is not a variable; global: 'payload' is written, and rust-gpu has no mutable statics; ray tracing: 'TraceRay' with N arguments has no rust-gpu lowering (target rust) [project.translate.r`: `ray-payload`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: geometry input 'gl_InvocationID' is not an array of one value per input vertex; built-in: 'gl_PerVertex' is used by name, and the rust-gpu output binds no entry-point parameter for it; stage interface: module-scope input 'gl_InvocationID' is not passed to an en`: `geometry-invocations`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: tessellation control value 'gl_InvocationID' is not an array of one value per control point; stage: tessellation control value 'gl_PatchVerticesIn' is not an array of one value per control point; stage interface: module-scope input 'gl_InvocationID' is not pass`: `tessellation-patch-vertices`

</details>
