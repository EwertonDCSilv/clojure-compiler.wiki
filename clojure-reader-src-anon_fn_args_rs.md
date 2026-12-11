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

## At a glance

- **Defines:** 1 const, 1 enum, 1 fn, 5 method
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (7), [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) (5)
- **Depends on:** [lib.rs](clojure-diagnostics-src-lib_rs) (4), [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-span-src-lib_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-anon_fn_args-mod_rs) (4)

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

**Used by** (2): `placeholder` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L67)), `invalid_placeholder` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L87))  

### `Placeholder`

**enum** · `pub(crate)` · [lines 29–34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L29-L34)

```rust
pub(crate) enum Placeholder
```

One valid argument placeholder of an anonymous function literal.

**Used by** (6): `(top level)` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L36)), `record` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L48)), `placeholder` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L58)), `collect_pct` in [lib.rs](clojure-reader-src-lib_rs) ([L607](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L607)), `(top level)` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L8)), `syntax_quoted_placeholder` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L131))  
**Exercised by tests** (2): `classifies_placeholder_tokens_like_arg_pat` in [mod.rs](clojure-reader-tests-unit-anon_fn_args-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L20)), `canonical_names_number_bare_percent` in [mod.rs](clojure-reader-tests-unit-anon_fn_args-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L44))  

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

**Used by** (1): `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L148))  
**Exercised by tests** (1): `canonical_names_number_bare_percent` in [mod.rs](clojure-reader-tests-unit-anon_fn_args-mod_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L44))  

### `crate::discard::DiscardedArgs::record`

**method** · `pub(crate)` · in `impl crate::discard::DiscardedArgs` · [lines 48–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L48-L53)

```rust
pub(crate) fn record(&mut self, placeholder: Placeholder)
```

Counts `placeholder` toward the anonymous function's parameters.

**Used by** (1): `syntax_quoted_placeholder` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L138))  
**Calls** (1): [`Placeholder`](clojure-reader-src-anon_fn_args_rs)  

### `placeholder`

**fn** · `pub(crate)` · [lines 58–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L58-L71)

```rust
pub(crate) fn placeholder(token: &str) -> Option<Placeholder>
```

The placeholder spelled `token`, or `None` when `token` does not match
`argPat` or names a parameter past `MAX_POSITIONAL`.

**Used by** (3): `classify_token` in [lib.rs](clojure-reader-src-lib_rs) ([L515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L515)), `collect_pct` in [lib.rs](clojure-reader-src-lib_rs) ([L606](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L606)), `syntax_quoted_placeholder` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L136))  
**Calls** (2): [`MAX_POSITIONAL`](clojure-reader-src-anon_fn_args_rs), [`Placeholder`](clojure-reader-src-anon_fn_args_rs)  
**Exercised by tests** (1): `classifies_placeholder_tokens_like_arg_pat` in [mod.rs](clojure-reader-tests-unit-anon_fn_args-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/anon_fn_args/mod.rs#L20))  

### `crate::Reader::in_anon_fn`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 75–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L75-L77)

```rust
pub(crate) fn in_anon_fn(&self) -> bool
```

Whether an anonymous function literal is being read.

**Used by** (2): `read_anon_fn` in [lib.rs](clojure-reader-src-lib_rs) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L317)), `classify_token` in [lib.rs](clojure-reader-src-lib_rs) ([L515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L515))  

### `crate::Reader::invalid_placeholder`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 80–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L80-L89)

```rust
pub(crate) fn invalid_placeholder(&self, token: &str, span: Span) -> Diagnostic
```

Builds E0038 for the `%`-token `token` at `span`, read inside `#(...)`.

**Used by** (1): `classify_token` in [lib.rs](clojure-reader-src-lib_rs) ([L516](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L516))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`MAX_POSITIONAL`](clojure-reader-src-anon_fn_args_rs), [`Span`](clojure-span-src-lib_rs)  

### `crate::Reader::nested_anon_fn`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 93–101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/anon_fn_args.rs#L93-L101)

```rust
pub(crate) fn nested_anon_fn(&mut self, start: u32) -> Diagnostic
```

Consumes the `(` of a nested `#(` that starts at `start` and builds
E0037 over it.

**Used by** (1): `read_anon_fn` in [lib.rs](clojure-reader-src-lib_rs) ([L318](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L318))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`with_help`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`span_from`](clojure-reader-src-lib_rs)
