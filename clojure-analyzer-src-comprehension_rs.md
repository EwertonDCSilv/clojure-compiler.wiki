# `src/compiler/clojure-analyzer/src/comprehension.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [comprehension.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs) · **Language:** Rust · **Lines:** 203 · **Functions:** 9 (7 documented)

## Overview

`for` and `doseq` comprehensions (issue #227).

Core-macro expansion calls `expand` for both macros. Each binding level
becomes a `clojure.core/reduce` whose step function destructures the level's
binding, so nested levels are nested reductions and patterns use the normal
`fn` parameter destructuring. Modifiers apply in source order to the level
they follow: `:let` wraps the rest in `let`, `:when` skips the item, and
`:while` stops that level with `clojure.core/reduced`.

`for` accumulates results by `conj` onto an empty list and reverses it, so it
is eager (the JVM's is lazy) and returns `()` when nothing matches. `doseq`
evaluates its body for effect and returns nil. Collections are evaluated once
per enclosing iteration, as on the JVM; maps fold over `[k v]` entries.
A malformed binding vector returns `None` and stays unexpanded.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L22) | enum | `Kind` | Which comprehension is being expanded. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L28) | enum | `Modifier` | A modifier following a binding, in source order. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L35) | struct | `Level` | One binding level: its pattern, its collection and its modifiers. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L42) | fn | `expand` | Expands `(for `bindings` body)` or `(doseq `bindings` body...)`, or returns `None`. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L74) | fn | `parse_levels` | Splits a binding vector into levels with their modifiers. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L102) | struct | `Builder` | Builds spanned forms and fresh accumulator locals for one comprehension. |
| [110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L110) | method | `Builder::sym` | *undocumented* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L115) | method | `Builder::core` | A `clojure.core`-qualified symbol, which user locals cannot shadow. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L122) | method | `Builder::list` | *undocumented* |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L127) | method | `Builder::comprehension` | The whole comprehension: the folded levels, reversed (`for`) or nil (`doseq`). |
| [144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L144) | method | `Builder::level` | `(clojure.core/reduce (fn [acc pattern] step) init coll)` for the first level. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L161) | method | `Builder::modifiers` | Applies `modifiers` in order, then the inner levels or the final step. |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L184) | method | `Builder::continuation` | The next level folded into `acc`, or the body's contribution at the innermost level. |

## Items

### `Kind`

**enum** · `pub(in ::comprehension)` · [lines 22–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L22-L25)

```rust
enum Kind
```

Which comprehension is being expanded.

| Member | Description |
| --- | --- |
| `For` | — |
| `Doseq` | — |

### `Modifier`

**enum** · `pub(in ::comprehension)` · [lines 28–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L28-L32)

```rust
enum Modifier<'f>
```

A modifier following a binding, in source order.

| Member | Description |
| --- | --- |
| `Let` | — |
| `When` | — |
| `While` | — |

### `Level`

**struct** · `pub(in ::comprehension)` · [lines 35–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L35-L39)

```rust
struct Level<'f>
```

One binding level: its pattern, its collection and its modifiers.

| Member | Description |
| --- | --- |
| `pattern` | — |
| `coll` | — |
| `modifiers` | — |

### `expand`

**fn** · `pub(crate)` · [lines 42–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L42-L68)

```rust
pub(crate) fn expand(
    name: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Expands `(for `bindings` body)` or `(doseq `bindings` body...)`, or returns `None`.

### `parse_levels`

**fn** · `pub(in ::comprehension)` · [lines 74–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L74-L99)

```rust
fn parse_levels(items: &[SForm]) -> Option<Vec<Level<'_>>>
```

Splits a binding vector into levels with their modifiers.

Returns `None` for an odd vector, a modifier before any binding, an unknown
keyword or an empty vector.

### `Builder`

**struct** · `pub(in ::comprehension)` · [lines 102–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L102-L107)

```rust
struct Builder<'g, 'a, 'b>
```

Builds spanned forms and fresh accumulator locals for one comprehension.

| Member | Description |
| --- | --- |
| `span` | — |
| `gensym` | — |
| `kind` | — |
| `body` | — |

### `Builder::sym`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 110–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L110-L112)

```rust
fn sym(&self, name: &str) -> SForm
```

*undocumented.*

### `Builder::core`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 115–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L115-L120)

```rust
fn core(&self, name: &str) -> SForm
```

A `clojure.core`-qualified symbol, which user locals cannot shadow.

### `Builder::list`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 122–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L122-L124)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

*undocumented.*

### `Builder::comprehension`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 127–141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L127-L141)

```rust
fn comprehension(&mut self, levels: &[Level<'_>]) -> SForm
```

The whole comprehension: the folded levels, reversed (`for`) or nil (`doseq`).

### `Builder::level`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 144–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L144-L158)

```rust
fn level(&mut self, levels: &[Level<'_>], init: SForm) -> SForm
```

`(clojure.core/reduce (fn [acc pattern] step) init coll)` for the first level.

### `Builder::modifiers`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 161–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L161-L181)

```rust
fn modifiers(&mut self, modifiers: &[Modifier<'_>], inner: &[Level<'_>], acc: &SForm) -> SForm
```

Applies `modifiers` in order, then the inner levels or the final step.

### `Builder::continuation`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 184–197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L184-L197)

```rust
fn continuation(&mut self, inner: &[Level<'_>], acc: &SForm) -> SForm
```

The next level folded into `acc`, or the body's contribution at the innermost level.
