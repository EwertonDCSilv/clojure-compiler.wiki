# `src/compiler/clojure-interp/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs) · **Language:** Rust · **Lines:** 884 · **Functions:** 36 (14 documented)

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
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L28) | const | `CORE_CLJ` | Minimal bootstrap `clojure.core` written in the interpreted subset. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L32) | struct | `EvalError` | Interpreter failure with an optional source range. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L40) | method | `EvalError::new` | *undocumented* |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L46) | method | `EvalError::at` | *undocumented* |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L58) | enum | `Control` | Internal non-local control flow for an error or `recur`. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L64) | trait impl method | `Control::from` | *trait implementation; see the trait's documentation* |
| [69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L69) | type | `E` | *undocumented* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L76) | struct | `Interp` | Mutable state of one bootstrap interpreter. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L91) | trait impl method | `Interp::default` | *trait implementation; see the trait's documentation* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L101) | method | `Interp::new` | Creates an interpreter with Rust primitives and an empty global scope. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L106) | method | `Interp::with_gensym` | Creates an interpreter whose generated names come from `counter`. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L128) | method | `Interp::take_output` | Removes and returns all captured program output. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L133) | method | `Interp::peek_output` | Clones the captured output without clearing it. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L143) | method | `Interp::with_core` | Creates an interpreter and evaluates the embedded bootstrap core. |
| [148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L148) | method | `Interp::define` | Defines or replaces one global value. |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L153) | method | `Interp::get_global` | Borrows a global value by its unqualified storage name. |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L157) | method | `Interp::next_gensym` | *undocumented* |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L183) | method | `Interp::eval_source` | Reads and evaluates every top-level form in source order. |
| [204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L204) | method | `Interp::eval_top` | Evaluates one form without an enclosing lexical environment. |
| [219](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L219) | method | `Interp::call_main` | Invokes global `-main` with no arguments when it is defined. |
| [232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L232) | method | `Interp::eval` | *undocumented* |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L267) | method | `Interp::resolve` | *undocumented* |
| [285](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L285) | method | `Interp::eval_list` | *undocumented* |
| [328](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L328) | method | `Interp::sf_quote` | *undocumented* |
| [335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L335) | method | `Interp::sf_if` | *undocumented* |
| [349](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L349) | method | `Interp::sf_do` | *undocumented* |
| [357](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L357) | method | `Interp::sf_let` | *undocumented* |
| [377](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L377) | method | `Interp::sf_fn` | *undocumented* |
| [414](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L414) | method | `Interp::sf_def` | *undocumented* |
| [427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L427) | method | `Interp::sf_loop` | *undocumented* |
| [493](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L493) | method | `Interp::sf_recur` | *undocumented* |
| [501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L501) | method | `Interp::sf_ns` | *undocumented* |
| [506](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L506) | method | `Interp::sf_var` | *undocumented* |
| [519](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L519) | method | `Interp::sf_apply` | *undocumented* |
| [548](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L548) | method | `Interp::invoke_pub` | Invokes a callable bootstrap value without a source call-site. |
| [555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L555) | method | `Interp::invoke` | *undocumented* |
| [624](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L624) | method | `Interp::expand_macro` | *undocumented* |
| [744](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L744) | fn | `arg` | *undocumented* |
| [751](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L751) | fn | `thread_into` | Inserts `expr` as the first (`->`) or last (`->>`) argument of `step`. |
| [770](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L770) | fn | `parse_method` | *undocumented* |
| [806](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L806) | fn | `bind_params` | *undocumented* |
| [842](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L842) | fn | `form_to_value` | Converts source syntax to bootstrap data for `quote`. |
| [870](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L870) | fn | `seq_items` | Materializes a sequential bootstrap value for `apply` and rest binding. |

## Items

### `CORE_CLJ`

**const** · `pub` · [lines 28–28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L28)

```rust
pub const CORE_CLJ: &str
```

Minimal bootstrap `clojure.core` written in the interpreted subset.

**Used by** (2): `(top level)` in [gensym.rs](clojure-interp-src-gensym_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L10)), `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L45))  

### `EvalError`

**struct** · `pub` · [lines 32–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L32-L37)

```rust
pub struct EvalError
```

Interpreter failure with an optional source range.

**Used by** (33): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L23)), `invalid` in [destructure.rs](clojure-interp-src-destructure_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L71)), `vector_elements` in [destructure.rs](clojure-interp-src-destructure_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L96)), `operand` in [destructure.rs](clojure-interp-src-destructure_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L121)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L128)), `map_option` in [destructure.rs](clojure-interp-src-destructure_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L150)), `map_pattern` in [destructure.rs](clojure-interp-src-destructure_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L193)), `keyword_arguments` in [destructure.rs](clojure-interp-src-destructure_rs) ([L226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L226)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L39)), `new` in [lib.rs](clojure-interp-src-lib_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L40)), `at` in [lib.rs](clojure-interp-src-lib_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L46)), `Control` in [lib.rs](clojure-interp-src-lib_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L59)) and 21 more  
**Calls** (1): [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (1): `eval_err` in [mod.rs](clojure-interp-tests-unit-tests-mod_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L16))  

| Member | Description |
| --- | --- |
| `msg` | User-facing Portuguese error text. |
| `span` | Source form responsible for the failure, when known. |

### `EvalError::new`

**method** · `pub(crate)` · in `impl EvalError` · [lines 40–45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L40-L45)

```rust
fn new(msg: impl Into<String>) -> EvalError
```

*undocumented.*

**Calls** (1): [`EvalError`](clojure-interp-src-lib_rs)  

### `EvalError::at`

**method** · `pub(crate)` · in `impl EvalError` · [lines 46–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L46-L51)

```rust
fn at(msg: impl Into<String>, span: Span) -> EvalError
```

*undocumented.*

**Calls** (2): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs)  

### `Control`

**enum** · `pub(crate)` · [lines 58–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L58-L61)

```rust
enum Control
```

Internal non-local control flow for an error or `recur`.

INVARIANT: only loop and function invocation boundaries consume `Recur`.
Reaching a top-level boundary is converted into an `EvalError`.

**Used by** (15): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L23)), `Bound` in [destructure.rs](clojure-interp-src-destructure_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L29)), `default_for` in [destructure.rs](clojure-interp-src-destructure_rs) ([L385](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L385)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L63)), `from` in [lib.rs](clojure-interp-src-lib_rs) ([L65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L65)), `E` in [lib.rs](clojure-interp-src-lib_rs) ([L69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L69)), `eval_top` in [lib.rs](clojure-interp-src-lib_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L207)), `call_main` in [lib.rs](clojure-interp-src-lib_rs) ([L222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L222)), `resolve` in [lib.rs](clojure-interp-src-lib_rs) ([L279](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L279)), `sf_loop` in [lib.rs](clojure-interp-src-lib_rs) ([L468](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L468)), `sf_recur` in [lib.rs](clojure-interp-src-lib_rs) ([L498](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L498)), `invoke_pub` in [lib.rs](clojure-interp-src-lib_rs) ([L550](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L550)) and 3 more  
**Calls** (2): [`EvalError`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

| Member | Description |
| --- | --- |
| `Err` | — |
| `Recur` | — |

### `Control::from`

**trait impl method** · `private` · in `impl From for Control` · [lines 64–66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L64-L66)

```rust
fn from(e: EvalError) -> Self
```

*trait implementation; see the trait's documentation.*

**Calls** (2): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs)  

### `E`

**type** · `pub(crate)` · [lines 69–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L69)

```rust
type E = Result<Value, Control>;
```

*undocumented.*

**Calls** (2): [`Control`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp`

**struct** · `pub` · [lines 76–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L76-L88)

```rust
pub struct Interp
```

Mutable state of one bootstrap interpreter.

Globals occupy a flat table in this bootstrap implementation. Lexical
bindings live in immutable `Scope` chains, and output is captured instead
of being written directly to a process stream.

**Used by** (26): `(top level)` in [destructure.rs](clojure-interp-src-destructure_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L23)), `(top level)` in [gensym.rs](clojure-interp-src-gensym_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L10)), `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L43)), `(top level)` in [host.rs](clojure-interp-src-host_rs) ([L16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/host.rs#L16)), `install` in [host.rs](clojure-interp-src-host_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/host.rs#L22)), `install_natives` in [host.rs](clojure-interp-src-host_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/host.rs#L40)), `(top level)` in [lib.rs](clojure-interp-src-lib_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L90)), `new` in [lib.rs](clojure-interp-src-lib_rs) ([L101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L101)), `with_gensym` in [lib.rs](clojure-interp-src-lib_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L106)), `with_core` in [lib.rs](clojure-interp-src-lib_rs) ([L143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L143)), `(top level)` in [namespace.rs](clojure-interp-src-namespace_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/namespace.rs#L15)), `(top level)` in [primitives.rs](clojure-interp-src-primitives_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L8)) and 14 more  
**Calls** (2): [`GensymCounter`](clojure-interp-src-gensym_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (26): `overflow_is_error` in [tests.rs](clojure-interp-src-tests_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L32)), `errors_have_span` in [tests.rs](clojure-interp-src-tests_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L117)), `(top level)` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L5)), `eval` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L10)), `(top level)` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L8)), `eval` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L12)), `eval_error` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L17)), `(top level)` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L6)), `eval_ok` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L10)), `eval_err` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L17)), `(top level)` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L3)), `eval` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L9)) and 14 more  

| Member | Description |
| --- | --- |
| `globals` | — |
| `macros` | — |
| `current_ns` | — |
| `aliases` | `:require … :as` aliases of the current `ns` form, alias to namespace. |
| `output` | Output buffer shared with the installed `print` and `println` primitives. |
| `gensym` | — |

### `Interp::default`

**trait impl method** · `private` · in `impl Default for Interp` · [lines 91–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L91-L93)

```rust
fn default() -> Self
```

*trait implementation; see the trait's documentation.*

### `Interp::new`

**method** · `pub` · in `impl Interp` · [lines 101–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L101-L103)

```rust
pub fn new() -> Interp
```

Creates an interpreter with Rust primitives and an empty global scope.

The self-hosted `CORE_CLJ` library is not loaded; use
`Self::with_core` for a ready-to-evaluate instance.

**Calls** (3): [`GensymCounter`](clojure-interp-src-gensym_rs), [`Interp`](clojure-interp-src-lib_rs), [`with_gensym`](clojure-interp-src-lib_rs)  

### `Interp::with_gensym`

**method** · `pub(crate)` · in `impl Interp` · [lines 106–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L106-L125)

```rust
pub(crate) fn with_gensym(counter: GensymCounter) -> Interp
```

Creates an interpreter whose generated names come from `counter`.

**Used by** (2): `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L44)), `new` in [lib.rs](clojure-interp-src-lib_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L102))  
**Calls** (4): [`GensymCounter`](clojure-interp-src-gensym_rs), [`install_natives`](clojure-interp-src-host_rs), [`Interp`](clojure-interp-src-lib_rs), [`set_namespace`](clojure-interp-src-namespace_rs)  

### `Interp::take_output`

**method** · `pub` · in `impl Interp` · [lines 128–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L128-L130)

```rust
pub fn take_output(&self) -> String
```

Removes and returns all captured program output.

**Used by** (3): `eval_out` in [tests.rs](clojure-interp-src-tests_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L13)), `cmd_eval` in [main.rs](clojure-native-cli-src-main_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L118)), `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L151))  
**Exercised by tests** (1): `eval_out` in [mod.rs](clojure-interp-tests-unit-tests-mod_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/tests/mod.rs#L13))  

### `Interp::peek_output`

**method** · `pub` · in `impl Interp` · [lines 133–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L133-L135)

```rust
pub fn peek_output(&self) -> String
```

Clones the captured output without clearing it.

### `Interp::with_core`

**method** · `pub` · in `impl Interp` · [lines 143–145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L143-L145)

```rust
pub fn with_core() -> Result<Interp, String>
```

Creates an interpreter and evaluates the embedded bootstrap core.

#### Errors

Returns the user-facing message from a reader or evaluation failure in
the embedded core.

**Used by** (5): `eval_str` in [tests.rs](clojure-interp-src-tests_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L6)), `eval_out` in [tests.rs](clojure-interp-src-tests_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L11)), `eval_err` in [tests.rs](clojure-interp-src-tests_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L17)), `cmd_eval` in [main.rs](clojure-native-cli-src-main_rs) ([L109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L109)), `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L141](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L141))  
**Calls** (3): [`GensymCounter`](clojure-interp-src-gensym_rs), [`with_core_and_gensym`](clojure-interp-src-gensym_rs), [`Interp`](clojure-interp-src-lib_rs)  
**Exercised by tests** (19): `overflow_is_error` in [tests.rs](clojure-interp-src-tests_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L32)), `errors_have_span` in [tests.rs](clojure-interp-src-tests_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L117)), `eval` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L10)), `eval` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L12)), `eval_error` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L17)), `eval_ok` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L10)), `eval_err` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L17)), `eval` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L9)), `value_to_form_reifies_data_with_the_given_span` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L41)), `value_to_form_rejects_functions` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L62)), `array_map_builds_maps_from_alternating_keys_and_values` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L87](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L87)), `gensym_returns_fresh_symbols_with_the_jvm_name_shapes` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L102)) and 7 more  

### `Interp::define`

**method** · `pub` · in `impl Interp` · [lines 148–150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L148-L150)

```rust
pub fn define(&mut self, name: impl Into<String>, v: Value)
```

Defines or replaces one global value.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `Interp::get_global`

**method** · `pub` · in `impl Interp` · [lines 153–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L153-L155)

```rust
pub fn get_global(&self, name: &str) -> Option<&Value>
```

Borrows a global value by its unqualified storage name.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `Interp::next_gensym`

**method** · `pub(crate)` · in `impl Interp` · [lines 157–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L157-L159)

```rust
fn next_gensym(&mut self, prefix: &str) -> String
```

*undocumented.*

**Used by** (1): `expand_macro` in [lib.rs](clojure-interp-src-lib_rs) ([L693](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L693))  

### `Interp::eval_source`

**method** · `pub` · in `impl Interp` · [lines 183–196](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L183-L196)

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

**Used by** (7): `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L45)), `load_bootstrap` in [strings.rs](clojure-interp-src-strings_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L60)), `eval_str` in [tests.rs](clojure-interp-src-tests_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L7)), `eval_out` in [tests.rs](clojure-interp-src-tests_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L12)), `eval_err` in [tests.rs](clojure-interp-src-tests_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L18)), `cmd_eval` in [main.rs](clojure-native-cli-src-main_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L116)), `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L150))  
**Calls** (4): [`EvalError`](clojure-interp-src-lib_rs), [`eval_top`](clojure-interp-src-lib_rs), [`read_all`](clojure-reader-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (21): `overflow_is_error` in [tests.rs](clojure-interp-src-tests_rs) ([L34](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L34)), `errors_have_span` in [tests.rs](clojure-interp-src-tests_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/tests.rs#L118)), `eval` in [build_time_strings.rs](clojure-interp-tests-build_time_strings_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/build_time_strings.rs#L13)), `eval` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L13)), `eval_error` in [destructuring.rs](clojure-interp-tests-destructuring_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/destructuring.rs#L18)), `eval_ok` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L12)), `eval_err` in [interp_gaps.rs](clojure-interp-tests-interp_gaps_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/interp_gaps.rs#L19)), `eval` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L10)), `value_to_form_reifies_data_with_the_given_span` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L43)), `value_to_form_rejects_functions` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L63)), `array_map_builds_maps_from_alternating_keys_and_values` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L89)), `gensym_returns_fresh_symbols_with_the_jvm_name_shapes` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L104)) and 9 more  

### `Interp::eval_top`

**method** · `pub` · in `impl Interp` · [lines 204–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L204-L210)

```rust
pub fn eval_top(&mut self, form: &SForm) -> Result<Value, EvalError>
```

Evaluates one form without an enclosing lexical environment.

#### Errors

Returns evaluation failures and rejects a `recur` that escapes its legal
loop or function boundary.

**Used by** (4): `eval_source` in [lib.rs](clojure-interp-src-lib_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L193)), `install` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L49)), `enter_namespace` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L94)), `remember` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L102))  
**Calls** (4): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `regex_values_are_self_evaluating_and_quote_preserves_their_type` in [regex.rs](clojure-interp-tests-regex_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/regex.rs#L10))  

### `Interp::call_main`

**method** · `pub` · in `impl Interp` · [lines 219–228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L219-L228)

```rust
pub fn call_main(&mut self) -> Result<Value, EvalError>
```

Invokes global `-main` with no arguments when it is defined.

A missing entry point returns `nil`.

#### Errors

Returns invocation, arity, or evaluation errors from `-main`.

**Used by** (1): `cmd_run` in [main.rs](clojure-native-cli-src-main_rs) ([L156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/main.rs#L156))  
**Calls** (3): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::eval`

**method** · `pub(crate)` · in `impl Interp` · [lines 232–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L232-L265)

```rust
fn eval(&mut self, form: &SForm, env: &Option<Rc<Scope>>) -> E
```

*undocumented.*

**Calls** (8): [`eval_list`](clojure-interp-src-lib_rs), [`form_to_value`](clojure-interp-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::resolve`

**method** · `pub(crate)` · in `impl Interp` · [lines 267–283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L267-L283)

```rust
fn resolve(&self, n: &Name, env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

**Calls** (6): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`qualified_global`](clojure-interp-src-namespace_rs), [`Span`](clojure-span-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs)  

### `Interp::eval_list`

**method** · `pub(crate)` · in `impl Interp` · [lines 285–324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L285-L324)

```rust
fn eval_list(&mut self, items: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval` in [lib.rs](clojure-interp-src-lib_rs) ([L262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L262))  
**Calls** (20): [`sf_apply`](clojure-interp-src-lib_rs), [`sf_def`](clojure-interp-src-lib_rs), [`sf_do`](clojure-interp-src-lib_rs), [`sf_fn`](clojure-interp-src-lib_rs), [`sf_if`](clojure-interp-src-lib_rs), [`sf_let`](clojure-interp-src-lib_rs), [`sf_loop`](clojure-interp-src-lib_rs), [`sf_ns`](clojure-interp-src-lib_rs), [`sf_quote`](clojure-interp-src-lib_rs), [`sf_recur`](clojure-interp-src-lib_rs), [`sf_var`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`empty`](clojure-value-src-lib_rs)  

### `Interp::sf_quote`

**method** · `pub(crate)` · in `impl Interp` · [lines 328–333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L328-L333)

```rust
fn sf_quote(&self, args: &[SForm], span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L296](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L296))  
**Calls** (4): [`EvalError`](clojure-interp-src-lib_rs), [`form_to_value`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `Interp::sf_if`

**method** · `pub(crate)` · in `impl Interp` · [lines 335–347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L335-L347)

```rust
fn sf_if(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L297))  
**Calls** (7): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`is_truthy`](clojure-value-src-lib_rs)  

### `Interp::sf_do`

**method** · `pub(crate)` · in `impl Interp` · [lines 349–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L349-L355)

```rust
fn sf_do(&mut self, args: &[SForm], env: &Option<Rc<Scope>>) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L298](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L298))  
**Calls** (3): [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_let`

**method** · `pub(crate)` · in `impl Interp` · [lines 357–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L357-L375)

```rust
fn sf_let(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L299))  
**Calls** (9): [`bind_pattern`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_fn`

**method** · `pub(crate)` · in `impl Interp` · [lines 377–412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L377-L412)

```rust
fn sf_fn(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L300))  
**Calls** (11): [`EvalError`](clojure-interp-src-lib_rs), [`parse_method`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Closure`](clojure-value-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_def`

**method** · `pub(crate)` · in `impl Interp` · [lines 414–425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L414-L425)

```rust
fn sf_def(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L301))  
**Calls** (10): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_loop`

**method** · `pub(crate)` · in `impl Interp` · [lines 427–491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L427-L491)

```rust
fn sf_loop(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L302](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L302))  
**Calls** (12): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `Interp::sf_recur`

**method** · `pub(crate)` · in `impl Interp` · [lines 493–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L493-L499)

```rust
fn sf_recur(&mut self, args: &[SForm], env: &Option<Rc<Scope>>) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L303](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L303))  
**Calls** (4): [`Control`](clojure-interp-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs)  

### `Interp::sf_ns`

**method** · `pub(crate)` · in `impl Interp` · [lines 501–504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L501-L504)

```rust
fn sf_ns(&mut self, args: &[SForm]) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L304](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L304))  
**Calls** (2): [`SForm`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::sf_var`

**method** · `pub(crate)` · in `impl Interp` · [lines 506–517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L506-L517)

```rust
fn sf_var(&self, args: &[SForm], span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L305))  
**Calls** (6): [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `Interp::sf_apply`

**method** · `pub(crate)` · in `impl Interp` · [lines 519–538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L519-L538)

```rust
fn sf_apply(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

**Used by** (1): `eval_list` in [lib.rs](clojure-interp-src-lib_rs) ([L306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L306))  
**Calls** (6): [`EvalError`](clojure-interp-src-lib_rs), [`seq_items`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Scope`](clojure-value-src-lib_rs)  

### `Interp::invoke_pub`

**method** · `pub` · in `impl Interp` · [lines 548–553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L548-L553)

```rust
pub fn invoke_pub(&mut self, f: &Value, args: Vec<Value>) -> Result<Value, EvalError>
```

Invokes a callable bootstrap value without a source call-site.

#### Errors

Returns an arity, callability, primitive, or body-evaluation failure.
An escaping `recur` is rejected as invalid.

**Used by** (1): `invoke` in [namespace.rs](clojure-native-cli-src-macroexpand-namespace_rs) ([L86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L86))  
**Calls** (3): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `Interp::invoke`

**method** · `pub(crate)` · in `impl Interp` · [lines 555–620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L555-L620)

```rust
fn invoke(&mut self, f: &Value, mut args: Vec<Value>, span: Option<Span>) -> E
```

*undocumented.*

**Calls** (13): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`bind_params`](clojure-interp-src-lib_rs), [`Native`](clojure-interp-src-strings_rs), [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Scope`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`arity_matches`](clojure-value-src-lib_rs), [`child`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`method_for`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `Interp::expand_macro`

**method** · `pub(crate)` · in `impl Interp` · [lines 624–741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L624-L741)

```rust
fn expand_macro(&mut self, name: &str, args: &[SForm], span: Span) -> Result<SForm, Control>
```

*undocumented.*

**Calls** (12): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`arg`](clojure-interp-src-lib_rs), [`next_gensym`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `arg`

**fn** · `pub(crate)` · [lines 744–748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L744-L748)

```rust
fn arg(args: &[SForm], i: usize, who: &str, span: Span) -> Result<SForm, Control>
```

*undocumented.*

**Used by** (1): `expand_macro` in [lib.rs](clojure-interp-src-lib_rs) ([L655](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L655))  
**Calls** (4): [`Control`](clojure-interp-src-lib_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `thread_into`

**fn** · `pub(crate)` · [lines 751–768](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L751-L768)

```rust
fn thread_into(step: &SForm, expr: SForm, first: bool, span: Span) -> SForm
```

Inserts `expr` as the first (`->`) or last (`->>`) argument of `step`.

**Calls** (7): [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `parse_method`

**fn** · `pub(crate)` · [lines 770–804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L770-L804)

```rust
fn parse_method(items: &[SForm], span: Span) -> Result<FnMethod, EvalError>
```

*undocumented.*

**Used by** (1): `sf_fn` in [lib.rs](clojure-interp-src-lib_rs) ([L391](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L391))  
**Calls** (8): [`ParameterPatterns`](clojure-interp-src-destructure_rs), [`wrap`](clojure-interp-src-destructure_rs), [`EvalError`](clojure-interp-src-lib_rs), [`Span`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `bind_params`

**fn** · `pub(crate)` · [lines 806–836](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L806-L836)

```rust
fn bind_params(method: &FnMethod, args: &[Value]) -> Result<Vec<(String, Value)>, EvalError>
```

*undocumented.*

**Used by** (1): `invoke` in [lib.rs](clojure-interp-src-lib_rs) ([L587](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L587))  
**Calls** (6): [`EvalError`](clojure-interp-src-lib_rs), [`len`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `form_to_value`

**fn** · `pub` · [lines 842–864](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L842-L864)

```rust
pub fn form_to_value(f: &SForm) -> Value
```

Converts source syntax to bootstrap data for `quote`.

Metadata wrappers are intentionally stripped because bootstrap values do not
carry metadata.

**Used by** (3): `eval` in [lib.rs](clojure-interp-src-lib_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L263)), `sf_quote` in [lib.rs](clojure-interp-src-lib_rs) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L332)), `call` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L351](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L351))  
**Calls** (9): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`from_vec`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `seq_items`

**fn** · `pub` · [lines 870–879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L870-L879)

```rust
pub fn seq_items(v: &Value) -> Option<Vec<Value>>
```

Materializes a sequential bootstrap value for `apply` and rest binding.

Returns `None` for maps, scalars, and functions. The result is eager and
cloned; this interpreter does not model lazy sequences.

**Used by** (3): `bind_vector` in [destructure.rs](clojure-interp-src-destructure_rs) ([L332](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L332)), `sf_apply` in [lib.rs](clojure-interp-src-lib_rs) ([L529](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L529)), `join` in [strings.rs](clojure-interp-src-strings_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L144))  
**Calls** (5): [`as_ref`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)
