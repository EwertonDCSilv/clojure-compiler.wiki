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

### `Pattern::compile`

**method** · `pub(crate)` · in `impl Pattern` · [lines 35–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L35-L42)

```rust
pub(crate) fn compile(source: &str) -> Result<Pattern, String>
```

Parses `source`.

#### Errors

Returns a Portuguese message naming an unsupported or malformed construct.

### `Pattern::find`

**method** · `pub(crate)` · in `impl Pattern` · [lines 45–59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L45-L59)

```rust
pub(crate) fn find(&self, text: &[char], from: usize) -> Option<Match>
```

The leftmost match starting at or after `from`, if any.

### `Pattern::find_all`

**method** · `pub(crate)` · in `impl Pattern` · [lines 63–75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/pattern.rs#L63-L75)

```rust
pub(crate) fn find_all(&self, text: &[char]) -> Vec<Match>
```

Every successive match, as `re-seq` and `Matcher.find` enumerate them:
after an empty match the search resumes one code point later.
