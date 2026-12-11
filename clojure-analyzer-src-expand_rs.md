# `src/compiler/clojure-analyzer/src/expand.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [expand.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs) · **Language:** Rust · **Lines:** 347 · **Functions:** 8 (6 documented)

## Overview

Deterministic core-macro expansion for the compiled pipeline.

AOT compilation does not execute a general macro interpreter. This module
expands the supported `clojure.core` macros (`when`, `when-not`, `if-not`,
`cond`, `and`, `or`, `->`, `->>`, and `doto`) into forms handled directly by
semantic analysis. Top-level `extend-protocol` becomes ordered `extend-type`
declarations. `let`, `loop`, `fn`, `defn`, and `defn-` with vector or map binding
patterns are rewritten by `crate::destructure`; without patterns they remain
intact. Condition maps of `fn`/`defn`/`defn-` are rewritten first by
`crate::fn_conditions`. Other special forms are kept, and quoted data is
never traversed.

Core-macro expansion mirrors the bootstrap interpreter without creating a
dependency on it; destructuring is implemented only for the compiled pipeline.
Generated symbols use a deterministic per-call counter.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L27) | fn | `expand_all` | Recursively expands supported macros in all top-level forms. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L42) | fn | `expand_protocol` | Desugars a top-level protocol extension without crossing expression boundaries. |
| [85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L85) | fn | `simple_params` | Whether `params` is a vector of simple, non-`&` symbols. |
| [96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L96) | fn | `method_arities_ok` | Whether the forms after a protocol method name are ``params` body...` or one or more `(`params` body...)` arities, each with simple parameters. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L109) | struct | `Expander` | *undocumented* |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L114) | method | `Expander::gensym` | *undocumented* |
| [119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L119) | method | `Expander::expand` | *undocumented* |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L173) | method | `Expander::try_expand` | Performs one supported macro rewrite, or returns `None`. |
| [326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L326) | fn | `thread_into` | Inserts `expr` first for `->` or last for `->>` in one threading step. |

## Items

### `expand_all`

**fn** · `pub` · [lines 27–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L27-L34)

```rust
pub fn expand_all(forms: &[SForm]) -> Vec<SForm>
```

Recursively expands supported macros in all top-level forms.

Source spans are preserved or inherited from the enclosing macro call.
Malformed macro forms remain unexpanded so semantic analysis can issue the
appropriate source diagnostic.

### `expand_protocol`

**fn** · `pub(in ::expand)` · [lines 42–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L42-L82)

```rust
fn expand_protocol(form: &SForm) -> Option<Vec<SForm>>
```

Desugars a top-level protocol extension without crossing expression boundaries.

Targets and method forms retain their original spans. Validate every target
before returning any declarations so malformed tails cannot be discarded.
A method is `(name `params` body...)` or, with several arities (#364),
`(name (`params` body...) ...)`; parameters are simple symbols without `&`.

### `simple_params`

**fn** · `pub(in ::expand)` · [lines 85–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L85-L92)

```rust
fn simple_params(params: &SForm) -> bool
```

Whether `params` is a vector of simple, non-`&` symbols.

### `method_arities_ok`

**fn** · `pub(in ::expand)` · [lines 96–107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L96-L107)

```rust
fn method_arities_ok(forms: &[SForm]) -> bool
```

Whether the forms after a protocol method name are ``params` body...` or one
or more `(`params` body...)` arities, each with simple parameters.

### `Expander`

**struct** · `pub(in ::expand)` · [lines 109–111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L109-L111)

```rust
struct Expander
```

*undocumented.*

| Member | Description |
| --- | --- |
| `g` | — |

### `Expander::gensym`

**method** · `pub(in ::expand)` · in `impl Expander` · [lines 114–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L114-L117)

```rust
fn gensym(&mut self, prefix: &str) -> String
```

*undocumented.*

### `Expander::expand`

**method** · `pub(in ::expand)` · in `impl Expander` · [lines 119–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L119-L170)

```rust
fn expand(&mut self, f: SForm) -> SForm
```

*undocumented.*

### `Expander::try_expand`

**method** · `pub(in ::expand)` · in `impl Expander` · [lines 173–322](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L173-L322)

```rust
fn try_expand(&mut self, name: &str, args: &[SForm], span: Span) -> Option<SForm>
```

Performs one supported macro rewrite, or returns `None`.

### `thread_into`

**fn** · `pub(crate)` · [lines 326–342](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L326-L342)

```rust
pub(crate) fn thread_into(step: &SForm, expr: SForm, first: bool, span: Span) -> SForm
```

Inserts `expr` first for `->` or last for `->>` in one threading step.
