# `src/compiler/clojure-interp/src/strings.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [strings.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs) · **Language:** Rust · **Lines:** 322 · **Functions:** 24 (24 documented)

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
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L23) | const | `STRINGS_CLJ` | Bootstrap source of `clojure.string/replace`. |
| [26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L26) | type | `Native` | Signature of a `clojure.string` native. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L29) | const | `QUALIFIED` | The natives installed under qualified names. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L43) | fn | `install` | Installs the `clojure.string` natives and the internal helpers of `replace`. |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L59) | fn | `load_bootstrap` | Evaluates `STRINGS_CLJ` and stores it as `clojure.string/replace`. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L68) | fn | `str_of` | `str` conversion: nil is empty, a regex is its source. |
| [77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L77) | fn | `arity` | The arguments as an array of exactly `N`, or an arity error. |
| [83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L83) | fn | `string` | The text of a string argument, or a type error. |
| [94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L94) | fn | `lower_case` | `lower-case` of the `str` conversion (Unicode default mapping). |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L100) | fn | `upper_case` | `upper-case` of the `str` conversion (Unicode default mapping). |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L106) | fn | `trim` | `trim` removes Unicode whitespace at both ends, as `clojure.string/trim`. |
| [112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L112) | fn | `blank` | `blank?`: nil, or a string of whitespace only. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L122) | fn | `affix` | Applies `test` to the two string arguments of `name`. |
| [128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L128) | fn | `starts_with` | `starts-with?`. |
| [133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L133) | fn | `ends_with` | `ends-with?`. |
| [138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L138) | fn | `includes` | `includes?`. |
| [143](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L143) | fn | `join` | `(join coll)` and `(join separator coll)`; each element is `str`-converted. |
| [161](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L161) | fn | `compiled` | Compiles a regex argument with the build-time subset. |
| [172](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L172) | fn | `slice` | The characters `start..end` as a string. |
| [179](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L179) | fn | `split` | `(split s re)` and `(split s re limit)` with `java.util.regex.Pattern.split` semantics: no leading empty piece for a zero-width match at the start, at most `li… |
| [197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L197) | fn | `split_pieces` | Pieces of `text` around the matches of `pattern`, with the `limit` rules of `Pattern.split`. |
| [228](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L228) | fn | `replace_all` | Literal replacement of every occurrence (`String.replace` of a `CharSequence` or `char` pattern). |
| [239](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L239) | fn | `is_regex` | `__regex?`: whether the single argument is a regex. |
| [246](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L246) | fn | `regex_segments` | `(__regex-segments re s)`: the text between matches as strings, and each match as a vector of the whole match and its groups (nil when a group did not particip… |
| [265](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L265) | fn | `groups_value` | A match as a vector of its group texts, nil for a group that did not participate. |
| [276](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L276) | fn | `regex_expand` | `(__regex-expand groups replacement)`: Java `appendReplacement`, where `$n` inserts group `n` (more digits while the group exists) and `\c` inserts `c` literal… |
| [300](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L300) | fn | `group_reference` | Reads the group number after `$`, extending it while the group exists. |

## Items

### `STRINGS_CLJ`

**const** · `pub` · [lines 23–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L23)

```rust
pub const STRINGS_CLJ: &str
```

Bootstrap source of `clojure.string/replace`.

**Used by** (1): `load_bootstrap` in [strings.rs](clojure-interp-src-strings_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L61))  

### `Native`

**type** · `pub(in ::strings)` · [lines 26–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L26)

```rust
type Native = fn(&[Value]) -> Result<Value, String>;
```

Signature of a `clojure.string` native.

**Used by** (7): `install` in [host.rs](clojure-interp-src-host_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/host.rs#L27)), `invoke` in [lib.rs](clojure-interp-src-lib_rs) ([L586](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/lib.rs#L586)), `install_fn` in [primitives.rs](clojure-interp-src-primitives_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L50)), `install` in [primitives.rs](clojure-interp-src-primitives_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/primitives.rs#L191)), `QUALIFIED` in [strings.rs](clojure-interp-src-strings_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L29)), `install` in [strings.rs](clojure-interp-src-strings_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L45)), `value_to_form` in [to_form.rs](clojure-interp-src-to_form_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/to_form.rs#L42))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `QUALIFIED`

**const** · `pub(in ::strings)` · [lines 29–40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L29-L40)

```rust
const QUALIFIED: [(&str, Native); 10]
```

The natives installed under qualified names.

**Used by** (1): `install` in [strings.rs](clojure-interp-src-strings_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L44))  
**Calls** (1): [`Native`](clojure-interp-src-strings_rs)  

### `install`

**fn** · `pub(crate)` · [lines 43–52](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L43-L52)

```rust
pub(crate) fn install(it: &mut Interp)
```

Installs the `clojure.string` natives and the internal helpers of `replace`.

**Calls** (6): [`Interp`](clojure-interp-src-lib_rs), [`Native`](clojure-interp-src-strings_rs), [`QUALIFIED`](clojure-interp-src-strings_rs), [`NativeFn`](clojure-value-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `load_bootstrap`

**fn** · `pub(crate)` · [lines 59–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L59-L65)

```rust
pub(crate) fn load_bootstrap(it: &mut Interp) -> Result<(), String>
```

Evaluates `STRINGS_CLJ` and stores it as `clojure.string/replace`.

#### Errors

Returns the evaluation message of the embedded source.

**Used by** (1): `with_core_and_gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/gensym.rs#L46))  
**Calls** (3): [`Interp`](clojure-interp-src-lib_rs), [`eval_source`](clojure-interp-src-lib_rs), [`STRINGS_CLJ`](clojure-interp-src-strings_rs)  

### `str_of`

**fn** · `pub(in ::strings)` · [lines 68–74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L68-L74)

```rust
fn str_of(value: &Value) -> String
```

`str` conversion: nil is empty, a regex is its source.

**Used by** (4): `lower_case` in [strings.rs](clojure-interp-src-strings_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L96)), `upper_case` in [strings.rs](clojure-interp-src-strings_rs) ([L102](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L102)), `join` in [strings.rs](clojure-interp-src-strings_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L146)), `regex_expand` in [strings.rs](clojure-interp-src-strings_rs) ([L291](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L291))  
**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`print_str`](clojure-value-src-lib_rs)  

### `arity`

**fn** · `pub(in ::strings)` · [lines 77–80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L77-L80)

```rust
fn arity<'a, const N: usize>(name: &str, args: &'a [Value]) -> Result<&'a [Value; N], String>
```

The arguments as an array of exactly `N`, or an arity error.

**Calls** (2): [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `string`

**fn** · `pub(in ::strings)` · [lines 83–91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L83-L91)

```rust
fn string<'a>(name: &str, value: &'a Value) -> Result<&'a str, String>
```

The text of a string argument, or a type error.

**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `lower_case`

**fn** · `pub(in ::strings)` · [lines 94–97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L94-L97)

```rust
fn lower_case(args: &[Value]) -> Result<Value, String>
```

`lower-case` of the `str` conversion (Unicode default mapping).

**Calls** (3): [`str_of`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `upper_case`

**fn** · `pub(in ::strings)` · [lines 100–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L100-L103)

```rust
fn upper_case(args: &[Value]) -> Result<Value, String>
```

`upper-case` of the `str` conversion (Unicode default mapping).

**Calls** (3): [`str_of`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `trim`

**fn** · `pub(in ::strings)` · [lines 106–109](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L106-L109)

```rust
fn trim(args: &[Value]) -> Result<Value, String>
```

`trim` removes Unicode whitespace at both ends, as `clojure.string/trim`.

**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `blank`

**fn** · `pub(in ::strings)` · [lines 112–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L112-L119)

```rust
fn blank(args: &[Value]) -> Result<Value, String>
```

`blank?`: nil, or a string of whitespace only.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `affix`

**fn** · `pub(in ::strings)` · [lines 122–125](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L122-L125)

```rust
fn affix(name: &str, args: &[Value], test: fn(&str, &str) -> bool) -> Result<Value, String>
```

Applies `test` to the two string arguments of `name`.

**Used by** (3): `starts_with` in [strings.rs](clojure-interp-src-strings_rs) ([L129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L129)), `ends_with` in [strings.rs](clojure-interp-src-strings_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L134)), `includes` in [strings.rs](clojure-interp-src-strings_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L139))  
**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `starts_with`

**fn** · `pub(in ::strings)` · [lines 128–130](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L128-L130)

```rust
fn starts_with(args: &[Value]) -> Result<Value, String>
```

`starts-with?`.

**Calls** (2): [`affix`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs)  

### `ends_with`

**fn** · `pub(in ::strings)` · [lines 133–135](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L133-L135)

```rust
fn ends_with(args: &[Value]) -> Result<Value, String>
```

`ends-with?`.

**Calls** (2): [`affix`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs)  

### `includes`

**fn** · `pub(in ::strings)` · [lines 138–140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L138-L140)

```rust
fn includes(args: &[Value]) -> Result<Value, String>
```

`includes?`.

**Calls** (2): [`affix`](clojure-interp-src-strings_rs), [`Value`](clojure-value-src-lib_rs)  

### `join`

**fn** · `pub(in ::strings)` · [lines 143–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L143-L158)

```rust
fn join(args: &[Value]) -> Result<Value, String>
```

`(join coll)` and `(join separator coll)`; each element is `str`-converted.

**Calls** (8): [`seq_items`](clojure-interp-src-lib_rs), [`str_of`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `compiled`

**fn** · `pub(in ::strings)` · [lines 161–169](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L161-L169)

```rust
fn compiled(name: &str, value: &Value) -> Result<Pattern, String>
```

Compiles a regex argument with the build-time subset.

**Used by** (2): `split` in [strings.rs](clojure-interp-src-strings_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L191)), `regex_segments` in [strings.rs](clojure-interp-src-strings_rs) ([L248](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L248))  
**Calls** (3): [`Pattern`](clojure-interp-src-pattern_rs), [`Value`](clojure-value-src-lib_rs), [`type_name`](clojure-value-src-lib_rs)  

### `slice`

**fn** · `pub(in ::strings)` · [lines 172–174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L172-L174)

```rust
fn slice(text: &[char], start: usize, end: usize) -> Value
```

The characters `start..end` as a string.

**Used by** (3): `split_pieces` in [strings.rs](clojure-interp-src-strings_rs) ([L211](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L211)), `regex_segments` in [strings.rs](clojure-interp-src-strings_rs) ([L256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L256)), `groups_value` in [strings.rs](clojure-interp-src-strings_rs) ([L268](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L268))  
**Calls** (3): [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `split`

**fn** · `pub(in ::strings)` · [lines 179–193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L179-L193)

```rust
fn split(args: &[Value]) -> Result<Value, String>
```

`(split s re)` and `(split s re limit)` with `java.util.regex.Pattern.split`
semantics: no leading empty piece for a zero-width match at the start, at
most `limit` pieces when positive, trailing empties removed when zero.

**Calls** (4): [`compiled`](clojure-interp-src-strings_rs), [`split_pieces`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `split_pieces`

**fn** · `pub(in ::strings)` · [lines 197–224](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L197-L224)

```rust
fn split_pieces(pattern: &Pattern, text: &[char], limit: i64) -> Vec<Value>
```

Pieces of `text` around the matches of `pattern`, with the `limit` rules of
`Pattern.split`.

**Used by** (1): `split` in [strings.rs](clojure-interp-src-strings_rs) ([L191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L191))  
**Calls** (5): [`Pattern`](clojure-interp-src-pattern_rs), [`find_all`](clojure-interp-src-pattern_rs), [`slice`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `replace_all`

**fn** · `pub(in ::strings)` · [lines 228–236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L228-L236)

```rust
fn replace_all(args: &[Value]) -> Result<Value, String>
```

Literal replacement of every occurrence (`String.replace` of a
`CharSequence` or `char` pattern).

**Calls** (2): [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `is_regex`

**fn** · `pub(in ::strings)` · [lines 239–241](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L239-L241)

```rust
fn is_regex(args: &[Value]) -> Result<Value, String>
```

`__regex?`: whether the single argument is a regex.

**Calls** (1): [`Value`](clojure-value-src-lib_rs)  

### `regex_segments`

**fn** · `pub(in ::strings)` · [lines 246–262](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L246-L262)

```rust
fn regex_segments(args: &[Value]) -> Result<Value, String>
```

`(__regex-segments re s)`: the text between matches as strings, and each
match as a vector of the whole match and its groups (nil when a group did
not participate), in order.

**Calls** (6): [`find_all`](clojure-interp-src-pattern_rs), [`compiled`](clojure-interp-src-strings_rs), [`groups_value`](clojure-interp-src-strings_rs), [`slice`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs)  

### `groups_value`

**fn** · `pub(in ::strings)` · [lines 265–271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L265-L271)

```rust
fn groups_value(text: &[char], found: &Match) -> Value
```

A match as a vector of its group texts, nil for a group that did not participate.

**Used by** (1): `regex_segments` in [strings.rs](clojure-interp-src-strings_rs) ([L257](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L257))  
**Calls** (5): [`Match`](clojure-interp-src-pattern_rs), [`slice`](clojure-interp-src-strings_rs), [`map`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `regex_expand`

**fn** · `pub(in ::strings)` · [lines 276–297](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L276-L297)

```rust
fn regex_expand(args: &[Value]) -> Result<Value, String>
```

`(__regex-expand groups replacement)`: Java `appendReplacement`, where
`$n` inserts group `n` (more digits while the group exists) and `\c`
inserts `c` literally.

**Calls** (5): [`group_reference`](clojure-interp-src-strings_rs), [`str_of`](clojure-interp-src-strings_rs), [`len`](clojure-span-src-lib_rs), [`Value`](clojure-value-src-lib_rs), [`str`](clojure-value-src-lib_rs)  

### `group_reference`

**fn** · `pub(in ::strings)` · [lines 300–321](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L300-L321)

```rust
fn group_reference(
    chars: &mut std::iter::Peekable<std::str::Chars>,
    group_count: usize,
) -> Result<usize, String>
```

Reads the group number after `$`, extending it while the group exists.

**Used by** (1): `regex_expand` in [strings.rs](clojure-interp-src-strings_rs) ([L290](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-interp/src/strings.rs#L290))
