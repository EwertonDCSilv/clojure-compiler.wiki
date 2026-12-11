# `src/compiler/clojure-native-cli/src/macroexpand/requires.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src/macroexpand](clojure-native-cli-src-macroexpand) · **Source:** [requires.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs) · **Language:** Rust · **Lines:** 114 · **Functions:** 6 (6 documented)

## Overview

Namespace references that let one namespace call another's macros.

`Refs::from_forms` reads the literal `(ns name (:require ...) (:use ...))`
declaration of a namespace group. A require spec is a bare namespace symbol
or a vector `[target & options]` with `:as`/`:as-alias` aliases and `:refer`
(a vector of names or `:all`); `(:use target)` refers every name. Prefix
lists and dynamic `require` calls are not recognized, so their macros are
reachable only through the full namespace name.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L16) | struct | `Refs` | Aliases, referred names and required namespaces of one namespace. |
| [25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L25) | method | `Refs::from_forms` | Reads the first `ns` declaration among `forms`; an absent one has no refs. |
| [54](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L54) | method | `Refs::alias` | The namespace an alias names, if `alias` is one. |
| [59](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L59) | method | `Refs::refer_targets` | Namespaces that may provide `name` unqualified, most specific first. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L68) | method | `Refs::required` | Every namespace this declaration requires or uses. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L73) | method | `Refs::add_spec` | Records one require spec; `use` specs refer every name. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L92) | method | `Refs::add_option` | Applies one `:as`, `:as-alias` or `:refer` option of a require spec. |

## Items

### `Refs`

**struct** · `pub(in ::macroexpand)` · [lines 16–21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L16-L21)

```rust
pub(super) struct Refs
```

Aliases, referred names and required namespaces of one namespace.

| Member | Description |
| --- | --- |
| `aliases` | — |
| `referred` | — |
| `refer_all` | — |
| `required` | — |

### `Refs::from_forms`

**method** · `pub(in ::macroexpand)` · in `impl Refs` · [lines 25–51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L25-L51)

```rust
pub(super) fn from_forms(forms: &[SForm]) -> Self
```

Reads the first `ns` declaration among `forms`; an absent one has no refs.

### `Refs::alias`

**method** · `pub(in ::macroexpand)` · in `impl Refs` · [lines 54–56](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L54-L56)

```rust
pub(super) fn alias(&self, alias: &str) -> Option<&str>
```

The namespace an alias names, if `alias` is one.

### `Refs::refer_targets`

**method** · `pub(in ::macroexpand)` · in `impl Refs` · [lines 59–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L59-L65)

```rust
pub(super) fn refer_targets<'r>(&'r self, name: &str) -> impl Iterator<Item = &'r str>
```

Namespaces that may provide `name` unqualified, most specific first.

### `Refs::required`

**method** · `pub(in ::macroexpand)` · in `impl Refs` · [lines 68–70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L68-L70)

```rust
pub(super) fn required(&self) -> impl Iterator<Item = &str>
```

Every namespace this declaration requires or uses.

### `Refs::add_spec`

**method** · `pub(in ::macroexpand::requires)` · in `impl Refs` · [lines 73–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L73-L89)

```rust
fn add_spec(&mut self, spec: &SForm, use_all: bool)
```

Records one require spec; `use` specs refer every name.

### `Refs::add_option`

**method** · `pub(in ::macroexpand::requires)` · in `impl Refs` · [lines 92–112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/requires.rs#L92-L112)

```rust
fn add_option(&mut self, target: &str, key: &SForm, value: &SForm)
```

Applies one `:as`, `:as-alias` or `:refer` option of a require spec.
