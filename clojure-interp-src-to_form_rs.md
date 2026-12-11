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

## At a glance

- **Defines:** 2 fn
- **Entry points** (public or exported): `value_to_form`
- **Used by:** [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (1)
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (6), [lib.rs](clojure-value-src-lib_rs) (5), [lib.rs](clojure-syntax-src-lib_rs) (3), [strings.rs](clojure-interp-src-strings_rs) (1)
- **Exercised by tests in:** [macro_support.rs](clojure-interp-tests-macro_support_rs) (2)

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

**Used by** (2): `all_to_forms` in [to_form.rs](clojure-interp-src-to_form_rs) ([L57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L57)), `call` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand.rs#L363))  
**Calls** (12): [`Native`](clojure-interp-src-strings_rs), [`all_to_forms`](clojure-interp-src-to_form_rs), [`Span`](clojure-span-src-lib_rs), [`Spanned`](clojure-span-src-lib_rs), [`as_ref`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  
**Exercised by tests** (2): `value_to_form_reifies_data_with_the_given_span` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L48)), `value_to_form_rejects_functions` in [macro_support.rs](clojure-interp-tests-macro_support_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/macro_support.rs#L64))  

### `all_to_forms`

**fn** · `pub(in ::to_form)` · [lines 53–58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L53-L58)

```rust
fn all_to_forms<'v>(
    values: impl Iterator<Item = &'v Value>,
    span: Span,
) -> Result<Vec<SForm>, String>
```

Converts each value of a sequence, stopping at the first error.

**Used by** (1): `value_to_form` in [to_form.rs](clojure-interp-src-to_form_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L33))  
**Calls** (5): [`value_to_form`](clojure-interp-src-to_form_rs), [`Span`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`Value`](clojure-value-src-lib_rs)
