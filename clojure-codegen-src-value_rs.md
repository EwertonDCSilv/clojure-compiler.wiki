# `src/compiler/clojure-codegen/src/value.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-codegen/src](clojure-codegen-src) · **Source:** [value.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs) · **Language:** Rust · **Lines:** 130 · **Functions:** 3 (2 documented)

## Overview

Static value classification used by `FnGen` to elide GC roots at
allocation safepoints and to fast-path primitives whose result never
needs boxing.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L8) | enum | `Flow` | *undocumented* |
| [19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L19) | enum | `VKind` | Static classification used to elide roots at allocation safepoints. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L26) | method | `VKind::join` | *undocumented* |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L36) | fn | `prim_fixnum_result` | Tests whether every successful path returns a tagged fixnum. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L51) | fn | `prim_imm_result` | Tests whether every path of a primitive returns an immediate Value. |

## Items

### `Flow`

**enum** · `pub(crate)` · [lines 8–11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L8-L11)

```rust
pub(crate) enum Flow
```

*undocumented.*

| Member | Description |
| --- | --- |
| `Val` | — |
| `Diverged` | — |

### `VKind`

**enum** · `pub(crate)` · [lines 19–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L19-L23)

```rust
pub(crate) enum VKind
```

Static classification used to elide roots at allocation safepoints.

`Imm` proves that a Value cannot be a heap pointer; `Heap` conservatively
retains eager rooting. GC: elision is sound because only proven immediates
omit roots. Unwritten frame slots remain NIL after frame entry.

| Member | Description |
| --- | --- |
| `Fixnum` | — |
| `Imm` | — |
| `Heap` | — |

### `VKind::join`

**method** · `pub(crate)` · in `impl VKind` · [lines 26–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L26-L32)

```rust
pub(crate) fn join(self, other: VKind) -> VKind
```

*undocumented.*

### `prim_fixnum_result`

**fn** · `pub(crate)` · [lines 36–48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L36-L48)

```rust
pub(crate) fn prim_fixnum_result(p: Prim) -> bool
```

Tests whether every successful path returns a tagged fixnum.

### `prim_imm_result`

**fn** · `pub(crate)` · [lines 51–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-codegen/src/value.rs#L51-L129)

```rust
pub(crate) fn prim_imm_result(p: Prim) -> bool
```

Tests whether every path of a primitive returns an immediate Value.
