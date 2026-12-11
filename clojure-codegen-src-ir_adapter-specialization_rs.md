# `src/compiler/clojure-codegen/src/ir_adapter/specialization.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src/ir_adapter](clojure-codegen-src-ir_adapter) · **Source:** [specialization.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs) · **Language:** Rust · **Lines:** 359 · **Functions:** 6 (6 documented)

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
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L18) | fn | `specialize_fixnums` | Rewrites `ast` so that arithmetic and comparison primitives whose arguments are all proven `FixnumTagged` call `Callee::ProvenFixnumPrim`. |
| [176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L176) | fn | `infer_representation` | Returns the representation `ast` is guaranteed to produce under `environment`. |
| [261](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L261) | fn | `always_diverges` | Returns whether an expression has no normal value-producing path. |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L274) | fn | `loop_representations` | Computes the representation of each `loop` slot: the join of its initializer and of the matching argument of every `recur` in `body`, iterated to a fixed point… |
| [312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L312) | fn | `collect_recur_representations` | Joins the representation of each argument of every `recur` that targets the current loop into `recur`, and sets `seen` when one exists. |
| [349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L349) | fn | `fixnum_specializable` | Whether `primitive` has a fixnum-specialized lowering for this argument count: `inc`/`dec` with one argument, variadic `+`/`-`/`*` with at least one, and `quot… |

## Items

### `specialize_fixnums`

**fn** · `pub(crate)` · [lines 18–165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L18-L165)

```rust
pub(crate) fn specialize_fixnums(ast: Ast, environment: &HashMap<u32, Representation>) -> Ast
```

Rewrites `ast` so that arithmetic and comparison primitives whose arguments
are all proven `FixnumTagged` call `Callee::ProvenFixnumPrim`.

The rewrite recurses through every expression and extends `environment` with
the representations of `let` and `loop` bindings. Codegen lowers a proven call
without the type guard, but still checks overflow.

**Used by** (1): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L70))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`fixnum_specializable`](clojure-codegen-src-ir_adapter-specialization_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`loop_representations`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  
**Exercised by tests** (1): `uses_intrinsic_fixnum_results_to_remove_downstream_guards` in [mod.rs](clojure-codegen-tests-unit-ir_adapter-mod_rs) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/tests/unit/ir_adapter/mod.rs#L247))  

### `infer_representation`

**fn** · `pub(crate)` · [lines 176–258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L176-L258)

```rust
pub(crate) fn infer_representation(
    ast: &Ast,
    environment: &HashMap<u32, Representation>,
) -> Representation
```

Returns the representation `ast` is guaranteed to produce under
`environment`.

`FixnumTagged` covers integer literals, fixnum arithmetic whose arguments are
all fixnums, and primitives that always return a fixnum (`quot`, `mod`,
`count`, `compare` and similar). Locals take their environment entry; `do`,
`let`, `loop` and `if` follow their result expressions, ignoring an `if` branch
that always diverges. Anything else is `UnknownTagged`. This is the single
judgment used by fact inference and specialization.

**Used by** (6): `optimize_program` in [ir_adapter.rs](clojure-codegen-src-ir_adapter_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter.rs#L72)), `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L250](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L250)), `join_arguments` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L444](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L444)), `specialize_fixnums` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L75)), `loop_representations` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L282](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L282)), `collect_recur_representations` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L322))  
**Calls** (7): [`Ast`](clojure-analyzer-src-ast_rs), [`Callee`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs), [`always_diverges`](clojure-codegen-src-ir_adapter-specialization_rs), [`fixnum_specializable`](clojure-codegen-src-ir_adapter-specialization_rs), [`loop_representations`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  

### `always_diverges`

**fn** · `pub(in ::ir_adapter::specialization)` · [lines 261–269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L261-L269)

```rust
fn always_diverges(ast: &Ast) -> bool
```

Returns whether an expression has no normal value-producing path.

**Used by** (1): `infer_representation` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L201))  
**Calls** (1): [`Ast`](clojure-analyzer-src-ast_rs)  

### `loop_representations`

**fn** · `pub(crate)` · [lines 274–306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L274-L306)

```rust
pub(crate) fn loop_representations(
    slots: &[(u32, Ast)],
    body: &Ast,
    environment: &HashMap<u32, Representation>,
) -> HashMap<u32, Representation>
```

Computes the representation of each `loop` slot: the join of its initializer
and of the matching argument of every `recur` in `body`, iterated to a fixed
point because a `recur` argument can depend on other loop slots.

**Used by** (3): `collect_incoming_facts` in [facts.rs](clojure-codegen-src-ir_adapter-facts_rs) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/facts.rs#L274)), `specialize_fixnums` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L94)), `infer_representation` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L198))  
**Calls** (4): [`Ast`](clojure-analyzer-src-ast_rs), [`collect_recur_representations`](clojure-codegen-src-ir_adapter-specialization_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  

### `collect_recur_representations`

**fn** · `pub(in ::ir_adapter::specialization)` · [lines 312–344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L312-L344)

```rust
fn collect_recur_representations(
    ast: &Ast,
    environment: &HashMap<u32, Representation>,
    recur: &mut [Representation],
    seen: &mut bool,
)
```

Joins the representation of each argument of every `recur` that targets the
current loop into `recur`, and sets `seen` when one exists. It follows the
tail positions of `if`, `let` and `do`; a nested `loop` is skipped because its
`recur` targets the inner loop.

**Used by** (1): `loop_representations` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L289](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L289))  
**Calls** (3): [`Ast`](clojure-analyzer-src-ast_rs), [`infer_representation`](clojure-codegen-src-ir_adapter-specialization_rs), [`Representation`](clojure-ir-src-model_rs)  

### `fixnum_specializable`

**fn** · `pub(in ::ir_adapter::specialization)` · [lines 349–358](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L349-L358)

```rust
fn fixnum_specializable(primitive: Prim, arguments: &[Ast]) -> bool
```

Whether `primitive` has a fixnum-specialized lowering for this argument
count: `inc`/`dec` with one argument, variadic `+`/`-`/`*` with at least one,
and `quot`, `mod` and the comparisons with exactly two.

**Used by** (2): `specialize_fixnums` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L113)), `infer_representation` in [specialization.rs](clojure-codegen-src-ir_adapter-specialization_rs) ([L229](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L229))  
**Calls** (2): [`Ast`](clojure-analyzer-src-ast_rs), [`Prim`](clojure-analyzer-src-ast_rs)
