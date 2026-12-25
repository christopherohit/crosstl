# CrossTL translation matrix: Metal to Rust

Measured on commit [`0433f66`](https://github.com/CrossGL/crosstl/commit/0433f66028492e1d4ffbdd63333f56016c2e962d) at 2026-12-25T08:53:31Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature Rust has too straight to Rust, and rust-gpu checked the result. The compute probes of its language constructs also ran on a runtime, compared with Rust's own. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 95.1 %: 391 supported, 20 refused, 0 wrong, 2 untested.

## Gaps

<details>
<summary>20 gaps: 20 refused, 0 wrong</summary>

Refused, by diagnostic:

- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: mesh entry point '<probe>' names no thread-group size (target rust) [project.translate.rust-lowering-unsupported]` (10): `mesh-cull-primitive`, `mesh-layer`, `mesh-local-invocation-index`, `mesh-output-lines`, `mesh-output-points`, `mesh-per-primitive-output`, `mesh-primitive-id`, `mesh-task-payload`, `mesh-viewport-index`, `mesh-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: task entry point '<probe>' names no thread-group size; function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]` (3): `task-local-invocation-index`, `task-payload-array`, `task-workgroup-id`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'NonUniformResourceIndex' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]` (2): `array-of-textures-loop-index`, `unsized-array-of-textures`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: built-in: 'gl_HelperInvocation' is used by name, and the rust-gpu output binds no entry-point parameter for it (target rust) [project.translate.rust-lowering-unsupported]`: `helper-invocation`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: function: 'float16' has no rust-gpu lowering for these operands (target rust) [project.translate.rust-lowering-unsupported]`: `half`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N construct: stage: mesh entry point '<probe>' names no thread-group size (target rust) [project.translate.rust-lowering-unsupported]`: `mesh`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: stage: task entry point '<probe>' names no thread-group size; function: 'DispatchMesh' hands on a payload that is not the task payload variable (target rust) [project.translate.rust-lowering-unsupported]`: `task`
- `project.translate.rust-lowering-unsupported: RustLoweringRefused: Rust cannot lower N constructs: type: Vec<f32> is a heap vector, which a no_std rust-gpu shader cannot allocate; type: a dynamic array (Vec) needs an allocator, which rust-gpu shaders do not have (target rust) [project.translate.rust-lowering-unsupported]`: `constant-array-size`

</details>

<details>
<summary>2 untested: function 2</summary>

- `the target's own probe is rejected: error: saturating_add is not implemented yet`: `addsat`
- `the target's own probe is rejected: error: saturating_sub is not implemented yet`: `subsat`

</details>
