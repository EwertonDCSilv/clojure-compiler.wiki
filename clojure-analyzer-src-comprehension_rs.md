# `src/compiler/clojure-analyzer/src/comprehension.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [comprehension.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs) · **Language:** Rust · **Lines:** 205 · **Functions:** 9 (9 documented)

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

## At a glance

- **Defines:** 2 enum, 2 fn, 7 method, 2 struct
- **Used by:** [ast.rs](clojure-analyzer-src-ast_rs) (2), [primitives.rs](clojure-analyzer-src-primitives_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (22), [lib.rs](clojure-span-src-lib_rs) (9), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L22) | enum | `Kind` | Which comprehension is being expanded. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L28) | enum | `Modifier` | A modifier following a binding, in source order. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L35) | struct | `Level` | One binding level: its pattern, its collection and its modifiers. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L42) | fn | `expand` | Expands `(for `bindings` body)` or `(doseq `bindings` body...)`, or returns `None`. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L74) | fn | `parse_levels` | Splits a binding vector into levels with their modifiers. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L102) | struct | `Builder` | Builds spanned forms and fresh accumulator locals for one comprehension. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L111) | method | `Builder::sym` | Unqualified symbol at the comprehension's span. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L116) | method | `Builder::core` | A `clojure.core`-qualified symbol, which user locals cannot shadow. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L124) | method | `Builder::list` | List form at the comprehension's span. |
| [129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L129) | method | `Builder::comprehension` | The whole comprehension: the folded levels, reversed (`for`) or nil (`doseq`). |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L146) | method | `Builder::level` | `(clojure.core/reduce (fn [acc pattern] step) init coll)` for the first level. |
| [163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L163) | method | `Builder::modifiers` | Applies `modifiers` in order, then the inner levels or the final step. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L186) | method | `Builder::continuation` | The next level folded into `acc`, or the body's contribution at the innermost level. |

## Items

### `Kind`

**enum** · `pub(in ::comprehension)` · [lines 22–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L22-L25)

```rust
enum Kind
```

Which comprehension is being expanded.

**Used by** (7): `RefOp` in [ast.rs](clojure-analyzer-src-ast_rs) ([L619](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L619)), `arity` in [ast.rs](clojure-analyzer-src-ast_rs) ([L748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/ast.rs#L748)), `expand` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L49)), `Builder` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L105)), `comprehension` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L131)), `continuation` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L191)), `prim_of` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/primitives.rs#L165))  

| Member | Description |
| --- | --- |
| `For` | — |
| `Doseq` | — |

### `Modifier`

**enum** · `pub(in ::comprehension)` · [lines 28–32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L28-L32)

```rust
enum Modifier<'f>
```

A modifier following a binding, in source order.

**Used by** (3): `Level` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L38)), `parse_levels` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L82)), `modifiers` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L163))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `Let` | — |
| `When` | — |
| `While` | — |

### `Level`

**struct** · `pub(in ::comprehension)` · [lines 35–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L35-L39)

```rust
struct Level<'f>
```

One binding level: its pattern, its collection and its modifiers.

**Calls** (2): [`Modifier`](clojure-analyzer-src-comprehension_rs), [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `pattern` | — |
| `coll` | — |
| `modifiers` | — |

### `expand`

**fn** · `pub(crate)` · [lines 42–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L42-L68)

```rust
pub(crate) fn expand(
    name: &str,
    args: &[SForm],
    span: Span,
    gensym: &mut Gensym<'_>,
) -> Option<SForm>
```

Expands `(for `bindings` body)` or `(doseq `bindings` body...)`, or returns `None`.

**Calls** (9): [`Kind`](clojure-analyzer-src-comprehension_rs), [`comprehension`](clojure-analyzer-src-comprehension_rs), [`parse_levels`](clojure-analyzer-src-comprehension_rs), [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `parse_levels`

**fn** · `pub(in ::comprehension)` · [lines 74–99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L74-L99)

```rust
fn parse_levels(items: &[SForm]) -> Option<Vec<Level<'_>>>
```

Splits a binding vector into levels with their modifiers.

Returns `None` for an odd vector, a modifier before any binding, an unknown
keyword or an empty vector.

**Used by** (1): `expand` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L60))  
**Calls** (5): [`Modifier`](clojure-analyzer-src-comprehension_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Builder`

**struct** · `pub(in ::comprehension)` · [lines 102–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L102-L107)

```rust
struct Builder<'g, 'a, 'b>
```

Builds spanned forms and fresh accumulator locals for one comprehension.

**Calls** (4): [`Kind`](clojure-analyzer-src-comprehension_rs), [`Gensym`](clojure-analyzer-src-destructure-pattern_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

| Member | Description |
| --- | --- |
| `span` | — |
| `gensym` | — |
| `kind` | — |
| `body` | — |

### `Builder::sym`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 111–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L111-L113)

```rust
fn sym(&self, name: &str) -> SForm
```

Unqualified symbol at the comprehension's span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::core`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 116–121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L116-L121)

```rust
fn core(&self, name: &str) -> SForm
```

A `clojure.core`-qualified symbol, which user locals cannot shadow.

**Calls** (4): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::list`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 124–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L124-L126)

```rust
fn list(&self, items: Vec<SForm>) -> SForm
```

List form at the comprehension's span.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::comprehension`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 129–143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L129-L143)

```rust
fn comprehension(&mut self, levels: &[Level<'_>]) -> SForm
```

The whole comprehension: the folded levels, reversed (`for`) or nil (`doseq`).

**Used by** (1): `expand` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L67))  
**Calls** (5): [`Kind`](clojure-analyzer-src-comprehension_rs), [`level`](clojure-analyzer-src-comprehension_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::level`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 146–160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L146-L160)

```rust
fn level(&mut self, levels: &[Level<'_>], init: SForm) -> SForm
```

`(clojure.core/reduce (fn [acc pattern] step) init coll)` for the first level.

**Used by** (2): `comprehension` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L134)), `continuation` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L188))  
**Calls** (4): [`modifiers`](clojure-analyzer-src-comprehension_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::modifiers`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 163–183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L163-L183)

```rust
fn modifiers(&mut self, modifiers: &[Modifier<'_>], inner: &[Level<'_>], acc: &SForm) -> SForm
```

Applies `modifiers` in order, then the inner levels or the final step.

**Used by** (1): `level` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L151))  
**Calls** (3): [`Modifier`](clojure-analyzer-src-comprehension_rs), [`continuation`](clojure-analyzer-src-comprehension_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Builder::continuation`

**method** · `pub(in ::comprehension)` · in `impl Builder` · [lines 186–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L186-L199)

```rust
fn continuation(&mut self, inner: &[Level<'_>], acc: &SForm) -> SForm
```

The next level folded into `acc`, or the body's contribution at the innermost level.

**Used by** (1): `modifiers` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/comprehension.rs#L165))  
**Calls** (3): [`Kind`](clojure-analyzer-src-comprehension_rs), [`level`](clojure-analyzer-src-comprehension_rs), [`SForm`](clojure-syntax-src-lib_rs)
