# `src/compiler/clojure-ir/src/analysis.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-ir/src](clojure-ir-src) · **Source:** [analysis.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs) · **Language:** Rust · **Lines:** 131 · **Functions:** 2 (2 documented)

## Overview

Backward liveness and conservative fixed shadow-stack root planning.

## At a glance

- **Defines:** 2 fn, 1 struct
- **Entry points** (public or exported): `compute_liveness`, `plan_roots`
- **Used by:** [lib.rs](clojure-ir-src-lib_rs) (1), [passes.rs](clojure-ir-src-passes_rs) (1), [verify.rs](clojure-ir-src-verify_rs) (1)
- **Depends on:** [model.rs](clojure-ir-src-model_rs) (7), [lib.rs](clojure-span-src-lib_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L8) | struct | `Liveness` | Block and instruction liveness sets for one verified function. |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L18) | fn | `compute_liveness` | Computes deterministic backward SSA liveness. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L99) | fn | `plan_roots` | Assigns deterministic root slots to heap-capable values crossing safepoints. |

## Items

### `Liveness`

**struct** · `pub` · [lines 8–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L8-L15)

```rust
pub struct Liveness
```

Block and instruction liveness sets for one verified function.

**Used by** (3): `compute_liveness` in [analysis.rs](clojure-ir-src-analysis_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L18)), `plan_roots` in [analysis.rs](clojure-ir-src-analysis_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L99)), `(top level)` in [lib.rs](clojure-ir-src-lib_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/lib.rs#L15))  
**Calls** (2): [`BlockId`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs)  

| Member | Description |
| --- | --- |
| `live_in` | Values live on entry to each block. |
| `live_out` | Values live after each block. |
| `live_after_instruction` | Values live immediately after `(block, instruction index)`. |

### `compute_liveness`

**fn** · `pub` · [lines 18–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L18-L92)

```rust
pub fn compute_liveness(function: &Function) -> Liveness
```

Computes deterministic backward SSA liveness.

**Used by** (2): `plan_roots` in [analysis.rs](clojure-ir-src-analysis_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L100)), `verify_roots` in [verify.rs](clojure-ir-src-verify_rs) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/verify.rs#L332))  
**Calls** (5): [`Liveness`](clojure-ir-src-analysis_rs), [`BlockId`](clojure-ir-src-model_rs), [`ValueId`](clojure-ir-src-model_rs), [`successors`](clojure-ir-src-model_rs), [`map`](clojure-span-src-lib_rs)  

### `plan_roots`

**fn** · `pub` · [lines 99–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/analysis.rs#L99-L130)

```rust
pub fn plan_roots(function: &mut Function) -> Liveness
```

Assigns deterministic root slots to heap-capable values crossing safepoints.

GC: unknown tagged values are heap-capable. Slots are unique in this initial
implementation; later interval coloring may reuse them without changing the
public root-visibility invariant.

**Used by** (1): `run_safe_pipeline` in [passes.rs](clojure-ir-src-passes_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-ir/src/passes.rs#L73))  
**Calls** (5): [`Liveness`](clojure-ir-src-analysis_rs), [`compute_liveness`](clojure-ir-src-analysis_rs), [`is_heap_capable`](clojure-ir-src-model_rs), [`may_safepoint`](clojure-ir-src-model_rs), [`map`](clojure-span-src-lib_rs)
