# `src/compiler/clojure-reader/src/discard.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [discard.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/discard.rs) · **Language:** Rust · **Lines:** 53 · **Functions:** 1 (1 documented)

## Overview

Reads the discard reader macro `#_`, which drops exactly one form.

As in Clojure 1.12.5 `LispReader$DiscardReader`, the discarded form is read
completely, so it keeps every structural check (delimiters, map parity,
duplicate literals, unreadable and reader-eval rejection) and leaves no
residue in the enclosing form. Trivia and further discards may separate
`#_` from its form, and `#_ #_ a b` drops both forms.

Inside `#(...)`, placeholders of a discarded form still count toward the
function's parameters: `#(+ 1 #_ %)` takes one argument, as on the JVM,
where the argument reader registers `%` while the discarded form is read.

`#_` with no form before the end of the source is E0033 over the `#_`.

## At a glance

- **Defines:** 1 method, 1 struct
- **Used by:** [lib.rs](clojure-reader-src-lib_rs) (4), [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) (1)
- **Depends on:** [lib.rs](clojure-reader-src-lib_rs) (2), [lib.rs](clojure-diagnostics-src-lib_rs) (1), [prefix_form.rs](clojure-reader-src-prefix_form_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-discard-mod_rs) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/discard.rs#L21) | struct | `DiscardedArgs` | Placeholders used by the forms discarded inside the anonymous function being read. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/discard.rs#L38) | method | `crate::Reader::skip_discarded_form` | Consumes `#_` at the current position and the one form it discards. |

## Items

### `DiscardedArgs`

**struct** · `pub(crate)` · [lines 21–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/discard.rs#L21-L26)

```rust
pub(crate) struct DiscardedArgs
```

Placeholders used by the forms discarded inside the anonymous function
being read.

**Used by** (4): `(top level)` in [anon_fn_args.rs](clojure-reader-src-anon_fn_args_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/anon_fn_args.rs#L19)), `(top level)` in [lib.rs](clojure-reader-src-lib_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L24)), `Reader` in [lib.rs](clojure-reader-src-lib_rs) ([L144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L144)), `read_anon_fn` in [lib.rs](clojure-reader-src-lib_rs) ([L335](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L335))  
**Exercised by tests** (1): `discarded_placeholders_are_recorded_inside_an_anonymous_function` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L9))  

| Member | Description |
| --- | --- |
| `max_pos` | The highest positional placeholder, where bare `%` counts as 1. |
| `has_rest` | Whether a discarded form used `%&`. |

### `crate::Reader::skip_discarded_form`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 38–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/discard.rs#L38-L47)

```rust
pub(crate) fn skip_discarded_form(&mut self) -> Result<(), Diagnostic>
```

Consumes `#_` at the current position and the one form it discards.

Records the discarded form's placeholders when an anonymous function
is being read.

#### Errors

E0033 over `#_` when only trivia or discarded forms follow it before
the end of the source; otherwise any error of the discarded form.

**Used by** (1): `skip_trivia` in [lib.rs](clojure-reader-src-lib_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L236))  
**Calls** (4): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`bump`](clojure-reader-src-lib_rs), [`collect_pct`](clojure-reader-src-lib_rs), [`read_required_form`](clojure-reader-src-prefix_form_rs)  
**Exercised by tests** (4): `discarded_placeholders_are_recorded_inside_an_anonymous_function` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L10)), `discarded_placeholders_are_ignored_outside_an_anonymous_function` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L22)), `a_discard_without_a_form_reports_e0033_over_the_prefix` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L30)), `a_malformed_discarded_form_keeps_its_own_error` in [mod.rs](clojure-reader-tests-unit-discard-mod_rs) ([L38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/discard/mod.rs#L38))
