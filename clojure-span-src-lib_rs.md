# `src/compiler/clojure-span/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-span/src](clojure-span-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs) · **Language:** Rust · **Lines:** 317 · **Functions:** 18 (18 documented)

## Overview

Source locations shared by the compiler frontend.

`Span` and `Spanned` preserve half-open UTF-8 byte ranges as source text
moves from the reader into syntax and diagnostics. `SourceMap` owns the
corresponding source buffers and converts byte offsets to one-based
character columns for human-readable diagnostics. This crate has no
dependency on Clojure syntax and is the lowest layer of the frontend.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L15) | type | `SourceId` | Numeric handle for a source registered in a `SourceMap`. |
| [22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L22) | struct | `Span` | Half-open UTF-8 byte range `[start, end)` within one source. |
| [46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L46) | method | `Span::new` | Creates a source range. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L54) | method | `Span::point` | Creates an empty range at `at`. |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L66) | method | `Span::to` | Returns the smallest range covering `self` and `other`. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L75) | method | `Span::len` | Returns the range length in bytes. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L80) | method | `Span::is_empty` | Returns whether the range contains no bytes. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L86) | trait impl method | `Span::fmt` | *trait implementation; see the trait's documentation* |
| [93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L93) | struct | `Spanned` | Value annotated with the source range that produced it. |
| [102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L102) | method | `Spanned::new` | Associates `node` with `span`. |
| [107](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L107) | method | `Spanned::map` | Transforms the node while preserving its source range. |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L115) | method | `Spanned::as_ref` | Borrows the node while copying its source range. |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L124) | trait impl method | `Spanned::fmt` | *trait implementation; see the trait's documentation* |
| [135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L135) | struct | `LineCol` | One-based line and character-column location. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L143) | struct | `Source` | Registered source buffer and its precomputed line index. |
| [154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L154) | fn | `compute_line_starts` | Builds a byte-offset index in one linear pass over the source. |
| [170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L170) | fn | `locate` | Resolves `offset` to a one-based line and character column in `starts`. |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L197) | fn | `line_col_of` | Resolves a byte `offset` of `text` to a one-based line and column without registering the text in a `SourceMap`. |
| [211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L211) | struct | `SourceMap` | Owns compiler source buffers and resolves their byte locations. |
| [217](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L217) | method | `SourceMap::new` | Creates an empty source registry. |
| [238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L238) | method | `SourceMap::add` | Registers source text and returns its stable identifier. |
| [255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L255) | method | `SourceMap::name` | Returns the registered display name. |
| [264](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L264) | method | `SourceMap::text` | Returns the complete registered UTF-8 source text. |
| [274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L274) | method | `SourceMap::snippet` | Returns the source slice covered by `span`. |
| [288](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L288) | method | `SourceMap::line_col` | Resolves a byte offset to a one-based line and character column. |
| [299](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L299) | method | `SourceMap::line_text` | Returns the complete line containing `offset`, without its LF, CR, or CRLF terminator. |

## Items

### `SourceId`

**type** · `pub` · [lines 15–15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L15)

```rust
pub type SourceId = u32;
```

Numeric handle for a source registered in a `SourceMap`.

Handles are local to the map that allocated them and are assigned in
insertion order.

### `Span`

**struct** · `pub` · [lines 22–29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L22-L29)

```rust
pub struct Span
```

Half-open UTF-8 byte range `[start, end)` within one source.

Offsets are bytes, not Unicode scalar values or display columns. Consumers
that slice source text must keep them on UTF-8 boundaries.

| Member | Description |
| --- | --- |
| `source` | Source containing this range. |
| `start` | Inclusive start byte offset. |
| `end` | Exclusive end byte offset. |

### `Span::new`

**method** · `pub` · in `impl Span` · [lines 46–49](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L46-L49)

```rust
pub fn new(source: SourceId, start: u32, end: u32) -> Self
```

Creates a source range.

#### Panics

Debug builds panic when `start > end`.

#### Examples

```rust
use clojure_span::Span;

let span = Span::new(0, 4, 7);
assert_eq!(span.len(), 3);
```

### `Span::point`

**method** · `pub` · in `impl Span` · [lines 54–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L54-L60)

```rust
pub fn point(source: SourceId, at: u32) -> Self
```

Creates an empty range at `at`.

Point spans represent synthetic nodes and end-of-file diagnostics.

### `Span::to`

**method** · `pub` · in `impl Span` · [lines 66–72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L66-L72)

```rust
pub fn to(self, other: Span) -> Span
```

Returns the smallest range covering `self` and `other`.

INVARIANT: callers provide spans from the same source. The method does
not check source IDs; mixing them produces a meaningless range.

### `Span::len`

**method** · `pub` · in `impl Span` · [lines 75–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L75-L77)

```rust
pub fn len(self) -> u32
```

Returns the range length in bytes.

### `Span::is_empty`

**method** · `pub` · in `impl Span` · [lines 80–82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L80-L82)

```rust
pub fn is_empty(self) -> bool
```

Returns whether the range contains no bytes.

### `Span::fmt`

**trait impl method** · `private` · in `impl Debug for Span` · [lines 86–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L86-L88)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `Spanned`

**struct** · `pub` · [lines 93–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L93-L98)

```rust
pub struct Spanned<T>
```

Value annotated with the source range that produced it.

| Member | Description |
| --- | --- |
| `node` | Parsed or analyzed value. |
| `span` | Source range associated with `node`. |

### `Spanned::new`

**method** · `pub` · in `impl Spanned` · [lines 102–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L102-L104)

```rust
pub fn new(node: T, span: Span) -> Self
```

Associates `node` with `span`.

### `Spanned::map`

**method** · `pub` · in `impl Spanned` · [lines 107–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L107-L112)

```rust
pub fn map<U>(self, f: impl FnOnce(T) -> U) -> Spanned<U>
```

Transforms the node while preserving its source range.

### `Spanned::as_ref`

**method** · `pub` · in `impl Spanned` · [lines 115–120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L115-L120)

```rust
pub fn as_ref(&self) -> Spanned<&T>
```

Borrows the node while copying its source range.

### `Spanned::fmt`

**trait impl method** · `private` · in `impl Debug for Spanned` · [lines 124–127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L124-L127)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `LineCol`

**struct** · `pub` · [lines 135–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L135-L140)

```rust
pub struct LineCol
```

One-based line and character-column location.

Columns count Unicode scalar values from the start of the line, rather than
UTF-8 bytes or terminal display cells.

| Member | Description |
| --- | --- |
| `line` | One-based line number. |
| `col` | One-based Unicode scalar-value column. |

### `Source`

**struct** · `pub(crate)` · [lines 143–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L143-L148)

```rust
struct Source
```

Registered source buffer and its precomputed line index.

| Member | Description |
| --- | --- |
| `name` | — |
| `text` | — |
| `line_starts` | Byte offset of every line start; the first entry is always zero. |

### `compute_line_starts`

**fn** · `pub(crate)` · [lines 154–164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L154-L164)

```rust
fn compute_line_starts(text: &str) -> Vec<u32>
```

Builds a byte-offset index in one linear pass over the source.

LF, CR, and CRLF each end one line, as in Clojure's
`LineNumberingPushbackReader`; the CR of a CRLF pair starts no line.

### `locate`

**fn** · `pub(crate)` · [lines 170–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L170-L181)

```rust
fn locate(text: &str, starts: &[u32], offset: u32) -> LineCol
```

Resolves `offset` to a one-based line and character column in `starts`.

INVARIANT: `starts` is sorted and begins with zero, so the insertion point
is never zero for an in-range offset.

### `line_col_of`

**fn** · `pub` · [lines 197–203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L197-L203)

```rust
pub fn line_col_of(text: &str, offset: u32) -> LineCol
```

Resolves a byte `offset` of `text` to a one-based line and column without
registering the text in a `SourceMap`.

Lines end at LF, CR, or CRLF, as in `SourceMap::line_col`. Offsets past
the end clamp to the end of `text`; an offset inside a UTF-8 sequence
counts up to the previous character boundary.

#### Examples

```rust
use clojure_span::{line_col_of, LineCol};

assert_eq!(line_col_of("a\rbc", 3), LineCol { line: 2, col: 2 });
```

### `SourceMap`

**struct** · `pub` · [lines 211–213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L211-L213)

```rust
pub struct SourceMap
```

Owns compiler source buffers and resolves their byte locations.

Sources remain stable after insertion, so every `SourceId` and `Span`
stays valid for the lifetime of the map. Line lookup uses a binary search in
the precomputed line-start table.

| Member | Description |
| --- | --- |
| `sources` | — |

### `SourceMap::new`

**method** · `pub` · in `impl SourceMap` · [lines 217–221](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L217-L221)

```rust
pub fn new() -> Self
```

Creates an empty source registry.

### `SourceMap::add`

**method** · `pub` · in `impl SourceMap` · [lines 238–248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L238-L248)

```rust
pub fn add(&mut self, name: impl Into<String>, text: impl Into<String>) -> SourceId
```

Registers source text and returns its stable identifier.

#### Panics

Panics if more than `u32::MAX` sources are registered.

#### Examples

```rust
use clojure_span::{SourceMap, Span};

let mut sources = SourceMap::new();
let id = sources.add("example.clj", "(println :ok)");
assert_eq!(sources.snippet(Span::new(id, 1, 8)), "println");
```

### `SourceMap::name`

**method** · `pub` · in `impl SourceMap` · [lines 255–257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L255-L257)

```rust
pub fn name(&self, id: SourceId) -> &str
```

Returns the registered display name.

#### Panics

Panics if `id` does not belong to this map.

### `SourceMap::text`

**method** · `pub` · in `impl SourceMap` · [lines 264–266](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L264-L266)

```rust
pub fn text(&self, id: SourceId) -> &str
```

Returns the complete registered UTF-8 source text.

#### Panics

Panics if `id` does not belong to this map.

### `SourceMap::snippet`

**method** · `pub` · in `impl SourceMap` · [lines 274–277](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L274-L277)

```rust
pub fn snippet(&self, span: Span) -> &str
```

Returns the source slice covered by `span`.

#### Panics

Panics if the source ID is invalid, either offset is out of bounds, or an
offset is not on a UTF-8 boundary.

### `SourceMap::line_col`

**method** · `pub` · in `impl SourceMap` · [lines 288–291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L288-L291)

```rust
pub fn line_col(&self, source: SourceId, offset: u32) -> LineCol
```

Resolves a byte offset to a one-based line and character column.

LF, CR, and CRLF each end one line. The lookup is `O(log L + C)`, where `L` is the number of lines and `C`
is the number of Unicode scalar values from the line start to `offset`.

#### Panics

Panics if the source ID is invalid, `offset` is outside the source, or it
is not on a UTF-8 boundary.

### `SourceMap::line_text`

**method** · `pub` · in `impl SourceMap` · [lines 299–311](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-span/src/lib.rs#L299-L311)

```rust
pub fn line_text(&self, source: SourceId, offset: u32) -> &str
```

Returns the complete line containing `offset`, without its LF, CR, or
CRLF terminator.

#### Panics

Panics if the source ID is invalid or `offset` is outside the source.
