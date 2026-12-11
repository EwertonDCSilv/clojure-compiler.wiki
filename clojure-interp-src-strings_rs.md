# `src/compiler/clojure-interp/src/strings.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [strings.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs) · **Language:** Rust · **Lines:** 306 · **Functions:** 24 (10 documented)

## Overview

Build-time `clojure.string` for macro helpers (#429).

Functions are stored under their qualified names (`clojure.string/join`),
which `crate::Interp` resolves through the current namespace's aliases, so
they never shadow `clojure.core` names such as `replace` or `reverse`.
Most are Rust natives. `replace` may call an interpreted function per match,
which a native cannot do, so it is written in `STRINGS_CLJ` over the
internal natives `__regex?`, `__regex-segments`, `__regex-expand` and
`__string-replace-all`.

Regex arguments are matched by the build-time subset of `crate::pattern`.
Semantics follow Clojure/JVM 1.12.5: `str` conversion of the subject, Java
`appendReplacement` for `$n` and `\` in replacement strings and
`Pattern.split` for `split`. Case mapping is Unicode's default mapping, as
Java's `toLowerCase`/`toUpperCase` in the root locale.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L23) | const | `STRINGS_CLJ` | Bootstrap source of `clojure.string/replace`. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L25) | type | `Native` | *undocumented* |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L28) | const | `QUALIFIED` | The natives installed under qualified names. |
| [42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L42) | fn | `install` | Installs the `clojure.string` natives and the internal helpers of `replace`. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L58) | fn | `load_bootstrap` | Evaluates `STRINGS_CLJ` and stores it as `clojure.string/replace`. |
| [67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L67) | fn | `str_of` | `str` conversion: nil is empty, a regex is its source. |
| [75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L75) | fn | `arity` | *undocumented* |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L80) | fn | `string` | *undocumented* |
| [90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L90) | fn | `lower_case` | *undocumented* |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L95) | fn | `upper_case` | *undocumented* |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L101) | fn | `trim` | `trim` removes Unicode whitespace at both ends, as `clojure.string/trim`. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L106) | fn | `blank` | *undocumented* |
| [115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L115) | fn | `affix` | *undocumented* |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L120) | fn | `starts_with` | *undocumented* |
| [124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L124) | fn | `ends_with` | *undocumented* |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L128) | fn | `includes` | *undocumented* |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L133) | fn | `join` | `(join coll)` and `(join separator coll)`; each element is `str`-converted. |
| [150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L150) | fn | `compiled` | *undocumented* |
| [160](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L160) | fn | `slice` | *undocumented* |
| [167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L167) | fn | `split` | `(split s re)` and `(split s re limit)` with `java.util.regex.Pattern.split` semantics: no leading empty piece for a zero-width match at the start, at most `li… |
| [183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L183) | fn | `split_pieces` | *undocumented* |
| [214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L214) | fn | `replace_all` | Literal replacement of every occurrence (`String.replace` of a `CharSequence` or `char` pattern). |
| [224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L224) | fn | `is_regex` | *undocumented* |
| [231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L231) | fn | `regex_segments` | `(__regex-segments re s)`: the text between matches as strings, and each match as a vector of the whole match and its groups (nil when a group did not particip… |
| [249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L249) | fn | `groups_value` | *undocumented* |
| [260](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L260) | fn | `regex_expand` | `(__regex-expand groups replacement)`: Java `appendReplacement`, where `$n` inserts group `n` (more digits while the group exists) and `\c` inserts `c` literal… |
| [284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L284) | fn | `group_reference` | Reads the group number after `$`, extending it while the group exists. |

## Items

### `STRINGS_CLJ`

**const** · `pub` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L23)

```rust
pub const STRINGS_CLJ: &str
```

Bootstrap source of `clojure.string/replace`.

### `Native`

**type** · `pub(in ::strings)` · [lines 25–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L25)

```rust
type Native = fn(&[Value]) -> Result<Value, String>;
```

*undocumented.*

### `QUALIFIED`

**const** · `pub(in ::strings)` · [lines 28–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L28-L39)

```rust
const QUALIFIED: [(&str, Native); 10]
```

The natives installed under qualified names.

### `install`

**fn** · `pub(crate)` · [lines 42–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L42-L51)

```rust
pub(crate) fn install(it: &mut Interp)
```

Installs the `clojure.string` natives and the internal helpers of `replace`.

### `load_bootstrap`

**fn** · `pub(crate)` · [lines 58–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L58-L64)

```rust
pub(crate) fn load_bootstrap(it: &mut Interp) -> Result<(), String>
```

Evaluates `STRINGS_CLJ` and stores it as `clojure.string/replace`.

#### Errors

Returns the evaluation message of the embedded source.

### `str_of`

**fn** · `pub(in ::strings)` · [lines 67–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L67-L73)

```rust
fn str_of(value: &Value) -> String
```

`str` conversion: nil is empty, a regex is its source.

### `arity`

**fn** · `pub(in ::strings)` · [lines 75–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L75-L78)

```rust
fn arity<'a, const N: usize>(name: &str, args: &'a [Value]) -> Result<&'a [Value; N], String>
```

*undocumented.*

### `string`

**fn** · `pub(in ::strings)` · [lines 80–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L80-L88)

```rust
fn string<'a>(name: &str, value: &'a Value) -> Result<&'a str, String>
```

*undocumented.*

### `lower_case`

**fn** · `pub(in ::strings)` · [lines 90–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L90-L93)

```rust
fn lower_case(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `upper_case`

**fn** · `pub(in ::strings)` · [lines 95–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L95-L98)

```rust
fn upper_case(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `trim`

**fn** · `pub(in ::strings)` · [lines 101–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L101-L104)

```rust
fn trim(args: &[Value]) -> Result<Value, String>
```

`trim` removes Unicode whitespace at both ends, as `clojure.string/trim`.

### `blank`

**fn** · `pub(in ::strings)` · [lines 106–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L106-L113)

```rust
fn blank(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `affix`

**fn** · `pub(in ::strings)` · [lines 115–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L115-L118)

```rust
fn affix(name: &str, args: &[Value], test: fn(&str, &str) -> bool) -> Result<Value, String>
```

*undocumented.*

### `starts_with`

**fn** · `pub(in ::strings)` · [lines 120–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L120-L122)

```rust
fn starts_with(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `ends_with`

**fn** · `pub(in ::strings)` · [lines 124–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L124-L126)

```rust
fn ends_with(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `includes`

**fn** · `pub(in ::strings)` · [lines 128–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L128-L130)

```rust
fn includes(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `join`

**fn** · `pub(in ::strings)` · [lines 133–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L133-L148)

```rust
fn join(args: &[Value]) -> Result<Value, String>
```

`(join coll)` and `(join separator coll)`; each element is `str`-converted.

### `compiled`

**fn** · `pub(in ::strings)` · [lines 150–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L150-L158)

```rust
fn compiled(name: &str, value: &Value) -> Result<Pattern, String>
```

*undocumented.*

### `slice`

**fn** · `pub(in ::strings)` · [lines 160–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L160-L162)

```rust
fn slice(text: &[char], start: usize, end: usize) -> Value
```

*undocumented.*

### `split`

**fn** · `pub(in ::strings)` · [lines 167–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L167-L181)

```rust
fn split(args: &[Value]) -> Result<Value, String>
```

`(split s re)` and `(split s re limit)` with `java.util.regex.Pattern.split`
semantics: no leading empty piece for a zero-width match at the start, at
most `limit` pieces when positive, trailing empties removed when zero.

### `split_pieces`

**fn** · `pub(in ::strings)` · [lines 183–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L183-L210)

```rust
fn split_pieces(pattern: &Pattern, text: &[char], limit: i64) -> Vec<Value>
```

*undocumented.*

### `replace_all`

**fn** · `pub(in ::strings)` · [lines 214–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L214-L222)

```rust
fn replace_all(args: &[Value]) -> Result<Value, String>
```

Literal replacement of every occurrence (`String.replace` of a
`CharSequence` or `char` pattern).

### `is_regex`

**fn** · `pub(in ::strings)` · [lines 224–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L224-L226)

```rust
fn is_regex(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

### `regex_segments`

**fn** · `pub(in ::strings)` · [lines 231–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L231-L247)

```rust
fn regex_segments(args: &[Value]) -> Result<Value, String>
```

`(__regex-segments re s)`: the text between matches as strings, and each
match as a vector of the whole match and its groups (nil when a group did
not participate), in order.

### `groups_value`

**fn** · `pub(in ::strings)` · [lines 249–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L249-L255)

```rust
fn groups_value(text: &[char], found: &Match) -> Value
```

*undocumented.*

### `regex_expand`

**fn** · `pub(in ::strings)` · [lines 260–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L260-L281)

```rust
fn regex_expand(args: &[Value]) -> Result<Value, String>
```

`(__regex-expand groups replacement)`: Java `appendReplacement`, where
`$n` inserts group `n` (more digits while the group exists) and `\c`
inserts `c` literally.

### `group_reference`

**fn** · `pub(in ::strings)` · [lines 284–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L284-L305)

```rust
fn group_reference(
    chars: &mut std::iter::Peekable<std::str::Chars>,
    group_count: usize,
) -> Result<usize, String>
```

Reads the group number after `$`, extending it while the group exists.
