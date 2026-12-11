# `src/compiler/clojure-interp/src/pattern.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-interp/src](clojure-interp-src) · **Source:** [pattern.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs) · **Language:** Rust · **Lines:** 81 · **Functions:** 3 (3 documented)

## Overview

Build-time regex matching for the bootstrap interpreter (#429).

The native runtime owns the full ADR-0022 engine (`clojure-codegen/runtime/
99_regex_*.c`), which the compiler cannot call. Macro helpers evaluated
during the build (for example `ring.util.codec`'s `string-replace-bug?`)
still need `clojure.string/replace` and `split` with a regex. This module
parses a documented subset of the dialect (`parse`) and matches it by
backtracking (`matcher`); constructs outside the subset are errors.

Positions are code-point offsets into the subject, as the matcher works on
code points; callers slice the subject's `char`s with them.

## At a glance

- **Defines:** 3 method, 1 struct, 1 type
- **Used by:** [strings.rs](clojure-interp-src-strings_rs) (7), [primitives.rs](clojure-interp-src-primitives_rs) (2), [destructure.rs](clojure-interp-src-destructure_rs) (1)
- **Depends on:** [matcher.rs](clojure-interp-src-pattern-matcher_rs) (4), [lib.rs](clojure-span-src-lib_rs) (3), [parse.rs](clojure-interp-src-pattern-parse_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L20) | struct | `Pattern` | A compiled build-time pattern. |
| [27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L27) | type | `Match` | One match: the whole span and each group's span, `None` when it did not participate. |
| [35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L35) | method | `Pattern::compile` | Parses `source`. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L45) | method | `Pattern::find` | The leftmost match starting at or after `from`, if any. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L63) | method | `Pattern::find_all` | Every successive match, as `re-seq` and `Matcher.find` enumerate them: after an empty match the search resumes one code point later. |

## Items

### `Pattern`

**struct** · `pub(crate)` · [lines 20–23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L20-L23)

```rust
pub(crate) struct Pattern
```

A compiled build-time pattern.

**Used by** (5): `(top level)` in [pattern.rs](clojure-interp-src-pattern_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L29)), `compile` in [pattern.rs](clojure-interp-src-pattern_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L35)), `(top level)` in [strings.rs](clojure-interp-src-strings_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L17)), `compiled` in [strings.rs](clojure-interp-src-strings_rs) ([L150](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L150)), `split_pieces` in [strings.rs](clojure-interp-src-strings_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L183))  
**Calls** (1): [`Node`](clojure-interp-src-pattern-parse_rs)  

| Member | Description |
| --- | --- |
| `root` | — |
| `groups` | — |

### `Match`

**type** · `pub(crate)` · [lines 27–27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L27)

```rust
pub(crate) type Match = Captures;
```

One match: the whole span and each group's span, `None` when it did not
participate.

**Used by** (4): `find` in [pattern.rs](clojure-interp-src-pattern_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L45)), `find_all` in [pattern.rs](clojure-interp-src-pattern_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L63)), `(top level)` in [strings.rs](clojure-interp-src-strings_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L17)), `groups_value` in [strings.rs](clojure-interp-src-strings_rs) ([L249](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L249))  
**Calls** (1): [`Captures`](clojure-interp-src-pattern-matcher_rs)  

### `Pattern::compile`

**method** · `pub(crate)` · in `impl Pattern` · [lines 35–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L35-L42)

```rust
pub(crate) fn compile(source: &str) -> Result<Pattern, String>
```

Parses `source`.

#### Errors

Returns a Portuguese message naming an unsupported or malformed construct.

**Calls** (2): [`Pattern`](clojure-interp-src-pattern_rs), [`Parser`](clojure-interp-src-pattern-parse_rs)  

### `Pattern::find`

**method** · `pub(crate)` · in `impl Pattern` · [lines 45–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L45-L59)

```rust
pub(crate) fn find(&self, text: &[char], from: usize) -> Option<Match>
```

The leftmost match starting at or after `from`, if any.

**Used by** (4): `default_for` in [destructure.rs](clojure-interp-src-destructure_rs) ([L387](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L387)), `find_all` in [pattern.rs](clojure-interp-src-pattern_rs) ([L67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L67)), `get` in [primitives.rs](clojure-interp-src-primitives_rs) ([L625](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L625)), `assoc_into` in [primitives.rs](clojure-interp-src-primitives_rs) ([L686](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/primitives.rs#L686))  
**Calls** (6): [`Match`](clojure-interp-src-pattern_rs), [`Captures`](clojure-interp-src-pattern-matcher_rs), [`Matcher`](clojure-interp-src-pattern-matcher_rs), [`node`](clojure-interp-src-pattern-matcher_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs)  

### `Pattern::find_all`

**method** · `pub(crate)` · in `impl Pattern` · [lines 63–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L63-L75)

```rust
pub(crate) fn find_all(&self, text: &[char]) -> Vec<Match>
```

Every successive match, as `re-seq` and `Matcher.find` enumerate them:
after an empty match the search resumes one code point later.

**Used by** (2): `split_pieces` in [strings.rs](clojure-interp-src-strings_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L187)), `regex_segments` in [strings.rs](clojure-interp-src-strings_rs) ([L237](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/strings.rs#L237))  
**Calls** (3): [`Match`](clojure-interp-src-pattern_rs), [`find`](clojure-interp-src-pattern_rs), [`len`](clojure-span-src-lib_rs)
