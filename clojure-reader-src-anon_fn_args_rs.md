# `src/compiler/clojure-reader/src/anon_fn_args.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [anon_fn_args.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs) · **Language:** Rust · **Lines:** 107 · **Functions:** 6 (6 documented)

## Overview

Validates the argument placeholders and nesting of anonymous function
literals `#(...)`.

As in Clojure 1.12.5 `LispReader.ArgReader`, inside `#(...)` every token
that starts with `%` must match `argPat`, `%(?:(&)|([1-9][0-9]*))?`: bare
`%` (the first argument), `%&` (the rest argument), or `%N` without a
leading zero. Any other such token (`%0`, `%01`, `%1.5`, `%foo`, `%&x`) is
E0038 over the token. `N` is limited to 20, the most positional parameters
a Clojure function accepts: the JVM reads `%21` and its compiler then
rejects the function, while the native reader rejects the token, which
also bounds the parameter vector it builds. Outside `#(...)`, `%`-tokens
are ordinary symbols.

A `#(` read while another `#(...)` is open is E0037 over the inner `#(`,
also inside `#_`, as the JVM `FnReader` rejects it before reading its body.
A placeholder under syntax-quote still counts toward the arity and expands
to an auto-gensym named after the parameter, like the JVM parameter symbol.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L25) | const | `MAX_POSITIONAL` | The most positional parameters `%N` may name. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L29) | enum | `Placeholder` | One valid argument placeholder of an anonymous function literal. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L38) | method | `Placeholder::canonical_name` | The parameter name the reader binds: `%N` or `%&`. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L48) | method | `crate::discard::DiscardedArgs::record` | Counts `placeholder` toward the anonymous function's parameters. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L58) | fn | `placeholder` | The placeholder spelled `token`, or `None` when `token` does not match `argPat` or names a parameter past `MAX_POSITIONAL`. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L75) | method | `crate::Reader::in_anon_fn` | Whether an anonymous function literal is being read. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L80) | method | `crate::Reader::invalid_placeholder` | Builds E0038 for the `%`-token `token` at `span`, read inside `#(...)`. |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L93) | method | `crate::Reader::nested_anon_fn` | Consumes the `(` of a nested `#(` that starts at `start` and builds E0037 over it. |

## Items

### `MAX_POSITIONAL`

**const** · `pub(crate)` · [lines 25–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L25)

```rust
pub(crate) const MAX_POSITIONAL: u32
```

The most positional parameters `%N` may name.

### `Placeholder`

**enum** · `pub(crate)` · [lines 29–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L29-L34)

```rust
pub(crate) enum Placeholder
```

One valid argument placeholder of an anonymous function literal.

| Member | Description |
| --- | --- |
| `Positional` | `%` or `%N`: the positional parameter with this 1-based index. |
| `Rest` | `%&`: the rest parameter. |

### `Placeholder::canonical_name`

**method** · `pub(crate)` · in `impl Placeholder` · [lines 38–43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L38-L43)

```rust
pub(crate) fn canonical_name(self) -> String
```

The parameter name the reader binds: `%N` or `%&`.

### `crate::discard::DiscardedArgs::record`

**method** · `pub(crate)` · in `impl crate::discard::DiscardedArgs` · [lines 48–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L48-L53)

```rust
pub(crate) fn record(&mut self, placeholder: Placeholder)
```

Counts `placeholder` toward the anonymous function's parameters.

### `placeholder`

**fn** · `pub(crate)` · [lines 58–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L58-L71)

```rust
pub(crate) fn placeholder(token: &str) -> Option<Placeholder>
```

The placeholder spelled `token`, or `None` when `token` does not match
`argPat` or names a parameter past `MAX_POSITIONAL`.

### `crate::Reader::in_anon_fn`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 75–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L75-L77)

```rust
pub(crate) fn in_anon_fn(&self) -> bool
```

Whether an anonymous function literal is being read.

### `crate::Reader::invalid_placeholder`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 80–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L80-L89)

```rust
pub(crate) fn invalid_placeholder(&self, token: &str, span: Span) -> Diagnostic
```

Builds E0038 for the `%`-token `token` at `span`, read inside `#(...)`.

### `crate::Reader::nested_anon_fn`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 93–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L93-L101)

```rust
pub(crate) fn nested_anon_fn(&mut self, start: u32) -> Diagnostic
```

Consumes the `(` of a nested `#(` that starts at `start` and builds
E0037 over it.
