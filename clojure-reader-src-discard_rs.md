# `src/compiler/clojure-reader/src/discard.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [discard.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/discard.rs) · **Language:** Rust · **Lines:** 53 · **Functions:** 1 (1 documented)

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

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/discard.rs#L21) | struct | `DiscardedArgs` | Placeholders used by the forms discarded inside the anonymous function being read. |
| [38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/discard.rs#L38) | method | `crate::Reader::skip_discarded_form` | Consumes `#_` at the current position and the one form it discards. |

## Items

### `DiscardedArgs`

**struct** · `pub(crate)` · [lines 21–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/discard.rs#L21-L26)

```rust
pub(crate) struct DiscardedArgs
```

Placeholders used by the forms discarded inside the anonymous function
being read.

| Member | Description |
| --- | --- |
| `max_pos` | The highest positional placeholder, where bare `%` counts as 1. |
| `has_rest` | Whether a discarded form used `%&`. |

### `crate::Reader::skip_discarded_form`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 38–47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/discard.rs#L38-L47)

```rust
pub(crate) fn skip_discarded_form(&mut self) -> Result<(), Diagnostic>
```

Consumes `#_` at the current position and the one form it discards.

Records the discarded form's placeholders when an anonymous function
is being read.

#### Errors

E0033 over `#_` when only trivia or discarded forms follow it before
the end of the source; otherwise any error of the discarded form.
