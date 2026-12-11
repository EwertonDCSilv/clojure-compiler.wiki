# `src/compiler/clojure-codegen/src/ir_adapter/specialization.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/ir_adapter](clojure-codegen-src-ir_adapter) · **Source:** [specialization.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs) · **Language:** Rust · **Lines:** 334 · **Functions:** 6 (1 documented)

## Overview

Fixnum representation inference and AST specialization: given a slot
environment of proven `Representation`s, rewrites primitive calls whose
arguments are all provably `FixnumTagged` to use `Callee::ProvenFixnumPrim`,
letting codegen skip the generic dispatch and boxing paths. `infer_representation`
is the single source of truth for what representation an expression produces;
`facts` and `scalar_lowering`'s caller both build on it.

## At a glance

- **Defines:** 6 fn
- **Used by:** [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) (3), [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) (2)
- **Depends on:** [ast.rs](clojure-analyzer-src-ast_rs) (11), [model.rs](clojure-ir-src-model_rs) (4)
- **Exercised by tests in:** [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L12) | fn | `specialize_fixnums` | *undocumented* |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L161) | fn | `infer_representation` | *undocumented* |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L246) | fn | `always_diverges` | Returns whether an expression has no normal value-producing path. |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L256) | fn | `loop_representations` | *undocumented* |
| [290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L290) | fn | `collect_recur_representations` | *undocumented* |
| [324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L324) | fn | `fixnum_specializable` | *undocumented* |

## Items

### `specialize_fixnums`

**fn** · `pub(crate)` · [lines 12–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L12-L159)

```rust
pub(crate) fn specialize_fixnums(ast: Ast, environment: &HashMap<u32, Representation>) -> Ast
```

*undocumented.*

**Used by** (1): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L70))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`fixnum_specializable`](clojure-codegen-src-ir_adapter-specialization_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`loop_representations`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `uses_intrinsic_fixnum_results_to_remove_downstream_guards` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L247))  

### `infer_representation`

**fn** · `pub(crate)` · [lines 161–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L161-L243)

```rust
pub(crate) fn infer_representation(
    ast: &Ast,
    environment: &HashMap<u32, Representation>,
) -> Representation
```

*undocumented.*

**Used by** (6): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter.rs#L72)), `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L224)), `join_arguments` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L416](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L416)), `specialize_fixnums` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L69)), `loop_representations` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L264)), `collect_recur_representations` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L300))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`always_diverges`](clojure-codegen-src-ir_adapter-specialization_rs), [`fixnum_specializable`](clojure-codegen-src-ir_adapter-specialization_rs), [`loop_representations`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  

### `always_diverges`

**fn** · `pub(in ::ir_adapter::specialization)` · [lines 246–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L246-L254)

```rust
fn always_diverges(ast: &Ast) -> bool
```

Returns whether an expression has no normal value-producing path.

**Used by** (1): `infer_representation` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L186))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  

### `loop_representations`

**fn** · `pub(crate)` · [lines 256–288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L256-L288)

```rust
pub(crate) fn loop_representations(
    slots: &[(u32, Ast)],
    body: &Ast,
    environment: &HashMap<u32, Representation>,
) -> HashMap<u32, Representation>
```

*undocumented.*

**Used by** (3): `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L248)), `specialize_fixnums` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L88)), `infer_representation` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L183))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`collect_recur_representations`](clojure-codegen-src-ir_adapter-specialization_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  

### `collect_recur_representations`

**fn** · `pub(in ::ir_adapter::specialization)` · [lines 290–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L290-L322)

```rust
fn collect_recur_representations(
    ast: &Ast,
    environment: &HashMap<u32, Representation>,
    recur: &mut [Representation],
    seen: &mut bool,
)
```

*undocumented.*

**Used by** (1): `loop_representations` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L271))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  

### `fixnum_specializable`

**fn** · `pub(in ::ir_adapter::specialization)` · [lines 324–333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L324-L333)

```rust
fn fixnum_specializable(primitive: Prim, arguments: &[Ast]) -> bool
```

*undocumented.*

**Used by** (2): `specialize_fixnums` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L107)), `infer_representation` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L214))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs)
