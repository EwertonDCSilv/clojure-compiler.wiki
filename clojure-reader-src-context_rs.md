# `src/compiler/clojure-reader/src/context.rs`

> Generated from commit [`7fef2f6`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7fef2f626eeb801291bf2bf63e5ea1b15ce94882) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-reader/src](clojure-reader-src) · **Source:** [context.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs) · **Language:** Rust · **Lines:** 208 · **Functions:** 13 (13 documented)

## Overview

Immutable name-resolution snapshots for context-sensitive reader features.

Callers supply namespace, alias, Var and symbolic class bindings explicitly,
optionally selecting a pinned core identity profile.
Lookups never evaluate source, load classes, inspect the analyzer or consult
global state. Auto-keywords consume this contract through contextual/source
reading; ordinary `crate::read_all` remains structural.

## At a glance

- **Defines:** 1 enum, 13 method, 1 struct
- **Entry points** (public or exported): `Resolver::new`, `Resolver::with_clojure_core`, `Resolver::with_alias`, `Resolver::with_var`, `Resolver::with_class`, `Resolver::current_namespace`, `Resolver::resolve_alias`, `Resolver::resolve_var`, `Resolver::resolve_class`, `ReaderContext::resolve_namespace`, `ReaderContext::resolve_symbol`
- **Used by:** [source_context.rs](clojure-reader-src-source_context_rs) (12), [form_reader.rs](clojure-reader-src-form_reader_rs) (7), [lib.rs](clojure-reader-src-lib_rs) (7), [main.rs](clojure-native-cli-src-main_rs) (4), [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) (4), [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) (3), [project.rs](clojure-native-cli-src-project_rs) (2)
- **Depends on:** [lib.rs](clojure-syntax-src-lib_rs) (9), [lib.rs](clojure-diagnostics-src-lib_rs) (3), [lib.rs](clojure-span-src-lib_rs) (2)
- **Exercised by tests in:** [context.rs](clojure-reader-tests-context_rs) (30), [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) (18), [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) (13), [mod.rs](clojure-reader-tests-unit-namespaced_map-mod_rs) (8), [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) (5), [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) (4), [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) (3), [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) (3), [regex.rs](clojure-reader-tests-regex_rs) (2)

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L20) | struct | `Resolver` | Owned resolution environment corresponding to `LispReader.Resolver` lookups. |
| [30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L30) | method | `Resolver::new` | Creates an empty snapshot in `namespace`, with no implicit core bindings. |
| [45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L45) | method | `Resolver::with_clojure_core` | Adds pinned Clojure 1.12.5 core Var and default class identities. |
| [70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L70) | method | `Resolver::fresh_namespace` | Seeds a new namespace with the selected profile, excluding local bindings. |
| [80](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L80) | method | `Resolver::with_alias` | Returns a snapshot with `alias` mapped to `namespace`, replacing that key. |
| [86](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L86) | method | `Resolver::with_var` | Returns a snapshot mapping a source symbol to its supplied Var identity. |
| [92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L92) | method | `Resolver::without_var` | Removes one local Var identity for a literal core exclusion or rename. |
| [100](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L100) | method | `Resolver::with_class` | Returns a snapshot mapping a source symbol to a symbolic class identity. |
| [106](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L106) | method | `Resolver::current_namespace` | Returns the explicitly supplied current namespace. |
| [111](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L111) | method | `Resolver::resolve_alias` | Looks up an alias exactly; an unknown alias returns `None`. |
| [116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L116) | method | `Resolver::resolve_var` | Looks up a Var identity exactly, without namespace or alias inference. |
| [121](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L121) | method | `Resolver::resolve_class` | Looks up a symbolic class identity exactly, without JVM reflection. |
| [131](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L131) | enum | `ReaderContext` | Explicit choice between structural reading and a borrowed resolution snapshot. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L149) | method | `ReaderContext::resolve_namespace` | Returns the current namespace or strictly resolves a required alias. |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L189) | method | `ReaderContext::resolve_symbol` | Resolves an ordinary symbol identity, or preserves it in structural mode. |

## Items

### `Resolver`

**struct** · `pub` · [lines 20–26](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L20-L26)

```rust
pub struct Resolver
```

Owned resolution environment corresponding to `LispReader.Resolver` lookups.

Values represent identities, not live Vars or JVM classes. Consuming builders
create a new snapshot; an existing borrowed snapshot cannot change. Names must
use the reader's canonical namespace/name split; bindings are caller-validated.

**Used by** (15): `cmd_read` in [main.rs](clojure-native-cli-src-main_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L92)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L334)), `load_deps` in [project.rs](clojure-native-cli-src-project_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/project.rs#L238)), `(top level)` in [context.rs](clojure-reader-src-context_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L28)), `ReaderContext` in [context.rs](clojure-reader-src-context_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L136)), `(top level)` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L21)), `FormReader` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L44](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L44)), `for_source` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L74](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L74)), `(top level)` in [lib.rs](clojure-reader-src-lib_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L51)), `read_source` in [lib.rs](clojure-reader-src-lib_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L114)), `Reader` in [lib.rs](clojure-reader-src-lib_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L139)), `(top level)` in [source_context.rs](clojure-reader-src-source_context_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L8)) and 3 more  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (34): `read` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L6)), `each_source_file_starts_in_user_even_after_another_namespace` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L99)), `(top level)` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L3)), `fixed_context_matches_pinned_jvm_valid_fixture` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L9)), `malformed_tokens_and_missing_aliases_have_full_spans` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L42)), `source_context_changes_only_after_real_top_level_namespace_declarations` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L84)), `source_prefix_libspecs_metadata_and_alias_only_specs_are_static` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L117)), `nonliteral_declarations_do_not_invent_a_namespace_or_alias` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L137)), `(top level)` in [context.rs](clojure-reader-tests-context_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L3)), `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L22)), `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces` in [context.rs](clojure-reader-tests-context_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L40)), `resolution_snapshots_are_isolated_and_deterministic_across_threads` in [context.rs](clojure-reader-tests-context_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L83)) and 22 more  

| Member | Description |
| --- | --- |
| `namespace` | — |
| `aliases` | — |
| `vars` | — |
| `classes` | — |
| `core_profile` | — |

### `Resolver::new`

**method** · `pub` · in `impl Resolver` · [lines 30–38](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L30-L38)

```rust
pub fn new(namespace: impl Into<String>) -> Self
```

Creates an empty snapshot in `namespace`, with no implicit core bindings.

### `Resolver::with_clojure_core`

**method** · `pub` · in `impl Resolver` · [lines 45–67](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L45-L67)

```rust
pub fn with_clojure_core(mut self) -> Self
```

Adds pinned Clojure 1.12.5 core Var and default class identities.

Existing explicit bindings win. This opt-in profile performs no JVM calls,
class loading or runtime feature installation. Source-file reading carries
the profile, but not namespace-local bindings, into newly declared namespaces.

**Used by** (4): `cmd_read` in [main.rs](clojure-native-cli-src-main_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L92)), `cmd_build` in [main.rs](clojure-native-cli-src-main_rs) ([L334](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/main.rs#L334)), `load_deps` in [project.rs](clojure-native-cli-src-project_rs) ([L238](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/src/project.rs#L238)), `fresh_namespace` in [context.rs](clojure-reader-src-context_rs) ([L73](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L73))  
**Calls** (2): [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (5): `read` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L6)), `each_source_file_starts_in_user_even_after_another_namespace` in [mod.rs](clojure-native-cli-tests-unit-macroexpand-mod_rs) ([L99](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-native-cli/tests/unit/macroexpand/mod.rs#L99)), `source_resolution_tracks_static_bindings_without_leaking_namespaces` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L45)), `source_resolution_honors_core_exclusions_and_renamed_refers` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L78)), `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L236](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L236))  

### `Resolver::fresh_namespace`

**method** · `pub(crate)` · in `impl Resolver` · [lines 70–77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L70-L77)

```rust
pub(super) fn fresh_namespace(&self, namespace: &str) -> Self
```

Seeds a new namespace with the selected profile, excluding local bindings.

**Used by** (1): `after_form` in [source_context.rs](clojure-reader-src-source_context_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L35))  
**Calls** (1): [`with_clojure_core`](clojure-reader-src-context_rs)  

### `Resolver::with_alias`

**method** · `pub` · in `impl Resolver` · [lines 80–83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L80-L83)

```rust
pub fn with_alias(mut self, alias: impl Into<String>, namespace: impl Into<String>) -> Self
```

Returns a snapshot with `alias` mapped to `namespace`, replacing that key.

**Used by** (1): `require` in [source_context.rs](clojure-reader-src-source_context_rs) ([L119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L119))  
**Exercised by tests** (10): `fixed_context_matches_pinned_jvm_valid_fixture` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L9)), `malformed_tokens_and_missing_aliases_have_full_spans` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L42)), `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces` in [context.rs](clojure-reader-tests-context_rs) ([L40](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L40)), `resolution_snapshots_are_isolated_and_deterministic_across_threads` in [context.rs](clojure-reader-tests-context_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L83)), `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` in [context.rs](clojure-reader-tests-context_rs) ([L112](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L112)), `check` in [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/fuzz/invariants.rs#L63)), `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L136](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L136)), `printed` in [mod.rs](clojure-reader-tests-unit-namespaced_map-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L8)), `first_error` in [mod.rs](clojure-reader-tests-unit-namespaced_map-mod_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/namespaced_map/mod.rs#L20)), `spans_of` in [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/span_contract/mod.rs#L117))  

### `Resolver::with_var`

**method** · `pub` · in `impl Resolver` · [lines 86–89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L86-L89)

```rust
pub fn with_var(mut self, symbol: Name, identity: Name) -> Self
```

Returns a snapshot mapping a source symbol to its supplied Var identity.

**Used by** (2): `after_form` in [source_context.rs](clojure-reader-src-source_context_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L72)), `require` in [source_context.rs](clojure-reader-src-source_context_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L139))  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (4): `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L23)), `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` in [context.rs](clojure-reader-tests-context_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L113)), `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L138)), `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L235](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L235))  

### `Resolver::without_var`

**method** · `pub(crate)` · in `impl Resolver` · [lines 92–95](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L92-L95)

```rust
pub(super) fn without_var(mut self, symbol: &Name) -> Self
```

Removes one local Var identity for a literal core exclusion or rename.

**Used by** (1): `after_form` in [source_context.rs](clojure-reader-src-source_context_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L61))  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  

### `Resolver::with_class`

**method** · `pub` · in `impl Resolver` · [lines 100–103](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L100-L103)

```rust
pub fn with_class(mut self, symbol: Name, identity: Name) -> Self
```

Returns a snapshot mapping a source symbol to a symbolic class identity.

This neither checks class existence nor loads or instantiates a class.

**Used by** (1): `import` in [source_context.rs](clojure-reader-src-source_context_rs) ([L165](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L165))  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L27](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L27)), `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` in [context.rs](clojure-reader-tests-context_rs) ([L114](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L114)), `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L137))  

### `Resolver::current_namespace`

**method** · `pub` · in `impl Resolver` · [lines 106–108](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L106-L108)

```rust
pub fn current_namespace(&self) -> &str
```

Returns the explicitly supplied current namespace.

**Used by** (5): `resolve_namespace` in [context.rs](clojure-reader-src-context_rs) ([L158](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L158)), `resolve_symbol` in [context.rs](clojure-reader-src-context_rs) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L205)), `for_source` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L76)), `after_form` in [source_context.rs](clojure-reader-src-source_context_rs) ([L89](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L89)), `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L207](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L207))  
**Exercised by tests** (2): `source_context_changes_only_after_real_top_level_namespace_declarations` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L97)), `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L28))  

### `Resolver::resolve_alias`

**method** · `pub` · in `impl Resolver` · [lines 111–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L111-L113)

```rust
pub fn resolve_alias(&self, alias: &str) -> Option<&str>
```

Looks up an alias exactly; an unknown alias returns `None`.

**Used by** (3): `resolve_namespace` in [context.rs](clojure-reader-src-context_rs) ([L159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L159)), `resolve_symbol` in [context.rs](clojure-reader-src-context_rs) ([L198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L198)), `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L197](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L197))  
**Calls** (1): [`map`](clojure-span-src-lib_rs)  
**Exercised by tests** (3): `source_context_changes_only_after_real_top_level_namespace_declarations` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L98](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L98)), `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces` in [context.rs](clojure-reader-tests-context_rs) ([L41](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L41)), `resolution_snapshots_are_isolated_and_deterministic_across_threads` in [context.rs](clojure-reader-tests-context_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L85))  

### `Resolver::resolve_var`

**method** · `pub` · in `impl Resolver` · [lines 116–118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L116-L118)

```rust
pub fn resolve_var(&self, symbol: &Name) -> Option<&Name>
```

Looks up a Var identity exactly, without namespace or alias inference.

**Used by** (3): `resolve_symbol` in [context.rs](clojure-reader-src-context_rs) ([L203](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L203)), `after_form` in [source_context.rs](clojure-reader-src-source_context_rs) ([L70](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/source_context.rs#L70)), `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L205](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L205))  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L29)), `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` in [context.rs](clojure-reader-tests-context_rs) ([L126](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L126)), `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L233](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L233))  

### `Resolver::resolve_class`

**method** · `pub` · in `impl Resolver` · [lines 121–123](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L121-L123)

```rust
pub fn resolve_class(&self, symbol: &Name) -> Option<&Name>
```

Looks up a symbolic class identity exactly, without JVM reflection.

**Used by** (2): `resolve_symbol` in [context.rs](clojure-reader-src-context_rs) ([L193](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L193)), `quoted_symbol` in [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/syntax_quote.rs#L183))  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (1): `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L30))  

### `ReaderContext`

**enum** · `pub` · [lines 131–137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L131-L137)

```rust
pub enum ReaderContext<'a>
```

Explicit choice between structural reading and a borrowed resolution snapshot.

Auto-keywords (#10) and syntax quote (#11) consume this context. Namespaced maps
(#20) and metadata class resolution (#24) remain planned consumers.

**Used by** (9): `(top level)` in [context.rs](clojure-reader-src-context_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L139)), `(top level)` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L21](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L21)), `with_context` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L64](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L64)), `for_source` in [form_reader.rs](clojure-reader-src-form_reader_rs) ([L75](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/form_reader.rs#L75)), `(top level)` in [lib.rs](clojure-reader-src-lib_rs) ([L51](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L51)), `read_all_with_context` in [lib.rs](clojure-reader-src-lib_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L94)), `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L491](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L491)), `(top level)` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L23](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/namespaced_map.rs#L23)), `resolve_map_namespace` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/namespaced_map.rs#L82))  
**Calls** (1): [`Resolver`](clojure-reader-src-context_rs)  
**Exercised by tests** (16): `(top level)` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L3)), `fixed_context_matches_pinned_jvm_valid_fixture` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L13)), `malformed_tokens_and_missing_aliases_have_full_spans` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L45](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/auto_keywords.rs#L45)), `(top level)` in [context.rs](clojure-reader-tests-context_rs) ([L3](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L3)), `assert_fixture` in [context.rs](clojure-reader-tests-context_rs) ([L7](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L7)), `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L32](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L32)), `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces` in [context.rs](clojure-reader-tests-context_rs) ([L43](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L43)), `absent_context_fixture_stays_structural_and_rejects_required_resolution` in [context.rs](clojure-reader-tests-context_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L63)), `resolution_snapshots_are_isolated_and_deterministic_across_threads` in [context.rs](clojure-reader-tests-context_rs) ([L90](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L90)), `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` in [context.rs](clojure-reader-tests-context_rs) ([L116](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L116)), `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/syntax_quote.rs#L133)), `explicit_context_resolves_auto_keywords` in [mod.rs](clojure-reader-tests-unit-form_reader-mod_rs) ([L128](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/unit/form_reader/mod.rs#L128)) and 4 more  

| Member | Description |
| --- | --- |
| `Structural` | Preserve names as supplied; operations requiring a namespace diagnose it. |
| `Resolved` | Resolve only from this snapshot; no implicit fallback environment exists. |

### `ReaderContext::resolve_namespace`

**method** · `pub` · in `impl ReaderContext` · [lines 149–167](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L149-L167)

```rust
pub fn resolve_namespace(&self, alias: Option<&str>, span: Span) -> Result<&str, Diagnostic>
```

Returns the current namespace or strictly resolves a required alias.

`None` requests the current namespace. `Some(alias)` requires an existing
alias, unlike an ordinary qualified symbol whose namespace may be literal.

#### Errors

Returns E0023 in structural mode or E0024 for an unknown alias. The supplied
source-byte `span` is attached unchanged to either diagnostic.

**Used by** (2): `read_keyword` in [lib.rs](clojure-reader-src-lib_rs) ([L492](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/lib.rs#L492)), `resolve_map_namespace` in [namespaced_map.rs](clojure-reader-src-namespaced_map_rs) ([L83](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/namespaced_map.rs#L83))  
**Calls** (6): [`Diagnostic`](clojure-diagnostics-src-lib_rs), [`error`](clojure-diagnostics-src-lib_rs), [`with_span`](clojure-diagnostics-src-lib_rs), [`current_namespace`](clojure-reader-src-context_rs), [`resolve_alias`](clojure-reader-src-context_rs), [`Span`](clojure-span-src-lib_rs)  
**Exercised by tests** (2): `alias_fixture_expands_known_aliases_and_preserves_literal_namespaces` in [context.rs](clojure-reader-tests-context_rs) ([L50](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L50)), `absent_context_fixture_stays_structural_and_rejects_required_resolution` in [context.rs](clojure-reader-tests-context_rs) ([L71](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L71))  

### `ReaderContext::resolve_symbol`

**method** · `pub` · in `impl ReaderContext` · [lines 189–206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/src/context.rs#L189-L206)

```rust
pub fn resolve_symbol(&self, symbol: &Name) -> Name
```

Resolves an ordinary symbol identity, or preserves it in structural mode.

Class mappings take precedence. Qualified symbols expand known aliases and
otherwise preserve their literal namespace. Unqualified symbols use a Var
mapping, then the current namespace. Special forms, gensyms, constructor and
member syntax remain the responsibility of the consuming reader feature.

#### Examples

```rust
use clojure_reader::{ReaderContext, Resolver};
use clojure_syntax::Name;

let resolver = Resolver::new("app").with_alias("s", "clojure.string");
let context = ReaderContext::Resolved(&resolver);
assert_eq!(context.resolve_symbol(&Name::qualified("s", "join")),
           Name::qualified("clojure.string", "join"));
assert_eq!(ReaderContext::Structural.resolve_symbol(&Name::simple("x")),
           Name::simple("x"));
```

**Calls** (5): [`current_namespace`](clojure-reader-src-context_rs), [`resolve_alias`](clojure-reader-src-context_rs), [`resolve_class`](clojure-reader-src-context_rs), [`resolve_var`](clojure-reader-src-context_rs), [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `assert_fixture` in [context.rs](clojure-reader-tests-context_rs) ([L12](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L12)), `resolution_snapshots_are_isolated_and_deterministic_across_threads` in [context.rs](clojure-reader-tests-context_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L94)), `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` in [context.rs](clojure-reader-tests-context_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7fef2f626eeb801291bf2bf63e5ea1b15ce94882/src/compiler/clojure-reader/tests/context.rs#L118))
