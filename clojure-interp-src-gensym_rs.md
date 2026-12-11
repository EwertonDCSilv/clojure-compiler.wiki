# `src/compiler/clojure-interp/src/gensym.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [gensym.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs) · **Language:** Rust · **Lines:** 81 · **Functions:** 3 (3 documented)

## Overview

Generated-name numbering for `gensym` and internal macro expansions (#247).

The CLI expands each namespace's macros in its own `crate::Interp`, and
expansions from different namespaces nest inside one compiled form. A
`GensymCounter` shared by every interpreter of one build therefore keeps
generated names distinct across interpreters; separate counters would restart
and let one macro's local capture another's. Numbering restarts with each
counter, so a build's expansion is deterministic.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L22) | struct | `GensymCounter` | Source of generated-name numbers; clones share the same sequence. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L26) | method | `GensymCounter::next` | Returns the next number of the shared sequence, starting at 1. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L43) | method | `crate::Interp::with_core_and_gensym` | Creates an interpreter with the bootstrap core whose `gensym` and internal expansions draw numbers from `counter`. |
| [61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L61) | fn | `gensym` | `(gensym)` and `(gensym prefix)`: a fresh unqualified symbol. |

## Items

### `GensymCounter`

**struct** · `pub` · [lines 22–22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L22)

```rust
pub struct GensymCounter(Rc<Cell<u64>>);
```

Source of generated-name numbers; clones share the same sequence.

INVARIANT: `GensymCounter::next` never returns the same number twice for
clones of one counter. The interpreter is single-threaded, so `Rc<Cell<_>>`
suffices.

| Member | Description |
| --- | --- |
| `0` | — |

### `GensymCounter::next`

**method** · `pub` · in `impl GensymCounter` · [lines 26–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L26-L30)

```rust
pub fn next(&self) -> u64
```

Returns the next number of the shared sequence, starting at 1.

### `crate::Interp::with_core_and_gensym`

**method** · `pub` · in `impl crate::Interp` · [lines 43–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L43-L50)

```rust
pub fn with_core_and_gensym(counter: GensymCounter) -> Result<Interp, String>
```

Creates an interpreter with the bootstrap core whose `gensym` and internal
expansions draw numbers from `counter`.

Interpreters of one build share a counter so that generated names never
repeat across them.

#### Errors

Returns the user-facing message from a failure in the embedded core.

### `gensym`

**fn** · `pub(crate)` · [lines 61–76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L61-L76)

```rust
pub(crate) fn gensym(counter: &GensymCounter, args: &[Value]) -> Result<Value, String>
```

`(gensym)` and `(gensym prefix)`: a fresh unqualified symbol.

The name is `G__N` without a prefix, or the prefix's `str` form followed by
`N`, as on the JVM.

#### Errors

Returns a Portuguese message when called with more than one argument.
