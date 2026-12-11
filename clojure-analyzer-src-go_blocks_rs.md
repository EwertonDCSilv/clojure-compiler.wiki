# `src/compiler/clojure-analyzer/src/go_blocks.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [go_blocks.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs) · **Language:** Rust · **Lines:** 230 · **Functions:** 12 (10 documented)

## Overview

The `clojure.core.async` `go` macro in compiled code (ADR-0023, #369).

Native programs have one thread, so a `go` block cannot block a thread at
`<!`/`>!` as the JVM's state machine does. After `crate::expand_all`, this
pass rewrites every `(go body...)` into continuation-passing style:

```clojure
(clojure.core.async/__go (fn* [k] <body calling k with its value>))
```

where `(<! port)` becomes `(clojure.core.async/__take port (fn* `v` rest))`,
`(>! port val)` becomes `(clojure.core.async/__put port val (fn* `ok` rest))`
and the continuation `rest` is the remainder of the block. The compiled-core
targets run every continuation through the dispatch queue, so a block never
grows the stack across a park.

Supported park positions are the expression positions of `do`, `if`,
`let`/`let*`, `loop`/`loop*`, function-call arguments (evaluated left to
right, as before) and vector, map and set literals. A `loop` that parks
becomes a local named function whose `recur` re-enters it through
`clojure.core.async/__bounce`. A park inside `fn`, `try`, `letfn`, `binding`
or another special form is E0100, because it would need the JVM's state
machine. Nested `go` blocks are rewritten first and are opaque to the outer
one, and quoted data is never traversed.

This module recognizes blocks and walks the program; the `cps` submodule
rewrites one block body.

The names `go`, `<!` and `>!` are recognized by the current namespace's
`:require` of `clojure.core.async` (alias, `:refer` or `:refer :all`) or by
full qualification; a local that shadows them is not distinguished.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L43) | const | `ASYNC_NS` | The namespace whose `go`, `<!` and `>!` this pass rewrites. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L47) | const | `OPAQUE_FORMS` | Special forms whose operands are not all evaluated expressions in order; a park inside them is rejected. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L68) | struct | `AsyncNames` | How the current namespace names `clojure.core.async`. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L79) | method | `AsyncNames::of_ns_form` | The names the `ns` form `form` gives to `clojure.core.async`. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L98) | method | `AsyncNames::names` | Whether `sym` names `clojure.core.async/<name>` here. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L114) | fn | `rewrite_program` | Rewrites every `go` block of the expanded top-level `forms`. |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L139) | fn | `list_items` | The list items of `form`, through metadata. |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L147) | fn | `head_symbol` | The head symbol of list `form`. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L155) | fn | `head_is` | Whether the unqualified head of `form` is `name`. |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L160) | struct | `Rewriter` | Rewriting state for one top-level form. |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L167) | method | `Rewriter::fresh` | *undocumented* |
| [173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L173) | method | `Rewriter::is_go` | Whether `form` is a `go` call. |
| [178](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L178) | method | `Rewriter::is_park` | Whether `form` is a `<!` or `>!` call. |
| [184](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L184) | method | `Rewriter::walk` | Copies `form`, rewriting each `go` block bottom-up. |
| [209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L209) | method | `Rewriter::contains_go` | Whether `form` contains a `go` block outside quoted data. |
| [222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L222) | method | `Rewriter::walk_all` | *undocumented* |

## Items

### `ASYNC_NS`

**const** · `pub(in ::go_blocks)` · [lines 43–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L43)

```rust
const ASYNC_NS: &str
```

The namespace whose `go`, `<!` and `>!` this pass rewrites.

### `OPAQUE_FORMS`

**const** · `pub(in ::go_blocks)` · [lines 47–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L47-L64)

```rust
const OPAQUE_FORMS: &[&str]
```

Special forms whose operands are not all evaluated expressions in order; a
park inside them is rejected.

### `AsyncNames`

**struct** · `pub(in ::go_blocks)` · [lines 68–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L68-L75)

```rust
struct AsyncNames
```

How the current namespace names `clojure.core.async`.

| Member | Description |
| --- | --- |
| `aliases` | Aliases of `clojure.core.async` (`:as`). |
| `referred` | Names referred unqualified (`:refer [...]`). |
| `all` | Whether everything is referred (`:refer :all`, `:use`). |

### `AsyncNames::of_ns_form`

**method** · `pub(in ::go_blocks)` · in `impl AsyncNames` · [lines 79–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L79-L95)

```rust
fn of_ns_form(form: &SForm) -> Self
```

The names the `ns` form `form` gives to `clojure.core.async`.

### `AsyncNames::names`

**method** · `pub(in ::go_blocks)` · in `impl AsyncNames` · [lines 98–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L98-L106)

```rust
fn names(&self, sym: &Name, name: &str) -> bool
```

Whether `sym` names `clojure.core.async/<name>` here.

### `rewrite_program`

**fn** · `pub(crate)` · [lines 114–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L114-L136)

```rust
pub(crate) fn rewrite_program(forms: &[SForm]) -> Result<Vec<SForm>, Diagnostic>
```

Rewrites every `go` block of the expanded top-level `forms`.

#### Errors

E0100 for `<!`/`>!` in a position the rewrite does not support.

### `list_items`

**fn** · `pub(in ::go_blocks)` · [lines 139–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L139-L144)

```rust
fn list_items(form: &SForm) -> Option<&[SForm]>
```

The list items of `form`, through metadata.

### `head_symbol`

**fn** · `pub(in ::go_blocks)` · [lines 147–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L147-L152)

```rust
fn head_symbol(form: &SForm) -> Option<&Name>
```

The head symbol of list `form`.

### `head_is`

**fn** · `pub(in ::go_blocks)` · [lines 155–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L155-L157)

```rust
fn head_is(form: &SForm, name: &str) -> bool
```

Whether the unqualified head of `form` is `name`.

### `Rewriter`

**struct** · `pub(in ::go_blocks)` · [lines 160–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L160-L164)

```rust
struct Rewriter<'a>
```

Rewriting state for one top-level form.

| Member | Description |
| --- | --- |
| `names` | — |
| `counter` | Build-wide counter for generated names. |

### `Rewriter::fresh`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 167–170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L167-L170)

```rust
fn fresh(&mut self, prefix: &str) -> String
```

*undocumented.*

### `Rewriter::is_go`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 173–175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L173-L175)

```rust
fn is_go(&self, form: &SForm) -> bool
```

Whether `form` is a `go` call.

### `Rewriter::is_park`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 178–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L178-L181)

```rust
fn is_park(&self, form: &SForm) -> bool
```

Whether `form` is a `<!` or `>!` call.

### `Rewriter::walk`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 184–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L184-L206)

```rust
fn walk(&mut self, form: &SForm) -> Result<SForm, Diagnostic>
```

Copies `form`, rewriting each `go` block bottom-up.

### `Rewriter::contains_go`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 209–220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L209-L220)

```rust
fn contains_go(&self, form: &SForm) -> bool
```

Whether `form` contains a `go` block outside quoted data.

### `Rewriter::walk_all`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 222–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/go_blocks.rs#L222-L224)

```rust
fn walk_all(&mut self, items: &[SForm]) -> Result<Vec<SForm>, Diagnostic>
```

*undocumented.*
