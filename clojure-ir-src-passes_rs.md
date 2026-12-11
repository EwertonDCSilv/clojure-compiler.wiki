# `src/compiler/clojure-ir/src/passes.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [passes.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs) · **Language:** Rust · **Lines:** 373 · **Functions:** 10 (1 documented)

## Overview

Deterministic conservative passes admitted to the initial local profile.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L9) | const | `FIXNUM_MIN` | *undocumented* |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L10) | const | `FIXNUM_MAX` | *undocumented* |
| [14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L14) | struct | `PassReport` | Structural changes made by the safe local pipeline. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L27) | fn | `run_safe_pipeline` | Runs verified local optimizations and plans roots after transformations. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L81) | fn | `remove_unreachable_blocks` | *undocumented* |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L116) | fn | `fold_constants` | *undocumented* |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L153) | fn | `fold_unary` | *undocumented* |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L168) | fn | `fold_binary` | *undocumented* |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L203) | fn | `propagate_copies` | *undocumented* |
| [234](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L234) | fn | `eliminate_common_subexpressions` | *undocumented* |
| [279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L279) | fn | `simplify_constant_branches` | *undocumented* |
| [323](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L323) | fn | `eliminate_dead_code` | *undocumented* |
| [365](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L365) | fn | `rewrite_uses` | *undocumented* |

## Items

### `FIXNUM_MIN`

**const** · `pub(in ::passes)` · [lines 9–9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L9)

```rust
const FIXNUM_MIN: i64
```

*undocumented.*

### `FIXNUM_MAX`

**const** · `pub(in ::passes)` · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L10)

```rust
const FIXNUM_MAX: i64
```

*undocumented.*

### `PassReport`

**struct** · `pub` · [lines 14–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L14-L21)

```rust
pub struct PassReport
```

Structural changes made by the safe local pipeline.

| Member | Description |
| --- | --- |
| `changed_passes` | Names of passes that changed the function, in execution order. |
| `removed_instructions` | Total removed instructions. |
| `removed_blocks` | Total removed unreachable blocks. |

### `run_safe_pipeline`

**fn** · `pub` · [lines 27–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L27-L79)

```rust
pub fn run_safe_pipeline(function: &mut Function) -> Result<PassReport, crate::VerifyError>
```

Runs verified local optimizations and plans roots after transformations.

The initial profile deliberately excludes LICM and guard elimination until
their independent semantic and Cormen gates are available.

### `remove_unreachable_blocks`

**fn** · `pub(in ::passes)` · [lines 81–114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L81-L114)

```rust
fn remove_unreachable_blocks(function: &mut Function) -> usize
```

*undocumented.*

### `fold_constants`

**fn** · `pub(in ::passes)` · [lines 116–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L116-L151)

```rust
fn fold_constants(function: &mut Function) -> bool
```

*undocumented.*

### `fold_unary`

**fn** · `pub(in ::passes)` · [lines 153–166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L153-L166)

```rust
fn fold_unary(operation: UnaryOp, value: &Constant) -> Option<Constant>
```

*undocumented.*

### `fold_binary`

**fn** · `pub(in ::passes)` · [lines 168–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L168-L201)

```rust
fn fold_binary(operation: BinaryOp, left: &Constant, right: &Constant) -> Option<Constant>
```

*undocumented.*

### `propagate_copies`

**fn** · `pub(in ::passes)` · [lines 203–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L203-L232)

```rust
fn propagate_copies(function: &mut Function) -> usize
```

*undocumented.*

### `eliminate_common_subexpressions`

**fn** · `pub(in ::passes)` · [lines 234–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L234-L277)

```rust
fn eliminate_common_subexpressions(function: &mut Function) -> usize
```

*undocumented.*

### `simplify_constant_branches`

**fn** · `pub(in ::passes)` · [lines 279–321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L279-L321)

```rust
fn simplify_constant_branches(function: &mut Function) -> bool
```

*undocumented.*

### `eliminate_dead_code`

**fn** · `pub(in ::passes)` · [lines 323–363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L323-L363)

```rust
fn eliminate_dead_code(function: &mut Function) -> usize
```

*undocumented.*

### `rewrite_uses`

**fn** · `pub(in ::passes)` · [lines 365–372](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/passes.rs#L365-L372)

```rust
fn rewrite_uses(function: &mut Function, replacements: &BTreeMap<ValueId, ValueId>)
```

*undocumented.*
