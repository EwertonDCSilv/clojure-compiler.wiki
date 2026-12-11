# `src/compiler/clojure-codegen/src/ir_adapter.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [ir_adapter.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs) · **Language:** Rust · **Lines:** 94 · **Functions:** 1 (1 documented)

## Overview

Analyzer-AST adapter for the optional compiler-owned optimization IR.

The first delivered slice lowers pure scalar islands to `clojure-ir`, runs
the verified local profile, and materializes proven constants back into the
analyzer program before the existing Cranelift lowering. Every AST variant is
traversed, while unsupported or effectful regions remain byte-for-byte
equivalent to the direct path. Full function CFG lowering remains tracked by
ADR-0014.

`optimize_program` is the single entry point and orchestrates four
independent passes, split by responsibility and invariant: `scalar_lowering`
(constant-folds pure scalar islands through `clojure-ir`), `escape`
(finds functions taken as a value, for `facts` to treat conservatively),
`facts` (an interprocedural fixed point proving which method parameters
are always called with a fixnum), and `specialization` (rewrites AST
primitive calls proven fixnum-only to their specialized form). Pass order
is fixed: scalar folding first, then fact inference (which depends on
`escape`), then specialization (applied both per-method with its proven
parameter environment, and once more over `main_body` with an empty one).

## At a glance

- **Defines:** 1 fn
- **Used by:** [lib.rs](clojure-codegen-src-lib_rs) (1)
- **Depends on:** [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) (2), [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) (2), [ast.rs](clojure-analyzer-src-ast_rs) (1), [scalar_lowering.rs](clojure-codegen-src-ir_adapter-scalar_lowering_rs) (1), [lib.rs](clojure-diagnostics-src-lib_rs) (1), [model.rs](clojure-ir-src-model_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L39) | fn | `optimize_program` | Clones and conservatively optimizes every expression in a program. |

## Items

### `optimize_program`

**fn** · `pub(crate)` · [lines 39–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L39-L89)

```rust
pub(super) fn optimize_program(program: &Program) -> Result<Program, Diagnostic>
```

Clones and conservatively optimizes every expression in a program.

**Used by** (1): `compile_object_with_options_and_stats` in [lib.rs](clojure-codegen-src-lib_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/lib.rs#L186))  
**Calls** (8): [`Program`](clojure-analyzer-src-ast_rs), [`infer_parameter_facts`](clojure-codegen-src-ir_adapter-facts_rs), [`method_environment`](clojure-codegen-src-ir_adapter-facts_rs), [`optimize_ast`](clojure-codegen-src-ir_adapter-scalar_lowering_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`specialize_fixnums`](clojure-codegen-src-ir_adapter-specialization_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Representation`](clojure-ir-src-model_rs)  
**Exercised by tests** (5): `marks_fixnum_operations_closed_over_a_loop_fixed_point` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L67)), `leaves_unknown_function_parameters_on_the_guarded_path` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L101)), `propagates_fixnum_facts_through_a_direct_function_call` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L133)), `does_not_specialize_parameters_of_an_escaped_function` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L184)), `joins_every_direct_call_before_specializing_a_parameter` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L227))
