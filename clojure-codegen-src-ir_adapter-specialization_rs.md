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

### `infer_representation`

**fn** · `pub(crate)` · [lines 161–243](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L161-L243)

```rust
pub(crate) fn infer_representation(
    ast: &Ast,
    environment: &HashMap<u32, Representation>,
) -> Representation
```

*undocumented.*

### `always_diverges`

**fn** · `pub(in ::ir_adapter::specialization)` · [lines 246–254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L246-L254)

```rust
fn always_diverges(ast: &Ast) -> bool
```

Returns whether an expression has no normal value-producing path.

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

### `fixnum_specializable`

**fn** · `pub(in ::ir_adapter::specialization)` · [lines 324–333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/ir_adapter/specialization.rs#L324-L333)

```rust
fn fixnum_specializable(primitive: Prim, arguments: &[Ast]) -> bool
```

*undocumented.*
