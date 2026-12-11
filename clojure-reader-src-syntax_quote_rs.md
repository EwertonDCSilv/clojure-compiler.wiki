# `src/compiler/clojure-reader/src/syntax_quote.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [syntax_quote.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs) · **Language:** Rust · **Lines:** 331 · **Functions:** 13 (5 documented)

## Overview

Expands syntax-quote templates into spanned Clojure constructor forms.

Resolution uses the reader's explicit snapshot. Gensym environments nest per
template, while identifiers use source ID and read-local ordinal. Constructor
nodes keep source ranges; generated operators use points in the same buffer.
Map/set traversal follows the native form's source order.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L18) | method | `crate::Reader::read_syntax_quote` | Expands one template and restores the enclosing gensym scope on errors. |
| [32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L32) | method | `crate::Reader::read_unquote` | Reads an unquote marker structurally; template expansion validates splicing. |
| [51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L51) | method | `crate::Reader::syntax_quote` | *undocumented* |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L111) | method | `crate::Reader::quoted_sequence` | *undocumented* |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L131) | method | `crate::Reader::syntax_quoted_placeholder` | Counts `symbol` as an argument of the anonymous function being read when it is a placeholder, and returns that placeholder. |
| [142](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L142) | method | `crate::Reader::quoted_symbol` | *undocumented* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L207) | fn | `anchored` | Gives the expansion of a whole template the span `span` of `` `form ``. |
| [220](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L220) | fn | `core_symbol` | *undocumented* |
| [227](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L227) | fn | `call` | *undocumented* |
| [233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L233) | fn | `quoted` | *undocumented* |
| [244](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L244) | fn | `unquote` | *undocumented* |
| [267](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L267) | fn | `is_special` | *undocumented* |
| [306](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L306) | fn | `explicit_metadata` | Splits `form` into its unannotated base and the merged entries of every metadata wrapper around it, outer entries winning. |

## Items

### `crate::Reader::read_syntax_quote`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 18–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L18-L29)

```rust
pub(super) fn read_syntax_quote(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Expands one template and restores the enclosing gensym scope on errors.

### `crate::Reader::read_unquote`

**method** · `pub(crate)` · in `impl crate::Reader` · [lines 32–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L32-L49)

```rust
pub(super) fn read_unquote(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads an unquote marker structurally; template expansion validates splicing.

### `crate::Reader::syntax_quote`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 51–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L51-L109)

```rust
fn syntax_quote(&mut self, form: &SForm) -> Result<SForm, Diagnostic>
```

*undocumented.*

### `crate::Reader::quoted_sequence`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 111–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L111-L127)

```rust
fn quoted_sequence(&mut self, items: &[SForm], span: Span) -> Result<SForm, Diagnostic>
```

*undocumented.*

### `crate::Reader::syntax_quoted_placeholder`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 131–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L131-L140)

```rust
fn syntax_quoted_placeholder(&mut self, symbol: &Name) -> Option<Placeholder>
```

Counts `symbol` as an argument of the anonymous function being read
when it is a placeholder, and returns that placeholder.

### `crate::Reader::quoted_symbol`

**method** · `pub(in ::syntax_quote)` · in `impl crate::Reader` · [lines 142–199](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L142-L199)

```rust
fn quoted_symbol(&mut self, symbol: &Name) -> Name
```

*undocumented.*

### `anchored`

**fn** · `pub(in ::syntax_quote)` · [lines 207–218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L207-L218)

```rust
fn anchored(mut expanded: SForm, span: Span) -> SForm
```

Gives the expansion of a whole template the span `span` of `` `form ``.

INVARIANT: a synthetic operator heading the expansion, such as `seq`,
`quote`, `apply` or `with-meta`, has an empty span at the start of its list;
it moves with the list to the backtick. Literal results keep no operator.

### `core_symbol`

**fn** · `pub(in ::syntax_quote)` · [lines 220–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L220-L225)

```rust
fn core_symbol(name: &str, span: Span) -> SForm
```

*undocumented.*

### `call`

**fn** · `pub(in ::syntax_quote)` · [lines 227–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L227-L231)

```rust
fn call(span: Span, name: &str, args: Vec<SForm>) -> SForm
```

*undocumented.*

### `quoted`

**fn** · `pub(in ::syntax_quote)` · [lines 233–242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L233-L242)

```rust
fn quoted(form: SForm) -> SForm
```

*undocumented.*

### `unquote`

**fn** · `pub(in ::syntax_quote)` · [lines 244–265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L244-L265)

```rust
fn unquote(form: &SForm) -> Option<(bool, SForm)>
```

*undocumented.*

### `is_special`

**fn** · `pub(in ::syntax_quote)` · [lines 267–295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L267-L295)

```rust
fn is_special(symbol: &Name) -> bool
```

*undocumented.*

### `explicit_metadata`

**fn** · `pub(in ::syntax_quote)` · [lines 306–326](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/syntax_quote.rs#L306-L326)

```rust
fn explicit_metadata(form: &SForm) -> Result<(&SForm, MetadataPairs), Diagnostic>
```

Splits `form` into its unannotated base and the merged entries of every
metadata wrapper around it, outer entries winning.

The reader already merges chained metadata into one wrapper; this also
accepts nested wrappers built by later stages.

#### Errors

E0027 when a base cannot carry metadata or a descriptor is invalid.
