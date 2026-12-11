# `src/compiler/clojure-reader/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs) · **Language:** Rust · **Lines:** 660 · **Functions:** 32 (18 documented)

## Overview

Reads UTF-8 Clojure source into spanned structural forms.

`read_all` tokenizes one source buffer and returns `SForm` values whose
`Span` offsets refer to that exact buffer. The reader recognizes numeric,
string, character, symbol, keyword, collection, metadata, quote, dereference,
var-quote, discard, opaque regex literals, anonymous functions and syntax quote.
Syntax quote expands
constructor forms; user macros are not evaluated. Auto-keywords and quoted
names use an explicit namespace/alias context.
Symbolic tokens retain embedded quote, `#`, and `%`; numeric tokens stop at
every reader macro. A leading quote or `#` still invokes its reader macro.
`read_all` is structural; `read_all_with_context` fixes one immutable
snapshot, while `read_source` follows static top-level namespace declarations.
`FormReader` reads the same forms one at a time, with a distinct
end-of-input result and a cursor that never passes the form it returned.

Unsupported reader features fail with stable diagnostics rather than being
accepted approximately. These include ratios and arbitrary-precision numeric
literals. Regex pattern validation is deferred.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L77) | fn | `read_all` | Reads every top-level form from `text`. |
| [91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L91) | fn | `read_all_with_context` | Reads forms with a fixed explicit context, without applying `ns` declarations. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L111) | fn | `read_source` | Reads a source file using static namespace/alias declarations in source order. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L120) | fn | `read_forms` | Reads every remaining form of `reader`, stopping at the first error. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L128) | struct | `Reader` | *undocumented* |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L151) | enum | `TokenKind` | *undocumented* |
| [157](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L157) | method | `Reader::new` | *undocumented* |
| [175](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L175) | method | `Reader::at_eof` | *undocumented* |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L179) | method | `Reader::peek` | *undocumented* |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L183) | method | `Reader::peek2` | *undocumented* |
| [188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L188) | method | `Reader::offset` | Returns the current byte offset, or the source length at EOF. |
| [195](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L195) | method | `Reader::bump` | *undocumented* |
| [203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L203) | method | `Reader::span_from` | *undocumented* |
| [207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L207) | method | `Reader::err` | *undocumented* |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L216) | method | `Reader::skip_trivia` | Skips whitespace, commas, comments, shebang lines, `#_` forms and reader conditionals, stopping early once a conditional queued forms. |
| [233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L233) | method | `Reader::read_form` | *undocumented* |
| [275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L275) | method | `Reader::read_dispatch` | *undocumented* |
| [301](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L301) | method | `Reader::unreadable_form` | Rejects the unreadable printed-object prefix `#<` with E0029. |
| [316](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L316) | method | `Reader::read_anon_fn` | Desugars `#(...)` to an `fn*` form with inferred `%N` parameters. |
| [361](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L361) | method | `Reader::read_coll` | Reads the forms of a collection whose opener, `open` or the dispatch `#open` that starts at `start`, is next, through its `close`. |
| [378](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L378) | method | `Reader::read_coll_items` | Reads forms through `close`, after the opener `open` that starts at `start`. |
| [398](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L398) | method | `Reader::at_coll_end` | Skips trivia and reports whether `close` ends the collection opened by `open` at `start`, consuming it; forms queued by a conditional come first. |
| [427](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L427) | method | `Reader::read_map` | *undocumented* |
| [434](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L434) | method | `Reader::map_from_items` | Pairs the forms `items` of a map literal spanning `span`: E0006 for an odd count, then the duplicate-key diagnostic. |
| [448](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L448) | method | `Reader::read_keyword` | *undocumented* |
| [483](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L483) | method | `Reader::read_atom` | Reads a numeric literal, scalar literal, or symbol. |
| [503](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L503) | method | `Reader::classify_token` | *undocumented* |
| [525](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L525) | method | `Reader::invalid_token` | Builds E0036 for the symbolic token `token` at `span`, which is neither a symbol nor a keyword in Clojure 1.12.5. |
| [530](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L530) | method | `Reader::parse_number` | *undocumented* |
| [557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L557) | method | `Reader::read_token_str` | *undocumented* |
| [571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L571) | fn | `valid_auto_keyword` | Checks the auto-keyword branch of LispReader's token grammar before resolution. |
| [592](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L592) | fn | `is_terminator` | Numeric tokens stop at every macro; symbolic tokens retain quote, # and %. |
| [604](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L604) | fn | `collect_pct` | Finds the highest `%N` and whether `%&` occurs in an anonymous function. |
| [631](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L631) | fn | `rewrite_pct` | Recursively rewrites bare `%` to `%1`, preserving every source span. |

## Items

### `read_all`

**fn** · `pub` · [lines 77–79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L77-L79)

```rust
pub fn read_all(src: SourceId, text: &str) -> Result<Vec<SForm>, Diagnostics>
```

Reads every top-level form from `text`.

`src` is copied into every returned span and must identify the same text in
the caller's source map. Commas, whitespace, comments, shebang lines, and
discarded forms are treated as trivia.

#### Errors

Returns the first lexical or structural error as a `Diagnostics`
collection. Successfully read forms before that error are not returned.
Auto-keywords require explicit context and return E0023 in this structural API.

#### Examples

```rust
use clojure_reader::read_all;
use clojure_syntax::Form;

let forms = read_all(7, "(inc 1) :done").unwrap();
assert_eq!(forms.len(), 2);
assert!(matches!(forms[0].node, Form::List(_)));
assert_eq!(forms[0].span.source, 7);
```

### `read_all_with_context`

**fn** · `pub` · [lines 91–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L91-L97)

```rust
pub fn read_all_with_context(
    src: SourceId,
    text: &str,
    context: ReaderContext<'_>,
) -> Result<Vec<SForm>, Diagnostics>
```

Reads forms with a fixed explicit context, without applying `ns` declarations.

Ordinary symbols remain structural. Auto-keywords and syntax quote use the
supplied namespace, aliases and symbolic bindings. The caller's snapshot is
copied once for this read and never modified.

#### Errors

Returns the first reader error, including E0023 for required missing context,
E0024 for an unknown alias or E0025 for a malformed auto-keyword.

### `read_source`

**fn** · `pub` · [lines 111–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L111-L117)

```rust
pub fn read_source(
    src: SourceId,
    text: &str,
    initial: &Resolver,
) -> Result<Vec<SForm>, Diagnostics>
```

Reads a source file using static namespace/alias declarations in source order.

Starts from `initial`, then snapshots top-level `(ns ...)` declarations and
their literal aliases, named refers and imports, plus top-level Var names.
Core exclusions/renames are applied to the optional identity profile. Revisiting
a namespace reuses bindings declared earlier in this source. No source is
evaluated and no dependency is loaded. Ordinary symbols remain structural.

#### Errors

Returns the first structural or resolution error with byte spans, including
E0026 for a root splice and E0027 for invalid syntax-quote metadata.

### `read_forms`

**fn** · `pub(crate)` · [lines 120–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L120-L126)

```rust
fn read_forms(mut reader: FormReader<'_>) -> Result<Vec<SForm>, Diagnostics>
```

Reads every remaining form of `reader`, stopping at the first error.

### `Reader`

**struct** · `pub(crate)` · [lines 128–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L128-L148)

```rust
struct Reader<'a>
```

*undocumented.*

| Member | Description |
| --- | --- |
| `src` | — |
| `chars` | `(byte offset, scalar value)` pairs preserve exact UTF-8 spans. |
| `len` | Source length in bytes, also used as the EOF offset. |
| `pos` | — |
| `text` | — |
| `resolver` | — |
| `gensyms` | — |
| `next_gensym` | — |
| `discarded_args` | Placeholders of forms discarded inside the `#(...)` being read, or `None` outside an anonymous function. |
| `pending` | Forms produced by reader conditionals and not yet read, last first. |
| `suppressed` | Depth of unselected reader-conditional branches being read. |
| `coll_depth` | Depth of collections and conditional lists being read; zero is the top level. |

### `TokenKind`

**enum** · `pub(crate)` · [lines 151–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L151-L154)

```rust
enum TokenKind
```

*undocumented.*

| Member | Description |
| --- | --- |
| `Symbolic` | — |
| `Number` | — |

### `Reader::new`

**method** · `pub(crate)` · in `impl Reader` · [lines 157–173](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L157-L173)

```rust
fn new(src: SourceId, text: &'a str) -> Self
```

*undocumented.*

### `Reader::at_eof`

**method** · `pub(crate)` · in `impl Reader` · [lines 175–177](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L175-L177)

```rust
fn at_eof(&self) -> bool
```

*undocumented.*

### `Reader::peek`

**method** · `pub(crate)` · in `impl Reader` · [lines 179–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L179-L181)

```rust
fn peek(&self) -> Option<char>
```

*undocumented.*

### `Reader::peek2`

**method** · `pub(crate)` · in `impl Reader` · [lines 183–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L183-L185)

```rust
fn peek2(&self) -> Option<char>
```

*undocumented.*

### `Reader::offset`

**method** · `pub(crate)` · in `impl Reader` · [lines 188–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L188-L193)

```rust
fn offset(&self) -> u32
```

Returns the current byte offset, or the source length at EOF.

### `Reader::bump`

**method** · `pub(crate)` · in `impl Reader` · [lines 195–201](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L195-L201)

```rust
fn bump(&mut self) -> Option<char>
```

*undocumented.*

### `Reader::span_from`

**method** · `pub(crate)` · in `impl Reader` · [lines 203–205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L203-L205)

```rust
fn span_from(&self, start: u32) -> Span
```

*undocumented.*

### `Reader::err`

**method** · `pub(crate)` · in `impl Reader` · [lines 207–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L207-L209)

```rust
fn err(&self, code: &'static str, msg: impl Into<String>, span: Span) -> Diagnostic
```

*undocumented.*

### `Reader::skip_trivia`

**method** · `pub(crate)` · in `impl Reader` · [lines 216–231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L216-L231)

```rust
fn skip_trivia(&mut self) -> Result<(), Diagnostic>
```

Skips whitespace, commas, comments, shebang lines, `#_` forms and
reader conditionals, stopping early once a conditional queued forms.

Discard is recursive because the ignored form is parsed with the normal
reader, including nested discard macros.

### `Reader::read_form`

**method** · `pub(crate)` · in `impl Reader` · [lines 233–273](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L233-L273)

```rust
fn read_form(&mut self) -> Result<SForm, Diagnostic>
```

*undocumented.*

### `Reader::read_dispatch`

**method** · `pub(crate)` · in `impl Reader` · [lines 275–295](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L275-L295)

```rust
fn read_dispatch(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

*undocumented.*

### `Reader::unreadable_form`

**method** · `pub(crate)` · in `impl Reader` · [lines 301–309](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L301-L309)

```rust
fn unreadable_form(&mut self, start: u32) -> Diagnostic
```

Rejects the unreadable printed-object prefix `#<` with E0029.

INVARIANT: only `#<` is consumed and spanned. The text after the prefix
is a printed host object, not Clojure syntax, so it is never read.

### `Reader::read_anon_fn`

**method** · `pub(crate)` · in `impl Reader` · [lines 316–353](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L316-L353)

```rust
fn read_anon_fn(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Desugars `#(...)` to an `fn*` form with inferred `%N` parameters.

The highest positional placeholder determines fixed arity; `%&` appends
a rest binding. Bare `%` is canonicalized to `%1`. Placeholders of
forms discarded with `#_` in the body also count, as in Clojure.

### `Reader::read_coll`

**method** · `pub(crate)` · in `impl Reader` · [lines 361–375](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L361-L375)

```rust
fn read_coll(
    &mut self,
    start: u32,
    open: char,
    close: char,
) -> Result<(Vec<SForm>, Span), Diagnostic>
```

Reads the forms of a collection whose opener, `open` or the dispatch
`#open` that starts at `start`, is next, through its `close`.

Nothing after `close` is read. E0004 spans the collection to the end
of the source; E0005 spans it through the wrong closing delimiter.
Both quote the complete opener, so `#{1` names `#{`.

### `Reader::read_coll_items`

**method** · `pub(crate)` · in `impl Reader` · [lines 378–389](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L378-L389)

```rust
fn read_coll_items(
    &mut self,
    start: u32,
    open: &str,
    close: char,
) -> Result<Vec<SForm>, Diagnostic>
```

Reads forms through `close`, after the opener `open` that starts at `start`.

### `Reader::at_coll_end`

**method** · `pub(crate)` · in `impl Reader` · [lines 398–425](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L398-L425)

```rust
fn at_coll_end(&mut self, start: u32, open: &str, close: char) -> Result<bool, Diagnostic>
```

Skips trivia and reports whether `close` ends the collection opened by
`open` at `start`, consuming it; forms queued by a conditional come first.

#### Errors

E0004 at the end of the source and E0005 for another closing delimiter,
both spanning from `start`.

### `Reader::read_map`

**method** · `pub(crate)` · in `impl Reader` · [lines 427–430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L427-L430)

```rust
fn read_map(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

*undocumented.*

### `Reader::map_from_items`

**method** · `pub(crate)` · in `impl Reader` · [lines 434–446](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L434-L446)

```rust
fn map_from_items(&self, items: Vec<SForm>, span: Span) -> Result<SForm, Diagnostic>
```

Pairs the forms `items` of a map literal spanning `span`: E0006 for an
odd count, then the duplicate-key diagnostic.

### `Reader::read_keyword`

**method** · `pub(crate)` · in `impl Reader` · [lines 448–480](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L448-L480)

```rust
fn read_keyword(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

*undocumented.*

### `Reader::read_atom`

**method** · `pub(crate)` · in `impl Reader` · [lines 483–501](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L483-L501)

```rust
fn read_atom(&mut self, start: u32) -> Result<SForm, Diagnostic>
```

Reads a numeric literal, scalar literal, or symbol.

### `Reader::classify_token`

**method** · `pub(crate)` · in `impl Reader` · [lines 503–521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L503-L521)

```rust
fn classify_token(&self, tok: &str, span: Span, kind: TokenKind) -> Result<Form, Diagnostic>
```

*undocumented.*

### `Reader::invalid_token`

**method** · `pub(crate)` · in `impl Reader` · [lines 525–528](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L525-L528)

```rust
fn invalid_token(&self, token: &str, span: Span) -> Diagnostic
```

Builds E0036 for the symbolic token `token` at `span`, which is neither a
symbol nor a keyword in Clojure 1.12.5.

### `Reader::parse_number`

**method** · `pub(crate)` · in `impl Reader` · [lines 530–555](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L530-L555)

```rust
fn parse_number(&self, tok: &str, span: Span) -> Result<Form, Diagnostic>
```

*undocumented.*

### `Reader::read_token_str`

**method** · `pub(crate)` · in `impl Reader` · [lines 557–567](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L557-L567)

```rust
fn read_token_str(&mut self, kind: TokenKind) -> String
```

*undocumented.*

### `valid_auto_keyword`

**fn** · `pub(crate)` · [lines 571–589](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L571-L589)

```rust
fn valid_auto_keyword(token: &str) -> bool
```

Checks the auto-keyword branch of LispReader's token grammar before resolution.

### `is_terminator`

**fn** · `pub(crate)` · [lines 592–598](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L592-L598)

```rust
fn is_terminator(c: char, kind: TokenKind) -> bool
```

Numeric tokens stop at every macro; symbolic tokens retain quote, # and %.

### `collect_pct`

**fn** · `pub(crate)` · [lines 604–628](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L604-L628)

```rust
fn collect_pct(f: &SForm, max_pos: &mut u32, has_rest: &mut bool)
```

Finds the highest `%N` and whether `%&` occurs in an anonymous function.

INVARIANT: metadata and every collection container are traversed, so
placeholder discovery and rewriting observe the same tree.

### `rewrite_pct`

**fn** · `pub(crate)` · [lines 631–651](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/src/lib.rs#L631-L651)

```rust
fn rewrite_pct(f: SForm) -> SForm
```

Recursively rewrites bare `%` to `%1`, preserving every source span.
