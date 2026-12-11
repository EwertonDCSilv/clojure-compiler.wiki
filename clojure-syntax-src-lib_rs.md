# `src/compiler/clojure-syntax/src/lib.rs`

> Generated from commit [`7da6c85`](https://github.com/EwertonDCSilv/clojure-compiler/tree/7da6c85e79a293e349e688ecb8c7389f608f3496) by `scripts/wiki_reference`. Do not edit in the wiki; regenerate instead.

**Folder:** [src/compiler/clojure-syntax/src](clojure-syntax-src) · **Source:** [lib.rs](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs) · **Language:** Rust · **Lines:** 276 · **Functions:** 12 (10 documented)

## Overview

Source-level Clojure forms produced by the reader.

`Form` is deliberately structural: lists are not calls and symbols are not
resolved until `clojure-analyzer` consumes them. Every node is wrapped in
`SForm` so reader byte ranges survive macro expansion and diagnostics.
Symbols and keywords use owned strings in this bootstrap representation;
this is separate from the tagged native runtime ABI.

## At a glance

- **Defines:** 1 enum, 6 fn, 6 method, 1 struct, 4 trait impl method, 1 type
- **Entry points** (public or exported): `Name::simple`, `Name::qualified`, `Form::sym`, `Form::kw`, `Form::kind`, `Form::strip_meta`
- **Used by:** [cps.rs](clojure-analyzer-src-go_blocks-cps_rs) (45), [lib.rs](clojure-interp-src-lib_rs) (45), [pattern.rs](clojure-analyzer-src-destructure-pattern_rs) (44), [top_level.rs](clojure-analyzer-src-top_level_rs) (43), [destructure.rs](clojure-interp-src-destructure_rs) (41), [conditional.rs](clojure-analyzer-src-conditional_rs) (40), [definition.rs](clojure-native-cli-src-macroexpand-definition_rs) (36), [lib.rs](clojure-reader-src-lib_rs) (32), [associative.rs](clojure-analyzer-src-destructure-associative_rs) (29), [analysis.rs](clojure-analyzer-src-analysis_rs) (27), [interop.rs](clojure-analyzer-src-interop_rs) (27), [syntax_quote.rs](clojure-reader-src-syntax_quote_rs) (26) and 56 more files
- **Depends on:** [lib.rs](clojure-span-src-lib_rs) (3), [double_text.rs](clojure-syntax-src-double_text_rs) (1)
- **Exercised by tests in:** [mod.rs](clojure-reader-tests-unit-lib-mod_rs) (17), [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) (15), [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) (11), [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) (10), [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) (9), [context.rs](clojure-reader-tests-context_rs) (9), [invariants.rs](clojure-reader-tests-fuzz-invariants_rs) (8), [mod.rs](clojure-reader-tests-unit-span_contract-mod_rs) (8), [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) (7), [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) (7), [mod.rs](clojure-value-tests-unit-lib-mod_rs) (6), [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) (5) and 27 more files

## Contents

| Line | Kind | Name | Summary |
| ---: | --- | --- | --- |
| [16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L16) | type | `SForm` | A source-level form paired with its UTF-8 byte range. |
| [20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L20) | struct | `Name` | Symbol or keyword name, optionally qualified as `namespace/name`. |
| [37](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L37) | method | `Name::simple` | Creates an unqualified name. |
| [48](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L48) | method | `Name::qualified` | Creates a namespace-qualified name. |
| [57](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L57) | trait impl method | `Name::fmt` | *trait implementation; see the trait's documentation* |
| [66](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L66) | trait impl method | `Name::fmt` | *trait implementation; see the trait's documentation* |
| [76](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L76) | enum | `Form` | Structural source form. |
| [117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L117) | method | `Form::sym` | Creates an unqualified symbol form. |
| [122](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L122) | method | `Form::kw` | Creates an unqualified keyword form. |
| [127](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L127) | method | `Form::kind` | Returns a stable human-readable category for diagnostics. |
| [149](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L149) | method | `Form::strip_meta` | Recursively removes outer metadata wrappers. |
| [159](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L159) | trait impl method | `Form::fmt` | *trait implementation; see the trait's documentation* |
| [189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L189) | trait impl method | `Form::fmt` | *trait implementation; see the trait's documentation* |
| [198](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L198) | fn | `write_meta` | Writes `form` with its metadata as Clojure's `print-meta` does under `*print-meta*`: nothing for an empty map, `^tag` for a map whose only key is `:tag`, and `… |
| [212](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L212) | fn | `is_simple_keyword` | Whether `form` is the unqualified keyword `:name`. |
| [216](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L216) | fn | `write_seq` | *undocumented* |
| [232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L232) | fn | `write_float` | Writes a float so that the reader reads the same value back. |
| [242](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L242) | fn | `char_name` | *undocumented* |
| [256](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L256) | fn | `escape_str` | Escapes the characters Clojure's string printer escapes (`char-escape-string`); other control characters print as themselves, as on the JVM. |

## Items

### `SForm`

**type** · `pub` · [lines 16–16](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L16)

```rust
pub type SForm = Spanned<Form>;
```

A source-level form paired with its UTF-8 byte range.

**Used by** (450): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L15)), `analyze_body` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L118](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L118)), `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L137)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L254](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L254)), `core_extremum_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L430](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L430)), `resolve_call` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L455](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L455)), `analyze_seq` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L521](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L521)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L527](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L527)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L566](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L566)), `analyze_recur` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L613](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L613)), `make_lambda` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L697](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L697)), `analyze_try` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L724](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L724)) and 438 more  
**Calls** (2): [`Spanned`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (33): `read` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L6)), `form` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L5)), `items` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L11)), `map_with_repeated_keys` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L24)), `generated_bindings_keep_the_spans_of_their_source_elements` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L253](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L253)), `read` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L5)), `target` in [mod.rs](clojure-analyzer-tests-unit-protocol_interop-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/protocol_interop/mod.rs#L5)), `read` in [mod.rs](clojure-analyzer-tests-unit-quote-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/quote/mod.rs#L5)), `forms` in [mod.rs](clojure-analyzer-tests-unit-reflection-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/reflection/mod.rs#L5)), `form` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L6](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L6)), `vector_items` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L10)), `map_entries` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L17)) and 21 more  

### `Name`

**struct** · `pub` · [lines 20–25](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L20-L25)

```rust
pub struct Name
```

Symbol or keyword name, optionally qualified as `namespace/name`.

**Used by** (128): `Prim` in [ast.rs](clojure-analyzer-src-ast_rs) ([L432](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/ast.rs#L432)), `(top level)` in [binding.rs](clojure-analyzer-src-binding_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L17)), `analyze_user_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L85)), `global_index` in [binding.rs](clojure-analyzer-src-binding_rs) ([L146](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L146)), `(top level)` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L29)), `dispatch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L194](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L194)), `(top level)` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L18](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L18)), `core` in [comprehension.rs](clojure-analyzer-src-comprehension_rs) ([L117](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/comprehension.rs#L117)), `(top level)` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L31](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L31)), `assert` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L187)), `thunk_call` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L206](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L206)), `(top level)` in [core_names.rs](clojure-analyzer-src-core_names_rs) ([L10](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/core_names.rs#L10)) and 116 more  
**Exercised by tests** (24): `name` in [mod.rs](clojure-analyzer-tests-unit-core_names-mod_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/core_names/mod.rs#L5)), `var_form_interns_by_qualified_name_with_a_qualified_getter` in [mod.rs](clojure-analyzer-tests-unit-var_objects-mod_rs) ([L30](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/var_objects/mod.rs#L30)), `keyword_arguments_coerce_lists_and_keep_other_values` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L92)), `(top level)` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L5)), `fixed_context_matches_pinned_jvm_valid_fixture` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L20](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L20)), `structural_mode_requires_context_and_never_interprets_namespace_declarations` in [auto_keywords.rs](clojure-reader-tests-auto_keywords_rs) ([L77](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/auto_keywords.rs#L77)), `(top level)` in [context.rs](clojure-reader-tests-context_rs) ([L5](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L5)), `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L24)), `resolution_snapshots_are_isolated_and_deterministic_across_threads` in [context.rs](clojure-reader-tests-context_rs) ([L94](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L94)), `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` in [context.rs](clojure-reader-tests-context_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L113)), `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L134](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L134)), `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L231](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L231)) and 12 more  

| Member | Description |
| --- | --- |
| `ns` | Namespace before the slash, or `None` for an unqualified name. |
| `name` | Unqualified name component. |

### `Name::simple`

**method** · `pub` · in `impl Name` · [lines 37–42](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L37-L42)

```rust
pub fn simple(name: impl Into<String>) -> Self
```

Creates an unqualified name.

#### Examples

```rust
use clojure_syntax::Name;

assert_eq!(Name::simple("map").to_string(), "map");
```

**Used by** (22): `analyze_user_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L85](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L85)), `assert` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L187](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L187)), `named_entry` in [associative.rs](clojure-analyzer-src-destructure-associative_rs) ([L204](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/destructure/associative.rs#L204)), `quoted_class` in [interop.rs](clojure-analyzer-src-interop_rs) ([L210](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/interop.rs#L210)), `field_read` in [record_fields.rs](clojure-analyzer-src-record_fields_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/record_fields.rs#L33)), `map_factory` in [records.rs](clojure-analyzer-src-records_rs) ([L78](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L78)), `method_with_fields` in [records.rs](clojure-analyzer-src-records_rs) ([L145](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/records.rs#L145)), `test_form` in [type_names.rs](clojure-analyzer-src-type_names_rs) ([L269](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/type_names.rs#L269)), `named_read` in [destructure.rs](clojure-interp-src-destructure_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L138)), `name` in [destructure.rs](clojure-interp-src-destructure_rs) ([L274](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/destructure.rs#L274)), `gensym` in [gensym.rs](clojure-interp-src-gensym_rs) ([L72](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/gensym.rs#L72)), `sf_def` in [lib.rs](clojure-interp-src-lib_rs) ([L424](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/src/lib.rs#L424)) and 10 more  
**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (13): `keyword_arguments_coerce_lists_and_keep_other_values` in [mod.rs](clojure-interp-tests-unit-destructure-mod_rs) ([L92](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-interp/tests/unit/destructure/mod.rs#L92)), `namespace_fixture_resolves_explicit_vars_and_class_identities` in [context.rs](clojure-reader-tests-context_rs) ([L24](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L24)), `resolution_snapshots_are_isolated_and_deterministic_across_threads` in [context.rs](clojure-reader-tests-context_rs) ([L104](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L104)), `class_identity_precedes_var_and_alias_resolution_is_separate_from_var_lookup` in [context.rs](clojure-reader-tests-context_rs) ([L113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/context.rs#L113)), `expansion_matches_pinned_jvm_fixture_with_bijective_gensym_renaming` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L137](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L137)), `explicit_core_profile_preserves_caller_overrides_and_plain_resolver_is_empty` in [syntax_quote.rs](clojure-reader-tests-syntax_quote_rs) ([L232](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/syntax_quote.rs#L232)), `keyword` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L28)), `nested_wrappers_merge_outer_metadata_over_inner` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L33)), `invalid_descriptor_reports_its_own_span` in [mod.rs](clojure-reader-tests-unit-syntax_quote-mod_rs) ([L46](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/syntax_quote/mod.rs#L46)), `classifies_tags_by_their_name_component` in [mod.rs](clojure-reader-tests-unit-tagged_literal-mod_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/unit/tagged_literal/mod.rs#L15)), `type_names_and_callability_cover_runtime_values` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L132](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L132)), `maps_and_sets_compare_without_insertion_order` in [mod.rs](clojure-value-tests-unit-lib-mod_rs) ([L151](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-value/tests/unit/lib/mod.rs#L151)) and 1 more  

### `Name::qualified`

**method** · `pub` · in `impl Name` · [lines 48–53](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L48-L53)

```rust
pub fn qualified(ns: impl Into<String>, name: impl Into<String>) -> Self
```

Creates a namespace-qualified name.

The constructor does not validate slash placement; the reader owns token
syntax validation.

**Calls** (1): [`Name`](clojure-syntax-src-lib_rs)  

### `Name::fmt`

**trait impl method** · `private` · in `impl Display for Name` · [lines 57–62](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L57-L62)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `Name::fmt`

**trait impl method** · `private` · in `impl Debug for Name` · [lines 66–68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L66-L68)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `Form`

**enum** · `pub` · [lines 76–113](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L76-L113)

```rust
pub enum Form
```

Structural source form.

A `Form::List` is only data at this layer. Operator position, special forms,
lexical bindings, and calls are assigned meaning by `clojure-analyzer`.

**Used by** (309): `(top level)` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L15](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L15)), `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L139](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L139)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L263)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L532](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L532)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L571](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L571)), `analyze_with_open` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L762)), `analyze_fn` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L808](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L808)), `(top level)` in [binding.rs](clojure-analyzer-src-binding_rs) ([L17](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L17)), `analyze_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L33)), `analyze_user_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L84](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L84)), `analyze_set_global` in [binding.rs](clojure-analyzer-src-binding_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L174)), `(top level)` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L29](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L29)) and 297 more  
**Calls** (2): [`Name`](clojure-syntax-src-lib_rs), [`SForm`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (78): `split` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L13)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-comprehension-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/comprehension/mod.rs#L9)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-conditional-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/conditional/mod.rs#L9)), `items` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L13)), `map_with_repeated_keys` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L28](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L28)), `generated_bindings_keep_the_spans_of_their_source_elements` in [mod.rs](clojure-analyzer-tests-unit-destructure-mod_rs) ([L247](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/destructure/mod.rs#L247)), `extend_protocol_preserves_target_and_method_spans` in [mod.rs](clojure-analyzer-tests-unit-expand-mod_rs) ([L91](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/expand/mod.rs#L91)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-fn_conditions-mod_rs) ([L9](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/fn_conditions/mod.rs#L9)), `names_follow_the_namespace_alias_refer_and_full_name` in [mod.rs](clojure-analyzer-tests-unit-go_blocks-mod_rs) ([L22](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/go_blocks/mod.rs#L22)), `lowered` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L11)), `bridge_lowers_unregistered_classes_and_guards_registered_members` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L218)), `guarded_call_evaluates_receiver_and_arguments_once` in [mod.rs](clojure-analyzer-tests-unit-jvm_interop-mod_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/jvm_interop/mod.rs#L35)) and 66 more  

| Member | Description |
| --- | --- |
| `Nil` | The `nil` literal. |
| `Bool` | A boolean literal. |
| `Int` | A signed 64-bit integer literal. |
| `Float` | An IEEE-754 double-precision literal. |
| `Char` | A Unicode scalar-value character literal. |
| `Str` | An owned UTF-8 string literal after escape decoding. |
| `Regex` | Opaque regex token interior, retaining backslashes and escaped quotes. |
| `Symbol` | A symbol that may be namespace-qualified. |
| `Keyword` | A keyword that may be namespace-qualified. |
| `List` | Parenthesized forms in source order. |
| `Vector` | Bracketed forms in source order. |
| `Map` | Key/value pairs preserving reader order. |
| `Set` | Set elements preserving reader order at this stage. |
| `Meta` | Reader metadata (`^meta form`) attached to another form. |

### `Form::sym`

**method** · `pub` · in `impl Form` · [lines 117–119](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L117-L119)

```rust
pub fn sym(name: &str) -> Form
```

Creates an unqualified symbol form.

**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `Form::kw`

**method** · `pub` · in `impl Form` · [lines 122–124](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L122-L124)

```rust
pub fn kw(name: &str) -> Form
```

Creates an unqualified keyword form.

**Calls** (3): [`Form`](clojure-syntax-src-lib_rs), [`Name`](clojure-syntax-src-lib_rs), [`simple`](clojure-syntax-src-lib_rs)  

### `Form::kind`

**method** · `pub` · in `impl Form` · [lines 127–144](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L127-L144)

```rust
pub fn kind(&self) -> &'static str
```

Returns a stable human-readable category for diagnostics.

**Used by** (3): `assert` in [conditional.rs](clojure-analyzer-src-conditional_rs) ([L189](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/conditional.rs#L189)), `unsupported_literal` in [primitives.rs](clojure-analyzer-src-primitives_rs) ([L510](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/primitives.rs#L510)), `canonical_form` in [comparison.rs](clojure-test-support-src-comparison_rs) ([L68](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-test-support/src/comparison.rs#L68))  
**Calls** (2): [`map`](clojure-span-src-lib_rs), [`Form`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (3): `regex_literals_remain_distinct_from_strings_and_round_trip_verbatim` in [regex.rs](clojure-reader-tests-regex_rs) ([L19](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L19)), `regex_escapes_and_literal_newlines_are_not_string_decoded` in [regex.rs](clojure-reader-tests-regex_rs) ([L35](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L35)), `closed_pattern_validation_is_deferred_without_losing_type_or_raw_text` in [regex.rs](clojure-reader-tests-regex_rs) ([L61](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-reader/tests/regex.rs#L61))  

### `Form::strip_meta`

**method** · `pub` · in `impl Form` · [lines 149–154](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L149-L154)

```rust
pub fn strip_meta(&self) -> &Form
```

Recursively removes outer metadata wrappers.

Non-metadata forms are returned unchanged by reference.

**Used by** (134): `analyze` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L138](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L138)), `analyze_list` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L263](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L263)), `analyze_let` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L531](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L531)), `analyze_loop` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L570](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L570)), `analyze_with_open` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L762](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L762)), `analyze_fn` in [analysis.rs](clojure-analyzer-src-analysis_rs) ([L807](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/analysis.rs#L807)), `analyze_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L33](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L33)), `analyze_user_binding` in [binding.rs](clojure-analyzer-src-binding_rs) ([L97](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L97)), `analyze_set_global` in [binding.rs](clojure-analyzer-src-binding_rs) ([L174](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/binding.rs#L174)), `clause_head` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L82](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L82)), `parse_catch` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L96](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L96)), `split_try` in [catch_clauses.rs](clojure-analyzer-src-catch_clauses_rs) ([L133](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/src/catch_clauses.rs#L133)) and 122 more  
**Calls** (1): [`Form`](clojure-syntax-src-lib_rs)  
**Exercised by tests** (5): `split` in [mod.rs](clojure-analyzer-tests-unit-catch_clauses-mod_rs) ([L13](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/catch_clauses/mod.rs#L13)), `lowered` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L11](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L11)), `bridge_lowers_unregistered_classes_and_guards_registered_members` in [mod.rs](clojure-analyzer-tests-unit-interop-mod_rs) ([L218](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/interop/mod.rs#L218)), `expanded` in [mod.rs](clojure-analyzer-tests-unit-loops-mod_rs) ([L8](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-analyzer/tests/unit/loops/mod.rs#L8)), `strip_meta_descends_through_nested_metadata` in [mod.rs](clojure-syntax-tests-unit-lib-mod_rs) ([L63](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/tests/unit/lib/mod.rs#L63))  

### `Form::fmt`

**trait impl method** · `private` · in `impl Display for Form` · [lines 159–185](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L159-L185)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

**Calls** (5): [`Form`](clojure-syntax-src-lib_rs), [`escape_str`](clojure-syntax-src-lib_rs), [`write_float`](clojure-syntax-src-lib_rs), [`write_meta`](clojure-syntax-src-lib_rs), [`write_seq`](clojure-syntax-src-lib_rs)  

### `Form::fmt`

**trait impl method** · `private` · in `impl Debug for Form` · [lines 189–191](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L189-L191)

```rust
fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result
```

*trait implementation; see the trait's documentation.*

### `write_meta`

**fn** · `pub(crate)` · [lines 198–209](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L198-L209)

```rust
fn write_meta(f: &mut fmt::Formatter<'_>, meta: &Form, form: &Form) -> fmt::Result
```

Writes `form` with its metadata as Clojure's `print-meta` does under
`*print-meta*`: nothing for an empty map, `^tag` for a map whose only key
is `:tag`, and `^{...}` for any other map. A descriptor that is not a map
(only built outside the reader) keeps its own text.

**Used by** (1): `fmt` in [lib.rs](clojure-syntax-src-lib_rs) ([L183](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L183))  
**Calls** (2): [`Form`](clojure-syntax-src-lib_rs), [`is_simple_keyword`](clojure-syntax-src-lib_rs)  

### `is_simple_keyword`

**fn** · `pub(crate)` · [lines 212–214](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L212-L214)

```rust
fn is_simple_keyword(form: &Form, name: &str) -> bool
```

Whether `form` is the unqualified keyword `:name`.

**Used by** (1): `write_meta` in [lib.rs](clojure-syntax-src-lib_rs) ([L202](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L202))  
**Calls** (1): [`Form`](clojure-syntax-src-lib_rs)  

### `write_seq`

**fn** · `pub(crate)` · [lines 216–225](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L216-L225)

```rust
fn write_seq(f: &mut fmt::Formatter<'_>, open: &str, items: &[SForm], close: &str) -> fmt::Result
```

*undocumented.*

**Used by** (1): `fmt` in [lib.rs](clojure-syntax-src-lib_rs) ([L170](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L170))  
**Calls** (1): [`SForm`](clojure-syntax-src-lib_rs)  

### `write_float`

**fn** · `pub(crate)` · [lines 232–240](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L232-L240)

```rust
fn write_float(f: &mut fmt::Formatter<'_>, x: f64) -> fmt::Result
```

Writes a float so that the reader reads the same value back.

Non-finite values use Clojure's symbolic `##Inf`, `##-Inf`, and `##NaN`;
finite values use the `Double.toString` text, which always keeps a fraction
digit, so dumps do not change the form category and match the JVM.

**Used by** (1): `fmt` in [lib.rs](clojure-syntax-src-lib_rs) ([L164](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L164))  
**Calls** (1): [`java_double_text`](clojure-syntax-src-double_text_rs)  

### `char_name`

**fn** · `pub(crate)` · [lines 242–252](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L242-L252)

```rust
fn char_name(c: char) -> String
```

*undocumented.*

### `escape_str`

**fn** · `pub(crate)` · [lines 256–271](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L256-L271)

```rust
fn escape_str(s: &str) -> String
```

Escapes the characters Clojure's string printer escapes (`char-escape-string`);
other control characters print as themselves, as on the JVM.

**Used by** (1): `fmt` in [lib.rs](clojure-syntax-src-lib_rs) ([L166](https://github.com/EwertonDCSilv/clojure-compiler/blob/7da6c85e79a293e349e688ecb8c7389f608f3496/src/compiler/clojure-syntax/src/lib.rs#L166))  
**Calls** (1): [`len`](clojure-span-src-lib_rs)
