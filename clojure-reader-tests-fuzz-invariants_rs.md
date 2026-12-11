# `src/compiler/clojure-reader/tests/fuzz/invariants.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/tests/fuzz](clojure-reader-tests-fuzz) · **Source:** [invariants.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs) · **Language:** Rust · **Lines:** 147 · **Functions:** 8 (8 documented)

## Overview

Invariants every reader input must satisfy, valid or not.

`check` reads one input through the whole-source, incremental and
source-mode entry points and reports the first violation: a span outside
the input, off a character boundary or outside its parent form; a
diagnostic span outside the input; or an incremental read that disagrees
with the whole read. `check_guarded` adds the no-panic and termination
invariants by reading on a watchdog thread.

## At a glance

- **Defines:** 8 fn
- **Entry points** (public or exported): `check_guarded`, `check`
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (6), [lib.rs](clojure-span-src-lib_rs) (4), [lib.rs](clojure-diagnostics-src-lib_rs) (3), [context.rs](clojure-reader-src-context_rs) (2), [form_reader.rs](clojure-reader-src-form_reader_rs) (2), [lib.rs](clojure-reader-src-lib_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L35) | fn | `check_guarded` | Checks `input` on a watchdog thread, turning a panic or a read that does not finish within `READ_TIMEOUT` into a violation. |
| [56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L56) | fn | `check` | Checks the span and consistency invariants of reading `input`. |
| [74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L74) | fn | `read_incrementally` | Reads `input` one form at a time, collecting the forms or the first error. |
| [84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L84) | fn | `render` | Renders forms with their spans, or the first diagnostic with its span. |
| [99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L99) | fn | `check_result` | Checks every form span, or every diagnostic span, against `input`. |
| [113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L113) | fn | `check_form` | Checks `form` and its descendants against the span of their parent. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L122) | fn | `check_span` | Checks that `span` is ordered, on character boundaries and inside `parent`. |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L140) | fn | `children` | Returns the direct children of `form`. |

## Items

### `check_guarded`

**fn** · `pub` · [lines 35–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L35-L53)

```rust
pub fn check_guarded(input: &str) -> Result<Outcome, String>
```

Checks `input` on a watchdog thread, turning a panic or a read that does not
finish within `READ_TIMEOUT` into a violation.

### `check`

**fn** · `pub` · [lines 56–71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L56-L71)

```rust
pub fn check(input: &str) -> Result<Outcome, String>
```

Checks the span and consistency invariants of reading `input`.

**Calls** (5): [`Resolver`](clojure-reader-src-context_rs), [`with_alias`](clojure-reader-src-context_rs), [`read_all`](clojure-reader-src-lib_rs), [`check_result`](clojure-reader-tests-fuzz-invariants_rs), [`read_incrementally`](clojure-reader-tests-fuzz-invariants_rs)  

### `read_incrementally`

**fn** · `private` · [lines 74–81](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L74-L81)

```rust
fn read_incrementally(input: &str) -> Result<Vec<SForm>, Diagnostics>
```

Reads `input` one form at a time, collecting the forms or the first error.

**Calls** (4): [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`FormReader`](clojure-reader-src-form_reader_rs), [`read_one`](clojure-reader-src-form_reader_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `check` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L59))  

### `render`

**fn** · `private` · [lines 84–96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L84-L96)

```rust
fn render(result: &Result<Vec<SForm>, Diagnostics>) -> String
```

Renders forms with their spans, or the first diagnostic with its span.

**Calls** (3): [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `check_result`

**fn** · `private` · [lines 99–110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L99-L110)

```rust
fn check_result(result: &Result<Vec<SForm>, Diagnostics>, input: &str) -> Result<(), String>
```

Checks every form span, or every diagnostic span, against `input`.

**Calls** (5): [`Diagnostics`](clojure-diagnostics-src-lib_rs), [`check_form`](clojure-reader-tests-fuzz-invariants_rs), [`check_span`](clojure-reader-tests-fuzz-invariants_rs), [`len`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `check` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L58))  

### `check_form`

**fn** · `private` · [lines 113–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L113-L119)

```rust
fn check_form(form: &SForm, parent: (u32, u32), input: &str) -> Result<(), String>
```

Checks `form` and its descendants against the span of their parent.

**Calls** (2): [`check_span`](clojure-reader-tests-fuzz-invariants_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `check_result` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L104))  

### `check_span`

**fn** · `private` · [lines 122–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L122-L137)

```rust
fn check_span(span: Span, parent: (u32, u32), input: &str) -> Result<(), String>
```

Checks that `span` is ordered, on character boundaries and inside `parent`.

**Calls** (2): [`Span`](clojure-span-src-lib_rs), [`len`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `check_result` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L106)), `check_form` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L114))  

### `children`

**fn** · `private` · [lines 140–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L140-L147)

```rust
fn children(form: &SForm) -> Vec<&SForm>
```

Returns the direct children of `form`.

**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
