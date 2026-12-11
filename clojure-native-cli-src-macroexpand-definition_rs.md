# `src/compiler/clojure-native-cli/src/macroexpand/definition.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-native-cli/src/macroexpand](clojure-native-cli-src-macroexpand) · **Source:** [definition.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs) · **Language:** Rust · **Lines:** 159 · **Functions:** 11 (11 documented)

## Overview

Syntax of `defmacro` and of the top-level forms the expander recognizes.

These helpers only inspect forms; evaluation lives in the parent module.

## At a glance

- **Defines:** 11 fn, 1 struct, 1 type
- **Used by:** [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) (6)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (33), [lib.rs](clojure-value-src-lib_rs) (9), [lib.rs](clojure-span-src-lib_rs) (8), [lib.rs](clojure-diagnostics-src-lib_rs) (3)
- **Exercised by tests in:** [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) (1)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L10) | type | `MacroMethod` | One `defmacro` arity: its parameter vector and body forms. |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L13) | struct | `MacroDefinition` | A parsed `defmacro`: its simple name, visibility and arities. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L28) | fn | `parse_defmacro` | Splits `(defmacro name doc? |
| [60](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L60) | fn | `marked_private` | Whether a name carries `^:private` or `^{:private true}` metadata. |
| [68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L68) | fn | `declares_private` | Whether a metadata form is `:private` or a map with `:private true`. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L80) | fn | `macro_methods` | Returns each arity of a single- or multi-arity macro body. |
| [95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L95) | fn | `macro_arity` | Builds `([&form &env params...] body...)` for one macro arity. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L106) | fn | `declared_namespace` | The namespace named by a top-level `(ns name ...)` form. |
| [120](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L120) | fn | `head_is` | Whether `form` is a list headed by one of `names`, optionally `clojure.core/`-qualified. |
| [132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L132) | fn | `head_is_quote` | Whether a list is a `quote` form. |
| [140](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L140) | fn | `definition_name` | The defined name of a `def`/`defn` form, for diagnostics. |
| [151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L151) | fn | `is_vector` | Whether `form` is a vector. |
| [156](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L156) | fn | `symbol` | Unqualified symbol at the span of `at`. |

## Items

### `MacroMethod`

**type** · `pub(in ::macroexpand)` · [lines 10–10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L10)

```rust
pub(super) type MacroMethod<'f> = (&'f SForm, &'f [SForm]);
```

One `defmacro` arity: its parameter vector and body forms.

**Used by** (2): `MacroDefinition` in [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L19)), `macro_methods` in [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) ([L80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L80))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `MacroDefinition`

**struct** · `pub(in ::macroexpand)` · [lines 13–20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L13-L20)

```rust
pub(super) struct MacroDefinition<'f>
```

A parsed `defmacro`: its simple name, visibility and arities.

**Used by** (1): `parse_defmacro` in [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L28))  
**Calls** (1): [`MacroMethod`](clojure-native-cli-src-macroexpand-definition_rs)  

| Member | Description |
| --- | --- |
| `name` | The macro's simple name. |
| `private` | Whether `^:private` or `{:private true}` marks the macro. |
| `methods` | Every arity in source order. |

### `parse_defmacro`

**fn** · `pub(in ::macroexpand)` · [lines 28–57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L28-L57)

```rust
pub(super) fn parse_defmacro(form: &SForm) -> Result<MacroDefinition<'_>, Diagnostic>
```

Splits `(defmacro name doc? attr-map? `params` body...)` or its multi-arity form.

#### Errors

Returns E0133 at the offending form for a missing or qualified name and for a
body that is neither a parameter vector nor a list of arities.

**Used by** (2): `expand_namespace` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L110](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L110)), `define` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L180](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L180))  
**Calls** (13): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`MacroDefinition`](clojure-native-cli-src-macroexpand-definition_rs), [`declares_private`](clojure-native-cli-src-macroexpand-definition_rs), [`macro_methods`](clojure-native-cli-src-macroexpand-definition_rs), [`marked_private`](clojure-native-cli-src-macroexpand-definition_rs), [`len`](clojure-span-src-lib_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs)  
**Exercised by tests** (1): `defmacro_parsing_accepts_docstrings_attribute_maps_and_arities` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L79](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L79))  

### `marked_private`

**fn** · `pub(in ::macroexpand::definition)` · [lines 60–65](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L60-L65)

```rust
fn marked_private(name: &SForm) -> bool
```

Whether a name carries `^:private` or `^{:private true}` metadata.

**Used by** (1): `parse_defmacro` in [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) ([L37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L37))  
**Calls** (3): [`declares_private`](clojure-native-cli-src-macroexpand-definition_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  

### `declares_private`

**fn** · `pub(in ::macroexpand::definition)` · [lines 68–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L68-L77)

```rust
fn declares_private(meta: &SForm) -> bool
```

Whether a metadata form is `:private` or a map with `:private true`.

**Used by** (2): `parse_defmacro` in [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) ([L47](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L47)), `marked_private` in [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) ([L62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L62))  
**Calls** (4): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `macro_methods`

**fn** · `pub(in ::macroexpand::definition)` · [lines 80–92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L80-L92)

```rust
fn macro_methods(rest: &[SForm]) -> Option<Vec<MacroMethod<'_>>>
```

Returns each arity of a single- or multi-arity macro body.

**Used by** (1): `parse_defmacro` in [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L50))  
**Calls** (7): [`MacroMethod`](clojure-native-cli-src-macroexpand-definition_rs), [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `macro_arity`

**fn** · `pub(in ::macroexpand)` · [lines 95–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L95-L103)

```rust
pub(super) fn macro_arity(params: &SForm, body: Vec<SForm>, at: &SForm) -> SForm
```

Builds `([&form &env params...] body...)` for one macro arity.

**Used by** (1): `define` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L187))  
**Calls** (6): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs), [`iter`](clojure-value-src-lib_rs)  

### `declared_namespace`

**fn** · `pub(in ::macroexpand)` · [lines 106–117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L106-L117)

```rust
pub(super) fn declared_namespace(form: &SForm) -> Option<String>
```

The namespace named by a top-level `(ns name ...)` form.

**Used by** (1): `expand_user_macros` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L77))  
**Calls** (4): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs)  

### `head_is`

**fn** · `pub(in ::macroexpand)` · [lines 120–129](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L120-L129)

```rust
pub(super) fn head_is(form: &SForm, names: &[&str]) -> bool
```

Whether `form` is a list headed by one of `names`, optionally `clojure.core/`-qualified.

**Calls** (6): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs)  

### `head_is_quote`

**fn** · `pub(in ::macroexpand)` · [lines 132–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L132-L137)

```rust
pub(super) fn head_is_quote(items: &[SForm]) -> bool
```

Whether a list is a `quote` form.

**Used by** (1): `expand` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L213](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L213))  
**Calls** (5): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `definition_name`

**fn** · `pub(in ::macroexpand)` · [lines 140–148](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L140-L148)

```rust
pub(super) fn definition_name(form: &SForm) -> String
```

The defined name of a `def`/`defn` form, for diagnostics.

**Used by** (1): `run` in [macroexpand.rs](clojure-native-cli-src-macroexpand_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand.rs#L170))  
**Calls** (4): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`List`](clojure-value-src-lib_rs)  

### `is_vector`

**fn** · `pub(in ::macroexpand::definition)` · [lines 151–153](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L151-L153)

```rust
fn is_vector(form: &SForm) -> bool
```

Whether `form` is a vector.

**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs), [`strip_meta`](clojure-syntax-src-lib_rs)  

### `symbol`

**fn** · `pub(in ::macroexpand)` · [lines 156–158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/macroexpand/definition.rs#L156-L158)

```rust
pub(super) fn symbol(name: &str, at: &SForm) -> SForm
```

Unqualified symbol at the span of `at`.

**Calls** (3): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)
