# `src/compiler/clojure-ir/src/analysis.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [analysis.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs) · **Language:** Rust · **Lines:** 131 · **Functions:** 2 (2 documented)

## Overview

Backward liveness and conservative fixed shadow-stack root planning.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L8) | struct | `Liveness` | Block and instruction liveness sets for one verified function. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L18) | fn | `compute_liveness` | Computes deterministic backward SSA liveness. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L99) | fn | `plan_roots` | Assigns deterministic root slots to heap-capable values crossing safepoints. |

## Items

### `Liveness`

**struct** · `pub` · [lines 8–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L8-L15)

```rust
pub struct Liveness
```

Block and instruction liveness sets for one verified function.

| Member | Description |
| --- | --- |
| `live_in` | Values live on entry to each block. |
| `live_out` | Values live after each block. |
| `live_after_instruction` | Values live immediately after `(block, instruction index)`. |

### `compute_liveness`

**fn** · `pub` · [lines 18–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L18-L92)

```rust
pub fn compute_liveness(function: &Function) -> Liveness
```

Computes deterministic backward SSA liveness.

### `plan_roots`

**fn** · `pub` · [lines 99–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-ir/src/analysis.rs#L99-L130)

```rust
pub fn plan_roots(function: &mut Function) -> Liveness
```

Assigns deterministic root slots to heap-capable values crossing safepoints.

GC: unknown tagged values are heap-capable. Slots are unique in this initial
implementation; later interval coloring may reuse them without changing the
public root-visibility invariant.
