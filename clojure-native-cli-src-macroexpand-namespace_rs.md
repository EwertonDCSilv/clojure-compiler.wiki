# `src/compiler/clojure-native-cli/src/macroexpand/namespace.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src/macroexpand](clojure-native-cli-src-macroexpand) · **Source:** [namespace.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs) · **Language:** Rust · **Lines:** 117 · **Functions:** 8 (8 documented)

## Overview

The macros, build-time helpers and interpreter of one namespace.

Each namespace that defines macros owns one bootstrap `Interp`; its macros
are interpreted closures that must run in that interpreter, so they keep
seeing the namespace's own helpers when another namespace calls them.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L13) | struct | `NamespaceMacros` | The interpreter state and macro table of one namespace. |
| [29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L29) | method | `NamespaceMacros::new` | Creates the interpreter with its bootstrap core, drawing generated names from the build's shared `gensym` counter. |
| [43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L43) | method | `NamespaceMacros::install` | Evaluates a macro's `fn` form and registers it under `name`. |
| [58](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L58) | method | `NamespaceMacros::has` | Whether `name` is a macro of this namespace. |
| [63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L63) | method | `NamespaceMacros::is_private` | Whether the macro `name` is private to this namespace. |
| [73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L73) | method | `NamespaceMacros::invoke` | Calls the macro `name` with `&form`, `&env` and argument values while `*ns*` names `caller`, the namespace being compiled, as on the JVM. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L92) | method | `NamespaceMacros::enter_namespace` | Evaluates the group's `ns` form, so build-time definitions resolve its `:require … :as` aliases (`str/replace`, #429). |
| [101](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L101) | method | `NamespaceMacros::remember` | Evaluates a top-level definition so later macro bodies can call it. |
| [108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L108) | method | `NamespaceMacros::skipped_note` | Names of definitions that could not be evaluated, if any. |

## Items

### `NamespaceMacros`

**struct** · `pub(in ::macroexpand)` · [lines 13–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L13-L20)

```rust
pub(super) struct NamespaceMacros
```

The interpreter state and macro table of one namespace.

| Member | Description |
| --- | --- |
| `interp` | — |
| `macros` | — |
| `private` | — |
| `skipped` | Definitions the interpreter could not evaluate, each with its reason, reported on failures. |

### `NamespaceMacros::new`

**method** · `pub(in ::macroexpand)` · in `impl NamespaceMacros` · [lines 29–36](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L29-L36)

```rust
pub(super) fn new(gensym: &GensymCounter) -> Result<Self, String>
```

Creates the interpreter with its bootstrap core, drawing generated names
from the build's shared `gensym` counter.

#### Errors

Returns the core's evaluation failure message.

### `NamespaceMacros::install`

**method** · `pub(in ::macroexpand)` · in `impl NamespaceMacros` · [lines 43–55](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L43-L55)

```rust
pub(super) fn install(
    &mut self,
    name: &str,
    private: bool,
    function: &SForm,
) -> Result<(), String>
```

Evaluates a macro's `fn` form and registers it under `name`.

#### Errors

Returns the interpreter's message when the function cannot be built.

### `NamespaceMacros::has`

**method** · `pub(in ::macroexpand)` · in `impl NamespaceMacros` · [lines 58–60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L58-L60)

```rust
pub(super) fn has(&self, name: &str) -> bool
```

Whether `name` is a macro of this namespace.

### `NamespaceMacros::is_private`

**method** · `pub(in ::macroexpand)` · in `impl NamespaceMacros` · [lines 63–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L63-L65)

```rust
pub(super) fn is_private(&self, name: &str) -> bool
```

Whether the macro `name` is private to this namespace.

### `NamespaceMacros::invoke`

**method** · `pub(in ::macroexpand)` · in `impl NamespaceMacros` · [lines 73–88](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L73-L88)

```rust
pub(super) fn invoke(
    &mut self,
    name: &str,
    caller: &str,
    args: Vec<Value>,
) -> Result<Value, String>
```

Calls the macro `name` with `&form`, `&env` and argument values while
`*ns*` names `caller`, the namespace being compiled, as on the JVM.

#### Errors

Returns the interpreter's message for a missing macro or a failing call.

### `NamespaceMacros::enter_namespace`

**method** · `pub(in ::macroexpand)` · in `impl NamespaceMacros` · [lines 92–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L92-L95)

```rust
pub(super) fn enter_namespace(&mut self, form: &SForm)
```

Evaluates the group's `ns` form, so build-time definitions resolve its
`:require … :as` aliases (`str/replace`, #429).

### `NamespaceMacros::remember`

**method** · `pub(in ::macroexpand)` · in `impl NamespaceMacros` · [lines 101–105](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L101-L105)

```rust
pub(super) fn remember(&mut self, form: &SForm, name: String)
```

Evaluates a top-level definition so later macro bodies can call it.

A definition the interpreter rejects is recorded with the reason
instead of failing the build; the compiled program still receives it.

### `NamespaceMacros::skipped_note`

**method** · `pub(in ::macroexpand)` · in `impl NamespaceMacros` · [lines 108–115](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/namespace.rs#L108-L115)

```rust
pub(super) fn skipped_note(&self) -> Option<String>
```

Names of definitions that could not be evaluated, if any.
