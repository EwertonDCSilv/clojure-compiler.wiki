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

### `EvalError`

**struct** · `pub` · [lines 32–37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L32-L37)

```rust
pub struct EvalError
```

Interpreter failure with an optional source range.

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

### `EvalError::at`

**method** · `pub(crate)` · in `impl EvalError` · [lines 46–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L46-L51)

```rust
fn at(msg: impl Into<String>, span: Span) -> EvalError
```

*undocumented.*

### `Control`

**enum** · `pub(crate)` · [lines 58–61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L58-L61)

```rust
enum Control
```

Internal non-local control flow for an error or `recur`.

INVARIANT: only loop and function invocation boundaries consume `Recur`.
Reaching a top-level boundary is converted into an `EvalError`.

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

### `E`

**type** · `pub(crate)` · [lines 69–69](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L69)

```rust
type E = Result<Value, Control>;
```

*undocumented.*

### `Interp`

**struct** · `pub` · [lines 76–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L76-L88)

```rust
pub struct Interp
```

Mutable state of one bootstrap interpreter.

Globals occupy a flat table in this bootstrap implementation. Lexical
bindings live in immutable `Scope` chains, and output is captured instead
of being written directly to a process stream.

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

### `Interp::with_gensym`

**method** · `pub(crate)` · in `impl Interp` · [lines 106–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L106-L125)

```rust
pub(crate) fn with_gensym(counter: GensymCounter) -> Interp
```

Creates an interpreter whose generated names come from `counter`.

### `Interp::take_output`

**method** · `pub` · in `impl Interp` · [lines 128–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L128-L130)

```rust
pub fn take_output(&self) -> String
```

Removes and returns all captured program output.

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

### `Interp::define`

**method** · `pub` · in `impl Interp` · [lines 148–150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L148-L150)

```rust
pub fn define(&mut self, name: impl Into<String>, v: Value)
```

Defines or replaces one global value.

### `Interp::get_global`

**method** · `pub` · in `impl Interp` · [lines 153–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L153-L155)

```rust
pub fn get_global(&self, name: &str) -> Option<&Value>
```

Borrows a global value by its unqualified storage name.

### `Interp::next_gensym`

**method** · `pub(crate)` · in `impl Interp` · [lines 157–159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L157-L159)

```rust
fn next_gensym(&mut self, prefix: &str) -> String
```

*undocumented.*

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

### `Interp::eval_top`

**method** · `pub` · in `impl Interp` · [lines 204–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L204-L210)

```rust
pub fn eval_top(&mut self, form: &SForm) -> Result<Value, EvalError>
```

Evaluates one form without an enclosing lexical environment.

#### Errors

Returns evaluation failures and rejects a `recur` that escapes its legal
loop or function boundary.

### `Interp::call_main`

**method** · `pub` · in `impl Interp` · [lines 219–228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L219-L228)

```rust
pub fn call_main(&mut self) -> Result<Value, EvalError>
```

Invokes global `-main` with no arguments when it is defined.

A missing entry point returns `nil`.

#### Errors

Returns invocation, arity, or evaluation errors from `-main`.

### `Interp::eval`

**method** · `pub(crate)` · in `impl Interp` · [lines 232–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L232-L265)

```rust
fn eval(&mut self, form: &SForm, env: &Option<Rc<Scope>>) -> E
```

*undocumented.*

### `Interp::resolve`

**method** · `pub(crate)` · in `impl Interp` · [lines 267–283](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L267-L283)

```rust
fn resolve(&self, n: &Name, env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

### `Interp::eval_list`

**method** · `pub(crate)` · in `impl Interp` · [lines 285–324](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L285-L324)

```rust
fn eval_list(&mut self, items: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

### `Interp::sf_quote`

**method** · `pub(crate)` · in `impl Interp` · [lines 328–333](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L328-L333)

```rust
fn sf_quote(&self, args: &[SForm], span: Span) -> E
```

*undocumented.*

### `Interp::sf_if`

**method** · `pub(crate)` · in `impl Interp` · [lines 335–347](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L335-L347)

```rust
fn sf_if(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

### `Interp::sf_do`

**method** · `pub(crate)` · in `impl Interp` · [lines 349–355](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L349-L355)

```rust
fn sf_do(&mut self, args: &[SForm], env: &Option<Rc<Scope>>) -> E
```

*undocumented.*

### `Interp::sf_let`

**method** · `pub(crate)` · in `impl Interp` · [lines 357–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L357-L375)

```rust
fn sf_let(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

### `Interp::sf_fn`

**method** · `pub(crate)` · in `impl Interp` · [lines 377–412](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L377-L412)

```rust
fn sf_fn(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

### `Interp::sf_def`

**method** · `pub(crate)` · in `impl Interp` · [lines 414–425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L414-L425)

```rust
fn sf_def(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

### `Interp::sf_loop`

**method** · `pub(crate)` · in `impl Interp` · [lines 427–491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L427-L491)

```rust
fn sf_loop(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

### `Interp::sf_recur`

**method** · `pub(crate)` · in `impl Interp` · [lines 493–499](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L493-L499)

```rust
fn sf_recur(&mut self, args: &[SForm], env: &Option<Rc<Scope>>) -> E
```

*undocumented.*

### `Interp::sf_ns`

**method** · `pub(crate)` · in `impl Interp` · [lines 501–504](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L501-L504)

```rust
fn sf_ns(&mut self, args: &[SForm]) -> E
```

*undocumented.*

### `Interp::sf_var`

**method** · `pub(crate)` · in `impl Interp` · [lines 506–517](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L506-L517)

```rust
fn sf_var(&self, args: &[SForm], span: Span) -> E
```

*undocumented.*

### `Interp::sf_apply`

**method** · `pub(crate)` · in `impl Interp` · [lines 519–538](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L519-L538)

```rust
fn sf_apply(&mut self, args: &[SForm], env: &Option<Rc<Scope>>, span: Span) -> E
```

*undocumented.*

### `Interp::invoke_pub`

**method** · `pub` · in `impl Interp` · [lines 548–553](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L548-L553)

```rust
pub fn invoke_pub(&mut self, f: &Value, args: Vec<Value>) -> Result<Value, EvalError>
```

Invokes a callable bootstrap value without a source call-site.

#### Errors

Returns an arity, callability, primitive, or body-evaluation failure.
An escaping `recur` is rejected as invalid.

### `Interp::invoke`

**method** · `pub(crate)` · in `impl Interp` · [lines 555–620](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L555-L620)

```rust
fn invoke(&mut self, f: &Value, mut args: Vec<Value>, span: Option<Span>) -> E
```

*undocumented.*

### `Interp::expand_macro`

**method** · `pub(crate)` · in `impl Interp` · [lines 624–741](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L624-L741)

```rust
fn expand_macro(&mut self, name: &str, args: &[SForm], span: Span) -> Result<SForm, Control>
```

*undocumented.*

### `arg`

**fn** · `pub(crate)` · [lines 744–748](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L744-L748)

```rust
fn arg(args: &[SForm], i: usize, who: &str, span: Span) -> Result<SForm, Control>
```

*undocumented.*

### `thread_into`

**fn** · `pub(crate)` · [lines 751–768](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L751-L768)

```rust
fn thread_into(step: &SForm, expr: SForm, first: bool, span: Span) -> SForm
```

Inserts `expr` as the first (`->`) or last (`->>`) argument of `step`.

### `parse_method`

**fn** · `pub(crate)` · [lines 770–804](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L770-L804)

```rust
fn parse_method(items: &[SForm], span: Span) -> Result<FnMethod, EvalError>
```

*undocumented.*

### `bind_params`

**fn** · `pub(crate)` · [lines 806–836](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L806-L836)

```rust
fn bind_params(method: &FnMethod, args: &[Value]) -> Result<Vec<(String, Value)>, EvalError>
```

*undocumented.*

### `form_to_value`

**fn** · `pub` · [lines 842–864](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L842-L864)

```rust
pub fn form_to_value(f: &SForm) -> Value
```

Converts source syntax to bootstrap data for `quote`.

Metadata wrappers are intentionally stripped because bootstrap values do not
carry metadata.

### `seq_items`

**fn** · `pub` · [lines 870–879](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L870-L879)

```rust
pub fn seq_items(v: &Value) -> Option<Vec<Value>>
```

Materializes a sequential bootstrap value for `apply` and rest binding.

Returns `None` for maps, scalars, and functions. The result is eager and
cloned; this interpreter does not model lazy sequences.
