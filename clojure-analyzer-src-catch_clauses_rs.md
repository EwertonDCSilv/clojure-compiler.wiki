# `src/compiler/clojure-analyzer/src/catch_clauses.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [catch_clauses.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs) · **Language:** Rust · **Lines:** 292 · **Functions:** 6 (6 documented)

## Overview

`try` clauses and class-based `catch` dispatch (ADR-0021 slice 3, #325).

`split_try` separates a `try` form into its body, `catch` clauses and
optional `finally`. `catch_handler` turns the clauses into the single
one-argument handler that `Prim::Try` calls with the thrown value:

- A `Throwable` clause matches every thrown value: it binds the value
  directly and ends the chain.
- A registered class tests the value's host class against the class and its
  registered subclasses: `(contains? '#{...} (__cljn-host-object-class v))`.
- `cljn.io/IOException` names the native I/O errors (IO_SPEC): `cljn.io` and
  the runtime throw `{:kind ...}` maps directly, so it selects exactly the
  values without a host class.
- Any other name is E0140 at the class symbol, as the JVM rejects an unknown
  class at compile time (#357); a misspelled class never catches silently.
- When no clause matches, the handler rethrows the value; the runtime still
  runs `finally` (`cljn_try`).

Values thrown directly (data maps, keywords) have no host class: they match
`Exception` (the set then also holds `nil`) and the catch-all clauses, as
their JVM counterparts, exceptions of other classes, would.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L33) | const | `CAUGHT` | Name of the handler parameter that holds the thrown value while the clauses test it. |
| [36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L36) | const | `NATIVE_IO_ERROR` | The `catch` class of native I/O errors, which are maps thrown directly. |
| [40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L40) | struct | `CatchClause` | One `(catch Class binding body...)` clause. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L53) | struct | `TryParts` | A `try` form split into its parts, in source order. |
| [64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L64) | enum | `CatchMatch` | How a `catch` class selects thrown values. |
| [81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L81) | fn | `clause_head` | The operator name of `form` when it is a list headed by an unqualified symbol. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L92) | fn | `parse_catch` | Parses `(catch Class binding body...)`, given as its list items. |
| [126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L126) | fn | `split_try` | Splits the arguments of `(try ...)` at `span` into body, catches and finally. |
| [162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L162) | fn | `catch_match` | The values a `catch` of `class` selects, or `None` for a name that is neither registered nor `NATIVE_IO_ERROR`. |
| [186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L186) | fn | `dispatch` | Builds the dispatch over `catches`, whose selections are `matches`, for the thrown value in [`CAUGHT`]: each clause binds the value and runs its body when its… |
| [258](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L258) | fn | `catch_handler` | The single handler for `catches` as `(parameter, body)`, or `None` without clauses. |

## Items

### `CAUGHT`

**const** · `pub(in ::catch_clauses)` · [lines 33–33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L33)

```rust
const CAUGHT: &str
```

Name of the handler parameter that holds the thrown value while the clauses
test it. The `__cljn` prefix keeps it out of user code's namespace.

### `NATIVE_IO_ERROR`

**const** · `pub(in ::catch_clauses)` · [lines 36–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L36)

```rust
const NATIVE_IO_ERROR: &str
```

The `catch` class of native I/O errors, which are maps thrown directly.

### `CatchClause`

**struct** · `pub(crate)` · [lines 40–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L40-L49)

```rust
pub(crate) struct CatchClause
```

One `(catch Class binding body...)` clause.

| Member | Description |
| --- | --- |
| `class` | The class symbol as written, e.g. |
| `class_span` | The span of the class symbol, for E0140. |
| `binding` | The local bound to the thrown value. |
| `body` | The handler body. |

### `TryParts`

**struct** · `pub(crate)` · [lines 53–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L53-L60)

```rust
pub(crate) struct TryParts
```

A `try` form split into its parts, in source order.

| Member | Description |
| --- | --- |
| `body` | Expressions before the first `catch` or `finally`. |
| `catches` | The `catch` clauses, tried in order. |
| `finally` | The `finally` body, if any. |

### `CatchMatch`

**enum** · `pub(crate)` · [lines 64–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L64-L78)

```rust
pub(crate) enum CatchMatch
```

How a `catch` class selects thrown values.

| Member | Description |
| --- | --- |
| `All` | Every thrown value. |
| `Classes` | Host objects whose class is one of these fully qualified names and, when `plain_values` holds, values without a host class. |
| `Java` | Java handles that are instances of this unregistered class, through the JVM bridge (#459). |

### `clause_head`

**fn** · `pub(in ::catch_clauses)` · [lines 81–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L81-L89)

```rust
fn clause_head(form: &SForm) -> Option<&str>
```

The operator name of `form` when it is a list headed by an unqualified symbol.

### `parse_catch`

**fn** · `pub(in ::catch_clauses)` · [lines 92–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L92-L118)

```rust
fn parse_catch(items: &[SForm], span: Span) -> Result<CatchClause, Diagnostic>
```

Parses `(catch Class binding body...)`, given as its list items.

### `split_try`

**fn** · `pub(crate)` · [lines 126–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L126-L155)

```rust
pub(crate) fn split_try(args: &[SForm], span: Span) -> Result<TryParts, Diagnostic>
```

Splits the arguments of `(try ...)` at `span` into body, catches and finally.

#### Errors

E0100 for a malformed `catch`, a second `finally`, or an expression after a
`catch`/`finally` clause.

### `catch_match`

**fn** · `pub(crate)` · [lines 162–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L162-L177)

```rust
pub(crate) fn catch_match(class: &str, resolve: ClassResolver<'_>) -> Option<CatchMatch>
```

The values a `catch` of `class` selects, or `None` for a name that is neither
registered nor `NATIVE_IO_ERROR`. `Throwable` catches everything; other
registered classes catch their own instances and those of their registered
subclasses, and `Exception` also catches values thrown directly, which have no
host class; the native I/O error class catches only those values.

### `dispatch`

**fn** · `pub(in ::catch_clauses)` · [lines 186–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L186-L248)

```rust
fn dispatch(
    catches: &[CatchClause],
    matches: Vec<CatchMatch>,
    bridged: Vec<Option<String>>,
    span: Span,
) -> SForm
```

Builds the dispatch over `catches`, whose selections are `matches`, for the
thrown value in [`CAUGHT`]: each clause binds the value and runs its body
when its class matches, otherwise the next clause is tried; after the last,
the value is rethrown.

`bridged` holds, per clause, the Java name of its class when the build uses
the JVM bridge: a Java exception handle of that class then matches too.

### `catch_handler`

**fn** · `pub(crate)` · [lines 258–287](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L258-L287)

```rust
pub(crate) fn catch_handler(
    catches: &[CatchClause],
    span: Span,
    resolve: ClassResolver<'_>,
    java: Option<JavaNamer<'_>>,
) -> Result<Option<(String, Vec<SForm>)>, Diagnostic>
```

The single handler for `catches` as `(parameter, body)`, or `None` without
clauses. One catch-all clause keeps its own binding and body unchanged.
`resolve` maps class names as written to registered classes (`:import`).

#### Errors

E0140 at the class symbol of the first clause whose class is unknown and,
without `java` (the JVM bridge namer, #459), unregistered.
