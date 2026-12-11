# `src/compiler/clojure-syntax/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-syntax/src](clojure-syntax-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs) · **Language:** Rust · **Lines:** 276 · **Functions:** 12 (10 documented)

## Overview

Source-level Clojure forms produced by the reader.

`Form` is deliberately structural: lists are not calls and symbols are not
resolved until `clojure-analyzer` consumes them. Every node is wrapped in
`SForm` so reader byte ranges survive macro expansion and diagnostics.
Symbols and keywords use owned strings in this bootstrap representation;
this is separate from the tagged native runtime ABI.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L16) | type | `SForm` | A source-level form paired with its UTF-8 byte range. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L20) | struct | `Name` | Symbol or keyword name, optionally qualified as `namespace/name`. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L37) | method | `Name::simple` | Creates an unqualified name. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L48) | method | `Name::qualified` | Creates a namespace-qualified name. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L57) | trait impl method | `Name::fmt` | *trait implementation; see the trait's documentation* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L66) | trait impl method | `Name::fmt` | *trait implementation; see the trait's documentation* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L76) | enum | `Form` | Structural source form. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L117) | method | `Form::sym` | Creates an unqualified symbol form. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L122) | method | `Form::kw` | Creates an unqualified keyword form. |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L127) | method | `Form::kind` | Returns a stable human-readable category for diagnostics. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L149) | method | `Form::strip_meta` | Recursively removes outer metadata wrappers. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L159) | trait impl method | `Form::fmt` | *trait implementation; see the trait's documentation* |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L189) | trait impl method | `Form::fmt` | *trait implementation; see the trait's documentation* |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L198) | fn | `write_meta` | Writes `form` with its metadata as Clojure's `print-meta` does under `*print-meta*`: nothing for an empty map, `^tag` for a map whose only key is `:tag`, and `… |
| [212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L212) | fn | `is_simple_keyword` | Whether `form` is the unqualified keyword `:name`. |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L216) | fn | `write_seq` | *undocumented* |
| [232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L232) | fn | `write_float` | Writes a float so that the reader reads the same value back. |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L242) | fn | `char_name` | *undocumented* |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L256) | fn | `escape_str` | Escapes the characters Clojure's string printer escapes (`char-escape-string`); other control characters print as themselves, as on the JVM. |

## Items

### `SForm`

**type** · `pub` · [lines 16–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L16)

```rust
pub type SForm = Spanned<Form>;
```

A source-level form paired with its UTF-8 byte range.

### `Name`

**struct** · `pub` · [lines 20–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L20-L25)

```rust
pub struct Name
```

Symbol or keyword name, optionally qualified as `namespace/name`.

| Member | Description |
| --- | --- |
| `ns` | Namespace before the slash, or `None` for an unqualified name. |
| `name` | Unqualified name component. |

### `Name::simple`

**method** · `pub` · in `impl Name` · [lines 37–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L37-L42)

```rust
pub fn simple(name: impl Into<String>) -> Self
```

Creates an unqualified name.

#### Examples

```rust
use clojure_syntax::Name;

assert_eq!(Name::simple("map").to_string(), "map");
```

### `Name::qualified`

**method** · `pub` · in `impl Name` · [lines 48–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L48-L53)

```rust
pub fn qualified(ns: impl Into<String>, name: impl Into<String>) -> Self
```

Creates a namespace-qualified name.

The constructor does not validate slash placement; the reader owns token
syntax validation.

### `Name::fmt`

**trait impl method** · `private` · in `impl Display for Name` · [lines 57–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L57-L62)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `Name::fmt`

**trait impl method** · `private` · in `impl Debug for Name` · [lines 66–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L66-L68)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `Form`

**enum** · `pub` · [lines 76–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L76-L113)

```rust
pub enum Form
```

Structural source form.

A `Form::List` is only data at this layer. Operator position, special forms,
lexical bindings, and calls are assigned meaning by `clojure-analyzer`.

| Member | Description |
| --- | --- |
| `Nil` | The `nil` literal. |
| `Bool` | A boolean literal. |
| `Int` | A signed 64-bit integer literal. |
| `Float` | An IEEE-754 double-precision literal. |
| `Char` | A Unicode scalar-value character literal. |
| `Str` | An owned UTF-8 string literal after escape decoding. |
| `Regex` | Opaque regex token interior, retaining backslashes and escaped quotes. |
| `Symbol` | A symbol that may be namespace-qualified. |
| `Keyword` | A keyword that may be namespace-qualified. |
| `List` | Parenthesized forms in source order. |
| `Vector` | Bracketed forms in source order. |
| `Map` | Key/value pairs preserving reader order. |
| `Set` | Set elements preserving reader order at this stage. |
| `Meta` | Reader metadata (`^meta form`) attached to another form. |

### `Form::sym`

**method** · `pub` · in `impl Form` · [lines 117–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L117-L119)

```rust
pub fn sym(name: &str) -> Form
```

Creates an unqualified symbol form.

### `Form::kw`

**method** · `pub` · in `impl Form` · [lines 122–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L122-L124)

```rust
pub fn kw(name: &str) -> Form
```

Creates an unqualified keyword form.

### `Form::kind`

**method** · `pub` · in `impl Form` · [lines 127–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L127-L144)

```rust
pub fn kind(&self) -> &'static str
```

Returns a stable human-readable category for diagnostics.

### `Form::strip_meta`

**method** · `pub` · in `impl Form` · [lines 149–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L149-L154)

```rust
pub fn strip_meta(&self) -> &Form
```

Recursively removes outer metadata wrappers.

Non-metadata forms are returned unchanged by reference.

### `Form::fmt`

**trait impl method** · `private` · in `impl Display for Form` · [lines 159–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L159-L185)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `Form::fmt`

**trait impl method** · `private` · in `impl Debug for Form` · [lines 189–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L189-L191)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `write_meta`

**fn** · `pub(crate)` · [lines 198–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L198-L209)

```rust
fn write_meta(f: &mut fmt::Formatter<'_>, meta: &Form, form: &Form) -> fmt::Result
```

Writes `form` with its metadata as Clojure's `print-meta` does under
`*print-meta*`: nothing for an empty map, `^tag` for a map whose only key
is `:tag`, and `^{...}` for any other map. A descriptor that is not a map
(only built outside the reader) keeps its own text.

### `is_simple_keyword`

**fn** · `pub(crate)` · [lines 212–214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L212-L214)

```rust
fn is_simple_keyword(form: &Form, name: &str) -> bool
```

Whether `form` is the unqualified keyword `:name`.

### `write_seq`

**fn** · `pub(crate)` · [lines 216–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L216-L225)

```rust
fn write_seq(f: &mut fmt::Formatter<'_>, open: &str, items: &[SForm], close: &str) -> fmt::Result
```

*undocumented.*

### `write_float`

**fn** · `pub(crate)` · [lines 232–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L232-L240)

```rust
fn write_float(f: &mut fmt::Formatter<'_>, x: f64) -> fmt::Result
```

Writes a float so that the reader reads the same value back.

Non-finite values use Clojure's symbolic `##Inf`, `##-Inf`, and `##NaN`;
finite values use the `Double.toString` text, which always keeps a fraction
digit, so dumps do not change the form category and match the JVM.

### `char_name`

**fn** · `pub(crate)` · [lines 242–252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L242-L252)

```rust
fn char_name(c: char) -> String
```

*undocumented.*

### `escape_str`

**fn** · `pub(crate)` · [lines 256–271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L256-L271)

```rust
fn escape_str(s: &str) -> String
```

Escapes the characters Clojure's string printer escapes (`char-escape-string`);
other control characters print as themselves, as on the JVM.
