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

## At a glance

- **Defines:** 2 const, 24 fn, 1 type
- **Used by:** [primitives.rs](clojure-interp-src-primitives_rs) (2), [gensym.rs](clojure-interp-src-gensym_rs) (1), [host.rs](clojure-interp-src-host_rs) (1), [lib.rs](clojure-interp-src-lib_rs) (1), [to_form.rs](clojure-interp-src-to_form_rs) (1)
- **Depends on:** [lib.rs](clojure-value-src-lib_rs) (39), [lib.rs](clojure-span-src-lib_rs) (8), [pattern.rs](clojure-interp-src-pattern_rs) (5), [lib.rs](clojure-interp-src-lib_rs) (4)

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

**Used by** (1): `load_bootstrap` in [strings.rs](clojure-interp-src-strings_rs) ([L60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L60))  

### `Native`

**type** · `pub(in ::strings)` · [lines 25–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L25)

```rust
type Native = fn(&[Value]) -> Result<Value, String>;
```

*undocumented.*

**Used by** (7): `install` in [host.rs](clojure-interp-src-host_rs) ([L26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/host.rs#L26)), `invoke` in [lib.rs](clojure-interp-src-lib_rs) ([L557](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L557)), `install_fn` in [primitives.rs](clojure-interp-src-primitives_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L46)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L186](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L186)), `QUALIFIED` in [strings.rs](clojure-interp-src-strings_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L28)), `install` in [strings.rs](clojure-interp-src-strings_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L44)), `value_to_form` in [to_form.rs](clojure-interp-src-to_form_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/to_form.rs#L42))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `QUALIFIED`

**const** · `pub(in ::strings)` · [lines 28–39](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L28-L39)

```rust
const QUALIFIED: [(&str, Native); 10]
```

The natives installed under qualified names.

**Used by** (1): `install` in [strings.rs](clojure-interp-src-strings_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L43))  
**Calls** (1): [`Native`](clojure-interp-src-strings_rs)  

### `install`

**fn** · `pub(crate)` · [lines 42–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L42-L51)

```rust
pub(crate) fn install(it: &mut Interp)
```

Installs the `clojure.string` natives and the internal helpers of `replace`.

**Calls** (6): [`Interp`](clojure-interp-src-lib_rs), [`Native`](clojure-interp-src-strings_rs), [`QUALIFIED`](clojure-interp-src-strings_rs), [`NativeFn`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `load_bootstrap`

**fn** · `pub(crate)` · [lines 58–64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L58-L64)

```rust
pub(crate) fn load_bootstrap(it: &mut Interp) -> Result<(), String>
```

Evaluates `STRINGS_CLJ` and stores it as `clojure.string/replace`.

#### Errors

Returns the evaluation message of the embedded source.

**Used by** (1): `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L46))  
**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`STRINGS_CLJ`](clojure-interp-src-strings_rs)  

### `str_of`

**fn** · `pub(in ::strings)` · [lines 67–73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L67-L73)

```rust
fn str_of(value: &Value) -> String
```

`str` conversion: nil is empty, a regex is its source.

**Used by** (4): `lower_case` in [strings.rs](clojure-interp-src-strings_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L92)), `upper_case` in [strings.rs](clojure-interp-src-strings_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L97)), `join` in [strings.rs](clojure-interp-src-strings_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L136)), `regex_expand` in [strings.rs](clojure-interp-src-strings_rs) ([L275](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L275))  
**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`print_str`](clojure-value-src-lib_rs)  

### `arity`

**fn** · `pub(in ::strings)` · [lines 75–78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L75-L78)

```rust
fn arity<'a, const N: usize>(name: &str, args: &'a [Value]) -> Result<&'a [Value; N], String>
```

*undocumented.*

**Calls** (2): [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `string`

**fn** · `pub(in ::strings)` · [lines 80–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L80-L88)

```rust
fn string<'a>(name: &str, value: &'a Value) -> Result<&'a str, String>
```

*undocumented.*

**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `lower_case`

**fn** · `pub(in ::strings)` · [lines 90–93](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L90-L93)

```rust
fn lower_case(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Calls** (3): [`str_of`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `upper_case`

**fn** · `pub(in ::strings)` · [lines 95–98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L95-L98)

```rust
fn upper_case(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Calls** (3): [`str_of`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `trim`

**fn** · `pub(in ::strings)` · [lines 101–104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L101-L104)

```rust
fn trim(args: &[Value]) -> Result<Value, String>
```

`trim` removes Unicode whitespace at both ends, as `clojure.string/trim`.

**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `blank`

**fn** · `pub(in ::strings)` · [lines 106–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L106-L113)

```rust
fn blank(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `affix`

**fn** · `pub(in ::strings)` · [lines 115–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L115-L118)

```rust
fn affix(name: &str, args: &[Value], test: fn(&str, &str) -> bool) -> Result<Value, String>
```

*undocumented.*

**Used by** (3): `starts_with` in [strings.rs](clojure-interp-src-strings_rs) ([L121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L121)), `ends_with` in [strings.rs](clojure-interp-src-strings_rs) ([L125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L125)), `includes` in [strings.rs](clojure-interp-src-strings_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L129))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `starts_with`

**fn** · `pub(in ::strings)` · [lines 120–122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L120-L122)

```rust
fn starts_with(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Calls** (2): [`affix`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs)  

### `ends_with`

**fn** · `pub(in ::strings)` · [lines 124–126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L124-L126)

```rust
fn ends_with(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Calls** (2): [`affix`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs)  

### `includes`

**fn** · `pub(in ::strings)` · [lines 128–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L128-L130)

```rust
fn includes(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Calls** (2): [`affix`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs)  

### `join`

**fn** · `pub(in ::strings)` · [lines 133–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L133-L148)

```rust
fn join(args: &[Value]) -> Result<Value, String>
```

`(join coll)` and `(join separator coll)`; each element is `str`-converted.

**Calls** (8): [`seq_items`](clojure-interp-src-lib_rs), [`str_of`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `compiled`

**fn** · `pub(in ::strings)` · [lines 150–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L150-L158)

```rust
fn compiled(name: &str, value: &Value) -> Result<Pattern, String>
```

*undocumented.*

**Used by** (2): `split` in [strings.rs](clojure-interp-src-strings_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L179)), `regex_segments` in [strings.rs](clojure-interp-src-strings_rs) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L233))  
**Calls** (3): [`Pattern`](clojure-interp-src-pattern_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `slice`

**fn** · `pub(in ::strings)` · [lines 160–162](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L160-L162)

```rust
fn slice(text: &[char], start: usize, end: usize) -> Value
```

*undocumented.*

**Used by** (3): `split_pieces` in [strings.rs](clojure-interp-src-strings_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L197)), `regex_segments` in [strings.rs](clojure-interp-src-strings_rs) ([L241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L241)), `groups_value` in [strings.rs](clojure-interp-src-strings_rs) ([L252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L252))  
**Calls** (3): [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `split`

**fn** · `pub(in ::strings)` · [lines 167–181](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L167-L181)

```rust
fn split(args: &[Value]) -> Result<Value, String>
```

`(split s re)` and `(split s re limit)` with `java.util.regex.Pattern.split`
semantics: no leading empty piece for a zero-width match at the start, at
most `limit` pieces when positive, trailing empties removed when zero.

**Calls** (4): [`compiled`](clojure-interp-src-strings_rs), [`split_pieces`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `split_pieces`

**fn** · `pub(in ::strings)` · [lines 183–210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L183-L210)

```rust
fn split_pieces(pattern: &Pattern, text: &[char], limit: i64) -> Vec<Value>
```

*undocumented.*

**Used by** (1): `split` in [strings.rs](clojure-interp-src-strings_rs) ([L179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L179))  
**Calls** (5): [`Pattern`](clojure-interp-src-pattern_rs), [`find_all`](clojure-interp-src-pattern_rs), [`slice`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `replace_all`

**fn** · `pub(in ::strings)` · [lines 214–222](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L214-L222)

```rust
fn replace_all(args: &[Value]) -> Result<Value, String>
```

Literal replacement of every occurrence (`String.replace` of a
`CharSequence` or `char` pattern).

**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `is_regex`

**fn** · `pub(in ::strings)` · [lines 224–226](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L224-L226)

```rust
fn is_regex(args: &[Value]) -> Result<Value, String>
```

*undocumented.*

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `regex_segments`

**fn** · `pub(in ::strings)` · [lines 231–247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L231-L247)

```rust
fn regex_segments(args: &[Value]) -> Result<Value, String>
```

`(__regex-segments re s)`: the text between matches as strings, and each
match as a vector of the whole match and its groups (nil when a group did
not participate), in order.

**Calls** (6): [`find_all`](clojure-interp-src-pattern_rs), [`compiled`](clojure-interp-src-strings_rs), [`groups_value`](clojure-interp-src-strings_rs), [`slice`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `groups_value`

**fn** · `pub(in ::strings)` · [lines 249–255](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L249-L255)

```rust
fn groups_value(text: &[char], found: &Match) -> Value
```

*undocumented.*

**Used by** (1): `regex_segments` in [strings.rs](clojure-interp-src-strings_rs) ([L242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L242))  
**Calls** (5): [`Match`](clojure-interp-src-pattern_rs), [`slice`](clojure-interp-src-strings_rs), [`map`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `regex_expand`

**fn** · `pub(in ::strings)` · [lines 260–281](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L260-L281)

```rust
fn regex_expand(args: &[Value]) -> Result<Value, String>
```

`(__regex-expand groups replacement)`: Java `appendReplacement`, where
`$n` inserts group `n` (more digits while the group exists) and `\c`
inserts `c` literally.

**Calls** (5): [`group_reference`](clojure-interp-src-strings_rs), [`str_of`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `group_reference`

**fn** · `pub(in ::strings)` · [lines 284–305](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L284-L305)

```rust
fn group_reference(
    chars: &mut std::iter::Peekable<std::str::Chars>,
    group_count: usize,
) -> Result<usize, String>
```

Reads the group number after `$`, extending it while the group exists.

**Used by** (1): `regex_expand` in [strings.rs](clojure-interp-src-strings_rs) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L274))
