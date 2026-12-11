# `src/compiler/clojure-analyzer/src/go_blocks.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [go_blocks.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs) · **Language:** Rust · **Lines:** 232 · **Functions:** 12 (12 documented)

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

## At a glance

- **Defines:** 2 const, 4 fn, 8 method, 2 struct
- **Used by:** [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) (9), [top_level.rs](clojure-analyzer-src-top_level_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (20), [lib.rs](clojure-span-src-lib_rs) (5), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (3), [lib.rs](clojure-diagnostics-src-lib_rs) (3), [grammar.rs](clojure-analyzer-src-regex_dialect-grammar_rs) (2), [top_level.rs](clojure-analyzer-src-top_level_rs) (2), [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) (1), [refers.rs](clojure-analyzer-src-refers_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L43) | const | `ASYNC_NS` | The namespace whose `go`, `<!` and `>!` this pass rewrites. |
| [47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L47) | const | `OPAQUE_FORMS` | Special forms whose operands are not all evaluated expressions in order; a park inside them is rejected. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L68) | struct | `AsyncNames` | How the current namespace names `clojure.core.async`. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L79) | method | `AsyncNames::of_ns_form` | The names the `ns` form `form` gives to `clojure.core.async`. |
| [98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L98) | method | `AsyncNames::names` | Whether `sym` names `clojure.core.async/<name>` here. |
| [114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L114) | fn | `rewrite_program` | Rewrites every `go` block of the expanded top-level `forms`. |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L139) | fn | `list_items` | The list items of `form`, through metadata. |
| [147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L147) | fn | `head_symbol` | The head symbol of list `form`. |
| [155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L155) | fn | `head_is` | Whether the unqualified head of `form` is `name`. |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L160) | struct | `Rewriter` | Rewriting state for one top-level form. |
| [168](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L168) | method | `Rewriter::fresh` | Fresh `__cljn_go_<prefix>_<n>` name. |
| [174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L174) | method | `Rewriter::is_go` | Whether `form` is a `go` call. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L179) | method | `Rewriter::is_park` | Whether `form` is a `<!` or `>!` call. |
| [185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L185) | method | `Rewriter::walk` | Copies `form`, rewriting each `go` block bottom-up. |
| [210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L210) | method | `Rewriter::contains_go` | Whether `form` contains a `go` block outside quoted data. |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L224) | method | `Rewriter::walk_all` | Rewrites each of `items`. |

## Items

### `ASYNC_NS`

**const** · `pub(in ::go_blocks)` · [lines 43–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L43)

```rust
const ASYNC_NS: &str
```

The namespace whose `go`, `<!` and `>!` this pass rewrites.

**Used by** (4): `of_ns_form` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L84)), `names` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L103)), `(top level)` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L11)), `async_sym` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L31))  

### `OPAQUE_FORMS`

**const** · `pub(in ::go_blocks)` · [lines 47–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L47-L64)

```rust
const OPAQUE_FORMS: &[&str]
```

Special forms whose operands are not all evaluated expressions in order; a
park inside them is rejected.

**Used by** (2): `(top level)` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L11)), `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L145))  

### `AsyncNames`

**struct** · `pub(in ::go_blocks)` · [lines 68–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L68-L75)

```rust
struct AsyncNames
```

How the current namespace names `clojure.core.async`.

**Used by** (3): `(top level)` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L77)), `rewrite_program` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L115)), `Rewriter` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L161))  
**Exercised by tests** (1): `names_follow_the_namespace_alias_refer_and_full_name` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L17))  

| Member | Description |
| --- | --- |
| `aliases` | Aliases of `clojure.core.async` (`:as`). |
| `referred` | Names referred unqualified (`:refer [...]`). |
| `all` | Whether everything is referred (`:refer :all`, `:use`). |

### `AsyncNames::of_ns_form`

**method** · `pub(in ::go_blocks)` · in `impl AsyncNames` · [lines 79–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L79-L95)

```rust
fn of_ns_form(form: &SForm) -> Self
```

The names the `ns` form `form` gives to `clojure.core.async`.

**Used by** (1): `rewrite_program` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L120))  
**Calls** (6): [`ASYNC_NS`](clojure-analyzer-src-go_blocks_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`form_refers`](clojure-analyzer-src-refers_rs), [`form_aliases`](clojure-analyzer-src-top_level_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `names_follow_the_namespace_alias_refer_and_full_name` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L17))  

### `AsyncNames::names`

**method** · `pub(in ::go_blocks)` · in `impl AsyncNames` · [lines 98–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L98-L106)

```rust
fn names(&self, sym: &Name, name: &str) -> bool
```

Whether `sym` names `clojure.core.async/<name>` here.

**Used by** (3): `is_go` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L175)), `is_park` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L181)), `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L133))  
**Calls** (2): [`ASYNC_NS`](clojure-analyzer-src-go_blocks_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `names_follow_the_namespace_alias_refer_and_full_name` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L25))  

### `rewrite_program`

**fn** · `pub(crate)` · [lines 114–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L114-L136)

```rust
pub(crate) fn rewrite_program(forms: &[SForm]) -> Result<Vec<SForm>, Diagnostic>
```

Rewrites every `go` block of the expanded top-level `forms`.

#### Errors

E0100 for `<!`/`>!` in a position the rewrite does not support.

**Used by** (1): `analyze_with` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/top_level.rs#L44))  
**Calls** (9): [`AsyncNames`](clojure-analyzer-src-go_blocks_rs), [`Rewriter`](clojure-analyzer-src-go_blocks_rs), [`contains_go`](clojure-analyzer-src-go_blocks_rs), [`of_ns_form`](clojure-analyzer-src-go_blocks_rs), [`walk`](clojure-analyzer-src-go_blocks_rs), [`form_ns`](clojure-analyzer-src-top_level_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `rewritten` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L10))  

### `list_items`

**fn** · `pub(in ::go_blocks)` · [lines 139–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L139-L144)

```rust
fn list_items(form: &SForm) -> Option<&[SForm]>
```

The list items of `form`, through metadata.

**Used by** (2): `head_symbol` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L148)), `values_from` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L212))  
**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `head_symbol`

**fn** · `pub(in ::go_blocks)` · [lines 147–152](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L147-L152)

```rust
fn head_symbol(form: &SForm) -> Option<&Name>
```

The head symbol of list `form`.

**Used by** (4): `head_is` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L156)), `is_go` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L175)), `is_park` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L180)), `cps_list` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L130))  
**Calls** (5): [`list_items`](clojure-analyzer-src-go_blocks_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `head_is`

**fn** · `pub(in ::go_blocks)` · [lines 155–157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L155-L157)

```rust
fn head_is(form: &SForm, name: &str) -> bool
```

Whether the unqualified head of `form` is `name`.

**Calls** (2): [`head_symbol`](clojure-analyzer-src-go_blocks_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Rewriter`

**struct** · `pub(in ::go_blocks)` · [lines 160–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L160-L164)

```rust
struct Rewriter<'a>
```

Rewriting state for one top-level form.

**Used by** (3): `rewrite_program` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L124)), `(top level)` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L166)), `(top level)` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L11))  
**Calls** (1): [`AsyncNames`](clojure-analyzer-src-go_blocks_rs)  

| Member | Description |
| --- | --- |
| `names` | — |
| `counter` | Build-wide counter for generated names. |

### `Rewriter::fresh`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 168–171](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L168-L171)

```rust
fn fresh(&mut self, prefix: &str) -> String
```

Fresh `__cljn_go_<prefix>_<n>` name.

### `Rewriter::is_go`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 174–176](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L174-L176)

```rust
fn is_go(&self, form: &SForm) -> bool
```

Whether `form` is a `go` call.

**Used by** (2): `walk` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L191)), `contains_go` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L214))  
**Calls** (3): [`head_symbol`](clojure-analyzer-src-go_blocks_rs), [`names`](clojure-analyzer-src-go_blocks_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Rewriter::is_park`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 179–182](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L179-L182)

```rust
fn is_park(&self, form: &SForm) -> bool
```

Whether `form` is a `<!` or `>!` call.

**Used by** (1): `needs` in [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks/cps.rs#L71))  
**Calls** (3): [`head_symbol`](clojure-analyzer-src-go_blocks_rs), [`names`](clojure-analyzer-src-go_blocks_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Rewriter::walk`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 185–207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L185-L207)

```rust
fn walk(&mut self, form: &SForm) -> Result<SForm, Diagnostic>
```

Copies `form`, rewriting each `go` block bottom-up.

**Used by** (2): `rewrite_program` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L130)), `walk_all` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L225))  
**Calls** (11): [`is_go`](clojure-analyzer-src-go_blocks_rs), [`walk_all`](clojure-analyzer-src-go_blocks_rs), [`rewrite_go`](clojure-analyzer-src-go_blocks-cps_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Rewriter::contains_go`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 210–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L210-L221)

```rust
fn contains_go(&self, form: &SForm) -> bool
```

Whether `form` contains a `go` block outside quoted data.

**Used by** (1): `rewrite_program` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L129))  
**Calls** (5): [`is_go`](clojure-analyzer-src-go_blocks_rs), [`quote`](clojure-analyzer-src-regex_dialect-grammar_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Rewriter::walk_all`

**method** · `pub(in ::go_blocks)` · in `impl Rewriter` · [lines 224–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L224-L226)

```rust
fn walk_all(&mut self, items: &[SForm]) -> Result<Vec<SForm>, Diagnostic>
```

Rewrites each of `items`.

**Used by** (1): `walk` in [go_blocks.rs](clojure-analyzer-src-go_blocks_rs) ([L190](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-analyzer/src/go_blocks.rs#L190))  
**Calls** (5): [`walk`](clojure-analyzer-src-go_blocks_rs), [`collect`](clojure-analyzer-src-protocol_interfaces_rs), [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
