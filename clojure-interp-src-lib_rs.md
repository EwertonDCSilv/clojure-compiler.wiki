# `src/compiler/clojure-interp/src/lib.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs) · **Language:** Rust · **Lines:** 920 · **Functions:** 36 (36 documented)

## Overview

Bootstrap interpreter for the source-level subset.

`Interp` reads and evaluates Clojure forms with `clojure_value::Value`,
installs fundamental primitives from Rust, and can load the self-hosted
bootstrap library in `CORE_CLJ`. It is useful for frontend execution and
macro bootstrap work. It is not the execution engine for generated programs:
native objects use the tagged C runtime owned by `clojure-codegen`.

## At a glance

- **Defines:** 1 const, 1 enum, 6 fn, 30 method, 2 struct, 2 trait impl method, 1 type
- **Entry points** (public or exported): `Interp::new`, `Interp::take_output`, `Interp::peek_output`, `Interp::with_core`, `Interp::define`, `Interp::get_global`, `Interp::eval_source`, `Interp::eval_top`, `Interp::call_main`, `Interp::invoke_pub`, `form_to_value`, `seq_items`
- **Used by:** [tests.rs](clojure-interp-src-tests_rs) (17), [destructure.rs](clojure-interp-src-destructure_rs) (13), [main.rs](clojure-native-cli-src-main_rs) (11), [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) (7), [gensym.rs](clojure-interp-src-gensym_rs) (6), [strings.rs](clojure-interp-src-strings_rs) (5), [host.rs](clojure-interp-src-host_rs) (3), [primitives.rs](clojure-interp-src-primitives_rs) (3), [namespace.rs](clojure-interp-src-namespace_rs) (1), [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (1)
- **Depends on:** [lib.rs](clojure-value-src-lib_rs) (61), [lib.rs](clojure-syntax-src-lib_rs) (42), [lib.rs](clojure-span-src-lib_rs) (37), [gensym.rs](clojure-interp-src-gensym_rs) (5), [destructure.rs](clojure-interp-src-destructure_rs) (3), [namespace.rs](clojure-interp-src-namespace_rs) (2), [host.rs](clojure-interp-src-host_rs) (1), [strings.rs](clojure-interp-src-strings_rs) (1), [lib.rs](clojure-reader-src-lib_rs) (1)
- **Exercised by tests in:** [macro_support.rs](clojure-interp-tests-macro_support_rs) (22), [mod.rs](clojure-interp-tests-unit-tests-mod_rs) (17), [destructuring.rs](clojure-interp-tests-destructuring_rs) (7), [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) (7), [regex.rs](clojure-interp-tests-regex_rs) (6), [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) (4)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L28) | const | `CORE_CLJ` | Minimal bootstrap `clojure.core` written in the interpreted subset. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L32) | struct | `EvalError` | Interpreter failure with an optional source range. |
| [41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L41) | method | `EvalError::new` | Error without a source range. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L48) | method | `EvalError::at` | Error located at `span`. |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L60) | enum | `Control` | Internal non-local control flow for an error or `recur`. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L66) | trait impl method | `Control::from` | *trait implementation; see the trait's documentation* |
| [72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L72) | type | `E` | Outcome of evaluating a form: a value, or an error or `recur` in flight. |
| [79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L79) | struct | `Interp` | Mutable state of one bootstrap interpreter. |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L94) | trait impl method | `Interp::default` | *trait implementation; see the trait's documentation* |
| [104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L104) | method | `Interp::new` | Creates an interpreter with Rust primitives and an empty global scope. |
| [109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L109) | method | `Interp::with_gensym` | Creates an interpreter whose generated names come from `counter`. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L131) | method | `Interp::take_output` | Removes and returns all captured program output. |
| [136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L136) | method | `Interp::peek_output` | Clones the captured output without clearing it. |
| [146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L146) | method | `Interp::with_core` | Creates an interpreter and evaluates the embedded bootstrap core. |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L151) | method | `Interp::define` | Defines or replaces one global value. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L156) | method | `Interp::get_global` | Borrows a global value by its unqualified storage name. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L161) | method | `Interp::next_gensym` | Fresh `prefix__N__auto` name for a bootstrap macro expansion. |
| [187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L187) | method | `Interp::eval_source` | Reads and evaluates every top-level form in source order. |
| [208](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L208) | method | `Interp::eval_top` | Evaluates one form without an enclosing lexical environment. |
| [223](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L223) | method | `Interp::call_main` | Invokes global `-main` with no arguments when it is defined. |
| [239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L239) | method | `Interp::eval` | Evaluates `form` in `env`. |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L276) | method | `Interp::resolve` | Resolves `n`: an unqualified name in the lexical scope first, then a global by its qualified name and finally by its simple name. |
| [296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L296) | method | `Interp::eval_list` | Evaluates a list. |
| [340](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L340) | method | `Interp::sf_quote` | `(quote form)`: the form as data, without metadata. |
| [348](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L348) | method | `Interp::sf_if` | `(if test then else?)`; a missing else branch yields nil. |
| [363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L363) | method | `Interp::sf_do` | `(do body...)`: the last value, or nil. |
| [373](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L373) | method | `Interp::sf_let` | `(let [pattern init ...] body...)`: binds each pair in order, destructuring patterns, then evaluates the body. |
| [395](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L395) | method | `Interp::sf_fn` | `(fn name? |
| [434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L434) | method | `Interp::sf_def` | `(def name init?)`: stores the value in the flat global table and returns the name as a symbol, since the bootstrap has no Var objects. |
| [449](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L449) | method | `Interp::sf_loop` | `(loop [name init ...] body...)` with simple-symbol bindings; `recur` rebinds them iteratively, without growing the Rust stack. |
| [517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L517) | method | `Interp::sf_recur` | `(recur args...)`: evaluates the arguments and unwinds to the enclosing loop or function as `Control::Recur`. |
| [526](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L526) | method | `Interp::sf_ns` | `(ns name ...)`: switches the current namespace and its aliases; returns nil. |
| [532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L532) | method | `Interp::sf_var` | `(var x)`: the global's value itself, since the bootstrap has no Var objects. |
| [546](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L546) | method | `Interp::sf_apply` | `(apply f args... |
| [575](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L575) | method | `Interp::invoke_pub` | Invokes a callable bootstrap value without a source call-site. |
| [584](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L584) | method | `Interp::invoke` | Calls `f` with `args`: a native directly, a keyword as a map lookup, a closure by arity with `recur` looping in the selected method. |
| [655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L655) | method | `Interp::expand_macro` | Expands a Rust bootstrap macro (`defn`, `when`, `cond`, `and`, `->`, ...) or a `host` macro to a form; an unknown name is an error. |
| [776](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L776) | fn | `arg` | Argument `i` of a macro call, or an error naming `who`. |
| [783](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L783) | fn | `thread_into` | Inserts `expr` as the first (`->`) or last (`->>`) argument of `step`. |
| [804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L804) | fn | `parse_method` | Parses `(`params` body...)`. |
| [842](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L842) | fn | `bind_params` | Pairs `args` with the parameters of `method` after the arity check; the rest arguments bind as a list, or nil when there are none. |
| [878](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L878) | fn | `form_to_value` | Converts source syntax to bootstrap data for `quote`. |
| [906](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L906) | fn | `seq_items` | Materializes a sequential bootstrap value for `apply` and rest binding. |

## Items

### `CORE_CLJ`

**const** · `pub` · [lines 28–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L28)

```rust
pub const CORE_CLJ: &str
```

Minimal bootstrap `clojure.core` written in the interpreted subset.

**Used by** (2): `(top level)` in [gensym.rs](clojure-interp-src-gensym_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L10)), `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L45))  

### `EvalError`

**struct** · `pub` · [lines 32–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L32-L37)

```rust
pub struct EvalError
```

Interpreter failure with an optional source range.

**Used by** (33): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L23)), `invalid` in [destructure.rs](clojure-interp-src-destructure_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L73)), `vector_elements` in [destructure.rs](clojure-interp-src-destructure_rs) ([L100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L100)), `operand` in [destructure.rs](clojure-interp-src-destructure_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L125)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L132)), `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L154)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L197)), `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L230](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L230)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L39)), `new` in [lib.rs](clojure-interp-src-lib_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L41)), `at` in [lib.rs](clojure-interp-src-lib_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L48)), `Control` in [lib.rs](clojure-interp-src-lib_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L61)) and 21 more  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `eval_err` in [mod.rs](clojure-interp-tests-unit-tests-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L16))  

| Member | Description |
| --- | --- |
| `msg` | User-facing Portuguese error text. |
| `span` | Source form responsible for the failure, when known. |

### `EvalError::new`

**method** · `pub(crate)` · in `impl EvalError` · [lines 41–46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L41-L46)

```rust
fn new(msg: impl Into<String>) -> EvalError
```

Error without a source range.

**Calls** (1): [`EvalError`](clojure-interp-src-lib_rs)  

### `EvalError::at`

**method** · `pub(crate)` · in `impl EvalError` · [lines 48–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L48-L53)

```rust
fn at(msg: impl Into<String>, span: Span) -> EvalError
```

Error located at `span`.

**Calls** (2): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `Control`

**enum** · `pub(crate)` · [lines 60–63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L60-L63)

```rust
enum Control
```

Internal non-local control flow for an error or `recur`.

INVARIANT: only loop and function invocation boundaries consume `Recur`.
Reaching a top-level boundary is converted into an `EvalError`.

**Used by** (15): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L23)), `Bound` in [destructure.rs](clojure-interp-src-destructure_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L30)), `default_for` in [destructure.rs](clojure-interp-src-destructure_rs) ([L393](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L393)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L65)), `from` in [lib.rs](clojure-interp-src-lib_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L67)), `E` in [lib.rs](clojure-interp-src-lib_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L72)), `eval_top` in [lib.rs](clojure-interp-src-lib_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L211)), `call_main` in [lib.rs](clojure-interp-src-lib_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L226)), `resolve` in [lib.rs](clojure-interp-src-lib_rs) ([L288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L288)), `sf_loop` in [lib.rs](clojure-interp-src-lib_rs) ([L490](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L490)), `sf_recur` in [lib.rs](clojure-interp-src-lib_rs) ([L522](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L522)), `invoke_pub` in [lib.rs](clojure-interp-src-lib_rs) ([L577](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L577)) and 3 more  
**Calls** (2): [`EvalError`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

| Member | Description |
| --- | --- |
| `Err` | — |
| `Recur` | — |

### `Control::from`

**trait impl method** · `private` · in `impl From for Control` · [lines 66–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L66-L68)

```rust
fn from(e: EvalError) -> Self
```

*trait implementation; see the trait's documentation.*

**Calls** (2): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs)  

### `E`

**type** · `pub(crate)` · [lines 72–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L72)

```rust
type E = Result<Value, Control>;
```

Outcome of evaluating a form: a value, or an error or `recur` in flight.

**Calls** (2): [`Control`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp`

**struct** · `pub` · [lines 79–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L79-L91)

```rust
pub struct Interp
```

Mutable state of one bootstrap interpreter.

Globals occupy a flat table in this bootstrap implementation. Lexical
bindings live in immutable `Scope` chains, and output is captured instead
of being written directly to a process stream.

**Used by** (26): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L23)), `(top level)` in [gensym.rs](clojure-interp-src-gensym_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L10)), `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L43)), `(top level)` in [host.rs](clojure-interp-src-host_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L16)), `install` in [host.rs](clojure-interp-src-host_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L23)), `install_natives` in [host.rs](clojure-interp-src-host_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L42)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L93)), `new` in [lib.rs](clojure-interp-src-lib_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L104)), `with_gensym` in [lib.rs](clojure-interp-src-lib_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L109)), `with_core` in [lib.rs](clojure-interp-src-lib_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L146)), `(top level)` in [namespace.rs](clojure-interp-src-namespace_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/namespace.rs#L15)), `(top level)` in [primitives.rs](clojure-interp-src-primitives_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L8)) and 14 more  
**Calls** (2): [`GensymCounter`](clojure-interp-src-gensym_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (26): `overflow_is_error` in [tests.rs](clojure-interp-src-tests_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L35)), `errors_have_span` in [tests.rs](clojure-interp-src-tests_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L120)), `(top level)` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/build_time_strings.rs#L5)), `eval` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/build_time_strings.rs#L10)), `(top level)` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/destructuring.rs#L8)), `eval` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/destructuring.rs#L12)), `eval_error` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/destructuring.rs#L17)), `(top level)` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/interp_gaps.rs#L6)), `eval_ok` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/interp_gaps.rs#L10)), `eval_err` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/interp_gaps.rs#L17)), `(top level)` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L3)), `eval` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L9)) and 14 more  

| Member | Description |
| --- | --- |
| `globals` | — |
| `macros` | — |
| `current_ns` | — |
| `aliases` | `:require … :as` aliases of the current `ns` form, alias to namespace. |
| `output` | Output buffer shared with the installed `print` and `println` primitives. |
| `gensym` | — |

### `Interp::default`

**trait impl method** · `private` · in `impl Default for Interp` · [lines 94–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L94-L96)

```rust
fn default() -> Self
```

*trait implementation; see the trait's documentation.*

### `Interp::new`

**method** · `pub` · in `impl Interp` · [lines 104–106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L104-L106)

```rust
pub fn new() -> Interp
```

Creates an interpreter with Rust primitives and an empty global scope.

The self-hosted `CORE_CLJ` library is not loaded; use
`Self::with_core` for a ready-to-evaluate instance.

**Calls** (3): [`GensymCounter`](clojure-interp-src-gensym_rs), [`Interp`](clojure-interp-src-lib_rs), [`with_gensym`](clojure-interp-src-lib_rs)  

### `Interp::with_gensym`

**method** · `pub(crate)` · in `impl Interp` · [lines 109–128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L109-L128)

```rust
pub(crate) fn with_gensym(counter: GensymCounter) -> Interp
```

Creates an interpreter whose generated names come from `counter`.

**Used by** (2): `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L44)), `new` in [lib.rs](clojure-interp-src-lib_rs) ([L105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L105))  
**Calls** (4): [`GensymCounter`](clojure-interp-src-gensym_rs), [`install_natives`](clojure-interp-src-host_rs), [`Interp`](clojure-interp-src-lib_rs), [`set_namespace`](clojure-interp-src-namespace_rs)  

### `Interp::take_output`

**method** · `pub` · in `impl Interp` · [lines 131–133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L131-L133)

```rust
pub fn take_output(&self) -> String
```

Removes and returns all captured program output.

**Used by** (3): `eval_out` in [tests.rs](clojure-interp-src-tests_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L15)), `cmd_eval` in [main.rs](clojure-native-cli-src-main_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L124)), `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L158))  
**Exercised by tests** (1): `eval_out` in [mod.rs](clojure-interp-tests-unit-tests-mod_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L13))  

### `Interp::peek_output`

**method** · `pub` · in `impl Interp` · [lines 136–138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L136-L138)

```rust
pub fn peek_output(&self) -> String
```

Clones the captured output without clearing it.

### `Interp::with_core`

**method** · `pub` · in `impl Interp` · [lines 146–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L146-L148)

```rust
pub fn with_core() -> Result<Interp, String>
```

Creates an interpreter and evaluates the embedded bootstrap core.

#### Errors

Returns the user-facing message from a reader or evaluation failure in
the embedded core.

**Used by** (5): `eval_str` in [tests.rs](clojure-interp-src-tests_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L7)), `eval_out` in [tests.rs](clojure-interp-src-tests_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L13)), `eval_err` in [tests.rs](clojure-interp-src-tests_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L20)), `cmd_eval` in [main.rs](clojure-native-cli-src-main_rs) ([L115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L115)), `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L148))  
**Calls** (3): [`GensymCounter`](clojure-interp-src-gensym_rs), [`with_core_and_gensym`](clojure-interp-src-gensym_rs), [`Interp`](clojure-interp-src-lib_rs)  
**Exercised by tests** (19): `overflow_is_error` in [tests.rs](clojure-interp-src-tests_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L35)), `errors_have_span` in [tests.rs](clojure-interp-src-tests_rs) ([L120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L120)), `eval` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/build_time_strings.rs#L10)), `eval` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/destructuring.rs#L12)), `eval_error` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/destructuring.rs#L17)), `eval_ok` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/interp_gaps.rs#L10)), `eval_err` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/interp_gaps.rs#L17)), `eval` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L9)), `value_to_form_reifies_data_with_the_given_span` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L41)), `value_to_form_rejects_functions` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L62)), `array_map_builds_maps_from_alternating_keys_and_values` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L87)), `gensym_returns_fresh_symbols_with_the_jvm_name_shapes` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L102)) and 7 more  

### `Interp::define`

**method** · `pub` · in `impl Interp` · [lines 151–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L151-L153)

```rust
pub fn define(&mut self, name: impl Into<String>, v: Value)
```

Defines or replaces one global value.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `Interp::get_global`

**method** · `pub` · in `impl Interp` · [lines 156–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L156-L158)

```rust
pub fn get_global(&self, name: &str) -> Option<&Value>
```

Borrows a global value by its unqualified storage name.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `Interp::next_gensym`

**method** · `pub(crate)` · in `impl Interp` · [lines 161–163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L161-L163)

```rust
fn next_gensym(&mut self, prefix: &str) -> String
```

Fresh `prefix__N__auto` name for a bootstrap macro expansion.

**Used by** (1): `expand_macro` in [lib.rs](clojure-interp-src-lib_rs) ([L724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L724))  

### `Interp::eval_source`

**method** · `pub` · in `impl Interp` · [lines 187–200](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L187-L200)

```rust
pub fn eval_source(&mut self, name: &str, text: &str) -> Result<Value, EvalError>
```

Reads and evaluates every top-level form in source order.

The last value is returned, or `nil` when `text` contains no forms.
Definitions mutate this interpreter and remain available to later calls.

#### Errors

Returns a reader error prefixed with `name`, or the first evaluation
error. Spans use source ID zero and byte offsets into `text`.

#### Examples

```rust
use clojure_interp::Interp;
use clojure_value::Value;

let mut interpreter = Interp::new();
assert_eq!(
    interpreter.eval_source("example.clj", "(+ 20 22)").unwrap(),
    Value::Int(42),
);
```

**Used by** (7): `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L45)), `load_bootstrap` in [strings.rs](clojure-interp-src-strings_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L61)), `eval_str` in [tests.rs](clojure-interp-src-tests_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L8)), `eval_out` in [tests.rs](clojure-interp-src-tests_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L14)), `eval_err` in [tests.rs](clojure-interp-src-tests_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L21)), `cmd_eval` in [main.rs](clojure-native-cli-src-main_rs) ([L122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L122)), `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L157))  
**Calls** (4): [`EvalError`](clojure-interp-src-lib_rs), [`eval_top`](clojure-interp-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (21): `overflow_is_error` in [tests.rs](clojure-interp-src-tests_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L37)), `errors_have_span` in [tests.rs](clojure-interp-src-tests_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/tests.rs#L121)), `eval` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/build_time_strings.rs#L13)), `eval` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/destructuring.rs#L13)), `eval_error` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/destructuring.rs#L18)), `eval_ok` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/interp_gaps.rs#L12)), `eval_err` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/interp_gaps.rs#L19)), `eval` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L10)), `value_to_form_reifies_data_with_the_given_span` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L43)), `value_to_form_rejects_functions` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L63)), `array_map_builds_maps_from_alternating_keys_and_values` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L89)), `gensym_returns_fresh_symbols_with_the_jvm_name_shapes` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/macro_support.rs#L104)) and 9 more  

### `Interp::eval_top`

**method** · `pub` · in `impl Interp` · [lines 208–214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L208-L214)

```rust
pub fn eval_top(&mut self, form: &SForm) -> Result<Value, EvalError>
```

Evaluates one form without an enclosing lexical environment.

#### Errors

Returns evaluation failures and rejects a `recur` that escapes its legal
loop or function boundary.

**Used by** (4): `eval_source` in [lib.rs](clojure-interp-src-lib_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L197)), `install` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L49)), `enter_namespace` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L94)), `remember` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L102))  
**Calls** (4): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `regex_values_are_self_evaluating_and_quote_preserves_their_type` in [regex.rs](clojure-interp-tests-regex_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/tests/regex.rs#L10))  

### `Interp::call_main`

**method** · `pub` · in `impl Interp` · [lines 223–232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L223-L232)

```rust
pub fn call_main(&mut self) -> Result<Value, EvalError>
```

Invokes global `-main` with no arguments when it is defined.

A missing entry point returns `nil`.

#### Errors

Returns invocation, arity, or evaluation errors from `-main`.

**Used by** (1): `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L163](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L163))  
**Calls** (3): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::eval`

**method** · `pub(crate)` · in `impl Interp` · [lines 239–272](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L239-L272)

```rust
fn eval(&mut self, form: &SForm, env: &Option<Rc<Scope>>) -> E
```

Evaluates `form` in `env`. Symbols resolve, collection literals evaluate their
items (sets drop duplicates), lists go through `eval_list`, and every other
form evaluates to itself.

**Calls** (8): [`eval_list`](clojure-interp-src-lib_rs), [`form_to_value`](clojure-interp-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::resolve`

**method** · `pub(crate)` · in `impl Interp` · [lines 276–292](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L276-L292)

```rust
fn resolve(&self, n: &Name, env: &Option<Rc<Scope>>, span: Span) -> E
```

Resolves `n`: an unqualified name in the lexical scope first, then a global by
its qualified name and finally by its simple name.

**Calls** (6): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`qualified_global`](clojure-interp-src-namespace_rs), [`Span`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs)  

### `Interp::eval_list`

**method** · `pub(crate)` · in `impl Interp` · [lines 296–335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L296-L335)

```rust
fn eval_list(&mut self, items: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

Evaluates a list. `()` is the empty list; a special-form or bootstrap-macro
head dispatches to its handler; anything else is an eager call.

**Used by** (1): `eval` in [lib.rs](clojure-interp-src-lib_rs) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L269))  
**Calls** (20): [`sf_apply`](clojure-interp-src-lib_rs), [`sf_def`](clojure-interp-src-lib_rs), [`sf_do`](clojure-interp-src-lib_rs), [`sf_fn`](clojure-interp-src-lib_rs), [`sf_if`](clojure-interp-src-lib_rs), [`sf_let`](clojure-interp-src-lib_rs), [`sf_loop`](clojure-interp-src-lib_rs), [`sf_ns`](clojure-interp-src-lib_rs), [`sf_quote`](clojure-interp-src-lib_rs), [`sf_recur`](clojure-interp-src-lib_rs), [`sf_var`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs)  

### `Interp::sf_quote`

**method** · `pub(crate)` · in `impl Interp` · [lines 340–345](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L340-L345)

```rust
fn sf_quote(&self, args: &[SForm], span: Span) -> E
```

`(quote form)`: the form as data, without metadata.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L307](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L307))  
**Calls** (4): [`EvalError`](clojure-interp-src-lib_rs), [`form_to_value`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Interp::sf_if`

**method** · `pub(crate)` · in `impl Interp` · [lines 348–360](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L348-L360)

```rust
fn sf_if(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

`(if test then else?)`; a missing else branch yields nil.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L308](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L308))  
**Calls** (7): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`is_truthy`](clojure-value-src-lib_rs)  

### `Interp::sf_do`

**method** · `pub(crate)` · in `impl Interp` · [lines 363–369](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L363-L369)

```rust
fn sf_do(&mut self, args: &[SForm], env: &Option<Rc<Scope>>) -> E
```

`(do body...)`: the last value, or nil.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L309))  
**Calls** (3): [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_let`

**method** · `pub(crate)` · in `impl Interp` · [lines 373–391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L373-L391)

```rust
fn sf_let(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

`(let [pattern init ...] body...)`: binds each pair in order, destructuring
patterns, then evaluates the body.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L310](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L310))  
**Calls** (9): [`bind_pattern`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_fn`

**method** · `pub(crate)` · in `impl Interp` · [lines 395–430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L395-L430)

```rust
fn sf_fn(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

`(fn name? `params` body...)` or `(fn name? (`params` body...)...)`: a closure
over `env`.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L311))  
**Calls** (11): [`EvalError`](clojure-interp-src-lib_rs), [`parse_method`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Closure`](clojure-value-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_def`

**method** · `pub(crate)` · in `impl Interp` · [lines 434–445](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L434-L445)

```rust
fn sf_def(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

`(def name init?)`: stores the value in the flat global table and returns the
name as a symbol, since the bootstrap has no Var objects.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L312](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L312))  
**Calls** (10): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_loop`

**method** · `pub(crate)` · in `impl Interp` · [lines 449–513](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L449-L513)

```rust
fn sf_loop(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

`(loop [name init ...] body...)` with simple-symbol bindings; `recur` rebinds
them iteratively, without growing the Rust stack.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L313](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L313))  
**Calls** (12): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `Interp::sf_recur`

**method** · `pub(crate)` · in `impl Interp` · [lines 517–523](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L517-L523)

```rust
fn sf_recur(&mut self, args: &[SForm], env: &Option<Rc<Scope>>) -> E
```

`(recur args...)`: evaluates the arguments and unwinds to the enclosing loop or
function as `Control::Recur`.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L314](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L314))  
**Calls** (4): [`Control`](clojure-interp-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs)  

### `Interp::sf_ns`

**method** · `pub(crate)` · in `impl Interp` · [lines 526–529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L526-L529)

```rust
fn sf_ns(&mut self, args: &[SForm]) -> E
```

`(ns name ...)`: switches the current namespace and its aliases; returns nil.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L315](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L315))  
**Calls** (2): [`SForm`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_var`

**method** · `pub(crate)` · in `impl Interp` · [lines 532–543](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L532-L543)

```rust
fn sf_var(&self, args: &[SForm], span: Span) -> E
```

`(var x)`: the global's value itself, since the bootstrap has no Var objects.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L316))  
**Calls** (6): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Interp::sf_apply`

**method** · `pub(crate)` · in `impl Interp` · [lines 546–565](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L546-L565)

```rust
fn sf_apply(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

`(apply f args... coll)`: spreads the sequential last argument after the others.

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L317](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L317))  
**Calls** (6): [`EvalError`](clojure-interp-src-lib_rs), [`seq_items`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs)  

### `Interp::invoke_pub`

**method** · `pub` · in `impl Interp` · [lines 575–580](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L575-L580)

```rust
pub fn invoke_pub(&mut self, f: &Value, args: Vec<Value>) -> Result<Value, EvalError>
```

Invokes a callable bootstrap value without a source call-site.

#### Errors

Returns an arity, callability, primitive, or body-evaluation failure.
An escaping `recur` is rejected as invalid.

**Used by** (1): `invoke` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L86))  
**Calls** (3): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::invoke`

**method** · `pub(crate)` · in `impl Interp` · [lines 584–649](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L584-L649)

```rust
fn invoke(&mut self, f: &Value, mut args: Vec<Value>, span: Option<Span>) -> E
```

Calls `f` with `args`: a native directly, a keyword as a map lookup, a closure
by arity with `recur` looping in the selected method. `span` locates errors.

**Calls** (13): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`bind_params`](clojure-interp-src-lib_rs), [`Native`](clojure-interp-src-strings_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`arity_matches`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`method_for`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `Interp::expand_macro`

**method** · `pub(crate)` · in `impl Interp` · [lines 655–772](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L655-L772)

```rust
fn expand_macro(&mut self, name: &str, args: &[SForm], span: Span) -> Result<SForm, Control>
```

Expands a Rust bootstrap macro (`defn`, `when`, `cond`, `and`, `->`, ...) or a
`host` macro to a form; an unknown name is an error.

**Calls** (12): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`arg`](clojure-interp-src-lib_rs), [`next_gensym`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `arg`

**fn** · `pub(crate)` · [lines 776–780](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L776-L780)

```rust
fn arg(args: &[SForm], i: usize, who: &str, span: Span) -> Result<SForm, Control>
```

Argument `i` of a macro call, or an error naming `who`.

**Used by** (1): `expand_macro` in [lib.rs](clojure-interp-src-lib_rs) ([L686](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L686))  
**Calls** (4): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `thread_into`

**fn** · `pub(crate)` · [lines 783–800](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L783-L800)

```rust
fn thread_into(step: &SForm, expr: SForm, first: bool, span: Span) -> SForm
```

Inserts `expr` as the first (`->`) or last (`->>`) argument of `step`.

**Calls** (7): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `parse_method`

**fn** · `pub(crate)` · [lines 804–838](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L804-L838)

```rust
fn parse_method(items: &[SForm], span: Span) -> Result<FnMethod, EvalError>
```

Parses `(`params` body...)`. Pattern parameters become generated names
destructured around the body; `& rest` names the variadic parameter.

**Used by** (1): `sf_fn` in [lib.rs](clojure-interp-src-lib_rs) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L409))  
**Calls** (8): [`ParameterPatterns`](clojure-interp-src-destructure_rs), [`wrap`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `bind_params`

**fn** · `pub(crate)` · [lines 842–872](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L842-L872)

```rust
fn bind_params(method: &FnMethod, args: &[Value]) -> Result<Vec<(String, Value)>, EvalError>
```

Pairs `args` with the parameters of `method` after the arity check; the rest
arguments bind as a list, or nil when there are none.

**Used by** (1): `invoke` in [lib.rs](clojure-interp-src-lib_rs) ([L616](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L616))  
**Calls** (6): [`EvalError`](clojure-interp-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `form_to_value`

**fn** · `pub` · [lines 878–900](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L878-L900)

```rust
pub fn form_to_value(f: &SForm) -> Value
```

Converts source syntax to bootstrap data for `quote`.

Metadata wrappers are intentionally stripped because bootstrap values do not
carry metadata.

**Used by** (3): `eval` in [lib.rs](clojure-interp-src-lib_rs) ([L270](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L270)), `sf_quote` in [lib.rs](clojure-interp-src-lib_rs) ([L344](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L344)), `call` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L353))  
**Calls** (9): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `seq_items`

**fn** · `pub` · [lines 906–915](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L906-L915)

```rust
pub fn seq_items(v: &Value) -> Option<Vec<Value>>
```

Materializes a sequential bootstrap value for `apply` and rest binding.

Returns `None` for maps, scalars, and functions. The result is eager and
cloned; this interpreter does not model lazy sequences.

**Used by** (3): `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L338](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/destructure.rs#L338)), `sf_apply` in [lib.rs](clojure-interp-src-lib_rs) ([L556](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L556)), `join` in [strings.rs](clojure-interp-src-strings_rs) ([L154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L154))  
**Calls** (5): [`as_ref`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)
