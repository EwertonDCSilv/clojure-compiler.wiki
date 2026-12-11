# `src/compiler/clojure-interp/src/to_form.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [to_form.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs) · **Language:** Rust · **Lines:** 59 · **Functions:** 2 (2 documented)

## Overview

Conversion of bootstrap values back to source forms.

Build-time macro expansion (ADR-0004) evaluates a macro in this interpreter
and hands its result to the compiled pipeline as syntax. `value_to_form` is
the inverse of `crate::form_to_value` for data: every generated form gets
the span of the macro call, because bootstrap values carry no source
positions. Functions have no source representation and are rejected.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L22) | fn | `value_to_form` | Converts `value` and every nested element into a form spanning `span`. |
| [53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L53) | fn | `all_to_forms` | Converts each value of a sequence, stopping at the first error. |

## Items

### `value_to_form`

**fn** · `pub` · [lines 22–50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L22-L50)

```rust
pub fn value_to_form(value: &Value, span: Span) -> Result<SForm, String>
```

Converts `value` and every nested element into a form spanning `span`.

Maps and sets keep their insertion order; symbols and keywords keep their
namespace; regex values keep their opaque pattern.

#### Errors

Returns a user-facing message naming the value type when `value` contains an
interpreted or native function.

### `all_to_forms`

**fn** · `pub(in ::to_form)` · [lines 53–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L53-L58)

```rust
fn all_to_forms<'v>(
    values: impl Iterator<Item = &'v Value>,
    span: Span,
) -> Result<Vec<SForm>, String>
```

Converts each value of a sequence, stopping at the first error.
