# `src/compiler/clojure-native-cli/src/macroexpand/definition.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src/macroexpand](clojure-native-cli-src-macroexpand) · **Source:** [definition.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs) · **Language:** Rust · **Lines:** 156 · **Functions:** 11 (8 documented)

## Overview

Syntax of `defmacro` and of the top-level forms the expander recognizes.

These helpers only inspect forms; evaluation lives in the parent module.

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L10) | type | `MacroMethod` | One `defmacro` arity: its parameter vector and body forms. |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L13) | struct | `MacroDefinition` | A parsed `defmacro`: its simple name, visibility and arities. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L28) | fn | `parse_defmacro` | Splits `(defmacro name doc? |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L60) | fn | `marked_private` | Whether a name carries `^:private` or `^{:private true}` metadata. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L68) | fn | `declares_private` | Whether a metadata form is `:private` or a map with `:private true`. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L80) | fn | `macro_methods` | Returns each arity of a single- or multi-arity macro body. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L95) | fn | `macro_arity` | Builds `([&form &env params...] body...)` for one macro arity. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L106) | fn | `declared_namespace` | The namespace named by a top-level `(ns name ...)` form. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L120) | fn | `head_is` | Whether `form` is a list headed by one of `names`, optionally `clojure.core/`-qualified. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L131) | fn | `head_is_quote` | *undocumented* |
| [139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L139) | fn | `definition_name` | The defined name of a `def`/`defn` form, for diagnostics. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L149) | fn | `is_vector` | *undocumented* |
| [153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L153) | fn | `symbol` | *undocumented* |

## Items

### `MacroMethod`

**type** · `pub(in ::macroexpand)` · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L10)

```rust
pub(super) type MacroMethod<'f> = (&'f SForm, &'f [SForm]);
```

One `defmacro` arity: its parameter vector and body forms.

### `MacroDefinition`

**struct** · `pub(in ::macroexpand)` · [lines 13–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L13-L20)

```rust
pub(super) struct MacroDefinition<'f>
```

A parsed `defmacro`: its simple name, visibility and arities.

| Member | Description |
| --- | --- |
| `name` | The macro's simple name. |
| `private` | Whether `^:private` or `{:private true}` marks the macro. |
| `methods` | Every arity in source order. |

### `parse_defmacro`

**fn** · `pub(in ::macroexpand)` · [lines 28–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L28-L57)

```rust
pub(super) fn parse_defmacro(form: &SForm) -> Result<MacroDefinition<'_>, Diagnostic>
```

Splits `(defmacro name doc? attr-map? `params` body...)` or its multi-arity form.

#### Errors

Returns E0133 at the offending form for a missing or qualified name and for a
body that is neither a parameter vector nor a list of arities.

### `marked_private`

**fn** · `pub(in ::macroexpand::definition)` · [lines 60–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L60-L65)

```rust
fn marked_private(name: &SForm) -> bool
```

Whether a name carries `^:private` or `^{:private true}` metadata.

### `declares_private`

**fn** · `pub(in ::macroexpand::definition)` · [lines 68–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L68-L77)

```rust
fn declares_private(meta: &SForm) -> bool
```

Whether a metadata form is `:private` or a map with `:private true`.

### `macro_methods`

**fn** · `pub(in ::macroexpand::definition)` · [lines 80–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L80-L92)

```rust
fn macro_methods(rest: &[SForm]) -> Option<Vec<MacroMethod<'_>>>
```

Returns each arity of a single- or multi-arity macro body.

### `macro_arity`

**fn** · `pub(in ::macroexpand)` · [lines 95–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L95-L103)

```rust
pub(super) fn macro_arity(params: &SForm, body: Vec<SForm>, at: &SForm) -> SForm
```

Builds `([&form &env params...] body...)` for one macro arity.

### `declared_namespace`

**fn** · `pub(in ::macroexpand)` · [lines 106–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L106-L117)

```rust
pub(super) fn declared_namespace(form: &SForm) -> Option<String>
```

The namespace named by a top-level `(ns name ...)` form.

### `head_is`

**fn** · `pub(in ::macroexpand)` · [lines 120–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L120-L129)

```rust
pub(super) fn head_is(form: &SForm, names: &[&str]) -> bool
```

Whether `form` is a list headed by one of `names`, optionally `clojure.core/`-qualified.

### `head_is_quote`

**fn** · `pub(in ::macroexpand)` · [lines 131–136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L131-L136)

```rust
pub(super) fn head_is_quote(items: &[SForm]) -> bool
```

*undocumented.*

### `definition_name`

**fn** · `pub(in ::macroexpand)` · [lines 139–147](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L139-L147)

```rust
pub(super) fn definition_name(form: &SForm) -> String
```

The defined name of a `def`/`defn` form, for diagnostics.

### `is_vector`

**fn** · `pub(in ::macroexpand::definition)` · [lines 149–151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L149-L151)

```rust
fn is_vector(form: &SForm) -> bool
```

*undocumented.*

### `symbol`

**fn** · `pub(in ::macroexpand)` · [lines 153–155](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L153-L155)

```rust
pub(super) fn symbol(name: &str, at: &SForm) -> SForm
```

*undocumented.*
