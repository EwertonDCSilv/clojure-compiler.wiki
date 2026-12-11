# `src/compiler/clojure-analyzer/src/core_names.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-analyzer/src](clojure-analyzer-src) · **Source:** [core_names.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs) · **Language:** Rust · **Lines:** 35 · **Functions:** 3 (3 documented)

## Overview

`clojure.core`-qualified names in the compiled pipeline.

Syntax quote qualifies every core reference (`clojure.core/+`,
`clojure.core/let`), so expanded macro output names core forms that way. The
pipeline treats `clojure.core/x` exactly like `x` wherever it recognizes a
built-in form, core macro, primitive, dynamic Var, or top-level definition
form. A qualified name never refers to a lexical local or to a same-named
definition of the current namespace; other namespaces are unaffected.

## At a glance

- **Defines:** 1 const, 3 fn
- **Used by:** [top_level.rs](clojure-analyzer-src-top_level_rs) (8), [analysis.rs](clojure-analyzer-src-analysis_rs) (3), [expand.rs](clojure-analyzer-src-expand_rs) (2), [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) (1)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (2)
- **Exercised by tests in:** [mod.rs](clojure-analyzer-tests-unit-core_names-mod_rs) (5)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L13) | const | `CORE_NS` | The namespace whose qualified names alias the built-in vocabulary. |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L16) | fn | `is_core` | Whether `ns` is the namespace qualifier of the built-in vocabulary. |
| [23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L23) | fn | `builtin_name` | The built-in name spelled by `name`, unqualified or `clojure.core`-qualified. |
| [28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L28) | fn | `names_form` | Whether `name` spells the built-in form `form`, with or without `clojure.core/`. |

## Items

### `CORE_NS`

**const** · `pub(crate)` · [lines 13–13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L13)

```rust
pub(crate) const CORE_NS: &str
```

The namespace whose qualified names alias the built-in vocabulary.

**Used by** (1): `is_core` in [core_names.rs](clojure-analyzer-src-core_names_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L17))  

### `is_core`

**fn** · `pub(crate)` · [lines 16–18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L16-L18)

```rust
pub(crate) fn is_core(ns: Option<&str>) -> bool
```

Whether `ns` is the namespace qualifier of the built-in vocabulary.

**Used by** (4): `analyze_symbol_value` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L188](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L188)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L284](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L284)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L458](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L458)), `builtin_name` in [core_names.rs](clojure-analyzer-src-core_names_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L24))  
**Calls** (1): [`CORE_NS`](clojure-analyzer-src-core_names_rs)  
**Exercised by tests** (1): `other_namespaces_and_other_names_are_not_builtins` in [mod.rs](clojure-analyzer-tests-unit-core_names-mod_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L28))  

### `builtin_name`

**fn** · `pub(crate)` · [lines 23–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L23-L25)

```rust
pub(crate) fn builtin_name(name: &Name) -> Option<&str>
```

The built-in name spelled by `name`, unqualified or `clojure.core`-qualified.

Returns `None` for names qualified by any other namespace.

**Used by** (2): `names_form` in [core_names.rs](clojure-analyzer-src-core_names_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L29)), `expand` in [expand.rs](clojure-analyzer-src-expand_rs) ([L124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L124))  
**Calls** (2): [`is_core`](clojure-analyzer-src-core_names_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `unqualified_and_core_qualified_names_spell_the_same_builtin` in [mod.rs](clojure-analyzer-tests-unit-core_names-mod_rs) ([L14](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L14)), `other_namespaces_and_other_names_are_not_builtins` in [mod.rs](clojure-analyzer-tests-unit-core_names-mod_rs) ([L25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L25))  

### `names_form`

**fn** · `pub(crate)` · [lines 28–30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L28-L30)

```rust
pub(crate) fn names_form(name: &Name, form: &str) -> bool
```

Whether `name` spells the built-in form `form`, with or without `clojure.core/`.

**Used by** (10): `expand_protocol` in [expand.rs](clojure-analyzer-src-expand_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/expand.rs#L46)), `headed` in [protocol_interfaces.rs](clojure-analyzer-src-protocol_interfaces_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/protocol_interfaces.rs#L138)), `match_defn` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L363](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L363)), `form_ns` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L409](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L409)), `match_def` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L488](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L488)), `match_defrecord` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L515](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L515)), `match_defprotocol` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L537](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L537)), `match_extend_type` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L588](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L588)), `match_defmulti` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L626](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L626)), `match_defmethod` in [top_level.rs](clojure-analyzer-src-top_level_rs) ([L653](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/top_level.rs#L653))  
**Calls** (2): [`builtin_name`](clojure-analyzer-src-core_names_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (2): `unqualified_and_core_qualified_names_spell_the_same_builtin` in [mod.rs](clojure-analyzer-tests-unit-core_names-mod_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L19)), `other_namespaces_and_other_names_are_not_builtins` in [mod.rs](clojure-analyzer-tests-unit-core_names-mod_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L27))
